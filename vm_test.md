# OCP Virtualization — VM Networking Combinations

Reference document covering all primary and secondary network combinations for VMs running in OpenShift Virtualization (OCP Virt / KubeVirt). For each combination, traffic behaviour is described across eight dimensions.

> **Verified on**: OCP 4.20.15 / OCP Virt 4.20.8 / OVN-Kubernetes — lab cluster (3-node converged, IBM Cloud VPC bare metal, eu-gb-1) — 2026-04-08. See `vm_test_results.csv` for full test data.

![Diagram of a VM in a virt-launcher pod on a bare metal worker node with up to two NICs. The default pod network with masquerade reaches the internet through the node address. A primary user defined network, a Layer 2 secondary network over Geneve and a localnet secondary network are the other attachment points. The localnet network reaches a VPC subnet through a VNI for each VM.](docs/guides/images/vm_test.drawio.svg)

[Download the diagram (draw.io SVG)](docs/guides/images/vm_test.drawio.svg) to open and edit it in draw.io. Bold labels are the four network types that the seven combinations use. Each number matches a line of the key. Layout file: [vm_test.json](docs/guides/diagrams/vm_test.json).

Key to the diagram:

1. The default pod network with masquerade is used by combinations 1, 6 and 7.
2. A primary user defined network (UDN), Layer 2 or Layer 3, is used by combinations 2 and 3.
3. A Layer 2 secondary network over Geneve is used by combinations 4 and 6.
4. A localnet secondary network to a VLAN of the VPC is used by combinations 5 and 7.

---

## Key Concepts

| Term | Meaning |
|---|---|
| **virt-launcher pod** | The pod wrapping each VM. Always has a primary pod network IP even if the VM itself does not see it. |
| **Masquerade binding** | Default binding for VM NICs on the pod network. VM sees internal gateway `10.0.2.2`; iptables NATs traffic to the pod IP. |
| **UDN** | User Defined Network — an OVN-Kubernetes construct replacing or supplementing the default pod network with a tenant-isolated L2 or L3 segment. |
| **Localnet** | OVN-K secondary network type that connects a logical switch directly to a physical VLAN via a `localnet` port and OVS bridge mapping on each node. No Geneve encapsulation. |
| **L2 secondary** | OVN-K secondary network providing a flat L2 segment across the cluster, encapsulated over Geneve. Not connected to the physical underlay. |
| **Pod network** | The default cluster network (OVN-Kubernetes). Every virt-launcher pod has a pod IP on this network regardless of what the VM sees. |

---

## Combination 1 — Default Pod Network (Masquerade)

VM has a single NIC on the pod network using masquerade binding. This is the cluster-native pattern.

### Topology

```
VM (10.0.2.2/24)
  └─ iptables MASQ ──► pod IP (172.16.x.x)
                          └─ OVN-K Geneve overlay
                                └─ node SNAT ──► internet
```

### Traffic Dimensions

**East-west (same node)**
Traffic from VM leaves via masquerade NAT to pod IP, then enters the OVN-K logical switch. Even for VMs co-located on the same node, traffic is not short-circuited — it traverses the OVN logical switch. Source seen by destination is the pod IP.

**East-west (cross-node)**
Pod IP is routed via OVN-K's Geneve tunnel to the destination node. Source seen by destination is the pod IP. No L2 adjacency between pods.

**Egress to internet**
VM → masquerade NAT → pod IP → OVN-K → node iptables SNAT → node IP → internet. Two NAT hops. Return traffic is tracked via conntrack on both the pod and node.

**Egress to other cluster pods/VMs**
Routed via OVN-K overlay. Destination sees the VM's pod IP as source. NetworkPolicy rules apply on pod IPs and work correctly.

**Egress to physical/external hosts**
Exits via node IP (SNAT). External hosts see the node IP, not the pod IP or VM's internal address.

**K8s Service reachability**
Fully functional. Services and Routes target the pod IP. Ingress controllers reach the VM via pod IP. Standard cluster-native behaviour.

**Live migration**
Supported with masquerade. OVN-K migrates the logical port; the pod IP follows the VM. Existing TCP connections may break during migration (no transparent handoff).

**DNS**
CoreDNS. Standard cluster DNS. VM resolves via the cluster DNS resolver injected at pod level.

---

## Combination 2 — Primary UDN, Layer 2

The default pod network is replaced by a UDN L2 segment as the primary interface. VM gets an IP on the UDN L2 subnet directly.

### Topology

```
VM (UDN L2 IP)
  └─ OVN logical switch (UDN L2 segment) ──► other VMs on same UDN (L2 switched)
                                          └─ UDN L2 GW (if configured) ──► egress
```

### Traffic Dimensions

**East-west (same node)**
Switched at the OVN UDN logical switch. VMs see each other's UDN IPs directly. ARP works across the segment. No masquerade — source IP is the VM's actual UDN IP.

**East-west (cross-node)**
OVN logical switch spans nodes via Geneve encapsulation, but this is transparent to the VM. VM-to-VM traffic on the same UDN L2 segment is switched — no routing hop, same subnet.

**Egress to internet**
~~No implicit egress path.~~ **Verified (OCP 4.20):** Internet egress works — pods and VMs on a primary UDN L2 can reach external hosts. OVN-K appears to provide implicit north-south routing via the node's physical interface, even for UDN primary networks. HTTP requests to external URLs succeed. This behaviour may differ from earlier OCP versions or future releases where UDN isolation was/is stricter.

**Egress to other cluster pods/VMs**
Blocked by default. UDN provides namespace-level network isolation. Pods on the default network or other UDNs are not reachable. **Verified:** curl to a ClusterIP service in a different namespace on the default pod network times out as expected.

