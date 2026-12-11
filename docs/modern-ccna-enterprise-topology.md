# CCNA Enterprise Campus Topology

This is a practical, redundant small-enterprise campus lab built around CCNA routing and switching fundamentals. It is aligned with the current Cisco 200-301 CCNA exam topic areas, not a claim to model the newest enterprise hardware or software. The existing `SAKTHITECH ENTERPRISE NETWORK.pkt` file is intentionally left unchanged.

## Learning goals and scope

The baseline practices VLANs and trunks, Layer 2 loop prevention, EtherChannel, inter-VLAN routing, first-hop redundancy, single-area OSPF, IPv4 addressing, and basic access controls. These map to Cisco's current exam areas of Network Access, IP Connectivity, and Security Fundamentals. The topology also gives context for Network Fundamentals and IP Services.

The exam topic page is authoritative for exam scope. The configuration examples below are IOS/IOS XE-style teaching examples; exam coverage does not guarantee that a particular Packet Tracer device implements every command. Check feature and syntax support for the models selected in your Packet Tracer version.

## Logical topology

```mermaid
flowchart TB
    ISP["ISP / upstream<br/>(simulated)"] --> R1["R1<br/>edge router"]
    R1 -->|"Routed /30<br/>10.10.254.0/30"| D1["DSW1<br/>multilayer"]
    R1 -->|"Routed /30<br/>10.10.254.4/30"| D2["DSW2<br/>multilayer"]
    D1 <-->|"LACP trunk<br/>Port-channel 1"| D2
    D1 -->|"802.1Q trunk"| A1["ASW1<br/>access"]
    D2 -->|"802.1Q trunk"| A1
    D1 -->|"802.1Q trunk"| A2["ASW2<br/>access"]
    D2 -->|"802.1Q trunk"| A2
    A1 --> CLIENTS["Users / voice / guest"]
    A2 --> SERVER["Server(s)"]
```

DSW1 and DSW2 provide the VLAN gateways and run HSRP for first-hop redundancy. The access switches are dual-connected; Rapid PVST+ prevents Layer 2 loops and may block a redundant path until a failure. The DSW interconnect is an LACP trunk so both distribution switches can carry the campus VLANs. OSPF runs on the routed links from each distribution switch to R1. The ISP is optional and can be represented by another router or a loopback in a small lab.

This is a teaching topology, not a reference design for a production campus. It does not assume multi-chassis EtherChannel, SD-Access, or other features beyond basic CCNA lab objectives.

## VLAN and IPv4 plan

| VLAN | Name | Subnet | Virtual gateway | Use |
|---:|---|---|---|---|
| 10 | USERS | 10.10.10.0/24 | 10.10.10.1 | User endpoints |
| 20 | VOICE | 10.10.20.0/24 | 10.10.20.1 | Voice endpoints / practice |
| 30 | SERVERS | 10.10.30.0/24 | 10.10.30.1 | Lab servers |
| 40 | GUEST | 10.10.40.0/24 | 10.10.40.1 | Guest endpoints |
| 99 | MGMT | 10.10.99.0/24 | 10.10.99.1 | Switch management |
| 999 | NATIVE-PARKING | No SVI | None | Unused native VLAN on trunks |

Use `.2` for DSW1's SVI address and `.3` for DSW2's SVI address in each routed VLAN; `.1` is the HSRP virtual gateway. Use `.10` for a static server when needed. Reserve `.2`-`.49` for infrastructure and static assignments; use another range for DHCP clients. Do not assign user devices to VLAN 999.

| Link | Endpoint A | Endpoint B |
|---|---|---|
| R1–DSW1 | R1 `10.10.254.1/30` | DSW1 `10.10.254.2/30` |
| R1–DSW2 | R1 `10.10.254.5/30` | DSW2 `10.10.254.6/30` |

These are separate routed links, not switchport trunks. Select interface names that exist on your devices; the examples use placeholders where port numbering varies.

## Configuration sequence

1. Create VLANs 10, 20, 30, 40, 99, and 999 on both distribution switches and access switches.
2. Configure the LACP distribution interconnect and the access-switch uplink trunks. Allow only the VLANs used by the lab and use VLAN 999 as the same native VLAN at both ends.
3. Configure access ports in the appropriate VLAN. Enable Rapid PVST+ and make DSW1 the primary and DSW2 the secondary root for the campus VLANs.
4. Configure the VLAN SVIs on both distribution switches, enable Layer 3 routing, and set up HSRP virtual gateways.
5. Address the routed links and configure single-area OSPF between R1 and both distribution switches. Advertise a default route from R1 only if an upstream/default route exists.
6. Apply and verify the guest ACL, then test normal forwarding and link/device failures.

## IOS-style configuration examples

### VLANs, trunks, and spanning tree

Apply the VLAN definitions on all switches:

```text
vlan 10
 name USERS
vlan 20
 name VOICE
vlan 30
 name SERVERS
vlan 40
 name GUEST
vlan 99
 name MGMT
vlan 999
 name NATIVE-PARKING
```

Example LACP trunk between DSW1 and DSW2 (use the same channel and trunk settings at both ends):

```text
interface range GigabitEthernet1/0/47-48
 channel-group 1 mode active
!
interface Port-channel1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,99,999
```

Example on each access-switch uplink; configure both uplinks and both ends consistently:

```text
interface GigabitEthernet1/0/1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,99,999
```

