# Expose OpenShift Virtualization VMs outside the cluster

Pick a way to reach a VM from outside the cluster, from virtctl to a VPC load balancer, and set up route advertisement so a VPC host reaches a primary L2 VM.

By the end of this tutorial you will have:

- a chosen access method for your VM's network type;
- a primary Layer 2 CUDN whose subnet is advertised to the VPC, with VPC custom routes that deliver traffic to the worker nodes;
- a check that a VPC host reaches the VM's UDN address.

## What you build

![Diagram of three external access paths: a VPC network load balancer to a localnet VM, a VPC application load balancer over custom routes and FRR to a VM on a primary Layer 2 network, and a MetalLB Service that reaches a VM on the pod network. Each path starts at a client.](images/06-reach-vms-from-outside.drawio.svg)

[Download the diagram (draw.io SVG)](images/06-reach-vms-from-outside.drawio.svg). Bold items are the access paths. Each has a number.

1. Localnet: the VPC network load balancer (NLB) targets the VM's VNI IP directly ([example 26](../../examples/26-vpc-nlb-localnet.yaml)).
2. Route advertisement: the VPC application load balancer (ALB) reaches the UDN IP over custom routes ([example 27](../../examples/27-vpc-alb-route-advertised.yaml)).
3. MetalLB: a `LoadBalancer` Service on the pod network ([example 28](../../examples/28-metallb-loadbalancer.yaml)).

## Terms used in this tutorial

- **NLB and ALB:** the IBM Cloud VPC network load balancer (Layer 4, TCP and UDP) and application load balancer (Layer 7, HTTP and HTTPS).
- **Route advertisement:** an OVN-Kubernetes feature that makes a user-defined network's subnet reachable from outside. OVN configures ingress flows on the node, and FRR exports the routes.
- **FRR (FRRouting):** the routing software that the MetalLB operator runs on each node.
- **BGP:** the routing protocol that FRR uses to advertise routes.
- **VPC custom route:** a route in a VPC routing table. The `deliver` action sends traffic for a destination to a next-hop IP. This VPC has no BGP listener, so custom routes stand in for BGP.
- **`RouteAdvertisements`:** the custom resource that selects which networks to advertise.
- **MetalLB:** an operator that gives `LoadBalancer` Services an address, in Layer 2 or BGP mode.
- **EgressIP:** an OVN-Kubernetes feature that gives pods in a namespace a fixed source IP for outbound traffic.
- **AdminPolicyBasedExternalRoute:** a custom resource that sends a namespace's outbound traffic to a chosen next hop.

## Choose a method

| Method | Layer | VM network | Needs | Example |
|---|---|---|---|---|
| `virtctl ssh` or `port-forward` | Tunnel through the API server | Any | Nothing | none |
| NodePort Service | 4 | Pod network (masquerade) | Nothing | [22](../../examples/22-rdp-access.yaml) |
| VPC NLB | 4, client IP kept | Localnet | VPC load balancer | [26](../../examples/26-vpc-nlb-localnet.yaml) |
| VPC ALB | 7, TLS | UDN with route advertisement | VPC load balancer, custom routes | [27](../../examples/27-vpc-alb-route-advertised.yaml) |
| MetalLB, Layer 2 or BGP | 4 | Pod network (masquerade) | MetalLB operator | [28](../../examples/28-metallb-loadbalancer.yaml) |
| Direct | 2 or 3 | Localnet or VPN | Reachability to the VM IP | [21](../../examples/21-localnet-vpc-dhcp.yaml) |

Where the VM's address lives decides the method. A localnet address is on the VPC subnet, so a VPC load balancer targets the VNI IP and no Kubernetes Service is needed. A route-advertised UDN address is reachable over custom routes, so a load balancer targets it the same way. A plain overlay address is not reachable from outside, so use a NodePort or MetalLB Service on the pod network, or add route advertisement or a localnet.

The manifests for examples 19 to 22 and 26 to 28 have no recorded result in the test record. Treat them as starting points and check each result with the steps in the manifest.

## Reach a VM with virtctl

`virtctl` tunnels through the Kubernetes API server, so it needs no network path to the VM.

```bash
virtctl ssh fedora@vm/<VM_NAME> -n <NAMESPACE>
virtctl port-forward vm/<VM_NAME> -n <NAMESPACE> 5555:3389
```

The second command forwards local port 5555 to port 3389 in the VM, for an RDP client. A tunnel through the API server carries all traffic, so for a long session use a Service. This command makes a NodePort Service for port 3389.

```bash
virtctl expose virtualmachine <VM_NAME> -n <NAMESPACE> \
  --name <VM_NAME>-rdp --port 3389 --target-port 3389 --type NodePort
```