**Egress to physical/external hosts**
~~Not possible without explicit configuration.~~ **Verified (OCP 4.20):** Physical host egress works — ping to 8.8.8.8 succeeds from UDN L2 primary pods/VMs. OVN-K routes through the node's external interface.

**K8s Service reachability**
Partially functional. The virt-launcher pod still has a pod IP on the default network at the infrastructure level, so cluster-internal infrastructure (e.g. API server) continues to function. However, Services targeting the VM will resolve to the pod IP, and whether that reaches the VM's actual listening stack depends on whether port forwarding is configured. Standard ingress to the VM's UDN IP via a K8s Service does not work without additional configuration.

**Live migration**
Supported. OVN logical port mobility preserves the VM's UDN IP across nodes. IP is stable post-migration.

**DNS**
CoreDNS. DNS resolution works via the cluster DNS infrastructure, which operates on the default pod network at the pod level. The VM's UDN IP will be registered in endpoints if the Service is configured correctly. **Verified (OCP 4.20):** CoreDNS at 172.30.0.10 responds but with "recursion not available" — external DNS resolution may fail depending on CoreDNS configuration for UDN namespaces.

---

## Combination 3 — Primary UDN, Layer 3

The default pod network is replaced by a UDN L3 routed network as the primary interface. VM gets an IP from the UDN's L3 subnet, assigned by OVN-K IPAM.

### Topology

```
VM (UDN L3 IP, e.g. 10.128.x.x/24)
  └─ OVN UDN logical router ──► east-west to other UDN VMs/pods (routed)
                             └─ *** no implicit north-south path ***
```

### Traffic Dimensions

**East-west (same node)**
Routed via the UDN's OVN logical router. No masquerade. Source IP is the VM's UDN L3 IP. VMs on the same L3 subnet are reached directly; VMs on different subnets within the same UDN are routed via the UDN logical router.

**East-west (cross-node)**
Same as same-node — routed via the UDN logical router. Geneve encapsulation is transparent. Source IP preserved.

**Egress to internet**
~~**Blocked by default.**~~ **Verified (OCP 4.20):** Internet egress works — same behaviour as UDN L2 primary. HTTP requests to external URLs succeed. OVN-K provides implicit north-south routing for UDN L3 primary networks via the node's physical interface.

**Egress to other cluster pods/VMs**
Blocked by default. UDN L3 provides namespace-level isolation. The default network and other UDNs are not reachable. **Verified:** curl to a ClusterIP service on the default pod network times out as expected.

**Egress to physical/external hosts**
~~Not possible without explicit gateway configuration.~~ **Verified (OCP 4.20):** Physical host egress works — ping to 8.8.8.8 succeeds from UDN L3 primary pods/VMs.

**K8s Service reachability**
Same caveat as UDN L2. Infrastructure-level pod network functions at the virt-launcher level. VM-targeted Services resolve to pod IPs; reaching the VM's UDN IP via standard ingress requires additional configuration.

**Live migration**
Supported. OVN IPAM retains the VM's L3 IP as the logical port migrates. IP is stable.

**DNS**
CoreDNS. Functions via the pod-level default network. The VM's UDN IP is used for endpoint registration.

---

## Combination 4 — L2 Secondary Only (no pod network NIC in VM)

VM has a single NIC mapped to an OVN-K L2 secondary network. The virt-launcher pod has a pod IP on the default network, but no corresponding NIC is passed into the VM. This is the standard output of MTV (Migration Toolkit for Virtualization) for lifted VMs.

### Topology

```
virt-launcher pod (pod IP — invisible to VM)
  └─ VM (L2 secondary IP)
       └─ OVN L2 logical switch (Geneve-encapsulated overlay)
            └─ other VMs on same L2 secondary (L2 switched)
            └─ *** no path to internet without external GW on segment ***
```

### Traffic Dimensions

**East-west (same node)**
Switched via the OVN L2 logical switch. ARP works. Source IP is the VM's L2 IP. No NAT. Co-located VMs on the same L2 secondary communicate directly at L2, though traffic still traverses the OVN logical switch.

**East-west (cross-node)**
OVN L2 logical switch spans nodes via Geneve. Transparent to the VM — behaves as a flat L2 segment. Source IP preserved.

**Egress to internet**
No egress by default. The L2 secondary segment is an overlay with no external gateway. Internet egress only works if an external gateway or router is reachable on the L2 segment (e.g. a gateway VM or physical router attached to the same logical switch). The cluster provides no routing or SNAT for this interface.

**Egress to other cluster pods/VMs**
Not possible. The VM is on an isolated L2 overlay. It has no interface to the default pod network and cannot reach pods or VMs on other networks. The pod IP on the virt-launcher is not accessible to the VM's network stack.

**Egress to physical/external hosts**
Not possible. The L2 secondary is a pure overlay — it is not connected to the physical underlay. Compare with Localnet (Combination 5) which does provide physical connectivity.

**K8s Service reachability**
Broken for practical purposes. K8s Services targeting the VMI resolve to the virt-launcher pod IP. Traffic arrives at the pod IP but the VM's listening stack is on its L2 secondary IP — the two are on different network planes with no forwarding between them. `virtctl` and virt-launcher infrastructure functions work because they use the pod IP directly, not the VM's network stack.

**Live migration**
Supported if the OVN-K secondary network backend is used (logical port mobility). Not guaranteed with linux-bridge backends unless the bridge is present on all candidate nodes. With OVN-K secondary: IP is preserved post-migration.

**DNS**
CoreDNS is available at the pod level for infrastructure. The VM's own DNS (as seen by applications inside the VM) is whatever is configured inside the guest — typically DHCP-assigned or static, from an external DHCP server on the L2 segment. Cluster CoreDNS is not injected into the VM's resolver.

