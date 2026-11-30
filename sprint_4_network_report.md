# Sprint 4: CML Network Verification Report

**Course:** CS 457  
**Project:** Mastermind Network Infrastructure  
**Environment:** Cisco Modeling Labs (CML)  
**Network:** Single-Router, Three-Subnet Topology  
**Status:** Implementation and connectivity verification completed

---

## 1. Network Topology and Addressing

The Sprint 4 network infrastructure was implemented in Cisco Modeling Labs using a single Cisco IOSv router (R1) to interconnect three distinct IPv4 subnets.

The topology consists of:
- Client 1 connected to Router R1 on Subnet A.
- Client 2 connected to Router R1 on Subnet B.
- The game server connected to Router R1 on Subnet C.
- An External Connector connected to R1 for external network access.

**Figure 1.** CML network topology showing Router R1, both client nodes, the game server, and the External Connector.

![CML network topology](sprint_4_screenshot_CML_topology.png)

### 1.1 IP Addressing Plan

| Device | Interface | IPv4 Address | Configuration |
|---|---|---|---|
| Client 1 | eth0 | 192.168.10.21/24 | DHCP |
| Client 2 | eth0 | 192.168.11.21/24 | DHCP |
| Router R1 | Gi0/1 | 192.168.10.1/24 | Static |
| Router R1 | Gi0/2 | 192.168.11.1/24 | Static |
| Router R1 | Gi0/3 | 192.168.20.1/24 | Static |
| Game Server | eth0 | 192.168.20.100/24 | Static |
| Router R1 | Gi0/0 | DHCP | External Connector |

---

## 2. Router Interface Configuration

Router R1 was configured with three routed interfaces to provide gateway services for the respective internal subnets.

The router interfaces were initially affected by an unexpected virtual Ethernet connectivity issue involving GigabitEthernet0/3 and the Alpine game server.

Following investigation by the course professor, the issue was identified as a CML backend quirk involving router startup and shutdown behavior. The professor corrected the issue on the backend, confirming that no configuration changes on the student's end could have resolved it.

After the backend correction, all three internal router interfaces successfully transitioned to an operational state.

### 2.1 Interface Verification

Command:

```text
show ip interface brief
```

Verified output:

```text
Interface              IP-Address      OK? Method Status Protocol
GigabitEthernet0/0     192.168.255.252 YES DHCP   up     up
GigabitEthernet0/1     192.168.10.1    YES NVRAM  up     up
GigabitEthernet0/2     192.168.11.1    YES NVRAM  up     up
GigabitEthernet0/3     192.168.20.1    YES NVRAM  up     up
```

All three internal interfaces report `up/up`, confirming that the router interfaces and their corresponding virtual Ethernet connections are operational.

[INSERT ROUTER INTERFACE VERIFICATION SCREENSHOT]

### 2.2 Routing Table Verification

Command:

```text
show ip route
```

[INSERT ACTUAL ROUTER ROUTING TABLE OUTPUT]

The routing table should demonstrate that all three internal subnets are directly connected to Router R1.

---

## 3. DHCP Configuration and Client Verification

Router R1 was configured as the DHCP server for Client 1 and Client 2.

Two independent DHCP pools were established:

| DHCP Pool | Network | Default Gateway | DNS Server |
|---|---|---|---|
| CLIENT1_POOL | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.1 |
| CLIENT2_POOL | 192.168.11.0/24 | 192.168.11.1 | 192.168.11.1 |

The router was also configured to exclude reserved addresses from DHCP assignment.

### 3.1 DHCP Lease Verification

Both Alpine Linux clients successfully obtained DHCP leases.

**Client 1:**

```text
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.10.21,
server 192.168.10.1
udhcpc: lease of 192.168.10.21 obtained
from 192.168.10.1, lease time 86400
```

**Client 2:**

```text
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.11.21,
server 192.168.11.1
udhcpc: lease of 192.168.11.21 obtained
from 192.168.11.1, lease time 86400
```

### 3.2 DHCP Binding Verification

Command:

```text
show ip dhcp binding
```

