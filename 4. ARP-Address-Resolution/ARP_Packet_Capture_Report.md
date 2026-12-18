# ARP Packet-Flow Analysis Report

**Lab:** ARP Resolution and Packet Forwarding in Cisco Packet Tracer  
**Client:** PC8 (`192.168.10.10/24`)  
**Local destination:** Printer1 (`192.168.10.50/24`)  
**Remote destination:** Server1 (`192.168.20.20/24`)  
**Default gateway:** R1 (`192.168.10.1/24`)

> **Evidence note:** This is a packet-flow analysis prepared from the topology, IP plan and ARP-cache output supplied so far. It is not a claim that a raw `.pcap` export or every individual PDU detail has been inspected. Packet numbers and timestamps below are conceptual sequence numbers, not capture timestamps. Fields not confirmed by the supplied output are marked unknown.

## 1. Address information used

| Role | IPv4 | MAC |
|---|---|---|
| PC8 | `192.168.10.10` | Not yet confirmed |
| Printer1 | `192.168.10.50` | `00:60:70:8c:10:3b` (seen in PC8 ARP cache) |
| R1 local interface / gateway | `192.168.10.1` | `00:e0:b0:ab:6c:01` (seen in PC8 ARP cache) |
| Server1 | `192.168.20.20` | Not yet confirmed |
| R1 remote interface | `192.168.20.1` | Not yet confirmed |

## 2. Packet sequence A — PC8 to Printer1 on the same subnet

### Packet 1 — ARP Request

**Purpose:** Discover the MAC address for `192.168.10.50`.

- Sender protocol address: `192.168.10.10`
- Target protocol address: `192.168.10.50`
- Ethernet destination: `ff:ff:ff:ff:ff:ff` (broadcast)
- ARP opcode: `1` (request)
- Sender hardware address: PC8 MAC (not confirmed in supplied data)
- Target hardware address: unknown/zero-filled in the request

**Interpretation:** PC8 determines that Printer1 is in the same `/24` subnet. It broadcasts the ARP question on the local LAN so the device using `192.168.10.50` can answer. Switch4 floods the broadcast within the local broadcast domain. The router does not route this Layer 2 broadcast to the remote subnet.

### Packet 2 — ARP Reply

**Purpose:** Tell PC8 the MAC address belonging to `192.168.10.50`.

- Sender protocol address: `192.168.10.50`
- Sender hardware address: `00:60:70:8c:10:3b`
- Target protocol address: `192.168.10.10`
- Target hardware address: PC8 MAC (not confirmed in supplied data)
- ARP opcode: `2` (reply)
- Ethernet delivery: normally unicast to PC8

**Interpretation:** Printer1 answers the request. PC8 can cache `192.168.10.50 → 00:60:70:8c:10:3b` and use that mapping for the following ICMP packet.

### Packet 3 — ICMP Echo Request

- Source IP: `192.168.10.10`
- Destination IP: `192.168.10.50`
- Ethernet destination MAC: `00:60:70:8c:10:3b`
- Ethernet source MAC: PC8 MAC (not confirmed)
- Protocol: ICMP Echo Request

**Interpretation:** The IP packet and Ethernet frame have different addressing roles. The IP destination is Printer1's IP; the Ethernet destination is Printer1's MAC because both hosts are on the same subnet.

### Packet 4 — ICMP Echo Reply

- Source IP: `192.168.10.50`
- Destination IP: `192.168.10.10`
- Ethernet source MAC: `00:60:70:8c:10:3b`
- Ethernet destination MAC: PC8 MAC (not confirmed)
- Protocol: ICMP Echo Reply

**Interpretation:** Printer1 returns the ping response. The actual TTL, ICMP identifier, sequence number, frame length and timestamp must be read from the actual capture; they are not inferred here.

## 3. Packet sequence B — PC8 to Server1 on a different subnet

### Packet 5 — ARP Request for the default gateway

**Purpose:** Resolve R1's local MAC address, not Server1's MAC address.

- Sender protocol address: `192.168.10.10`
- Target protocol address: `192.168.10.1`
- Ethernet destination: `ff:ff:ff:ff:ff:ff` (broadcast)
- ARP opcode: `1` (request)
- Sender hardware address: PC8 MAC (not confirmed)

**Interpretation:** PC8 compares the destination `192.168.20.20` with its `/24` network. Because the server is outside `192.168.10.0/24`, PC8 sends the packet to its default gateway. It therefore needs the MAC address for `192.168.10.1`.

### Packet 6 — ARP Reply from R1

- Sender protocol address: `192.168.10.1`
- Sender hardware address: `00:e0:b0:ab:6c:01`
- Target protocol address: `192.168.10.10`
- Target hardware address: PC8 MAC (not confirmed)
- ARP opcode: `2` (reply)

**Interpretation:** R1 supplies the gateway MAC address. PC8 can now send the remote-destination IP packet in an Ethernet frame addressed to R1's local interface.

### Packet 7 — ICMP Echo Request toward Server1

- Source IP: `192.168.10.10`
- Destination IP: `192.168.20.20`
- Ethernet destination on the PC8-to-R1 segment: `00:e0:b0:ab:6c:01`
- Ethernet source on the PC8-to-R1 segment: PC8 MAC (not confirmed)
- Protocol: ICMP Echo Request

**Interpretation:** The IP destination remains Server1 (`192.168.20.20`), but the Layer 2 destination for this first hop is R1 (`192.168.10.1`). R1 routes the packet and creates a new Ethernet frame on FastEthernet0/1. If R1's ARP cache does not already contain Server1's MAC, R1 must first ARP for `192.168.20.20` on the remote subnet. The MAC addresses on that remote segment are not confirmed in the supplied information.

### Packet 8 — ICMP Echo Reply from Server1

- Source IP: `192.168.20.20`
- Destination IP: `192.168.10.10`
- Protocol: ICMP Echo Reply
- Ethernet addressing: changes at each Layer 2 hop; exact source/destination MAC values are not yet confirmed for the remote segment.

**Interpretation:** The response returns through the routed path. Do not state a specific TTL or frame length until those values are read from the actual Packet Tracer event details or a packet capture.

## 4. Verified ARP-cache evidence

PC8's ARP cache was provided as:

```text
C:\> arp -a
Internet Address      Physical Address      Type
192.168.10.1          00e0.b0ab.6c01        dynamic
192.168.10.50         0060.708c.103b        dynamic
```

After the cache was cleared, PC8 displayed:

```text
C:\> arp -a
No ARP Entries Found
```

This directly supports the gateway and printer IP-to-MAC mappings and confirms that the PC8 ARP cache was empty after the clear operation.

## 5. What the capture should be checked for

When the actual capture or Packet Tracer PDU details are available, verify the following rather than estimating them:

1. PC8 MAC address and exact ARP sender hardware address.
2. The exact PDU order, timestamps and lengths.
3. The ARP reply's exact target hardware address.
4. ICMP identifier, sequence number and TTL values.
5. R1 FastEthernet0/1 MAC address and Server1 MAC address.
6. Whether R1 performs a separate ARP exchange for Server1 during the remote ping, or already has the mapping cached.

## 6. Main conclusion

ARP resolution depends on the next Layer 2 destination. For a local destination, PC8 resolves Printer1's MAC. For a remote destination, PC8 resolves the default gateway's MAC. R1 then forwards the IP packet onto the remote network, using Layer 2 addressing appropriate to that outgoing segment. The IP destination identifies the end host, while Ethernet MAC addresses identify the next hop on each local link.