---

## Combination 5 — Localnet Secondary Only (no pod network NIC in VM)

VM has a single NIC mapped to an OVN-K localnet secondary network. Localnet connects the OVN logical switch to a physical VLAN via a `localnet` port on each node, requiring an OVS bridge mapping configured via NNCP/nmstate. This is the correct pattern for MTV-migrated VMs that need to retain connectivity to physical infrastructure.

### Topology

```
virt-launcher pod (pod IP — invisible to VM)
  └─ VM (VLAN IP — e.g. existing data centre IP)
       └─ OVN localnet logical switch
            └─ localnet port ──► OVS bridge ──► physical NIC ──► physical VLAN fabric
                                                                   └─ bare metal hosts
                                                                   └─ physical router/GW
                                                                   └─ internet (via GW)
```

### Traffic Dimensions

**East-west (same node)**
Switched via OVN logical switch, exits to physical fabric via localnet port and OVS bridge. Other VMs on the same VLAN (whether in the cluster or on physical hosts) are reachable at L2. No Geneve encapsulation — traffic is native on the VLAN.

**East-west (cross-node)**
Traffic exits the source node onto the physical VLAN, traverses the physical fabric, and enters the destination node via its OVS bridge. Full L2 adjacency across nodes via the physical underlay. No overlay tunnelling.

**Egress to internet**
Via the physical router/gateway on the VLAN. The cluster provides no routing or SNAT. Egress works exactly as it would for any physical host on that VLAN — the VM uses its existing default gateway.

**Egress to other cluster pods/VMs**
Not directly possible via the localnet interface. The VM is on the physical VLAN and has no path to the cluster overlay. Cluster pods are reachable only if they are also on the same VLAN or if a router on the physical network has routes to the cluster pod CIDRs.

**Egress to physical/external hosts**
Fully functional. The VM is a native participant on the physical VLAN. It is reachable by and can reach any host on that VLAN or any network routable from it — identical to a physical host.

**K8s Service reachability**
Same limitation as Combination 4. Services resolve to the virt-launcher pod IP. The VM's physical VLAN IP is unknown to the cluster service mesh. `virtctl` and virt infrastructure work via the pod IP.

**Live migration**
Requires the OVS bridge mapping to be present and correctly configured on every candidate target node. If a target node lacks the mapping, the localnet port will not come up post-migration and the VM loses network connectivity. Node readiness for localnet is a prerequisite for live migration scheduling. VM IP is preserved (it is a physical VLAN IP — the cluster does not manage it).

**DNS**
Same as Combination 4. The VM uses whatever DNS is configured on the physical VLAN (existing DHCP/DNS infrastructure). Cluster CoreDNS is not used by the VM's applications.

---

## Combination 6 — Default Primary (Masquerade) + L2 Secondary

VM has two NICs: primary on the pod network (masquerade), secondary on an OVN-K L2 secondary network. The VM can route different traffic classes to different interfaces.

### Topology

```
VM
  ├─ eth0: masquerade ──► pod IP ──► OVN-K overlay ──► internet (SNAT via node)
  └─ eth1: L2 secondary IP ──► OVN L2 logical switch ──► other VMs on same L2
```

### Traffic Dimensions

**East-west (same node)**
Via masquerade/pod network: traverses OVN-K logical switch, source is pod IP.
Via L2 secondary: switched on the OVN L2 logical switch, source is L2 IP. VM can choose interface per destination via routing table inside the guest.

**East-west (cross-node)**
Masquerade path: Geneve-tunnelled via pod network.
L2 secondary path: Geneve-tunnelled via OVN L2 logical switch. Both transparent to the VM.

**Egress to internet**
Via the masquerade/pod network interface (eth0). Full SNAT chain as in Combination 1. L2 secondary has no internet path unless an external GW is on the segment.

**Egress to other cluster pods/VMs**
Via pod network (eth0). Pod network reaches other cluster pods normally. L2 secondary reaches only VMs on the same L2 segment.

**Egress to physical/external hosts**
Via pod network: exits via node SNAT, external hosts see node IP.
Via L2 secondary: no path (overlay only, no physical underlay).

**K8s Service reachability**
Fully functional via the pod network NIC. Services, Routes, and Ingress target the pod IP (eth0). Standard cluster-native behaviour restored compared to Combinations 4/5.

**Live migration**
Supported on both interfaces. Pod network live migration as per Combination 1. L2 secondary live migration as per Combination 4. Both IPs are preserved if OVN-K manages both networks.

**DNS**
CoreDNS injected at pod level. VM uses cluster DNS via the pod network interface.

---

## Combination 7 — Default Primary (Masquerade) + Localnet Secondary

VM has two NICs: primary on the pod network (masquerade), secondary on a localnet network connected to a physical VLAN. Provides both cluster-native integration and physical network participation simultaneously.

### Topology

```
VM
  ├─ eth0: masquerade ──► pod IP ──► OVN-K overlay ──► internet (SNAT via node)
  └─ eth1: VLAN IP ──► OVN localnet switch ──► OVS bridge ──► physical VLAN fabric
```

### Traffic Dimensions

**East-west (same node)**
eth0: OVN-K overlay, source is pod IP.
eth1: physical VLAN, native L2. Other hosts on the VLAN are reachable directly.

**East-west (cross-node)**
eth0: Geneve tunnel via pod network.
eth1: physical VLAN fabric. Cross-node VM-to-VM on localnet traverses the physical switch.

**Egress to internet**
eth0: SNAT via node IP (masquerade chain). Reliable, cluster-managed.
eth1: via physical VLAN gateway if present. Both paths independently functional.

