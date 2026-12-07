# Plan OpenShift Virtualization VM networks on IBM Cloud

Choose and build networks for VMs in OpenShift Virtualization on IBM Cloud VPC with OVN-Kubernetes: design, addressing, localnet, policy, access and results.

By the end of this guide you will know:

- which network pattern fits a VM, and what each choice costs;
- how a VM gets its IP address and why a wrong static address fails silently;
- how to put a VM on a VPC subnet, restrict its traffic and reach it from outside;
- what the recorded tests showed for each combination and each example.

## The two selected secondary networks

![Diagram of two worker nodes in a VPC. VMs attach to a Layer 2 CUDN overlay between the nodes and to localnet CUDNs that reach a VPC subnet through a VNI for each VM.](images/README.drawio.svg)

[Download the diagram (draw.io SVG)](images/README.drawio.svg). Bold items are the two secondary networks that this guide selects. Each number is explained here.

1. VMs attach to secondary networks. The pod network stays in place.
2. Layer 2 CUDN: VM-to-VM traffic across nodes in Geneve tunnels.
3. Localnet CUDN: a VM on the VPC subnet, with a VNI for each VM.

## Terms used in this guide

- **OVN-Kubernetes:** the default network plug-in of OpenShift. It builds virtual switches and routers in the cluster.
- **UDN and CUDN:** a user-defined network in one namespace, and a user-defined network at cluster scope.
- **Layer 2, Layer 3, localnet:** the three network topologies. [Understand VM networking in OpenShift Virtualization](01-understand-vm-networking.md) defines each one.
- **VNI:** an IBM Cloud VPC virtual network interface, one for each VM on a localnet.

## Reading order

| Page | What it answers |
|---|---|
| [Understand VM networking in OpenShift Virtualization](01-understand-vm-networking.md) | How a VM sits in a pod, and how `virtctl` reaches it. |
| [Choose a network design for OpenShift Virtualization VMs](02-choose-a-network-design.md) | Which pattern to use, with design requirements and their costs. |
| [Configure IP addressing for OpenShift Virtualization VMs](03-configure-ipam-for-vms.md) | Where a VM's address comes from, and what port security drops. |
| [Connect OpenShift Virtualization VMs to a VPC subnet](04-connect-vms-to-a-vpc-subnet.md) | How to build a localnet, step by step. |
| [Restrict traffic between OpenShift Virtualization VMs](05-restrict-traffic-between-vms.md) | Which policy reaches which network. |
| [Expose OpenShift Virtualization VMs outside the cluster](06-reach-vms-from-outside.md) | How to reach a VM, including route advertisement. |
| [Compare traffic behaviour of OpenShift Virtualization VMs](07-compare-traffic-behaviour.md) | What seven combinations did in the tests. |
| [Troubleshoot VM networking in OpenShift Virtualization](08-troubleshoot-vm-networking.md) | Six checks and a symptom table. |
| [Find the OpenShift Virtualization example for each network](09-find-the-manifest-for-each-example.md) | Each of the 30 manifests and its recorded result. |

## Where the records are

The 30 manifests are in the examples folder, and [Find the OpenShift Virtualization example for each network](09-find-the-manifest-for-each-example.md) links each one. The test record is [Test results for 30 VM network combinations](../../vm_test.md), with the raw table in [vm_test_results.csv](../../vm_test_results.csv).

## Next steps

Start with [Understand VM networking in OpenShift Virtualization](01-understand-vm-networking.md).
