# Understand VM networking in OpenShift Virtualization

A VM in OpenShift Virtualization runs in a pod, and OVN-Kubernetes supplies its interfaces. This page explains the parts and how virtctl reaches it.

By the end of this page you will know:

- how a VM runs inside a virt-launcher pod on a worker node;
- what the default pod network, a secondary network and a primary network are;
- why `virtctl` reaches a VM without using the VM's own network interface;
- which VMware terms map to which OpenShift terms.

## How the parts fit together

![Diagram of the path from a virtctl client through the API server, virt-handler and the virt-launcher pod to the VM guest, with the default network under the pod and a secondary network under the VM.](images/01-understand-vm-networking.drawio.svg)

[Download the diagram (draw.io SVG)](images/01-understand-vm-networking.drawio.svg). Bold items are the parts of the VM networking path. Grey items are the default cluster network that already exists.

1. `virtctl` sends the request to the Kubernetes API server.
2. The API server passes the request to `virt-handler`, an agent that runs on the node.
3. `virt-handler` connects to the virt-launcher pod.
4. The pod carries the VM process and has an IP address on the default cluster network.
5. The VM guest has its own network interface.
6. The guest interface attaches to a secondary network.

## Terms used on this page

- **OVN-Kubernetes (OVN-K):** the network plug-in that OpenShift uses by default. It builds virtual switches and routers inside the cluster. Open Virtual Network (OVN) programs Open vSwitch (OVS) on every node.
- **Pod:** the smallest unit that Kubernetes schedules. A pod holds one or more containers and has an IP address on the default cluster network.
- **Namespace:** a named group of resources in a cluster. Access control and network isolation apply per namespace.
- **virt-launcher pod:** the pod that hosts one VM process. OpenShift Virtualization creates one for each running VM.
- **Multus:** a plug-in that gives a pod more than one network interface. OpenShift Virtualization uses it to attach a VM to a secondary network.
- **UDN (UserDefinedNetwork):** a custom network in one namespace. It has a Layer 2 or a Layer 3 topology.
- **CUDN (ClusterUserDefinedNetwork):** a custom network at cluster scope that can cover several namespaces. A cluster administrator creates it.
- **NAD (NetworkAttachmentDefinition):** the object that tells Multus how to attach to a network. A UDN or CUDN creates its NAD for you.
- **Primary network:** a user-defined network that replaces the default pod network for a namespace.
- **Secondary network:** a user-defined network that is added next to the default pod network.
- **Layer 2, Layer 3, localnet:** the three topologies. Layer 2 is one flat segment. Layer 3 gives each node its own subnet. Localnet connects to a physical VLAN through an OVS bridge on the node.
- **Overlay and underlay:** an overlay is a virtual network carried over the physical network in Geneve tunnels. An underlay is the physical network itself, which localnet uses.
- **Geneve:** the tunnel protocol that OVN uses to carry overlay traffic between nodes.
- **Port security:** an OVN check on each logical switch port. It drops frames whose source MAC address, and with IPAM enabled whose source IP address, differ from what OVN allocated to the port.
- **IPAM:** IP address management, OVN's allocation and tracking of IP addresses.

## Why a VM lives in a pod

OpenShift Virtualization is based on KubeVirt. It wraps each VM in a virt-launcher pod, which is a normal pod. Kubernetes monitoring, scheduling and API access talk to the pod. The VM's own interfaces can be on different networks from the pod.

Without a user-defined network, the pod has one interface on the default cluster network. Multus adds more interfaces. A user-defined network that is secondary adds an interface next to the default one. A primary user-defined network replaces the default one for the namespace.

## How virtctl reaches the VM

`virtctl ssh`, `virtctl console` and `virtctl port-forward` open a websocket tunnel through the API server. The API server proxies the tunnel to `virt-handler` on the node. `virt-handler` connects to the virt-launcher pod over the default cluster network. The VM's secondary interfaces are not on this path.

For that reason a VM can have any number of secondary networks and `virtctl` keeps working. A primary user-defined network changes the pod's own network, so the tunnel path needs checking. The recorded test found that `virtctl ssh` failed with an EOF error on VMs that used bridge binding on a primary Layer 2 network. [Choose a network design for OpenShift Virtualization VMs](02-choose-a-network-design.md) lists what else to check.

## Overlay and localnet compared

| | Overlay | Underlay (localnet) |
|---|---|---|
| What it is | A virtual network on top of the physical fabric | A connection to a physical VLAN |
| How traffic moves | Encapsulated in Geneve tunnels between nodes | Natively on the physical switch fabric |
| What it needs | IP connectivity between nodes | An OVS bridge, a bridge mapping, a physical NIC and a VLAN |
| Typical use | VM-to-VM traffic inside the cluster | A VM that talks to physical hosts, firewalls or VPC resources |

## VMware terms and OpenShift terms

This table is an approximate mapping for orientation. It is not an exact equivalence.

| VMware or traditional term | OpenShift or OVN term | Note |
|---|---|---|
| VLAN | Layer 2 UDN (virtual) or localnet (physical VLAN) | An overlay exists only inside the cluster |
| Physical switch | OVN logical switch | One for each network |
| Physical router | OVN logical router | Layer 3 topology |
| DHCP server | OVN IPAM and its built-in DHCP responder | Active only when IPAM is enabled |
| Port group | NAD | Created for you by a UDN or CUDN |
| Distributed switch | CUDN | Cluster scope |
| Standard switch on one host | UDN | One namespace |
| VM console | `virtctl console` or `virtctl ssh` | Goes through the Kubernetes API |

## Next steps

- [Choose a network design for OpenShift Virtualization VMs](02-choose-a-network-design.md)
- [Configure IP addressing for OpenShift Virtualization VMs](03-configure-ipam-for-vms.md)

## Where these come from

The statements on this page come from the project's test record, [Test results for 30 VM network combinations](../../vm_test.md). Check the Red Hat OpenShift documentation for your cluster's version for the definitions of UDN, CUDN and Multus.