**Egress to other cluster pods/VMs**
Via eth0 (pod network). Full cluster connectivity. eth1 does not reach cluster overlay workloads.

**Egress to physical/external hosts**
eth1: native VLAN participant. Reaches any host on the VLAN or routable from it directly, with original VM IP visible to external hosts.
eth0: reaches external hosts via node SNAT — external hosts see node IP.

**K8s Service reachability**
Fully functional via eth0 (pod network). Services and ingress work normally. eth1 IP is unknown to the cluster service layer.

**Live migration**
eth0 (pod network): supported, IP follows VM.
eth1 (localnet): requires OVS bridge mapping on all candidate nodes. This is the constraining factor — live migration target selection must account for localnet bridge availability. VM retains its VLAN IP if migration succeeds.

**DNS**
CoreDNS via pod network (eth0). VM applications use cluster DNS. eth1 may additionally receive DNS config from the physical VLAN DHCP server if the guest is configured to use it — typically guest-OS routing table determines which interface is used for DNS queries.

---

## Summary Table

| Combination | Internet egress | East-west cluster | Physical hosts | K8s Services | Live migration |
|---|---|---|---|---|---|
| 1 · Default masquerade | ✓ SNAT via node | ✓ Via OVN overlay (pod IP) | ✓ Via node SNAT (public only†) | ✓ Full | ✓ |
| 2 · Primary UDN L2 | ✓ Works (OCP 4.20)‡ | ✓ UDN-only, isolated from default | ✓ Works (OCP 4.20)‡ | Partial (pod IP only) | ✓ |
| 3 · Primary UDN L3 | ✓ Works (OCP 4.20)‡ | ✓ UDN-only, isolated from default | ✓ Works (OCP 4.20)‡ | Partial (pod IP only) | ✓ |
| 4 · L2 secondary only | ✗ (ext GW required) | ✓ Via OVN overlay | ✗ (overlay only) | ✗ Broken | ✓ (OVN-K backend) |
| 5 · Localnet secondary only | ✓ Via physical GW | ✓ Via physical VLAN | ✓ Native VLAN | ✗ Broken | ⚠ Bridge mapping + VPC VNI per VM |
| 6 · Masquerade + L2 secondary | ✓ SNAT via node (eth0) | ✓ Both paths work | ✓ Via node SNAT | ✓ Full | ✓ |
| 7 · Masquerade + Localnet | ✓ SNAT via node (eth0) | ✓ Both paths | ✓ Via SNAT (eth0); native VLAN (eth1) | ✓ Full | ⚠ Bridge mapping + VPC VNI per VM |

† IBM Cloud private DNS (161.26.0.x) is not reachable via masquerade SNAT; public DNS (8.8.8.8) works.
‡ Contradicts prior documentation — OCP 4.20 OVN-K provides implicit north-south routing for UDN primary networks. Cross-namespace/cross-UDN isolation is maintained.
§ On IBM Cloud VPC bare metal, each VM using localnet requires a VPC Virtual Network Interface (VNI) with the VM's IP and a VLAN bare metal attachment on the host. Without these, the VPC fabric has no forwarding entry and cross-node traffic fails. Once configured, localnet works fully across nodes.
¶ Static IP via cloud-init is technically possible but **silently breaks connectivity** unless the static IP exactly matches the IP OVN allocated to the logical switch port. OVN port security drops all traffic with a mismatched source IP. Use DHCP instead. See example-15 and the "Verified: DHCP vs static IP" section below.

---

## Notes

- **Combinations 4 and 5** are the typical output of MTV for lift-and-shift VM migration. The choice between them depends on whether the VM needs to rejoin its original physical VLAN (use Localnet) or only communicate with other cluster VMs on an isolated segment (use L2 secondary).
- **UDN internet egress** (Combinations 2 and 3): ~~the absence of a default outbound path is intentional~~ **Verified on OCP 4.20:** UDN primary networks DO have implicit internet egress via OVN-K node routing. Cross-namespace isolation to the default pod network is maintained (Services on the default network are unreachable), but north-south traffic to external hosts works without EgressIP or EgressRouter. This may represent a change from earlier OCP versions.
- **K8s Service brokenness** in Combinations 4 and 5 is a fundamental consequence of the VM's network stack being on a different plane to the pod IP. This is expected behaviour for lifted VMs that are managed externally.
- **Localnet bridge mapping** must be consistent across all nodes in the migration pool. Missing mappings on target nodes are a silent failure mode — the VM migrates successfully but loses network connectivity immediately after.
- **IBM Cloud VPC localnet VNI requirement** (Combinations 5 and 7): On IBM Cloud VPC bare metal, each VM using a localnet interface requires a VPC Virtual Network Interface (VNI) on the localnet subnet with the VM's IP address, plus a VLAN bare metal attachment (matching the localnet VLAN ID) on the host where the VM runs. The VM's localnet interface should use the VNI's MAC address and obtain its IP via DHCP. Without this configuration, the VPC fabric has no forwarding entry for the VM's IP and cross-node traffic will fail. Once correctly configured, localnet works fully: cross-node east-west, gateway access, and internet egress via the physical router all function as expected.
- **UDN primary DNS** (Combinations 2 and 3): CoreDNS at 172.30.0.10 responds to queries from UDN primary pods/VMs but with "recursion not available", which may prevent external name resolution. Cluster-internal DNS (e.g. `kubernetes.default.svc.cluster.local`) resolution should be tested per deployment.
- **virtctl ssh** does not work with UDN primary VMs using bridge binding — the websocket connection fails with EOF. Use `oc exec` into a test pod in the same UDN namespace, or use `virtctl console` for interactive access.

---

## IP Addressing Modes by Network Type