The test record shows that `virtctl ssh` worked for secondary-network VMs and failed with EOF on a primary Layer 2 network with bridge binding.

## Step 1: Turn on route advertisement

The manifest header for [example 14](../../examples/14-primary-l2-route-advertisement.yaml) lists these changes. Install the MetalLB operator first, because it provides the FRR daemonset in `openshift-frr-k8s`. Then patch the network operator.

```bash
oc patch Network.operator.openshift.io cluster --type=merge \
  -p='{"spec":{"additionalRoutingCapabilities":{"providers":["FRR"]},
       "defaultNetwork":{"ovnKubernetesConfig":{"routeAdvertisements":"Enabled"}}}}'
```

The header records that on OpenShift 4.20 the network operator did not pass the flags on, so it edits the `ovnkube-config` config map in `openshift-ovn-kubernetes`. Add `enable-route-advertisements=true`, `enable-multi-network=true` and `advertised-udn-isolation-mode=loose` to its `[ovnkubernetesfeature]` section, then restart the OVN pods.

```bash
oc delete pods -n openshift-ovn-kubernetes -l app=ovnkube-control-plane
oc delete pods -n openshift-ovn-kubernetes -l app=ovnkube-node
```

## Step 2: Apply the network, the advertisement and the VM

Apply [example 14](../../examples/14-primary-l2-route-advertisement.yaml). It creates the override config map, a namespace with the `k8s.ovn.org/primary-user-defined-network` label, a primary Layer 2 CUDN with the subnet `10.50.0.0/24`, a `RouteAdvertisements` resource that selects CUDNs labelled `advertise: "true"`, an `FRRConfiguration`, and a VM. Check `oc get vmi -n example-14` for the VM's address. In the recorded test the VM's address was `10.50.0.3`.

## Step 3: Create VPC custom routes

The VPC delivers traffic for the UDN subnet to the worker nodes. Make one route for each node.

```bash
ibmcloud is vpc-routing-table-create <VPC> --name udn-l2-routes
ibmcloud is vpc-routing-table-route-create <VPC> udn-l2-routes \
  --name udn-route0 --action deliver --zone <ZONE> \
  --destination 10.50.0.0/24 --priority 1 --next-hop <NODE_IP_1>
ibmcloud is subnet-update <SUBNET_ID> --rt <ROUTING_TABLE_ID>
```

Repeat the route command with `<NODE_IP_2>` and the name `udn-route1`. `--priority 1` gives both routes the same priority. The last command attaches the table to the subnet.

## Step 4: Allow the traffic in the security group

```bash
ibmcloud is security-group-rule-add <SG> inbound tcp --remote 10.50.0.0/24
ibmcloud is security-group-rule-add <SG> inbound icmp --remote 10.50.0.0/24
```

## Step 5: Check from a VPC host

Ping the VM's UDN address from a VSI in the VPC. In the recorded test, a ping from a VPC VSI to `10.50.0.3` was answered.

## Other mechanisms

These have manifests or descriptions but no recorded result. Check the Red Hat documentation for your version before you rely on them.

- **Multiple isolated networks:** [example 29](../../examples/29-multi-cudn-primary-l2-route-advertisement.yaml) builds two primary Layer 2 CUDNs, `green-net` and `white-net`, from one `/16` and advertises both. The manifest states that VMs on different CUDNs cannot talk to each other. No ping result was recorded.
- **Public inbound access:** [example 19](../../examples/19-par-localnet.yaml) and [example 20](../../examples/20-par-l2-router-localnet.yaml) use a VPC public address range. A VPC ingress route sends traffic for the range to a router VM or pod, which rewrites the destination to the backend VMs.
- **Fixed outbound address:** an `EgressIP` gives a namespace a stable source IP. The IP must be on the node's primary subnet and nodes need an egress label. Not tested.
- **Chosen outbound gateway:** `AdminPolicyBasedExternalRoute` sends a namespace's traffic to a static next hop. Not tested.

## Clean up

```bash
oc delete -f <FILE_OF_EXAMPLE_14>
```

`<FILE_OF_EXAMPLE_14>` is the manifest of [example 14](../../examples/14-primary-l2-route-advertisement.yaml) that you applied.

Delete the VPC custom routes, the routing table and the security group rules that you added.

## Next steps

- [Troubleshoot VM networking in OpenShift Virtualization](08-troubleshoot-vm-networking.md)
- [Compare traffic behaviour of OpenShift Virtualization VMs](07-compare-traffic-behaviour.md)

## Where these come from

The recorded results are in [Test results for 30 VM network combinations](../../vm_test.md).
