# Troubleshoot VM networking in OpenShift Virtualization

Find the cause of a VM with no network, a failed `virtctl ssh`, a policy that does not block, or a localnet that fails across nodes, and run the check for each.

By the end of this page you will be able to:

- run six checks in order, from the guest to the VPC;
- match a symptom to its likely cause;
- tell a design limit from a fault.

## Where to check

![Diagram of six checks in order: guest address and route, logical switch port, NAD and namespace labels, bridge mapping, VLAN attachment and VNI.](images/08-troubleshoot-vm-networking.drawio.svg)

[Download the diagram (draw.io SVG)](images/08-troubleshoot-vm-networking.drawio.svg). Bold items are the checks. Each number is the order to run it.

1. Guest address and route.
2. What OVN expects for the port.
3. NAD created and namespace labels match.
4. Bridge mapping on every candidate node.
5. VLAN attachment on the node that runs the VM.
6. VNI MAC and IP match the VM.

## Terms used on this page

The terms LSP, port security, NAD, NNCP, VNI and IPAM are defined in earlier pages of this guide. [Understand VM networking in OpenShift Virtualization](01-understand-vm-networking.md) and [Configure IP addressing for OpenShift Virtualization VMs](03-configure-ipam-for-vms.md) define them.

- **VLAN attachment:** an IBM Cloud object that attaches a VNI to a bare metal server on a VLAN.
- **`ovn-trace`:** a tool that follows a made-up packet through the OVN logical pipeline and prints where it is dropped.

## Run the checks

Run each command and read the field named.

```bash
# 1. In the guest
ip addr
ip route

# 2. What OVN expects for the VM's port (MAC, IP, port security)
ovn-nbctl get Logical_Switch_Port <port-name> addresses port_security

# 3. NAD in the namespace, and the namespace labels
oc get net-attach-def -n <namespace>
oc get ns <namespace> --show-labels

# 4. Bridge mappings applied on nodes
oc get nncp

# 5. VLAN attachments on the server that runs the VM
ibmcloud is bm-nics <server-id> --output json

# 6. VNIs in the VPC
ibmcloud is virtual-network-interfaces --output json
```

For check 2, compare the IP in `port_security` with the IP from check 1. For check 5, look for an attachment on the VLAN that the localnet uses. For check 6, compare the VNI's MAC and IP with the VM's `macAddress` and its address. To follow a dropped frame, use `ovn-trace`.

```bash
ovn-trace <datapath> 'inport=="<port>" && eth.src==<mac> && ip4.src==<guest-ip>'
```

`<datapath>` is the logical switch, `<port>` is the LSP name, `<mac>` is the guest MAC and `<guest-ip>` is the guest address. Run `ovn-nbctl` and `ovn-trace` where you can reach the OVN Northbound database. How you reach it depends on your cluster.

## Match the symptom to the cause

| Symptom | Likely cause | Check |
|---|---|---|
| The VM shows `Running` and `Ready` and has no network. | The guest IP differs from the IP that OVN allocated, and port security drops the traffic. This happened with static addresses on IPAM-enabled networks. | Checks 1 and 2. See [Configure IP addressing](03-configure-ipam-for-vms.md). |
| A localnet works on one node and fails across nodes. | The VPC has no forwarding entry for the VM, because the VNI or the VLAN attachment is missing for that node. | Checks 5 and 6. Each VM needs a VNI and an attachment on every node it may run on. |
| A VM on a Layer 2 secondary network cannot reach the internet. | The overlay has no gateway. This is by design. | Add a pod router ([example 16](../../examples/16-l2-router-localnet.yaml)) or a localnet ([example 21](../../examples/21-localnet-vpc-dhcp.yaml)). |
| `virtctl ssh` ends with EOF. | The VM is on a primary network with bridge binding. | Look for the namespace label `k8s.ovn.org/primary-user-defined-network`. Use `virtctl console`. |
| A MultiNetworkPolicy allow rule does not block other senders. | IPAM is disabled, so OVN has no IP to turn the selector into an ACL. | Check 2. If the output has a MAC only, use a guest firewall or separate networks. See [Restrict traffic between VMs](05-restrict-traffic-between-vms.md). |
| The VM boots with DHCP and gets no address. | IPAM is disabled, or the network has no `subnets`, so OVN's DHCP responder is not answering. | Read `ipam.mode` and `subnets` in the CUDN or UDN. With IPAM disabled, the guest needs a static address or an external DHCP server. |
| Two VMs on a secondary network ping each other and cannot reach pods on the default network. | A secondary network has no path to the pod network. | Expose the service with a Route, Ingress or NodePort. |
| The VM loses its network after a live migration. | The target node may lack the bridge mapping or the VLAN attachment. Not tested. | Check 4 on the target node, and check 5 for its VLAN attachment, before you migrate. |
| `oc apply` of a CUDN works and no NAD appears. | The namespace labels do not match the CUDN's `namespaceSelector`. | Check 3. |
| A pod fails with `addLogicalPort failed: invalid primary network state`. | The namespace has the primary-network label and no primary UDN or CUDN selects it. | Create a primary network for the namespace, or remove the label. |

## Next steps

- [Find the OpenShift Virtualization example for each network](09-find-the-manifest-for-each-example.md)

## Where these come from

The recorded results are in [Test results for 30 VM network combinations](../../vm_test.md).
