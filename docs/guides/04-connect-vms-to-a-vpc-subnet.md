# Connect OpenShift Virtualization VMs to a VPC subnet

Put a VM on an IBM Cloud VPC subnet with a localnet CUDN, a VNI and a VLAN attachment, so that VPC DHCP gives the VM its IP address, gateway and DNS.

By the end of this tutorial you will have:

- an OVS bridge mapping on every node that can run the VM;
- a localnet CUDN with IPAM disabled, on VLAN 101;
- a VNI and a VLAN attachment for each VM;
- a VM whose interface uses the VNI's MAC address and receives its IP, gateway and DNS from the VPC subnet's DHCP server.

## What you build

![Diagram of a bare metal worker node holding a VM, a localnet CUDN and an OVS bridge, a VLAN attachment on the server, and a VPC VNI and DHCP server in the VPC subnet.](images/04-connect-vms-to-a-vpc-subnet.drawio.svg)

[Download the diagram (draw.io SVG)](images/04-connect-vms-to-a-vpc-subnet.drawio.svg). Bold items are the layers you configure. Each has a number that matches a layer below.

1. Host: an NNCP creates the OVS bridge mapping.
2. Cluster: the localnet CUDN names the mapping and the VLAN.
3. VM: the interface takes the MAC address of its VNI.
4. VPC: one VNI and one VLAN attachment for each VM on each host.

## Before you begin

- You have an OpenShift cluster on IBM Cloud VPC bare metal servers, with OpenShift Virtualization and the NMState operator installed.
- An OVS bridge exists on every node and is attached to a physical NIC. The example manifest names it `br-vm-1`. This page does not create the bridge. Check with `oc get nncp`.
- You have the IBM Cloud CLI with the VPC plug-in, and a VPC subnet on the VLAN that the localnet uses.
- The placeholders in the steps are:
  - `<VNI_NAME>` is the name of the VNI, and `<SUBNET>` is the VPC subnet.
  - `<VM_IP>` is the address to reserve for the VM.
  - `<SECURITY_GROUP>` and `<VPC>` are the security group and the VPC.
  - `<SERVER_NAME>` is the bare metal server that runs the VM.

## Terms used in this tutorial

- **Localnet:** a topology that connects an OVN logical switch to a physical VLAN through an OVS bridge on the node. There is no Geneve tunnel.
- **OVS bridge:** a software switch on the node that holds the physical NIC.
- **Bridge mapping:** a link from a name (`physicalNetworkName`) to an OVS bridge. The CUDN uses the name.
- **VLAN attachment:** an IBM Cloud object that attaches a VNI to a bare metal server on a VLAN.
- **VNI:** a virtual network interface on a VPC subnet. It holds the MAC address and the IP address of the VM.
- **`allow-ip-spoofing`:** a VNI setting that lets the interface send frames with other source IP addresses. The router example sets it to `true`. The VM example sets it to `false`.

## Step 1: Map a physical network name to the bridge

Create the bridge mapping on all nodes. The CUDN in step 3 uses the name `example-21-physnet`. The name must match.

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: example-21-mapping
spec:
  desiredState:
    ovn:
      bridge-mappings:
      - localnet: example-21-physnet
        bridge: br-vm-1
        state: present
```

Apply the file, then check `oc get nncp`. The policy shows as available when each node has the mapping. A node without it loses the VM's network after a migration to that node, without an error.

## Step 2: Create a VNI for each VM

The VNI holds the address that the VPC gives the VM.

```bash
ibmcloud is virtual-network-interface-create --name <VNI_NAME> \
  --subnet <SUBNET> --rip-address <VM_IP> \
  --allow-ip-spoofing false --enable-infrastructure-nat true \
  --sgs <SECURITY_GROUP> --vpc <VPC>
```

`--rip-address` reserves the IP. The output includes the VNI's MAC address. Copy it, because step 5 sets it on the VM. A VNI MAC address looks like `02:00:0D:CB:7E:F9`.

## Step 3: Create the localnet CUDN

IPAM is disabled so that OVN does not allocate addresses. The `vlanID` is the VLAN of the attachments.

```yaml
apiVersion: k8s.ovn.org/v1
kind: ClusterUserDefinedNetwork
metadata:
  name: example-21-localnet
spec:
  namespaceSelector:
    matchExpressions:
    - key: kubernetes.io/metadata.name
      operator: In
      values:
        - example-21
  network:
    topology: Localnet
    localnet:
      role: Secondary
      physicalNetworkName: example-21-physnet
      vlanID: 101
      ipam:
        mode: Disabled
```

Check with `oc get cudn,nad -A`. A NAD named for the CUDN appears in the namespace `example-21`.

## Step 4: Attach the VNI to the server

The VLAN attachment connects the VNI to the server on the VLAN. Without it the VPC has no forwarding entry for the VM's IP and cross-node traffic fails.

```bash
ibmcloud is bm-nacc <SERVER_NAME> --interface-type vlan \
  --vlan 101 --vni <VNI_NAME> --name <VNI_NAME>-vlan101
```

Check with `ibmcloud is bm-nics <server-id>`. A VLAN attachment on VLAN 101 appears for the server.

## Step 5: Create the VM with the VNI's MAC address

Set `macAddress` to the VNI's MAC and attach the interface to the CUDN's NAD. Leave out `networkData` so the guest uses DHCP, and set `autoattachPodInterface: false` so that the guest sees only this interface.

```yaml
interfaces:
- name: localnet
  bridge: {}
  macAddress: "<VNI_MAC>"
```

The full manifest is [example 21](../../examples/21-localnet-vpc-dhcp.yaml). It pins each VM to the node that has its VLAN attachment with a `nodeSelector`.

## Step 6: Check the address

Open the VM with `virtctl ssh` and look at the interface. The address matches `<VM_IP>`, the default route points to the VPC subnet gateway and `/etc/resolv.conf` lists the VPC name servers. The manifest also checks internet access with `curl http://httpbin.org/ip`, which needs a public gateway on the subnet.

## Live migration and more nodes

A VM on a localnet needs the bridge mapping and a VLAN attachment on every node that it can move to. Create the attachment on the target host before the migration, or use `allow-to-float` on the VLAN attachment, which this page does not cover. The test record did not test live migration, so check it on your cluster.

## Clean up

Delete the VMs and the CUDN, delete the VLAN attachments and VNIs, then delete the bridge mapping policy.

```bash
oc delete -f <FILE_OF_EXAMPLE_21>
```

`<FILE_OF_EXAMPLE_21>` is the manifest of [example 21](../../examples/21-localnet-vpc-dhcp.yaml) that you applied.

## Next steps

- [Expose OpenShift Virtualization VMs outside the cluster](06-reach-vms-from-outside.md)
- [Troubleshoot VM networking in OpenShift Virtualization](08-troubleshoot-vm-networking.md)

## Where these come from

The recorded results are in [Test results for 30 VM network combinations](../../vm_test.md).
