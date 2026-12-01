# VXLAN-EVPN Data Center Network (Cisco NX-OS / CML)

A Cisco Modeling Labs (CML) lab of a **2-spine / 3-leaf Clos fabric** running VXLAN with an MP-BGP EVPN control plane, built on Nexus 9000v (NX-OS 10.4(2)).

It covers a multicast underlay, a vPC leaf pair with an anycast VTEP, a dual-homed Linux host, L2 VNIs, and symmetric IRB routing in a single tenant VRF. The lab has been validated end to end, layer by layer.

---

## Topology

### Concept Architecture

![Concept Architecture](Topology_Architecture.jpeg)

### CML Canvas

![CML Lab Topology](Topology_CML.png)

| Role | Nodes |
|------|-------|
| Spines / BGP route reflectors | S1, S2 |
| vPC leaf pair (anycast VTEP) | L1, L2 |
| Standalone leaf | L3 |
| Hosts (Alpine Linux) | H0 – H4 (H1 is dual-homed to L1 + L2) |

---

## Addressing

### Loopbacks

| Node | Role | Loopback0 (router-id / PIP) | Loopback0 secondary (anycast VTEP) | Loopback1 (anycast RP) |
|------|------|------|------|------|
| S1 | Spine / RR | `10.0.0.11/32` | — | `10.100.100.100/32` |
| S2 | Spine / RR | `10.0.0.12/32` | — | `10.100.100.100/32` |
| L1 | vPC leaf | `10.0.0.1/32` | `10.1.1.100/32` | — |
| L2 | vPC leaf | `10.0.0.2/32` | `10.1.1.100/32` | — |
| L3 | Standalone leaf | `10.0.0.3/32` | — | — |

L1 and L2 both carry `10.1.1.100` as a secondary address on Loopback0. Remote VTEPs see the pair as one VTEP at that address. Each leaf's primary address is its own physical IP (PIP), used with `advertise-pip`.

### Underlay point-to-point links (OSPF area 0, MTU 9216)

| Link | Subnet | Spine side | Leaf side |
|------|--------|-----------|-----------|
| S1 E1/1 ↔ L1 E1/1 | `10.1.11.0/24` | `.11` | `.1` |
| S1 E1/2 ↔ L2 E1/1 | `10.2.11.0/24` | `.11` | `.2` |
| S1 E1/3 ↔ L3 E1/1 | `10.3.11.0/24` | `.11` | `.3` |
| S2 E1/1 ↔ L1 E1/2 | `10.1.12.0/24` | `.12` | `.1` |
| S2 E1/2 ↔ L2 E1/2 | `10.2.12.0/24` | `.12` | `.2` |
| S2 E1/3 ↔ L3 E1/2 | `10.3.12.0/24` | `.12` | `.3` |

### vPC links

| Link | Purpose |
|------|---------|
| L1 E1/3 ↔ L2 E1/3 | Peer-keepalive, routed in VRF `VPC` (`10.255.255.1/30` ↔ `.2`) |
| L1 E1/4–5 ↔ L2 E1/4–5 | Peer-link, Po100 (LACP active, trunk) |

---

## Underlay

- **OSPF** process `UNDERLAY`, area 0, point-to-point network type on all fabric links; loopbacks advertised
- **MTU 9216** on all fabric links to absorb the 50-byte VXLAN overhead
- **PIM sparse mode** on all fabric links and loopbacks
- **Anycast RP** `10.100.100.100` on Loopback1 of both spines, with `ip pim anycast-rp` listing both spine Loopback0 addresses

## Overlay Control Plane

- **iBGP AS 65000**, address family L2VPN EVPN, peering between loopbacks
- **S1 and S2 are route reflectors**; L1, L2 and L3 are clients of both
- `send-community extended` on every EVPN session (route targets and the router MAC travel as extended communities)
- `retain route-target all` on the spines, so they keep EVPN routes even though they have no VRFs or VNIs of their own
- Spines are control plane only. They have no NVE interface and do no VXLAN encap/decap.

## Overlay Services

