# Wireshark – Network Traffic Capture & Packet Analysis Practicals (01–07)

A collection of **7 hands-on Wireshark labs** documenting live network traffic capture, layered packet inspection, and protocol analysis across **DNS, TCP, HTTP, ICMP, ARP, UDP, TLS, and QUIC**.

---

## Practicals Overview

| # | Practical Title | Command / Target | Display Filter | Key Observations |
|---|---|---|---|---|
| **01** | **Capture Live Network Traffic** | Navigate to `http://example.com` | *(None initially)* | Captured multi-protocol traffic (`TCP`, `TLSv1.2`, `UDP`, `DNS`, `QUIC`) on Wi-Fi; saved as `Wire_Prac_1.pcapng`. |
| **02** | **Analyse DNS Traffic** | `nslookup example.com` | `dns` | Inspected Standard Query `0x0002` (A record) and matching `0x8180` No Error response over UDP port 53. |
| **03** | **Analyse TCP Traffic** | `curl http://example.com` | `tcp` / `tcp.flags.syn == 1` | Verified Source/Destination ports, Sequence/Acknowledgement numbers, and isolated `SYN` / `SYN, ACK` handshake packets. |
| **04** | **Analyse HTTP Traffic** | Visit `http://neverssl.com` | `http` | Inspected unencrypted `GET / HTTP/1.1` request (TCP port 80) and `HTTP/1.1 200 OK` HTML response. |
| **05** | **Analyse ICMP Using Ping** | `ping 8.8.8.8` | `icmp` | Captured 4 pairs of ICMP Echo Request (`ttl=128`) and Echo Reply (`ttl=118`) diagnostic packets. |
| **06** | **Analyse ARP Traffic** | Ping local default gateway | `arp` | Observed Layer 2 Broadcast ARP Request (`ff:ff:ff:ff:ff:ff`) and Unicast ARP Reply resolving IPv4 to MAC. |
| **07** | **Analyse UDP Traffic** | `nslookup example.com` | `udp` / `udp.port == 53` | Inspected connectionless UDP headers (Source Port, Destination Port, Length) and isolated DNS traffic on port 53. |

---

## Requirements & Files

* **Software:** Wireshark (captured on active `Wi-Fi` interface)
* **Report Document:** `Wireshark_Practical_Report.docx`
* **Saved Capture:** `Wire_Prac_1.pcapng` *(Practical 01)*

---

## Wireshark Interface Overview

| Interface Area | Purpose |
|---|---|
| **Interface List** | Displays available network interfaces (e.g., Wi-Fi, Ethernet) with live traffic activity graphs. |
| **Display Filter Bar** | Filters captured packets using protocol or field expressions (e.g., `dns`, `tcp`, `http`, `icmp`, `arp`, `udp`). |
| **Packet List Pane** | Lists packets with `No.`, `Time`, `Source`, `Destination`, `Protocol`, `Length`, and `Info` columns. |
| **Packet Details Pane** | Expands the selected packet into layered headers (Frame, Ethernet II, IPv4, TCP/UDP, Application). |
| **Packet Bytes Pane** | Shows raw packet bytes in hexadecimal and ASCII format. |

---

## Quick Display Filter Cheat Sheet

```text
dns                       ! DNS queries and responses
tcp                       ! All TCP segments
tcp.flags.syn == 1        ! TCP SYN / SYN-ACK handshake packets
http                      ! Unencrypted HTTP requests and responses
icmp                      ! Ping Echo Requests and Replies
arp                       ! Layer 2 Address Resolution Protocol packets
udp                       ! All UDP datagrams
udp.port == 53            ! DNS traffic over UDP port 53
```

---

## Privacy & Redaction Note

All sensitive local **IPv4** and **MAC** addresses have been redacted from the screenshots included in `Wireshark_Practical_Report.docx`.