[INSERT ACTUAL DHCP BINDING OUTPUT AFTER CLIENT LEASES]

### 3.3 Client Network Configuration

The following configurations were verified on both clients.

**Client 1:**
- IPv4 address: `192.168.10.21/24`
- Default gateway: `192.168.10.1`
- DNS server: `192.168.10.1`

**Client 2:**
- IPv4 address: `192.168.11.21/24`
- Default gateway: `192.168.11.1`
- DNS server: `192.168.11.1`

Both clients successfully received the expected network configuration through DHCP.

---

## 4. End-to-End Connectivity Verification

Connectivity between both client subnets and the game server was verified using ICMP echo requests.

The game server was configured with the following static network settings:

- IPv4 address: `192.168.20.100/24`
- Default gateway: `192.168.20.1`

### 4.1 Game Server Connectivity

The game server successfully communicated with Router R1 at `192.168.20.1`, confirming connectivity across the Subnet C Ethernet connection.

### 4.2 Client 1 Connectivity

Command:

```bash
ping -c 4 192.168.20.100
```

Result:

```text
4 packets transmitted, 4 packets received,
0% packet loss
```

### 4.3 Client 2 Connectivity

Command:

```bash
ping -c 4 192.168.20.100
```

Result:

```text
4 packets transmitted, 4 packets received,
0% packet loss
```

Both clients successfully communicated with the game server across their respective routed subnets without packet loss.

---

## 5. DNS Configuration and Verification

Router R1 was configured to provide DNS resolution for the game server.

The router's DNS service was enabled using the following commands:

```text
ip domain lookup
ip dns server
ip host server.falk.edu 192.168.20.100
```

The hostname `server.falk.edu` was configured as a permanent IPv4 host record pointing to the game server's static address.

### 5.1 Router Host Record Verification

Command:

```text
show hosts
```

Verified host record:

```text
Host
server.falk.edu

Port  Flags       Age  Type  Address(es)
None  (perm, OK)  0    IP    192.168.20.100
```

### 5.2 Client 1 DNS Resolution

Command:

```bash
nslookup -type=A server.falk.edu
```

Result:

```text
Server:    192.168.10.1
Address:   192.168.10.1:53

Non-authoritative answer:
Name:      server.falk.edu
Address:   192.168.20.100
```

### 5.3 Client 2 DNS Resolution

Command:

```bash
nslookup -type=A server.falk.edu
```

Result:

```text
Server:    192.168.11.1
Address:   192.168.11.1:53

Non-authoritative answer:
Name:      server.falk.edu
Address:   192.168.20.100
```

Both clients successfully resolved the game server's hostname through Router R1, receiving the expected IPv4 address.

---

## 6. Wireshark DNS Packet Capture

A packet capture was initiated on the Ethernet link connecting Client 1 to Router R1:

- Client 1: `eth0`
- Router R1: `GigabitEthernet0/1`

The capture successfully recorded the DNS query and corresponding DNS response.

### 6.1 Captured DNS Exchange

The following packets were identified in the capture:

| Packet | Source | Destination | Protocol |
|---|---|---|---|
| No. 3 — DNS Query | 192.168.10.21 | 192.168.10.1 | DNS |
| No. 4 — DNS Response | 192.168.10.1 | 192.168.10.21 | DNS |

The captured traffic demonstrates the DNS request traveling from Client 1 to Router R1 and the corresponding response returning to Client 1.

The client-side DNS lookup independently confirmed that the requested hostname resolved to `192.168.20.100`.

### 6.2 Packet Capture Deliverable

**Filename:** `sprint_4_dns_lookup.pcap`

**Capture location:** Client 1 ↔ Router R1 Ethernet link.

[INSERT WIRESHARK SCREENSHOT SHOWING THE DNS QUERY AND RESPONSE]

The raw packet capture was saved and committed to the project's public GitHub repository.

---

## 7. Resolution of the Original CML Connectivity Issue

During the initial implementation, Router R1's GigabitEthernet0/3 interface repeatedly reported a `down/down` state despite the Alpine game server reporting its `eth0` interface as operational.

