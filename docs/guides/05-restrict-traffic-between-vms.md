# Restrict traffic between OpenShift Virtualization VMs

Find which controls filter a VM's pod and secondary networks, then apply a guest firewall or a MultiNetworkPolicy where Kubernetes policy does not reach.

By the end of this page you will be able to:

- say which policy type acts on which network of a VM;
- block inbound traffic on a secondary NIC with a firewall inside the guest;
- say when MultiNetworkPolicy works and when it silently does not.

## Which control reaches which network

![Diagram of two VMs with a pod NIC and a secondary NIC. Kubernetes NetworkPolicy and AdminNetworkPolicy act on the pod network. A guest nftables rule and MultiNetworkPolicy act on the secondary Layer 2 network.](images/05-restrict-traffic-between-vms.drawio.svg)

[Download the diagram (draw.io SVG)](images/05-restrict-traffic-between-vms.drawio.svg). Bold items are the controls and the networks they reach.

1. Each VM has a pod NIC and a secondary NIC.
2. Kubernetes NetworkPolicy and AdminNetworkPolicy act on the pod network.
3. Neither policy acted on the secondary network in the test.
4. MultiNetworkPolicy acts on the secondary network when OVN knows each IP.
5. A rule inside the guest acts on the NIC that it names.

## Terms used on this page

- **NetworkPolicy:** the Kubernetes policy object (`networking.k8s.io/v1`) that filters pod traffic by selector, port and protocol.
- **AdminNetworkPolicy (ANP):** a cluster-wide policy object (`policy.networking.k8s.io`) that an administrator sets.
- **MultiNetworkPolicy (MNP):** a separate custom resource (`k8s.cni.cncf.io/v1beta1`) that applies NetworkPolicy-style rules to a secondary network. It is not enabled by default.
- **ACL:** an OVN access control list on a logical switch port. OVN builds one from a policy.
- **nftables:** the Linux packet filter. A rule in the guest filters traffic in the guest, not in OVN.

## Results by policy type

| Policy type | Default pod network | Secondary, IPAM enabled | Secondary, IPAM disabled |
|---|---|---|---|
| NetworkPolicy | Blocked traffic in the test | No effect in the test | No effect in the test |
| AdminNetworkPolicy | Blocked traffic in the test | Not tested | No effect in the test |
| MultiNetworkPolicy | Not applicable | Blocked the unwanted sender | Did not block the unwanted sender |
| Guest nftables rule | Not tested | Not tested | Blocked inbound traffic |

## What the secondary-network test showed

Two VMs had a secondary Layer 2 network with IPAM disabled. Their addresses were `10.1.1.60` and `10.1.1.61`, and each had a masquerade NIC on the pod network. See [example 18](../../examples/18-networkpolicy-secondary-l2.yaml).

| State | Ping to 8.8.8.8 on the pod network | Ping between the VMs on the secondary network |
|---|---|---|
| Deny-all NetworkPolicy active | 0 of 3 answered | 3 of 3 answered |
| Deny-all NetworkPolicy removed | 3 of 3 answered | 3 of 3 answered |
| Deny-all AdminNetworkPolicy active | 0 of 3 answered | 3 of 3 answered |
| Guest nftables drop rule on `enp2s0` | not tested | 0 of 3 answered |
| After `nft flush ruleset` | not tested | 3 of 3 answered |

The test record concludes that the two Kubernetes policy types apply to the pod network only.

## Step 1: Block inbound traffic on the secondary NIC

Add a rule in the guest. The rule drops inbound traffic that arrives on the secondary NIC. It needs an `inet filter` table with an input chain, which example 24 creates. The test used this rule.

```bash
nft add rule inet filter input iifname enp2s0 drop
```

`iifname enp2s0` selects traffic that arrives on the secondary interface. The pod interface `enp1s0` is not named, so it stays unfiltered. Ping from the other VM. It gets no answer. To remove the rule, run `nft flush ruleset`. Ping again. It gets answers.

[Example 24](../../examples/24-guest-firewall-cloud-init.yaml) installs a longer rule set through cloud-init. It accepts established connections, ICMP echo, TCP 22 and TCP 8080 on `enp2s0` and drops the rest. The record does not hold a result for example 24. After you apply it, check that `ping -c3 10.1.2.60` and `curl 10.1.2.60:8080` from the other VM work and that port 9999 times out. For rules that survive a reboot, save them to `/etc/nftables.conf` and enable the `nftables` service.

## Step 2: Separate security zones with separate networks

Create one UDN for each security zone. VMs on different UDNs are on different OVN logical switches, so they have no L2 path to each other. This is the cluster-level equivalent of separate VLANs. It was described in the test record and not run as a test.

## Step 3: Use MultiNetworkPolicy on IPAM-enabled networks

Enable the feature, then wait for its definition to exist.

```bash
oc patch network.operator.openshift.io cluster --type merge -p '{"spec":{"useMultiNetworkPolicy":true}}'
oc get crd multi-networkpolicies.k8s.cni.cncf.io
```

The second command lists the CRD when the feature is on. [Example 23](../../examples/23-multinetworkpolicy.yaml) has two Layer 2 networks, one with IPAM enabled and one with IPAM disabled, and a policy that denies all ingress except from `vm-23a`. The manifest records these results.

| Direction | IPAM enabled | IPAM disabled |
|---|---|---|
| `vm-23a` to `vm-23b` | Allowed, 3 of 3 | Allowed, 3 of 3 |
| `vm-23b` to `vm-23a` | Blocked, 0 of 3 | Allowed, 3 of 3 |

With IPAM disabled, the LSP holds no IP, so OVN cannot turn the pod selector into an IP-based ACL. The selective allow silently turned into allow-all. The manifest notes that a blanket deny-all with an empty `ingress` list needs no IP match, and that it works in both modes. That deny-all case is not in the recorded results. Check it with a ping after you apply it.

## NetworkPolicy on a primary network

On a primary network, OVN-Kubernetes manages the VM's main interface, so standard NetworkPolicy applies to it. The test record lists [example 30](../../examples/30-networkpolicy-primary-l2.yaml) with this result: a policy that allows only TCP 8080 let `curl` on 8080 through and blocked ping and other ports. The namespace needs the `k8s.ovn.org/primary-user-defined-network` label when it is created.

## Next steps

- [Expose OpenShift Virtualization VMs outside the cluster](06-reach-vms-from-outside.md)
- [Troubleshoot VM networking in OpenShift Virtualization](08-troubleshoot-vm-networking.md)

## Where these come from

The recorded results are in [Test results for 30 VM network combinations](../../vm_test.md).
