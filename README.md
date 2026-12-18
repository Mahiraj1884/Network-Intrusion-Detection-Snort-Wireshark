# Network Intrusion Detection | Snort IDS & Wireshark

## Overview
A cybersecurity project focused on network security monitoring and intrusion detection using Snort IDS and Wireshark. The project explores network traffic analysis, rule-based detection and investigation of suspicious network activities.

## Objectives
- Monitor network traffic using Snort IDS.
- Understand intrusion detection rules.
- Capture and analyze packets using Wireshark.
- Investigate IDS-generated alerts.
- Identify suspicious network communication.
- Understand network threat detection techniques.

## Tools & Technologies
- Snort IDS
- Wireshark
- Kali Linux
- VMware Workstation
- TCP/IP Networking

## Sample Snort Rule

```text
alert icmp any any -> any any (msg:"ICMP Traffic Detected"; sid:1000001; rev:1;)
```

This rule generates an alert when matching ICMP traffic is detected.

## Useful Wireshark Filters

| Filter | Purpose |
|---|---|
| `icmp` | Analyze ICMP traffic |
| `dns` | Analyze DNS packets |
| `tcp` | Display TCP traffic |
| `udp` | Display UDP traffic |
| `http` | Display HTTP traffic |
| `ip.addr == 192.168.1.10` | Filter traffic by IP |
| `tcp.port == 443` | Filter HTTPS-related TCP traffic |

## Investigation Workflow
1. Configure Snort IDS in a virtual lab.
2. Monitor network traffic.
3. Generate and observe IDS alerts.
4. Capture packets using Wireshark.
5. Analyze packet information.
6. Investigate suspicious network activities.
7. Document observations and findings.

## Key Learning Outcomes
- Understanding IDS functionality.
- Network traffic monitoring.
- Packet analysis using Wireshark.
- Snort rule fundamentals.
- Security alert investigation.
- Network security monitoring.

## Disclaimer
This project is intended for educational purposes and was designed for use in an authorized virtual lab environment.
