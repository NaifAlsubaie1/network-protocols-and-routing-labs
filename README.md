<div align="center">

<img src="assets/slide-01.png" alt="Enterprise Network Architecture & Byte-Level Protocol Analysis — Naif Alsubaie" width="100%" />

<br/><br/>

# Enterprise Network Architecture & Byte-Level Protocol Analysis

**End-to-End GNS3 + VMware Enterprise OSPF Lab & Full TCP/IP Stack Wireshark Packet Dissections**

[![GNS3](https://img.shields.io/badge/GNS3-Cisco%20IOS%20%26%20IOU-0B2447?style=for-the-badge&logo=cisco&logoColor=white)](01-Enterprise-OSPF-Capstone/)
[![Wireshark](https://img.shields.io/badge/Wireshark-Byte--Level%20Hex%20Analysis-0E7490?style=for-the-badge&logo=wireshark&logoColor=white)](02-COS372-Network-Simulation-L2-L3/)
[![VMware](https://img.shields.io/badge/VMware-9%20Live%20Server%20VMs-1D4ED8?style=for-the-badge&logo=vmware&logoColor=white)](01-Enterprise-OSPF-Capstone/)
[![OSPF](https://img.shields.io/badge/Routing-OSPF%20Area%200%20%7C%20ECMP-0F766E?style=for-the-badge)](01-Enterprise-OSPF-Capstone/configs/)
[![Labs](https://img.shields.io/badge/Reports-24%20Verified%20PDFs-6D28D9?style=for-the-badge)](04-Visual-Showcase/Naif_Alsubaie_Network_Protocols_And_Routing_Labs.pdf)

*Completed across **COS 370 (Computer Network Protocols)** & **COS 372 (Computer Network Simulation)** — College of Applied Computer Science, King Saud University*

</div>

---

## Overview

This repository documents a complete, hands-on journey from **building a multi-service enterprise network from scratch** to **dissecting every core TCP/IP protocol byte-by-byte in Wireshark**.

Rather than stopping at theoretical textbook headers, every single experiment in this portfolio pairs:
1. **Live Lab Implementation** on **GNS3 (Cisco c7200 / c3725 / IOU L2)** and **VMware Workstation (Windows Server 2012 R2, Windows Clients, Ubuntu Linux, CentOS 6.8 Asterisk PBX)**.
2. **Real Packet Captures & Verification** matching Cisco IOS CLI outputs (`show ip route`, `show ip ospf neighbor`, `show mac address-table`) against raw Wireshark hex streams.
3. **Vector-Mapped Header Dissections** highlighting exact bit/byte offsets, flags, checksums, TLV options, and protocol state transitions.

> **Quick Visual Tour:** Open the 10-page executive carousel PDF directly here:  
> 📄 [`04-Visual-Showcase/Naif_Alsubaie_Network_Protocols_And_Routing_Labs.pdf`](04-Visual-Showcase/Naif_Alsubaie_Network_Protocols_And_Routing_Labs.pdf)

---

## 1. Enterprise OSPF & Multi-Service Capstone Lab

A full-mesh 4-router backbone (`189.17.0.0/16` segmented into `/20` VLSM subnets) running **OSPF Area 0** with custom link costs, **ECMP equal-cost load balancing**, and **ASBR default route origination (`O*E2 0.0.0.0/0` via R2)** — interconnecting **9 live Windows Server 2012 R2 VMs** running production-style enterprise services.

<p align="center">
  <img src="assets/slide-02.png" alt="Enterprise OSPF & Live Multi-Service Topology" width="96%" />
</p>

### Network Architecture & Addressing Summary

| Subnet | Router & Gateway | L2 Switch | Hosted Live VMs & Services (Windows Server 2012 R2) | Cisco IOS Config |
| :--- | :--- | :--- | :--- | :--- |
| **Network 1** `189.17.32.0/20` | **R1** (`189.17.32.1`) | `IOU1` | `CLIENT1` (`.32.2`, ext 101) · **DNS** (`.36.177`, `alsubaie.com`) · **Mail SMTP/POP3** (`.32.3`) | [`R1.cfg`](01-Enterprise-OSPF-Capstone/configs/R1.cfg) |
| **Network 2** `189.17.64.0/20` | **R2** (`189.17.64.1`) *(ASBR / Default GW)* | `IOU2` | `CLIENT2` (`.64.2`, ext 102) · **Web IIS** (`.65.245`, `www.alsubaie.com`) | [`R2-DefaultGateway.cfg`](01-Enterprise-OSPF-Capstone/configs/R2-DefaultGateway.cfg) |
| **Network 3** `189.17.16.0/20` | **R3** (`189.17.16.1`) | `IOU3` | `CLIENT3` (`.16.2`, ext 103) · **VoIP SIP/RTP** (`.25.197`) | [`R3.cfg`](01-Enterprise-OSPF-Capstone/configs/R3.cfg) |
| **Network 4** `189.17.48.0/20` | **R4** (`189.17.48.1`) | `IOU4` | `CLIENT4` (`.48.2`, ext 104) · **FTP Server** (`.51.233`, `ftp.alsubaie.com`) | [`R4.cfg`](01-Enterprise-OSPF-Capstone/configs/R4.cfg) |
| **L2 Access Layer** | — | `IOU1`–`IOU4` | Full port & verified MAC address-table documentation | [`IOU1-IOU4-Switches.cfg`](01-Enterprise-OSPF-Capstone/configs/IOU1-IOU4-Switches.cfg) |

### OSPF Convergence & Live CLI Verification

<p align="center">
  <img src="assets/slide-03.png" alt="OSPF Routing Table & Live GNS3 CLI Verification" width="96%" />
</p>

- **Full Capstone Documentation:** [`P4-Conclusion-Enterprise-OSPF.pdf`](01-Enterprise-OSPF-Capstone/P4-Conclusion-Enterprise-OSPF.pdf)
- **Complete `show ip route` Verification (R1–R4):** [`P4-Conclusion-Show-IP-Route-Verification.pdf`](01-Enterprise-OSPF-Capstone/P4-Conclusion-Show-IP-Route-Verification.pdf)

---

## 2. Byte-Level Protocol Dissections (Full TCP/IP Stack)

### Visual Highlights Across Every Layer

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/slide-04.png" alt="OSPF Type-1 Router-LSA Hex Dissection" width="100%" /><br/>
      <sub><b>L3 · OSPF v2:</b> Type 4 LSU &amp; Router-LSA Hex Decode + Theory vs. Trace Verification</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/slide-05.png" alt="IEEE 802.1Q VLAN Tagging & Inter-VLAN Routing" width="100%" /><br/>
      <sub><b>L2/L3 · 802.1Q:</b> Router-on-a-Stick &amp; <code>0x8100</code> VLAN Tag Dissection</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/slide-06.png" alt="Multi-Hop IPv4 Fragmentation Tree" width="100%" /><br/>
      <sub><b>L3 · IPv4 MTU:</b> Cascading Multi-Hop Fragmentation (1400 → 700 → 380 B)</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/slide-07.png" alt="IPv4 Record Route Option Type 7" width="100%" /><br/>
      <sub><b>L3 · IPv4 Options:</b> 40-Byte Header (<code>0x4A</code>) &amp; Record Route (Type 7)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/slide-08.png" alt="DNS Response Hex Anatomy" width="100%" /><br/>
      <sub><b>L7 · DNS:</b> Response Hex Decode (<code>www.naif.com</code>), Flags <code>0x8580</code> &amp; <code>0xC00C</code> Pointer</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/slide-09.png" alt="DHCP Discover Packet Anatomy" width="100%" /><br/>
      <sub><b>L7 · DHCP:</b> 236-Byte BOOTP Header, Magic Cookie &amp; 7 TLV Options</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/slide-10.png" alt="Asterisk PBX VoIP Call Flow (SIP / RTP / RTCP)" width="82%" /><br/>
  <sub><b>L7 · VoIP (Asterisk PBX):</b> Full 17-Step SIP Signaling, 407 Digest Auth, G.711 RTP Audio &amp; RTCP Telemetry</sub>
</p>

---

## 3. Complete Lab & Report Index

### Layer 2 & Layer 3 — Network Simulation (`COS 372`)

| Layer | Topic | Technical Scope | Document |
| :--- | :--- | :--- | :--- |
| **L2 / L3** | **ARP & ICMP** | Broadcast ARP Request (`FF:FF:FF:FF:FF:FF`), Unicast Reply, ICMP Echo Type 8/0, Ethernet II encapsulation | [`ICMP_and_ARP_Analysis.pdf`](02-COS372-Network-Simulation-L2-L3/01-ICMP-and-ARP/ICMP_and_ARP_Analysis.pdf) |
| **L2 / L3** | **VLAN & Inter-VLAN (802.1Q)** | Cisco IOU trunks, Router-on-a-Stick (`Fa0/0.10`, `Fa0/0.20`), 4-byte 802.1Q tag (`TPID 0x8100`, VID 10/20) | [`VLAN_and_InterVLAN_802.1Q.pdf`](02-COS372-Network-Simulation-L2-L3/02-VLAN-and-InterVLAN-802.1Q/VLAN_and_InterVLAN_802.1Q.pdf) |
| **L3** | **OSPF Header & Router-LSA** | OSPFv2 Type 4 LSU, Type-1 Router-LSA, auto Router-ID, DR election, Transit vs. Stub links, Theory vs. Wireshark audit | [`OSPF_Header_and_Router_LSA.pdf`](02-COS372-Network-Simulation-L2-L3/03-OSPF-Router-LSA-Dissection/OSPF_Header_and_Router_LSA.pdf) |
| **L3** | **IPv4 Multi-Hop Fragmentation** | Path MTU drops (`1400 → 700 → 380 → 1400`), cascading fragment tree, MF flags & 8-byte offset math (`0, 41, 81`) | [`IPv4_MultiHop_Fragmentation.pdf`](02-COS372-Network-Simulation-L2-L3/04-IPv4-Multi-Hop-Fragmentation/IPv4_MultiHop_Fragmentation.pdf) |
| **L3** | **IPv4 Header Options** | Record Route (Type 7), Loose Source Route (Type 131), Strict Source Route (Type 137) & Timestamp (Type 68) across 4 hops | [`IPv4_Options_RR_LSRR_SSRR_Timestamp.pdf`](02-COS372-Network-Simulation-L2-L3/05-IPv4-Header-Options/IPv4_Options_RR_LSRR_SSRR_Timestamp.pdf) |
| **Theory** | **MTU & IEEE 802 Standards** | Technical reports on Path MTU mechanics, IEEE 802 protocol codes, and Ethernet/WLAN standards | [`Report 1`](02-COS372-Network-Simulation-L2-L3/Reports/Report1_MTU_Analysis.pdf) · [`Report 2`](02-COS372-Network-Simulation-L2-L3/Reports/Report2_IEEE_802_Codes.pdf) · [`Report 3`](02-COS372-Network-Simulation-L2-L3/Reports/Report3_IEEE_Standards.pdf) |

### Layer 4 & Layer 7 — Network Protocols (`COS 370`)

| Layer | Protocol | Technical Scope | Documents |
| :--- | :--- | :--- | :--- |
| **L4** | **TCP Mechanics & Recovery** | Piggybacking, sequence/acknowledgment progression, Fast Retransmit, Duplicate ACKs & Abnormal TCP recovery | [`Piggybacking`](03-COS370-Network-Protocols-L4-L7/07-TCP-Transport-Reports/Report_TCP_Piggybacking.pdf) · [`Abnormal TCP`](03-COS370-Network-Protocols-L4-L7/07-TCP-Transport-Reports/Report_Abnormal_TCP_Recovery.pdf) |
| **L7** | **FTP (Control & Bulk Data)** | Port 21 control session (`USER`, `PASS`, `PASV`, `LIST`), ephemeral data channel & full TCP bulk transfer timeline | [`FTP Control`](03-COS370-Network-Protocols-L4-L7/01-FTP-Control-and-Bulk/FTP_Protocol_Control.pdf) · [`FTP Bulk Timeline`](03-COS370-Network-Protocols-L4-L7/01-FTP-Control-and-Bulk/FTP_Bulk_Transfer_Timeline.pdf) |
| **L7** | **SMTP & POP3 Mail** | Port 25 mail submission (`EHLO`, `AUTH LOGIN`, `MAIL FROM`, `RCPT TO`, `DATA`) & Port 110 retrieval (`RETR`, `QUIT`) | [`SMTP & POP3 Analysis`](03-COS370-Network-Protocols-L4-L7/02-SMTP-and-POP3/SMTP_and_POP3_Mail_Protocols.pdf) |
| **L7** | **Telnet (`IAC` Negotiation)** | Port 23 character-by-character terminal echo, `IAC WILL/DO/WONT` option negotiation, ANSI escape sequences & timeline | [`Telnet Report`](03-COS370-Network-Protocols-L4-L7/03-Telnet-Option-Negotiation/Telnet_IAC_Negotiation_Report.pdf) |
| **L7** | **DHCP (DORA & TLV Options)** | Full DORA lifecycle + Lease Renewal & Release, 236-byte BOOTP header, Magic Cookie `63 82 53 63`, VMware & Home Gateway | [`VMware DHCP`](03-COS370-Network-Protocols-L4-L7/04-DHCP-DORA-and-Options/DHCP_VMware_Packet_Anatomy.pdf) · [`Home Router`](03-COS370-Network-Protocols-L4-L7/04-DHCP-DORA-and-Options/DHCP_HomeRouter_Analysis.pdf) · [`Options Report`](03-COS370-Network-Protocols-L4-L7/04-DHCP-DORA-and-Options/Report_DHCP_Options.pdf) |
| **L7** | **DNS (Query/Response & Compression)** | Local Windows DNS + IIS (`www.naif.com`) & public lookups, Flags `0x8580`, `A`/`AAAA`/`SOA` records & `0xC00C` pointers | [`VMware DNS`](03-COS370-Network-Protocols-L4-L7/05-DNS-Resolution-and-Compression/DNS_VMware_Packet_Anatomy.pdf) · [`Home Router`](03-COS370-Network-Protocols-L4-L7/05-DNS-Resolution-and-Compression/DNS_HomeRouter_Analysis.pdf) · [`DNS Report`](03-COS370-Network-Protocols-L4-L7/05-DNS-Resolution-and-Compression/Report_DNS_Deep_Dive.pdf) |
| **L7** | **VoIP (Asterisk PBX · SIP/RTP)** | CentOS 6.8 Asterisk PBX, SIP `INVITE` → `407 Auth` → `180 Ringing` → `200 OK`, SDP negotiation, G.711 RTP & RTCP SR | [`VoIP Analysis`](03-COS370-Network-Protocols-L4-L7/06-VoIP-Asterisk-SIP-RTP/VoIP_Asterisk_SIP_RTP_Analysis.pdf) · [`VoIP Report`](03-COS370-Network-Protocols-L4-L7/06-VoIP-Asterisk-SIP-RTP/Report_VoIP_Architecture.pdf) |

---

## 4. Tools & Lab Stack

| Category | Technologies Used |
| :--- | :--- |
| **Network Emulation** | GNS3, Cisco IOS (`c7200`, `c3725`), Cisco IOU L2 Switches, VPCS |
| **Virtualization & Servers** | VMware Workstation, Windows Server 2012 R2 (DNS, IIS 8.5, FTP, hMailServer, miniSIPServer), CentOS 6.8 (Asterisk PBX), Ubuntu Linux |
| **Packet Forensics** | Wireshark, TShark, Raw Hex Stream Dissection & RFC Header Verification |
| **Routing & Switching** | OSPF Area 0 (Full-Mesh, Custom Link Costs, ECMP, `O*E2`), Static Routing, VLSM (`/20`), IEEE 802.1Q VLANs & Router-on-a-Stick |

---

## Author

**Naif Alsubaie**  
Computer Science Student — King Saud University  
- GitHub: [@NaifAlsubaie1](https://github.com/NaifAlsubaie1)