OVN-K with `ovn-k8s-cni-overlay` manages IPAM internally — there are no external CNI IPAM plugins (`whereabouts`, `host-local`, `static`) involved. IP addressing is controlled at the network level (OVN-K IPAM) and optionally overridden at the guest OS level (cloud-init).

### Pod vs VM — how IP assignment differs

This distinction is critical and easy to miss:

- **Pods**: There is **no DHCP**. OVN-K assigns the IP directly to the pod interface via CNI at creation time. The pod's `eth0` is configured immediately — no DHCP client/server exchange occurs.
- **VMs**: There **is real DHCP**. The VM runs a full guest OS with its own network stack inside the `virt-launcher` pod. OVN-K's built-in DHCP responder answers the guest's DHCP discover/request through the tap/bridge interface. The VM genuinely performs a DHCP handshake to obtain its IP — it is not injected via CNI.

This means that for VMs, the DHCP column in the matrix below refers to actual DHCP protocol exchanges between the guest OS and OVN's DHCP responder. Static IPs set via cloud-init bypass this by configuring the guest interface directly (e.g. via `nmcli` with `ipv4.method manual`), so the guest never sends a DHCP request.

### Addressing modes

| Mode | Mechanism | Where it happens |
|---|---|---|
| **DHCP (dynamic)** | OVN-K assigns an IP from the NAD `subnets` range; the VM guest receives it via a real DHCP exchange with OVN's built-in DHCP responder | Network level — real DHCP protocol |
| **Static** | cloud-init `networkData` or `bootcmd` (e.g. `nmcli`) configures a fixed IP inside the guest OS, bypassing DHCP entirely | Guest OS level |
| **Persistent IP (DHCP reserved equivalent)** | `allowPersistentIPs: true` on the NAD; OVN-K remembers the assigned IP across pod/VM restarts and serves the same IP via DHCP on next boot | Network level (OVN-K IPAM + DHCP) |

### Availability matrix

| # | Network Type | Topology | Role | Binding | DHCP (auto) | Static (cloud-init) | Persistent IP | Cluster Examples |
|---|---|---|---|---|---|---|---|---|
| 1 | Default pod network | — | default | masquerade | Yes | No — masquerade NATs all traffic; guest IP is always `10.0.2.2` | No | combo1, example-07/08/09/10/11 |
| 2 | Primary UDN | Layer2 | primary | bridge | Yes | Yes¶ | Yes | combo2, example-07/08, example-15, yellow-primary |
| 3 | Primary UDN | Layer3 | primary | bridge | Yes | Yes | No — not supported on L3 topology | combo3, example-09/10 |
| 4 | Primary UDN + FRR/BGP | Layer2 | primary | bridge | Yes | Yes | Yes | example-14 (bgpnet, subnet advertised via RouteAdvertisements) |
| 5 | Secondary UDN | Layer2 | secondary | bridge | Yes | Yes | Yes | example-01/02/12, green, yellow |
| 6 | Secondary UDN | Layer3 | secondary | bridge | Yes | Yes | No — not supported on L3 topology | example-03/04 |
| 7 | Secondary localnet (no subnets) | localnet | secondary | bridge | No — no OVN-K IPAM; static via cloud-init is required | Yes (required) | No | combo7, e2e-test |
| 8 | Secondary localnet (with subnets) | localnet | secondary | bridge | Yes | Yes | Yes | example-05/13 |
| 9 | Secondary UDN (IPAM disabled) | Layer2 | secondary | bridge | No — no OVN-K IPAM | Yes (required) | No | example-16 (pod router), example-17 (MTV static IP), example-18 (NetworkPolicy test) |
| 10 | Multi-CUDN Primary L2 + FRR/BGP | Layer2 | primary | bridge | Yes | Yes | Yes | example-29 (green-net + white-net, two isolated CUDNs from /16 supernet) |
| 11 | Primary L2 + NetworkPolicy | Layer2 | primary | bridge | Yes | Yes | Yes | example-30 (NetworkPolicy works on primary — allow TCP 8080 blocks ICMP/other ports) |

### Key constraints

- **Masquerade binding** (row 1): The guest always sees `10.0.2.2/24` with gateway `10.0.2.1`. All traffic is NATed to the pod IP. Setting a static IP in the guest has no effect on external reachability.
- **Layer3 topology** (rows 3, 6): `allowPersistentIPs` is not supported. Each node gets its own subnet slice (e.g. `/24` from a `/16`), and IPs are assigned per-node. Restarts may yield a different IP.
- **Localnet without subnets** (row 7): OVN-K performs no IPAM at all. The VM must configure its own IP via cloud-init. The IP must be valid on the external physical/VLAN network.
- **Static IP via cloud-init**: The IP chosen must fall within the NAD's `subnets` range (if defined) and not conflict with other allocations. OVN-K is not aware of the override — if another VM is dynamically assigned the same IP, there will be a conflict. **Critically, even if there is no IP conflict, the static IP will not work unless it matches the IP OVN allocated to the logical switch port** — see the verified test below.
- **Primary L2 + FRR/BGP** (row 4): Functionally identical to row 2 for IP addressing. The difference is that the subnet is advertised externally via BGP using `RouteAdvertisements` and `FRRConfiguration`, enabling external routers to reach VM IPs directly.
- **Multi-CUDN Primary L2 + FRR/BGP** (row 10): Extends row 4 to multiple isolated CUDNs from a supernet. Each CUDN is a separate OVN logical switch — VMs on different CUDNs cannot communicate. All subnets are advertised via FRR and routed externally via VPC custom routes.
- **Primary L2 + NetworkPolicy** (row 11): Standard K8s NetworkPolicy works on primary UDNs because OVN-K manages the VM's main interface. This is unlike secondary networks (row 9) where NetworkPolicy has no effect. No additional CRDs needed.
- **IPAM disabled is required for pod-based routing** (row 9): With IPAM enabled, OVN `check_out_port_sec()` drops packets where `dst_ip` doesn't match the destination port's assigned IP. This prevents a pod from acting as an IP router/gateway — forwarded packets with external destination IPs are silently dropped at the OVN logical switch level. With IPAM disabled (`ipam.mode: Disabled`), port security only checks MAC addresses, allowing IP forwarding. See example-16.
- **Secondary L2 with IPAM disabled** (row 9): `ipam.mode: Disabled` disables both IPAM and IP port security. OVN assigns MAC addresses only. The VM must configure its own IP. No `subnets` field is allowed. Standard K8s NetworkPolicy does not affect secondary interfaces (verified — deny-all policy blocks pod network but L2 secondary traffic passes through unaffected). MultiNetworkPolicy would also not work because OVN has no IPs to match. K8s Services cannot target this interface. This is the recommended pattern for MTV migrations of VMs with static IPs to an L2 overlay.

