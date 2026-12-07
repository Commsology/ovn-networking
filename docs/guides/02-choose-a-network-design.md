# Choose a network design for OpenShift Virtualization VMs

Pick between secondary and primary networks, Layer 2, Layer 3 and localnet, and CUDN and UDN, for VMs that keep static or externally managed IP addresses.

By the end of this page you will be able to:

- pick a pattern for a VM from three selected patterns;
- read the design requirements and the cost of each;
- find the example manifest for each pattern and for each pattern that the design rules out.

## The three selected patterns

![Diagram of three patterns: VMs on a Layer 2 CUDN, a VM on a localnet CUDN that reaches a VPC subnet through a VNI, and a VM on a Layer 2 CUDN that reaches the VPC through a router pod.](images/02-choose-a-network-design.drawio.svg)

[Download the diagram (draw.io SVG)](images/02-choose-a-network-design.drawio.svg). Bold items are the three patterns. Each pattern has a number.

1. VM-to-VM traffic inside the cluster on a Layer 2 overlay ([example 01](../../examples/01-secondary-l2-cudn.yaml) with a CUDN, [example 02](../../examples/02-secondary-l2-udn.yaml) with a UDN).
2. A VM on the VPC subnet through a localnet ([example 21](../../examples/21-localnet-vpc-dhcp.yaml)).
3. Overlay VMs that reach the VPC through a router pod ([example 16](../../examples/16-l2-router-localnet.yaml)).

## Terms used on this page

The terms UDN, CUDN, NAD, Layer 2, Layer 3, localnet, primary and secondary are defined in [Understand VM networking in OpenShift Virtualization](01-understand-vm-networking.md). These terms are new here.

- **Masquerade binding:** a VM interface type on the pod network. The guest sees a private address, `10.0.2.2` in the tests, and the pod translates its traffic (NAT) to the pod IP.
- **Bridge binding:** a VM interface type that connects the guest directly to the network's L2 segment, so the guest has an address on that network.
- **VNI (Virtual Network Interface):** an IBM Cloud VPC object, a virtual network interface on a VPC subnet.
- **NNCP (NodeNetworkConfigurationPolicy):** an OpenShift object that sets host networking, such as an OVS bridge, through nmstate.
- **MTV (Migration Toolkit for Virtualization):** Red Hat's tool that migrates VMs from VMware to OpenShift Virtualization.

## How to pick

Answer these questions in order.

| Question | Answer | Pattern |
|---|---|---|
| Does the VM need to be on a physical VLAN, such as a VPC subnet with bare metal hosts and firewalls? | Yes | Localnet CUDN (example 21) |
| Does an overlay VM need to reach the VPC or the internet through a gateway? | Yes | Layer 2 CUDN with IPAM disabled, a pod router and a localnet (example 16) |
| Does the VM only talk to other VMs in the cluster? | Yes | Layer 2 CUDN for production (example 01), Layer 2 UDN for dev and test (example 02) |

A CUDN needs cluster-admin rights, so a network team can own it. A UDN lets a namespace owner create a network without a cluster administrator. A localnet must be a CUDN.

## Design requirements