| Resource | Detail | Present on |
|----------|--------|-----------|
| VRF `TENANT-A` | L3 VNI 50000, `rd auto`, `route-target both auto evpn` | L1, L2, L3 |
| VLAN 10 | L2 VNI 100010, BUM group `239.0.0.10` | L1, L2 |
| VLAN 20 | L2 VNI 100020, BUM group `239.0.0.20` | L1, L2, L3 |
| VLAN 999 `L3-TRANSIT` | Transit VLAN for L3 VNI 50000 (`ip forward`, no IP address) | L1, L2, L3 |
| VLAN 1234 `VPC-Peerlink` | Declared as NVE infra VLAN (`system nve infra-vlans 1234`) | L1, L2 |
| Anycast gateway MAC | `0000.2222.3333` | all leaves |
| SVI 10 | `192.168.10.1/24`, anycast gateway | L1, L2 |
| SVI 20 | `192.168.20.1/24`, anycast gateway | L1, L2, L3 |

Host subnets are pushed into EVPN as type-5 routes with `redistribute direct route-map OVERLAY_SUBNETS`. The route map matches tag 50000, which is set on the SVI addresses, so only tenant subnets are advertised.

## vPC Domain (L1 ↔ L2)

| Parameter | Value |
|-----------|-------|
| Domain | 1 |
| Peer-keepalive | E1/3 in VRF `VPC`, `10.255.255.1` ↔ `10.255.255.2` |
| Peer-link | Po100 (E1/4 + E1/5, LACP) |
| vPC member | Po10: L1 E1/7 + L2 E1/9 → H1, access VLAN 10, static (`channel-group 10`, mode on) |
| Options | `peer-switch`, `peer-gateway`, `ip arp synchronize`, `ipv6 nd synchronize` |
| NVE | Shared anycast VTEP `10.1.1.100`, `advertise virtual-rmac` |
| BGP | `advertise-pip` under `address-family l2vpn evpn` |

---

## Hosts

| Host | IP | Gateway | Connected to | VLAN | Notes |
|------|----|---------|--------------|------|-------|
| H0 | `192.168.10.10/24` | `192.168.10.1` | L1 E1/6 | 10 | Orphan port on L1 |
| H1 | `192.168.10.11/24` | `192.168.10.1` | L1 E1/7 + L2 E1/9 (Po10) | 10 | Dual-homed, vPC 10 |
| H2 | `192.168.10.12/24` | `192.168.10.1` | L2 E1/6 | 10 | Orphan port on L2 |
| H3 | `192.168.20.13/24` | `192.168.20.1` | L2 E1/7 | 20 | Orphan port on L2 |
| H4 | `192.168.20.14/24` | `192.168.20.1` | L3 E1/3 | 20 | Single-homed |

H1 runs Linux bonding: `bond0` in mode 2 (balance-xor), `eth0` to L1 E1/7 and `eth1` to L2 E1/9. Balance-xor doesn't use LACP, so the switch side is a static port-channel. Host network settings live in each node's `node.cfg` in CML and are applied at boot.

---

## Design Notes

**Symmetric IRB.** Inter-subnet traffic is routed twice: once at the ingress leaf into L3 VNI 50000, and once at the egress leaf out of it. A leaf only needs the VLANs of its own attached hosts plus the L3 VNI, rather than every VLAN in the tenant.

**Anycast VTEP on the vPC pair.** L1 and L2 share `10.1.1.100` as their NVE source. Remote leaves send traffic for any host behind the pair to that one address, and the underlay ECMPs it to either leaf. That only works if both leaves can handle any packet that arrives, which drives the next two points.

**`advertise virtual-rmac` + `advertise-pip`.** Without these, each vPC leaf advertised its own router MAC alongside the shared VTEP IP. Routed traffic encapsulated with one leaf's router MAC could hash to the other leaf and be dropped. With `advertise virtual-rmac`, both leaves advertise a shared virtual router MAC (derived from `10.1.1.100`) for routes behind the anycast VTEP. With `advertise-pip`, type-5 prefix routes go out with each leaf's own IP and router MAC.

**Symmetric vPC config.** Because remote traffic can land on either vPC leaf, every VLAN/VNI attached behind the pair has to exist on both leaves. That's why VLAN 20 / VNI 100020 is on L1 even though no VLAN 20 host is plugged into L1.

**Multicast BUM replication.** Each L2 VNI maps to its own multicast group, with the spines as anycast RP, rather than using ingress replication.