### Verified: DHCP vs static IP on primary UDN L2 (example-15)

> **Verified on**: OCP 4.20.15 / OCP Virt 4.20.8 / OVN-Kubernetes — lab cluster — 2026-04-10. See `examples/15-primary-l2-ip-addressing.yaml`.

Three VMs on the same primary UDN L2 segment (`10.33.15.0/24`), all using bridge binding:

| VM | IP Mode | cloud-init networkData | Guest IP | OVN Port Security IP | Connectivity |
|---|---|---|---|---|---|
| vm-15a | DHCP | None | 10.33.15.3/24 | 10.33.15.3 | **Works** |
| vm-15b | Static (in-subnet) | `10.33.15.100/24` | 10.33.15.100/24 | 10.33.15.4 | **Broken** |
| vm-15c | Static (wrong subnet) | `192.168.99.10/24` | 192.168.99.10/24 | 10.33.15.5 | **Broken** |

#### What happens

**vm-15a (DHCP)**: The guest sends a DHCP discover. OVN's built-in DHCP responder replies with `10.33.15.3` — the same IP OVN allocated to the logical switch port. The guest accepts it. Port security check passes (`src_ip == port.ip`). Full connectivity.

**vm-15b (static, in-subnet mismatch)**: cloud-init configures `10.33.15.100/24` via networkData. The guest never sends a DHCP request. OVN allocated `10.33.15.4` to the logical switch port with port security `["0a:58:0a:21:0f:04 10.33.15.4"]`. When the guest sends any packet with `src_ip=10.33.15.100`, OVN port security checks `10.33.15.100 == 10.33.15.4` → **mismatch → DROP**. When an external host pings `.100`, ARP for `.100` is unanswered because OVN's ARP responder only knows `.4` for that MAC. When an external host pings `.4`, ARP resolves correctly but the guest ignores the packet (it's not configured for `.4`). **Dead both ways. No errors visible in the guest.**

**vm-15c (static, wrong subnet)**: cloud-init configures `192.168.99.10/24`. Same port security DROP mechanism as vm-15b, plus the guest's default gateway (`192.168.99.1`) doesn't exist anywhere on the network. Doubly broken.

#### OVN Northbound DB state

```
# vm-15a (DHCP — working)
Logical_Switch_Port vm-15a:
  addresses:      ["0a:58:0a:21:0f:03 10.33.15.3"]
  port_security:  ["0a:58:0a:21:0f:03 10.33.15.3"]
  Guest sees:     10.33.15.3/24 (DHCP)          ← MATCH ✓

# vm-15b (static — broken)
Logical_Switch_Port vm-15b:
  addresses:      ["0a:58:0a:21:0f:04 10.33.15.4"]
  port_security:  ["0a:58:0a:21:0f:04 10.33.15.4"]
  Guest sees:     10.33.15.100/24 (cloud-init)   ← MISMATCH ✗

# vm-15c (static — broken)
Logical_Switch_Port vm-15c:
  addresses:      ["0a:58:0a:21:0f:05 10.33.15.5"]
  port_security:  ["0a:58:0a:21:0f:05 10.33.15.5"]
  Guest sees:     192.168.99.10/24 (cloud-init)  ← MISMATCH ✗
```

#### Ping results from test pod (10.33.15.9) in the same UDN namespace

```
10.33.15.3   (vm-15a, DHCP)           → 3/3 received, 0% loss     ✓
10.33.15.4   (vm-15b, OVN-allocated)  → 0/3 received, 100% loss   ✗ (guest not listening on .4)
10.33.15.100 (vm-15b, cloud-init set) → Host Unreachable           ✗ (OVN has no port with .100)
10.33.15.5   (vm-15c, OVN-allocated)  → 0/3 received, 100% loss   ✗ (guest not listening on .5)
192.168.99.10 (vm-15c, cloud-init)    → 0/3 received, 100% loss   ✗ (wrong subnet entirely)
```

#### Why this is a dangerous failure mode

- The VM boots successfully and shows `Running` / `Ready` in `kubectl get vmi`
- The guest OS shows the interface as UP with the static IP configured
- There are no errors in the guest logs or `dmesg`
- The only symptom is total network silence — no pings, no connections, no ARP replies
- The root cause (port security mismatch) is only visible in the OVN Northbound DB

#### Debugging

```bash
# Check what OVN expects vs what the guest has
ovn-nbctl get Logical_Switch_Port <port-name> addresses port_security

# Trace traffic through the OVN pipeline to see where it's dropped
ovn-trace <datapath> 'inport=="<port>" && eth.src==<mac> && ip4.src==<guest-ip>'
```

#### Correct approaches for static IPs