Configure Rapid PVST+ on all switches. On DSW1, make it the primary root; on DSW2, make it the secondary:

```text
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40,99 root primary
```

```text
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40,99 root secondary
```

Example user-facing access port (repeat with the correct access VLAN). PortFast and BPDU Guard belong on endpoint-facing access ports, not switch-to-switch trunks:

```text
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

### SVIs and first-hop redundancy

Enable Layer 3 switching on each distribution switch and configure an example SVI for VLAN 10 on DSW1:

```text
ip routing
!
interface Vlan10
 ip address 10.10.10.2 255.255.255.0
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
```

On DSW2, use `10.10.10.3/24` and the same HSRP virtual IP/group, with the default priority (100) and `standby 10 preempt`. Repeat for VLANs 20, 30, 40, and 99 using their planned addresses and matching group numbers. Ensure each VLAN exists and is carried to both distribution switches. HSRP command availability and syntax depend on the modeled platform; where it is unsupported, use the device's supported first-hop redundancy feature or treat this part as a design exercise.

### Routed uplinks and OSPF

Configure the R1-to-DSW links as routed ports. Example on DSW1:

```text
interface GigabitEthernet1/0/1
 no switchport
 ip address 10.10.254.2 255.255.255.252
 no shutdown
```

Configure the two R1 interfaces with the matching addresses; interface names vary by router:

```text
interface GigabitEthernet0/0/0
 ip address 10.10.254.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/0/1
 ip address 10.10.254.5 255.255.255.252
 no shutdown
```

On each distribution switch, advertise the campus SVIs and the routed uplink in area 0. The passive-interface pattern advertises SVI networks without trying to form OSPF neighbors with endpoints:

```text
router ospf 10
 router-id 10.255.0.1
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 network 10.10.0.0 0.0.255.255 area 0
```

Use a unique router ID on DSW2 (for example `10.255.0.2`) and R1 (`10.255.0.254`). On R1, enable OSPF on both /30 transit links:

```text
router ospf 10
 router-id 10.255.0.254
 network 10.10.254.0 0.0.0.3 area 0
 network 10.10.254.4 0.0.0.3 area 0
```

If R1 has a real or simulated upstream next hop, add a default route using that next hop and originate it into OSPF:

```text
ip route 0.0.0.0 0.0.0.0 <ISP-next-hop>
router ospf 10
 default-information originate
```

`<ISP-next-hop>` is a placeholder, not a literal command argument. Without an upstream route, omit both the default route and default origination. Confirm that your simulator supports the selected OSPF and Layer 3 switch commands before treating these snippets as paste-ready.

### Guest isolation ACL (optional lab)

This example permits DHCP client broadcasts, denies guest-originated traffic to the campus `10.10.0.0/16`, and permits other IPv4 destinations. Apply the same ACL inbound on VLAN 40 on both distribution switches so behavior does not change with the active HSRP peer:

```text
ip access-list extended GUEST-TO-OUTSIDE
 permit udp any eq bootpc any eq bootps
 deny ip 10.10.40.0 0.0.0.255 10.10.0.0 0.0.255.255
 permit ip 10.10.40.0 0.0.0.255 any
!
interface Vlan40
 ip access-group GUEST-TO-OUTSIDE in
```

This is a teaching policy for the subnets in this plan, not a complete production guest-security policy. If you add internal prefixes outside `10.10.0.0/16`, add explicit denies for them before the final permit. If guests need an internal DNS server, add a narrowly scoped DNS permit before the campus deny. Test DHCP, DNS, and upstream behavior after applying the ACL.

## Verification and failure tests

Check the control plane before testing clients:

```text
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree vlan 10
show standby brief
show ip interface brief
show ip ospf neighbor
show ip route
show access-lists
```

- Confirm each endpoint is in its intended VLAN and receives the correct subnet and gateway.
- Ping the local virtual gateway, a host in another permitted VLAN, and the simulated upstream.
- Confirm OSPF neighbors reach `FULL` on both routed links and that campus subnets appear in the routing tables.
- Disconnect one access uplink and confirm STP reconverges without a loop; restore it and check the root/port roles.
- Shut down one distribution SVI or switch in a controlled lab and verify HSRP gateway failover and client recovery.
- Verify a guest cannot reach the planned internal subnets but can reach permitted upstream services.

For optional IPv6 practice, add a documentation-only `/64` per user VLAN (for example `2001:db8:10:10::/64`) and configure IPv6 addressing and routing separately. The `2001:db8::/32` prefix is for documentation and is not a real allocation.

## Cisco references

- [Cisco CCNA 200-301 overview](https://www.cisco.com/site/us/en/learn/training-certifications/exams/ccna.html) — exam duration and current domain summary.
- [Cisco CCNA exam topics (v1.1)](https://learningnetwork.cisco.com/s/ccna-v1-1-exam-topics) — detailed objectives; the Cisco Learning Network page may require JavaScript.
- [Catalyst 9300 IOS XE 17.18 VLAN configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-18/configuration_guide/vlan/b_1718_vlan_9300_cg.html) — VLANs and trunks.
- [Catalyst 9300 IOS XE 17.18 routing configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-18/configuration_guide/rtng/b_1718_rtng_9300_cg.html) — Layer 3 routing and OSPF.
- [Cisco IP ACL configuration guide](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — ACL concepts, wildcard masks, and application.
