# Configure IP addressing for OpenShift Virtualization VMs

Decide whether OVN-Kubernetes or the VM owns the IP address on a network, set `ipam.mode`, and check what OVN expects from a VM's port.

By the end of this page you will be able to:

- set IPAM to enabled or disabled for a network, and say what each choice changes;
- give a VM its address by DHCP from OVN, DHCP from the VPC, or a static address;
- read what OVN allocated to a VM's port and compare it with the guest.

## Where an address comes from

![Diagram of a DHCP request from a VM guest to the logical switch port, then either to the OVN DHCP responder when IPAM is enabled, or out the localnet port to the VPC DHCP server when IPAM is disabled.](images/03-configure-ipam-for-vms.drawio.svg)

[Download the diagram (draw.io SVG)](images/03-configure-ipam-for-vms.drawio.svg). Bold items are the path of a DHCP request. The grey frame is the IBM Cloud VPC outside the cluster.

1. The guest sends a DHCP discover on its NIC.
2. The logical switch port enforces port security.
3. With IPAM enabled, the OVN DHCP responder answers with the IP that OVN allocated.
4. With IPAM disabled, the request leaves through the localnet port to the VPC DHCP server.
5. With IPAM enabled, a frame whose source IP differs from the allocation is dropped.

## Terms used on this page

- **IPAM mode:** the `ipam.mode` field of a UDN or CUDN. `Enabled` is the default. `Disabled` is allowed only on secondary networks.
- **Logical switch port (LSP):** OVN's record of a VM's connection to a network. It holds the MAC address, the IP address and the port security rule.
- **Port security:** a rule on the LSP. OVN drops frames that do not match it.
- **DHCP responder:** a function of the OVN logical switch. It answers a guest's DHCP request without a DHCP server.
- **Static IP:** an address set inside the guest, for example with cloud-init `networkData`.
- **`ovn-nbctl`:** the command-line client of the OVN Northbound database, which holds the LSPs.

## What IPAM changes

| Mode | IP assignment | Port security | DHCP |
|---|---|---|---|
| Enabled | OVN allocates an IP from `subnets` | MAC and IP | OVN answers the guest |
| Disabled | None, MAC only | MAC only | None. A DHCP request passes through to the physical network |

In the test, a network with IPAM disabled showed an LSP with `addresses: ["02:ad:52:94:d1:fa"]`, a MAC with no IP. A network with IPAM enabled showed `addresses: ["0a:58:0a:21:0f:04 10.33.15.4"]`. A network with IPAM disabled takes no `subnets` field, and OVN-Kubernetes rejected one in the test.

## Choose the mode

| Scenario | IPAM mode | Reason |
|---|---|---|
| Layer 2 overlay, OVN gives out the IPs | Enabled | OVN is the whole network. |
| Layer 2 overlay, VMs keep static IPs (MTV migration) | Disabled | Port security checks the MAC only, so the guest keeps its IP. |
| Layer 2 overlay with a router pod | Disabled | A router forwards frames with other source and destination IPs. |
| Localnet on a VPC | Disabled | The VPC VNI holds the MAC and IP. |
| Localnet on a network with its own DHCP | Disabled | The external DHCP server gives out the IPs. |

The record gives no case where IPAM enabled is correct on a localnet, because another system manages addresses on the physical network.

## Three ways a VM gets its address

### OVN DHCP, with IPAM enabled

The guest sends a DHCP discover. OVN answers with the address it allocated to the port. In the test, the VM `vm-15a` had no `networkData`, received `10.33.15.3/24`, and the port security IP was `10.33.15.3`. Three pings from a test pod in the same namespace were all answered. [Example 15](../../examples/15-primary-l2-ip-addressing.yaml) holds the three VMs.

### Static IP, with IPAM enabled

A static IP breaks connectivity unless it equals the OVN allocation. Both tested static VMs booted and showed `Running` and `Ready`, and the guest showed the interface up with its address. Neither answered a ping.

| VM | Guest address | OVN port security IP | Result |
|---|---|---|---|
| `vm-15b` | `10.33.15.100/24` | `10.33.15.4` | 0 of 3 pings to `.4`; Host Unreachable for `.100` |
| `vm-15c` | `192.168.99.10/24` | `10.33.15.5` | 0 of 3 pings, and no gateway on that subnet |

The only symptom was silence. The cause shows only in OVN, with the check in the next section.

### Static IP or VPC DHCP, with IPAM disabled

With IPAM disabled on a Layer 2 network, two VMs with the static addresses `10.1.1.50/24` and `10.1.1.51/24` answered each other's pings, 3 of 3 each way. See [example 17](../../examples/17-secondary-l2-static-ip-mtv.yaml).

On a localnet with IPAM disabled, the VM sets the MAC of its VPC VNI and the VPC DHCP server answers with the VNI's IP, gateway and DNS. The manifest [example 21](../../examples/21-localnet-vpc-dhcp.yaml) sets no `networkData`, so the guest uses DHCP. To check the result, open the VM and look at `ip addr` for the VNI address and `ip route` for the VPC gateway.

## Step 1: Check what OVN expects for a port

Read the LSP of the VM. The command prints the MAC and IP that OVN allocated and the port security rule.

```bash
ovn-nbctl get Logical_Switch_Port <port-name> addresses port_security
```

`<port-name>` is the name of the LSP. List the ports of a network with `ovn-nbctl lsp-list <switch-name>`. Run these commands where you can reach the OVN Northbound database. How you reach it depends on your cluster.

With IPAM enabled, the output holds a MAC and an IP in both fields. With IPAM disabled, the output holds the MAC only. Compare the IP with `ip addr` inside the guest.

## Step 2: Trace a dropped frame

Trace a frame through the OVN pipeline to see where a mismatch drops it.

```bash
ovn-trace <datapath> 'inport=="<port>" && eth.src==<mac> && ip4.src==<guest-ip>'
```

`<datapath>` is the OVN logical switch. Read the result for the step where the frame drops.

## Keep the address across restarts

`ipam.lifecycle: Persistent` is meant to keep the IP in an `ipamclaims.k8s.cni.cncf.io` object, so that the same VM gets the same IP back after it is recreated. The test record lists persistent IPs as supported on Layer 2 and not on Layer 3, and shows no restart test. After you set it, restart a VM and compare its address.

## Why OVN IPAM does not suit a VPC localnet

The VPC fabric enforces the MAC and IP binding itself. Every frame on the VLAN must come from a MAC that the VPC issued through a VNI. OVN's own MAC and IP are invisible to the VPC. With IPAM enabled on a VPC localnet, five steps follow:

1. OVN assigns an IP, and a VNI must then be made to match it.
2. The VNI gets a different MAC, so the VM must be patched and restarted.
3. OVN supplies no gateway or DNS on a localnet, so `networkData` must supply them.
4. A recreated VM may get a different IP, so the VNI must be recreated.
5. `excludeSubnets` must list every reserved VPC address, and one missed address gives a conflicting allocation.

[Example 05](../../examples/05-secondary-localnet-cudn.yaml) records this pattern. [Example 21](../../examples/21-localnet-vpc-dhcp.yaml) creates the VNI first and sets IPAM to disabled.

## Next steps

- [Connect OpenShift Virtualization VMs to a VPC subnet](04-connect-vms-to-a-vpc-subnet.md)
- [Restrict traffic between OpenShift Virtualization VMs](05-restrict-traffic-between-vms.md)

## Where these come from

The recorded results are in [Test results for 30 VM network combinations](../../vm_test.md).