1. **Use DHCP** (recommended): Don't set networkData in cloud-init. Let OVN assign the IP via its built-in DHCP responder. The guest gets the correct IP automatically.

2. **Use persistent IPs with DHCP**: Set `ipam.lifecycle: Persistent` on the UDN (as in this example). OVN will assign the same IP across VM restarts via DHCP. The guest still uses DHCP but the IP is stable.

3. **Match cloud-init to OVN's allocation**: First create the VM with DHCP, observe the allocated IP, then reconfigure with a matching static IP in cloud-init. Fragile and not recommended.

4. **Secondary L2 UDN with IPAM disabled** (row 9 in the matrix, recommended for MTV): Use a secondary L2 UDN with `ipam.mode: Disabled`. OVN assigns MAC addresses only and enforces MAC-only port security. The VM keeps its original static IP. No physical VLAN required — pure overlay. See example-16 below.

5. **Localnet without subnets** (row 7 in the matrix): If you need guest-controlled static IPs AND physical VLAN connectivity, use a localnet secondary network with no `subnets` defined. OVN-K performs no IPAM and port security is not enforced for IPs. The VM is responsible for its own IP, which must be valid on the external physical network.

### Verified: Secondary L2 with IPAM disabled for MTV static IPs (example-16)

> **Verified on**: OCP 4.20.15 / OCP Virt 4.20.8 / OVN-Kubernetes — lab cluster — 2026-04-10. See `examples/16-secondary-l2-static-ip-mtv.yaml`.

This is the recommended pattern for migrating VMware VMs with static IPs to an OVN L2 overlay using MTV.

#### The pattern

```yaml
apiVersion: k8s.ovn.org/v1
kind: UserDefinedNetwork
metadata:
  name: mtv-l2
  namespace: migrated-vms
spec:
  topology: Layer2
  layer2:
    role: Secondary
    ipam:
      mode: Disabled    # ← key setting: disables IPAM and IP port security
```

**Note**: No `subnets` field — OVN-K rejects subnets when IPAM is disabled.

VMs attach via Multus annotation and use masquerade on the pod network for cluster integration:

```yaml
template:
  metadata:
    annotations:
      k8s.v1.cni.cncf.io/networks: mtv-l2
  spec:
    domain:
      devices:
        interfaces:
        - name: default
          masquerade: {}      # pod network — cluster services, DNS, internet
        - name: l2-net
          bridge: {}          # L2 overlay — VMware static IP preserved here
    networks:
    - name: default
      pod: {}
    - name: l2-net
      multus:
        networkName: mtv-l2
```

#### What IPAM disabled changes in OVN