A controlled diagnostic test demonstrated conflicting link-state reports between the two virtual endpoints:

- Alpine server reported `UP, LOWER_UP`, with carrier value `1`.
- IOSv reported `DOWN (NO CARRIER)`.
- CML's connectivity panel confirmed that the two interfaces were mapped to one another.

Repeated troubleshooting efforts included interface reconfiguration, node restarts, and deletion and recreation of the virtual connection.

The issue ultimately proved to be a CML backend quirk involving router startup and shutdown behavior.

The course professor investigated the issue, identified the backend problem, and implemented a correction. The professor explicitly confirmed that the issue could not have been resolved through configuration changes on my end.

Following the backend correction, GigabitEthernet0/3 successfully transitioned to `up/up`, restoring Ethernet connectivity between Router R1 and the game server.

Subsequent testing confirmed successful end-to-end connectivity, DHCP operation, and DNS resolution.

---

## 8. External Connectivity and NAT Verification

Following successful configuration of the CML External Connector, Router R1 was configured to provide Network Address Translation (NAT) with Port Address Translation (PAT) for all three internal IPv4 subnets.

### 8.1 External Connectivity Verification

External connectivity was tested independently from all three internal devices using ICMP echo requests to `1.1.1.1`.

Command executed on each device:

```bash
ping -c 4 1.1.1.1
```

All three devices successfully received responses:

| Device | Internal IPv4 Address | Result |
|---|---|---|
| Client 1 | 192.168.10.21 | 4/4 received, 0% loss |
| Client 2 | 192.168.11.21 | 4/4 received, 0% loss |
| Game Server | 192.168.20.100 | 4/4 received, 0% loss |

These results confirm successful external IP connectivity from all three internal subnets.

### 8.2 NAT/PAT Configuration

Router R1 was configured with the following NAT/PAT implementation:

- GigabitEthernet0/0 designated as the outside interface.
- GigabitEthernet0/1, GigabitEthernet0/2, and GigabitEthernet0/3 designated as inside interfaces.
- Standard access list 1 permitting traffic originating from all three internal subnets.
- NAT overload enabled on the external interface.

Router R1's external interface dynamically obtained the IPv4 address `192.168.255.252` through DHCP via the CML External Connector.

### 8.3 NAT Translation Verification

The command `show ip nat translations` was used to inspect active translations generated by external connectivity tests.

The following translations were observed:

| Internal Device | Inside Local | Inside Global |
|---|---|---|
| Client 1 | 192.168.10.21 | 192.168.255.252 |
| Client 2 | 192.168.11.21 | 192.168.255.252 |
| Game Server | 192.168.20.100 | 192.168.255.252 |

All three internal devices successfully shared the router's external IPv4 address through PAT.

**Figure 2.** Router R1 NAT translation output demonstrating successful address translation for all three internal devices.

![NAT translation evidence](evidence/nat_translation_table.png)

The observed translations confirm that Router R1 successfully translated traffic originating from each internal subnet to its externally assigned IPv4 address.

## 9. Conclusion

The Sprint 4 network infrastructure was successfully implemented and verified in Cisco Modeling Labs.

The completed implementation demonstrates:

- A single Cisco IOSv router interconnecting three IPv4 subnets.
- Operational Ethernet connectivity across all three internal router interfaces.
- Independent DHCP pools providing client addressing, default gateways, and DNS server configuration.
- Successful communication between both client subnets and the game server.
- Functional DNS resolution of `server.falk.edu` to `192.168.20.100`.
- A Wireshark packet capture documenting the DNS query and corresponding response.
- Successful external IP connectivity from all three internal devices.
- Functional NAT/PAT translating traffic from all three internal subnets through Router R1's external interface.

The original Ethernet connectivity issue was resolved through a correction to the CML backend by the course professor.

The three Sprint 4 deliverables consist of:

1. `sprint_4_topology.yaml`
2. `sprint_4_dns_lookup.pcap`
3. `sprint_4_network_report.md`

The deliverables are maintained in the project's public GitHub repository.