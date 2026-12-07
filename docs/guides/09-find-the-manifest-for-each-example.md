# Find the OpenShift Virtualization example for each network

Match each of the 30 example manifests to its network pattern and its recorded test result, with a link to the manifest and its topology diagram.

By the end of this page you will be able to:

- open the manifest for a pattern and apply it;
- see which examples have a recorded result and which do not;
- read the environment that produced the results.

## The test environment

![Diagram of three bare metal nodes running OpenShift 4.20 with test VMs and a test pod, a VPC subnet with a gateway and a VNI for each localnet VM, and the results CSV.](images/09-find-the-manifest-for-each-example.drawio.svg)

[Download the diagram (draw.io SVG)](images/09-find-the-manifest-for-each-example.drawio.svg). Bold items are what produced the recorded results. The grey VPC items are the network that the localnet tests used.

1. Three bare metal nodes ran OpenShift 4.20.15 with OpenShift Virtualization 4.20.8.
2. Test VMs and test pods came from the example manifests.
3. Results went to `vm_test_results.csv`, which holds 50 rows.

## Terms used on this page

- **Manifest:** a YAML file in the `examples/` folder. Each starts with header comments that give its status, prerequisites, apply command, check command and clean-up command.
- **Recorded result:** a result in the test record (`vm_test.md` and `vm_test_results.csv`) or a results table in the manifest's own header.
- **Combination:** one of seven network combinations in [Compare traffic behaviour of OpenShift Virtualization VMs](07-compare-traffic-behaviour.md).

## How to use a manifest

Read the header first. Apply with the command that the header gives, for example `oc apply -f examples/21-localnet-vpc-dhcp.yaml`. Each header also gives a check command and a clean-up command. Several manifests need host or VPC configuration first, which the header lists.

## Selected patterns

| Example | Pattern | Recorded result |
|---|---|---|
| [01](../../examples/01-secondary-l2-cudn.yaml) | Secondary Layer 2, CUDN | None of its own. Combination 4 was inferred. |
| [02](../../examples/02-secondary-l2-udn.yaml) | Secondary Layer 2, UDN | None of its own. |
| [21](../../examples/21-localnet-vpc-dhcp.yaml) | Localnet CUDN with VPC DHCP | None of its own. Combination 5 passed with the same VNI and VLAN 101 pattern. |

## Patterns the design rules out

| Example | Pattern | Recorded result |
|---|---|---|
| [03](../../examples/03-secondary-l3-cudn.yaml), [04](../../examples/04-secondary-l3-udn.yaml) | Secondary Layer 3 | None. |
| [05](../../examples/05-secondary-localnet-cudn.yaml) | Localnet with OVN IPAM | None. The header explains the extra steps. |
| [06](../../examples/06-secondary-localnet-udn.yaml) | Localnet as a UDN | The header records the refusal message. |
| [07](../../examples/07-primary-l2-cudn.yaml), [08](../../examples/08-primary-l2-udn.yaml) | Primary Layer 2 | Combination 2 results. |
| [09](../../examples/09-primary-l3-cudn.yaml), [10](../../examples/10-primary-l3-udn.yaml) | Primary Layer 3 | Combination 3 results. |
| [11](../../examples/11-default-masquerade.yaml) | Default pod network | Combination 1 results. |
| [12](../../examples/12-masquerade-plus-l2-secondary.yaml) | Pod network and Layer 2 secondary | Combination 6 results. |
| [13](../../examples/13-masquerade-plus-localnet-secondary.yaml) | Pod network and localnet secondary | Combination 7 results. |

## Advanced patterns

| Example | Pattern | Recorded result |
|---|---|---|
| [14](../../examples/14-primary-l2-route-advertisement.yaml) | Primary Layer 2 with route advertisement | Ping from a VPC VSI answered. |
| [15](../../examples/15-primary-l2-ip-addressing.yaml) | DHCP and static IP on a primary network | Three VMs, pings recorded. |
| [16](../../examples/16-l2-router-localnet.yaml) | Overlay, pod router and localnet | None. |
| [17](../../examples/17-secondary-l2-static-ip-mtv.yaml) | Static IPs on an IPAM-disabled Layer 2 | Pings 3 of 3 each way. |
| [18](../../examples/18-networkpolicy-secondary-l2.yaml) | Policy on a secondary network | Results recorded. |
| [19](../../examples/19-par-localnet.yaml), [20](../../examples/20-par-l2-router-localnet.yaml) | Public inbound access through a public address range | None. |
| [22](../../examples/22-rdp-access.yaml) | RDP through `virtctl` and NodePort | None. |
| [23](../../examples/23-multinetworkpolicy.yaml) | MultiNetworkPolicy, IPAM on and off | Results in the header. |
| [24](../../examples/24-guest-firewall-cloud-init.yaml) | Guest firewall through cloud-init | None. A drop rule was tested in example 18. |
| [25](../../examples/25-mtv-migration-plan.yaml) | MTV plan template | Template. Replace the placeholders first. |
| [26](../../examples/26-vpc-nlb-localnet.yaml), [27](../../examples/27-vpc-alb-route-advertised.yaml) | VPC NLB and ALB | None. |
| [28](../../examples/28-metallb-loadbalancer.yaml) | MetalLB Service | None. The header says it may need validation on VPC bare metal. |
| [29](../../examples/29-multi-cudn-primary-l2-route-advertisement.yaml) | Two isolated primary CUDNs, advertised | Listed in the test record's matrix. No ping result. |
| [30](../../examples/30-networkpolicy-primary-l2.yaml) | NetworkPolicy on a primary Layer 2 | Behaviour listed in the test record's matrix. |

## Next steps

Return to [Plan OpenShift Virtualization VM networks on IBM Cloud](README.md) for the reading order.

## Where these come from

The recorded results are in [Test results for 30 VM network combinations](../../vm_test.md).