| | IPAM Enabled (default) | IPAM Disabled |
|---|---|---|
| LSP addresses | `["0a:58:0a:21:0f:04 10.33.15.4"]` | `["02:ad:52:94:d1:fa"]` |
| Port security | MAC + IP enforced | MAC only — IP can be anything |
| DHCP responder | Active — serves allocated IP | Inactive — no IP to serve |
| Standard K8s NetworkPolicy | No effect on secondary interfaces (applies to pod network only) | Same — no effect |
| MultiNetworkPolicy (if installed) | Works (OVN knows IPs to match) | Does not work (OVN doesn't know IPs) |
| K8s Services on this interface | Requires explicit endpoint config | Does not work (OVN doesn't know IPs) |

#### Verified: NetworkPolicy behaviour on IPAM-disabled L2 (example-18)

> **Verified on**: OCP 4.20.15 / OCP Virt 4.20.8 / OVN-Kubernetes — lab cluster — 2026-04-10. See `examples/18-networkpolicy-secondary-l2.yaml`.

Two VMs on a secondary L2 UDN with `ipam.mode: Disabled`, each with a static IP (10.1.1.60, 10.1.1.61) and masquerade on the pod network. Three policy mechanisms were tested:

**K8s NetworkPolicy** (deny-all ingress + egress):

| State | Pod network (ping 8.8.8.8) | L2 secondary (ping 10.1.1.61) |
|---|---|---|
| deny-all active | **0/3, 100% loss** | **3/3, 0% loss — unaffected** |
| deny-all removed | 3/3, 0% loss | 3/3, 0% loss |

**AdminNetworkPolicy** (deny-all egress to 0.0.0.0/0, deny-all ingress from all namespaces):

| State | Pod network (ping 8.8.8.8) | L2 secondary (ping 10.1.1.61) |
|---|---|---|
| ANP active | **0/3, 100% loss** | **3/3, 0% loss — unaffected** |

**Guest-level nftables firewall** (`nft add rule inet filter input iifname enp2s0 drop`):

| State | L2 secondary (ping from vm-18b → vm-18a 10.1.1.60) |
|---|---|
| nftables drop on enp2s0 | **0/3, 100% loss — blocked** |
| nft flush ruleset | 3/3, 0% loss — recovered |

#### Summary: what works for secondary network isolation

| Mechanism | Affects pod network? | Affects secondary L2? | IPAM required? |
|---|---|---|---|
| K8s NetworkPolicy | Yes | **No** | n/a |
| AdminNetworkPolicy | Yes | **No** | n/a |
| MultiNetworkPolicy (CRD) | n/a | Yes (if installed) | **Yes** — cannot match IPs when IPAM disabled |
| Guest firewall (nftables/iptables) | Yes | **Yes** | No |
| Network segmentation (separate UDNs) | n/a | **Yes** — different logical switches | No |

Standard K8s NetworkPolicy and AdminNetworkPolicy only apply to the default pod network. Neither has any effect on secondary network interfaces regardless of IPAM mode.

For traffic isolation on IPAM-disabled secondary L2 (e.g. MTV-migrated VMs), the practical options are:

1. **Network segmentation**: Create separate L2 UDNs per security zone. VMs on different UDNs are on different OVN logical switches and cannot reach each other at L2. This is the cluster-level equivalent of using separate VLANs in VMware.

2. **Guest-level firewall**: Use nftables, iptables, or firewalld inside the VM to control traffic on the secondary interface. This can be deployed via cloud-init, Ansible, or baked into the VM image. Verified: an nftables drop rule on `enp2s0` immediately blocks all inbound L2 traffic.

3. **MultiNetworkPolicy** (requires CRD installation + IPAM enabled): If you can accept OVN-managed IPAM (not IPAM disabled), install the `multi-networkpolicy` CRD and use it to enforce policy on secondary networks. This is incompatible with IPAM-disabled networks.

This applies equally to secondary L2 UDN and localnet without subnets — any network where OVN does not manage IPs.

#### Test results

Two VMs with static IPs (simulating VMware migrated VMs):

| VM | Static IP (cloud-init) | Ping from other VM | Result |
|---|---|---|---|
| vm-16a | 10.1.1.50/24 | 10.1.1.51 → 10.1.1.50 | **3/3, 0% loss** |
| vm-16b | 10.1.1.51/24 | 10.1.1.50 → 10.1.1.51 | **3/3, 0% loss** |

Static IPs work because OVN port security only checks the MAC address, not the IP.

#### Trade-offs

**What you get**:
- VMs keep their original static IPs — zero guest reconfiguration
- Pure OVN L2 overlay — no physical VLAN, no OVS bridge mapping, no VNIs
- Works across nodes via Geneve encapsulation (transparent to the VM)
- Pod network (masquerade) provides cluster integration: DNS, Services, internet egress

**What you lose on the L2 interface**:
- No K8s NetworkPolicy (OVN doesn't know the IPs)
- No K8s Services targeting the L2 IP
- No OVN DHCP — the guest must configure its own IP
- IP conflicts are not detected — if two VMs use the same IP, both will break

#### MTV network mapping

In an MTV migration plan, map the VMware port group to the IPAM-disabled L2 UDN:

```yaml
# MTV NetworkMap
apiVersion: forklift.konveyor.io/v1beta1
kind: NetworkMap
metadata:
  name: vmware-to-l2
spec:
  map:
  - source:
      type: network
      id: <vmware-portgroup-id>      # VMware port group
    destination:
      type: multus
      name: migrated-vms/mtv-l2      # IPAM-disabled L2 UDN
```

---

## All Examples

### Advanced

| # | File | Topology | Description |
|---|------|----------|-------------|
| 14 | `14-primary-l2-route-advertisement.yaml` | Primary L2 + BGP | UDN subnet advertised via FRR, externally routable via VPC custom routes. Requires MetalLB operator + RouteAdvertisements CR. |
| 15 | `15-primary-l2-ip-addressing.yaml` | Primary L2 | Demonstrates OVN DHCP vs static IP — shows how port security silently breaks static IPs when IPAM is enabled. |
| 16 | `16-l2-router-localnet.yaml` | L2 + Localnet | L2 overlay VMs reach VPC/internet via a pod router with NAT. IPAM disabled for routing. |
| 17 | `17-secondary-l2-static-ip-mtv.yaml` | Layer2 | MTV-migrated VMs with static IPs on IPAM-disabled L2 overlay. |
| 18 | `18-networkpolicy-secondary-l2.yaml` | Layer2 | Network policy on secondary L2 — demonstrates limitations with IPAM disabled. |
| 19 | `19-par-localnet.yaml` | Localnet + PAR | Public inbound access via VPC Public Address Range. Router VM DNATs PAR IPs to backend VMs on localnet. |
| 20 | `20-par-l2-router-localnet.yaml` | L2 + Localnet + PAR | Public inbound access to isolated L2 overlay VMs via PAR and router pod. |
| 22 | `22-rdp-access.yaml` | Default + Layer2 | RDP access via virtctl port-forward and NodePort Service. Shows management path independence from secondary networks. |
| 23 | `23-multinetworkpolicy.yaml` | Layer2 | MultiNetworkPolicy on IPAM-enabled vs IPAM-disabled L2. Demonstrates silent failure when IPAM is disabled. |
| 24 | `24-guest-firewall-cloud-init.yaml` | Layer2 | Guest nftables firewall via cloud-init. Demonstrates the only reliable isolation mechanism for IPAM-disabled secondary L2. |
| 25 | `25-mtv-migration-plan.yaml` | Layer2 | MTV migration plan template. Annotated Provider, NetworkMap, StorageMap, Plan for VMware-to-OCP migration with IPAM-disabled L2. |
| 26 | `26-vpc-nlb-localnet.yaml` | Localnet | Localnet VM exposed via IBM Cloud VPC Network Load Balancer (L4). NLB targets VNI IP directly. |
| 27 | `27-vpc-alb-route-advertised.yaml` | Primary L2 + BGP | Route-advertised UDN VM exposed via IBM Cloud VPC Application Load Balancer (L7, TLS). |
| 28 | `28-metallb-loadbalancer.yaml` | Layer2 | VM exposed via MetalLB LoadBalancer Service. Shows L2 mode with BGP alternative. |
| 29 | `29-multi-cudn-primary-l2-route-advertisement.yaml` | Primary L2 + BGP | Two isolated primary L2 CUDNs (green-net, white-net) from /16 supernet. Multi-tenant with VPC custom routes. |
| 30 | `30-networkpolicy-primary-l2.yaml` | Primary L2 | NetworkPolicy on primary L2 UDN. Standard K8s NetworkPolicy works — allow TCP 8080 blocks ping/iperf3. |

The VM boots with its original disk, finds its original static IP config, and connectivity works immediately.