Each requirement has a justification made of recorded results or cited statements. The Implication column states what the requirement costs.

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| OVN-NET-REQD-001 | Attach VMs to secondary networks and leave the default pod network in place. | <ul><li>`virtctl ssh` failed with EOF on VMs that used bridge binding on a primary Layer 2 network.</li><li>On a primary network a static guest IP broke connectivity because port security allowed only the IP that OVN allocated (see [Configure IP addressing](03-configure-ipam-for-vms.md)).</li><li>IPAM cannot be disabled on a primary network. This was not tested.</li></ul> | A VM with only secondary NICs has no Kubernetes Service path and no CoreDNS in its resolver (expected, not observed). The VM needs a Route, Ingress or NodePort to offer a service. |
| OVN-NET-REQD-002 | Use Layer 2 rather than Layer 3. | <ul><li>Layer 3 gives each node its own slice of the subnet, for example a /24 from a /16.</li><li>`allowPersistentIPs` is not supported on Layer 3, so a restart may give a different IP.</li><li>East-west ping between VMs on a primary Layer 3 network passed across nodes.</li></ul> | A Layer 2 network spans every node as one segment, so its address space is shared by the whole cluster. |
| OVN-NET-REQD-003 | Use a CUDN for production and for every localnet. Use a UDN for dev and test. | <ul><li>A UDN accepts only Layer 2 and Layer 3. The example 06 manifest records the refusal `spec.topology: Unsupported value: "Localnet": supported values: "Layer2", "Layer3"`.</li><li>A CUDN selects namespaces with a label selector and creates a NAD in each.</li></ul> | A cluster administrator creates every CUDN. |
| OVN-NET-REQD-004 | Use a localnet when a VM must be a native participant on a VPC subnet. | <ul><li>Cross-node ping, gateway reach and physical host reach passed with a VNI and a VLAN 101 attachment for each VM.</li></ul> | Each VM needs a VNI and a VLAN attachment on every host it can run on. See [Connect OpenShift Virtualization VMs to a VPC subnet](04-connect-vms-to-a-vpc-subnet.md). |
| OVN-NET-REQD-005 | Give a VM one NIC, on a secondary network, unless it must use cluster Services or CoreDNS. | <ul><li>A VM with a masquerade NIC and a secondary NIC passed every tested dimension, so a dual-NIC VM works.</li><li>The guest chooses the NIC for each destination with its own routing table.</li></ul> | A VM with two NICs needs routing set inside the guest. |

## What the design rules out

The manifests below are in the examples folder so that the choices can be compared. The [examples page](09-find-the-manifest-for-each-example.md) shows which result is recorded for each one.

| Pattern | Example | What the record shows |
|---|---|---|
| Default pod network only | [11](../../examples/11-default-masquerade.yaml) | Pod IP ping, internet and cluster service reach passed. The guest address is always `10.0.2.2`. |
| Primary Layer 2 | [07](../../examples/07-primary-l2-cudn.yaml), [08](../../examples/08-primary-l2-udn.yaml) | East-west, internet and physical egress passed. `virtctl ssh` failed. |
| Primary Layer 3 | [09](../../examples/09-primary-l3-cudn.yaml), [10](../../examples/10-primary-l3-udn.yaml) | East-west, internet and physical egress passed. |
| Secondary Layer 3 | [03](../../examples/03-secondary-l3-cudn.yaml), [04](../../examples/04-secondary-l3-udn.yaml) | Not in the test record. |
| Localnet with OVN IPAM | [05](../../examples/05-secondary-localnet-cudn.yaml) | The manifest header explains why IPAM on a VPC localnet needs extra steps. |
| Localnet as a UDN | [06](../../examples/06-secondary-localnet-udn.yaml) | The manifest records the refusal. |
| Pod network plus Layer 2 or localnet | [12](../../examples/12-masquerade-plus-l2-secondary.yaml), [13](../../examples/13-masquerade-plus-localnet-secondary.yaml) | All tested dimensions passed. |

## What happens when you apply a CUDN

1. `oc apply` creates the CUDN. OVN-Kubernetes reads its `namespaceSelector` and creates a NAD in each matching namespace.
2. A VM references the NAD through Multus. Kubernetes schedules the virt-launcher pod.
3. Multus calls OVN-Kubernetes, which creates a logical switch port for the VM.
4. With IPAM enabled, OVN allocates a MAC address and an IP address and turns on port security. The built-in DHCP responder answers the guest.
5. With IPAM disabled on a localnet, OVN allocates only a MAC address. The guest's DHCP request leaves through the localnet port to the VPC DHCP server.

Check the result with `oc get cudn,nad -A` and look for the network name. If no NAD appears, compare the namespace labels with the CUDN's selector using `oc get ns <namespace> --show-labels`.

## Rules that apply to every network

- A namespace labelled `k8s.ovn.org/primary-user-defined-network` with no primary network makes pods fail to schedule with `addLogicalPort failed: invalid primary network state`.
- A namespace has at most one primary network. It can have several secondary networks.
- A localnet needs host configuration, VPC configuration and a CUDN. [Connect OpenShift Virtualization VMs to a VPC subnet](04-connect-vms-to-a-vpc-subnet.md) lists them.

## Next steps

- [Configure IP addressing for OpenShift Virtualization VMs](03-configure-ipam-for-vms.md)

## Where these come from

The recorded results are in [Test results for 30 VM network combinations](../../vm_test.md). Check the Red Hat OpenShift documentation for your version for the supported fields of a UDN and a CUDN.