**`peer-gateway`** lets each vPC leaf route frames sent to its peer's MAC. **`peer-switch`** makes the pair appear as one STP root to attached devices.

---

## Getting Started

1. Clone this repo.
2. In CML, **Import Lab** and upload `VXLAN-EVPN Data Center Network.yaml`.
3. **Start the switches one at a time** (S1 → S2 → L1 → L2 → L3), waiting for a login prompt before starting the next, then start the hosts. Each 9000v takes several minutes and a lot of RAM.
4. If a switch stops at `loader >`:
   ```
   loader > boot nxos64-cs.10.4.2.F.bin
   ```
   then once it's up:
   ```
   conf t
    boot nxos bootflash:nxos64-cs.10.4.2.F.bin
   end
   copy running-config startup-config
   ```
5. Run the verification steps below in order.

---

## Verification

Work bottom-up. Don't move to the next layer until the current one is clean.

| # | Layer | Command | Expected |
|---|-------|---------|----------|
| 1 | Links | `show ip interface brief` | Fabric links and loopbacks up/up |
| 2 | OSPF | `show ip ospf neighbors` | Spines: 3 FULL. Leaves: 2 FULL |
| 3 | Routes | `show ip route ospf-UNDERLAY` | All Loopback0s; `10.1.1.100` and `10.100.100.100` via 2 paths each |
| 4 | MTU | `ping 10.0.0.11 source 10.0.0.3 packet-size 8972 df-bit` | Success |
| 5 | PIM | `show ip pim neighbor` / `show ip pim rp` | Neighbors on fabric links; RP `10.100.100.100` |
| 6 | vPC | `show vpc brief` | Peer adjacency OK, keepalive alive, vPC 10 up, consistency success |
| 7 | BGP | `show bgp l2vpn evpn summary` | Sessions established, prefixes received |
| 8 | NVE | `show nve peers` / `show nve vni` | Peers up; all VNIs up on each leaf, identical VNIs on L1 and L2 |
| 9 | Routing | `show ip route vrf TENANT-A` | Remote host /32s and subnets via VXLAN, segid 50000 |
| 10 | Router MAC | `show bgp l2vpn evpn <host-ip>` (on L3) | Routes behind `10.1.1.100` carry router MAC `0200.0a01.0164` |

### Host test matrix

| From → To | What it tests |
|-----------|---------------|
| H0 → `192.168.10.1` | Anycast gateway |
| H1 → H0 | vPC-attached host to orphan host, same leaf |
| H0 → H2 | L2 VNI 100010 across leaves |
| H4 → H3 | L2 VNI 100020 between L3 and the vPC pair |
| H0 → H4 | Symmetric IRB via L3 VNI 50000 |
| H0 → H3 | Symmetric IRB to a host behind the anycast VTEP |
| H0 → H4 with `ping -s 1472` | Full-size frames through the fabric |

Test with host-to-host pings. Pings from a switch sourced from an anycast gateway IP (`192.168.x.1`) aren't reliable, because that IP exists on several leaves and the reply can be absorbed by a different leaf.

---

## Credentials

| Device | Username | Password |
|--------|----------|----------|
| Nexus 9000v | `admin` | `admin` |
| Alpine hosts | `cisco` | `cisco` |

Lab defaults only.

## Platform

| Item | Value |
|------|-------|
| Simulator | Cisco Modeling Labs (CML) |
| Switch node | `nxosv9000`, NX-OS 10.4(2) |
| Host node | Alpine Linux (CML built-in) |
| BGP AS | 65000 |

## Files

| File | Description |
|------|-------------|
| `VXLAN-EVPN Data Center Network.yaml` | CML lab file: topology, switch configs, host configs |
| `Topology_Architecture.jpeg` | Concept diagram with addressing |
| `Topology_CML.png` | CML canvas screenshot |

---

## Roadmap

- [ ] Backup underlay SVI on VLAN 1234 over the peer-link (OSPF + PIM), so a leaf that loses both uplinks can still reach the fabric through its vPC peer
- [ ] Explicit OSPF router-ids on all switches
- [ ] ARP suppression on the L2 VNIs
- [ ] Border leaf with eBGP to an external router
- [ ] Second tenant VRF

## License

MIT, see [LICENSE](LICENSE).
