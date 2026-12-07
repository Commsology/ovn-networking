# Compare traffic behaviour of OpenShift Virtualization VMs

Read the recorded results for seven VM network combinations: east-west, internet, cluster pods, physical hosts, Services, live migration and DNS.

By the end of this page you will know:

- which of seven combinations were tested and what each result was;
- which dimensions were not tested or were inferred;
- which results differ from what the design expected.

## The network planes a VM uses

![Diagram of a VM with a pod-network NIC and a secondary NIC reaching the internet through the pod network, other VMs through a Layer 2 secondary network, and a VPC subnet through a localnet secondary network.](images/07-compare-traffic-behaviour.drawio.svg)

[Download the diagram (draw.io SVG)](images/07-compare-traffic-behaviour.drawio.svg). Bold items are the planes that the seven combinations use.

1. A VM with a pod-network NIC and a secondary NIC.
2. Pod network: internet egress through node SNAT.
3. Layer 2 secondary: overlay only, no gateway.
4. Localnet secondary: native VLAN, with a VNI for each VM.

## Terms used on this page

- **Combination:** one choice of primary and secondary network for a VM. The seven are in the table in the next section.
- **SNAT:** source network address translation. The node rewrites the source IP of outbound packets to the node IP.
- **Masquerade:** the VM interface type on the pod network. The pod translates the guest's traffic to the pod IP.
- **East-west:** traffic between workloads inside the cluster.
- **Egress:** traffic that leaves a workload for another network.
- **CoreDNS:** the cluster DNS service at `172.30.0.10` in these tests.

## The seven combinations

The tests ran on a three-node OpenShift 4.20.15 cluster with OpenShift Virtualization 4.20.8 on IBM Cloud VPC bare metal servers. Test names in this guide follow the test record's numbering.

| Combination | East-west across nodes | Internet | Cluster pods | Physical hosts |
|---|---|---|---|---|
| 1. Default pod network, masquerade | Passed | HTTP 200 | HTTP 200 | `8.8.8.8` passed; `161.26.0.7` failed |
| 2. Primary Layer 2 network | Passed | HTTP 200 | Blocked | `8.8.8.8` passed |
| 3. Primary Layer 3 network | Passed | HTTP 200 | Blocked | `8.8.8.8` passed |
| 4. Layer 2 secondary only | Inferred from combination 6 | Expected blocked | Expected blocked | Expected blocked |
| 5. Localnet secondary only | Passed | VPC gateway reached | Expected blocked | Passed |
| 6. Pod network and Layer 2 secondary | Passed on both | HTTP 200 | HTTP 200 | `8.8.8.8` passed |
| 7. Pod network and localnet secondary | Passed on both | HTTP 200 | HTTP 200 | Passed on both NICs |

"Expected" means the record states the result from the design and no test produced it. "Blocked" in combinations 2 and 3 means a `curl` to a ClusterIP Service in another namespace on the default network timed out.

## Results that differ from the design's expectations

- **Primary networks reached the internet.** The design expected no outbound path on primary Layer 2 and Layer 3 networks. A VM or pod on either one fetched external URLs and pinged `8.8.8.8`. Isolation from other namespaces on the default network held. The record states that OVN-Kubernetes routes this traffic through the node's external interface.
- **IBM Cloud private DNS failed through the node.** From combination 1, `161.26.0.7` was not reachable through masquerade and node SNAT, while `8.8.8.8` was.
- **CoreDNS answered with "recursion not available" on primary networks.** CoreDNS at `172.30.0.10` responded to queries from VMs and pods on primary Layer 2 and Layer 3 networks. The record states that this may prevent external name resolution. No result for an external name was recorded there, and cluster-internal names such as `kubernetes.default.svc.cluster.local` were not tested there.
- **`virtctl ssh` failed on primary networks with bridge binding.** The websocket connection ended with EOF. Use `virtctl console`, or `oc exec` into a test pod in the same namespace.

## Combinations 1, 6 and 7: the pod network stays

DNS in combinations 1, 6 and 7 resolved `kubernetes.default.svc.cluster.local`. In combinations 1 and 6, `google.com` also resolved. With a pod-network NIC the VM reaches cluster Services, and standard NetworkPolicy applies to pod IPs. In combination 7 the localnet NIC reached the gateway natively with the VNI and VLAN attachment, and the masquerade NIC reached `8.8.8.8` through node SNAT. The guest's own routing table decides which NIC a destination uses.

## Combinations 4 and 5: no pod-network NIC

A VM that has only a secondary NIC is the usual output of an MTV migration. The virt-launcher pod still has a pod IP, but no interface from it is passed into the guest. Kubernetes Services target the pod IP, not the VM's secondary address, so the record marks Service reachability as expected broken. No test produced that result. `virtctl` keeps working because it uses the pod. Combination 5 passed same-node and cross-node ping, gateway reach and physical host reach once each VM had a VNI and a VLAN 101 attachment.

## Live migration and Services

No live migration was run. A `nodeSelector` on the test VMs prevented scheduling elsewhere, and the record marks it blocked or not tested for every combination. Service reachability was not tested for combinations 1 and 2. The design's statements that live migration is supported, and that a migration needs the bridge mapping and VLAN attachment on the target node, are untested. Check both on your cluster before a production migration.

## Next steps

- [Connect OpenShift Virtualization VMs to a VPC subnet](04-connect-vms-to-a-vpc-subnet.md)
- [Find the OpenShift Virtualization example for each network](09-find-the-manifest-for-each-example.md)

## Where these come from

The recorded results are in [Test results for 30 VM network combinations](../../vm_test.md).
