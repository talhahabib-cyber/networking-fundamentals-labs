# ARP Resolution and Packet Forwarding in Cisco Packet Tracer

**Project type:** Networking mini-project  
**Platform:** Cisco Packet Tracer  
**Focus:** IPv4 Address Resolution Protocol (ARP), Ethernet MAC addressing, ICMP and basic router forwarding

## 1. Project overview

This lab demonstrates how a host discovers the Layer 2 destination address it needs before sending IPv4 traffic. It compares two situations:

- **Same subnet:** PC8 communicates directly with Printer1 and resolves the printer's MAC address.
- **Different subnet:** PC8 communicates with Server1 on a remote subnet and resolves the MAC address of its default gateway, R1. R1 then forwards the packet toward the server.

The project explains the distinction between an IP destination and the Ethernet destination used on an individual network segment.

## 2. Topology

The Packet Tracer topology contains:

- PC8 — local client
- Laptop1 — another host on the local subnet
- Printer1 — local-network destination
- Switch4 — connects the local devices
- Router2, configured with hostname **R1** — connects the local and remote subnets
- Server1 — remote-network destination

**Logical path:** PC8 / Laptop1 / Printer1 → Switch4 → R1 → Server1.  
Printer1 is attached to the local switched network; Server1 is on the network connected to R1's second interface.

## 3. IP addressing plan

| Device / interface | IPv4 address | Subnet mask | Default gateway |
|---|---:|---:|---:|
| PC8 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| Laptop1 | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |
| Printer1 | `192.168.10.50` | `255.255.255.0` | `192.168.10.1` |
| R1 FastEthernet0/0 | `192.168.10.1` | `255.255.255.0` | — |
| R1 FastEthernet0/1 | `192.168.20.1` | `255.255.255.0` | — |
| Server1 | `192.168.20.20` | `255.255.255.0` | `192.168.20.1` |

## 4. MAC addresses confirmed from the available PC8 ARP output

The following mappings were visible in PC8's ARP cache before it was cleared:

| IPv4 address | MAC address | Device |
|---|---|---|
| `192.168.10.1` | `00:e0:b0:ab:6c:01` | R1 local interface / default gateway |
| `192.168.10.50` | `00:60:70:8c:10:3b` | Printer1 |

PC8's own MAC address, R1 FastEthernet0/1's MAC address, and Server1's MAC address have not been confirmed in the information currently available. They are intentionally not fabricated in this report.

## 5. How the ARP process works

### Step 1 — PC8 requests the printer's MAC address

PC8 (`192.168.10.10/24`) wants to communicate with Printer1 (`192.168.10.50`). Both addresses belong to `192.168.10.0/24`, so the destination is on the same subnet. PC8 needs Printer1's MAC address to build the Ethernet frame. If the mapping is not in its ARP cache, PC8 sends an ARP Request as an Ethernet broadcast. The request asks: **“Who has 192.168.10.50? Tell 192.168.10.10.”**

The Ethernet destination is broadcast (`ff:ff:ff:ff:ff:ff`). The ARP target hardware address is unknown at this point. Switch4 floods the broadcast within the relevant Layer 2 broadcast domain. The router does not forward this broadcast to the remote subnet.

### Step 2 — Printer1 replies with its MAC address

Printer1 owns `192.168.10.50`, so it responds with an ARP Reply. The reply tells PC8 that `192.168.10.50` is at `00:60:70:8c:10:3b`. The reply is normally unicast to the requesting host. PC8 can store the learned mapping in its ARP cache. Printer1 may also learn the sender's IP-to-MAC mapping from the request.

### Step 3 — PC8 sends the local ping

After resolution, PC8 can send the ICMP Echo Request to `192.168.10.50` inside an Ethernet frame addressed to Printer1's MAC (`00:60:70:8c:10:3b`). The IP destination remains `192.168.10.50`. Printer1 returns an ICMP Echo Reply. Once the mapping is cached, another ARP exchange is not required until the entry is missing or expires.

### Step 4 — PC8 requests the default gateway's MAC address

PC8 now wants to reach Server1 (`192.168.20.20`). The destination is outside PC8's local subnet `192.168.10.0/24`. PC8 does **not** ARP for Server1's MAC on the local LAN. Instead, it ARPs for its next hop: the default gateway `192.168.10.1`.

The request is: **“Who has 192.168.10.1? Tell 192.168.10.10.”** R1 responds with its local-interface MAC, which was observed as `00:e0:b0:ab:6c:01` in PC8's ARP cache. PC8 can then send the remote-destination packet to R1 at Layer 2.

### Step 5 — R1 forwards traffic toward Server1

PC8 sends an Ethernet frame to R1's local-interface MAC (`00:e0:b0:ab:6c:01`), while the IP packet's destination remains `192.168.20.20`. R1 receives the frame, removes the incoming Layer 2 header, checks its routing information, and forwards the IP packet out FastEthernet0/1 toward the `192.168.20.0/24` network.

On the outgoing segment, R1 builds a new Ethernet frame. If R1 does not already have Server1's MAC address cached, it must resolve `192.168.20.20` with an ARP Request on that remote segment. The exact MAC addresses on this outgoing segment have not been confirmed here. The important point is that the IP destination remains Server1, while the Ethernet source and destination addresses are specific to each hop and therefore change across the router.

### Step 6 — ARP cache entries are temporary

ARP caches and switch MAC address tables are dynamic learning tables. Entries can be refreshed or removed after an inactivity/aging period; the precise timers depend on the operating system, switch model and configuration. When a required ARP entry is absent, the device performs resolution again. This project does not claim a particular expiry time because no timer output from this Packet Tracer topology has been supplied.

## 6. Verified observations available for this report

The following PC8 command output was provided during the lab:

```text
C:\> arp -a
Internet Address      Physical Address      Type
192.168.10.1          00e0.b0ab.6c01        dynamic
192.168.10.50         0060.708c.103b        dynamic
```

After clearing PC8's ARP cache, the output was:

```text
C:\> arp -a
No ARP Entries Found
```

These outputs confirm that PC8 had learned the gateway and printer mappings, and that the PC8 ARP cache was subsequently cleared. They do not, by themselves, prove every packet in the six-step walkthrough. Exact packet numbers, timestamps, PC8's MAC address, Server1's MAC address, and the remote-side ARP exchange should be filled from the actual capture if it is later supplied.

## 7. Useful commands

On PC8:

```text
arp -a
arp -d
ping 192.168.10.50
ping 192.168.20.20
```

On R1:

```text
enable
show ip interface brief
show ip route
show ip arp
```

The Packet Tracer IOS image used in this lab did not accept the attempted `clear arp-cache` / `clear ip arp` commands. Router ARP-table clearing is not required to explain PC8's ARP resolution, so those commands are not presented as successful evidence.

## 8. Key learning outcomes

- ARP resolves an IPv4 address to a MAC address on a local Layer 2 network.
- ARP Requests use Ethernet broadcast; ARP Replies are normally unicast.
- For a same-subnet destination, a host resolves the destination host's MAC.
- For a remote-subnet destination, a host resolves its default gateway's MAC.
- Routers do not forward local Ethernet broadcasts; they route IP packets and create new Layer 2 frames on outgoing interfaces.
- The IP destination can remain the remote server while the Ethernet addresses change at each routed hop.
- A switch MAC address table and a device ARP cache are different tables serving different purposes.

## 9. Evidence status

This README is based on the stated Packet Tracer topology, the IP plan, and the PC8 ARP-cache output shared so far. The six-step packet sequence is an explanatory reconstruction of how the configured network should behave. It is **not represented as a raw packet capture or as packet-by-packet evidence independently verified from a `.pcap` file**. Add the actual Packet Tracer event-list screenshots or exported capture before publishing exact packet numbers, timestamps, PC8/Server1 MAC addresses, or TTL values.
