# LAB6-Scanning

Lab Overview

This lab introduces network scanning and port discovery using two cybersecurity tools: Nmap and Metasploit Framework. The lab demonstrates how to identify open ports, detect services, and verify scanning results within a controlled testing environment.

Objectives

- Understand the concept of network port scanning.
- Identify open ports on a target system.
- Perform service version detection using Nmap.
- Explore different Nmap scanning techniques.
- Use Metasploit auxiliary modules for TCP port scanning.
- Compare scanning results from Nmap and Metasploit.

LAB A - NMAP

1. Introduction

Nmap (Network Mapper) is a network scanning tool used to discover hosts, open ports, running services, and other information about network systems. It is commonly used by network administrators and cybersecurity professionals for network inventory, troubleshooting, and security assessment.

In this lab, Nmap was used to scan a locally hosted HTTP service and an authorized external scanning target.

2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Virtualization Platform | Oracle VirtualBox |
| Network Configuration | NAT |
| Network Interface | eth0 |
| Scanning Tools | Nmap and Metasploit Framework |
| Local IP Address | 10.0.2.15 |
| Local Target | 127.0.0.1 (localhost) |
| Local Target Port | 8000 |
| External Test Target | scanme.nmap.org |
| Web Server | Python HTTP Server |
| Web Server Port | 8000 |

3. Local HTTP Server Setup

| Command | Description |
|---|---|
| `mkdir -p ~/lab/http-server` | Creates a directory for the lab HTTP server. |
| `cd ~/lab/http-server` | Navigates into the HTTP server directory. |
| `python3 -m http.server 8000` | Starts a Python HTTP server on port 8000. |

4. NMAP Scanning Commands

| Part | Command | Description |
|---|---|---|
| Part 1 – Basic Scan | `nmap -p 8000 localhost` | Scans port 8000 on the local machine. |
| Part 2 – Service Detection | `nmap -p 8000 -sV localhost` | Detects the service and version running on port 8000. |
| Part 3 – Verbose Scan | `nmap -p 8000 -v localhost` | Displays detailed scanning information. |
| Part 4 – TCP Connect Scan | `nmap -p 8000 -sT localhost` | Performs a TCP Connect scan on port 8000. |
| Part 5 – External Scan | `nmap -4 --top-ports 100 --max-retries 2 scanme.nmap.org` | Scans the top 100 TCP ports on the authorized test target. |

LAB B - Metasploit

Metasploit Command Used

| Step | Command | Description |
|---|---|---|
| Step 1 | `msfconsole` | Launches Metasploit Framework. |
| Step 2 | `search portscan` | Searches for port scanning modules. |
| Step 3 | `use auxiliary/scanner/portscan/tcp` | Selects the TCP port scanning module. |
| Step 4 | `show options` | Displays the module configuration options. |
| Step 5 | `set RHOSTS 127.0.0.1` | Sets the target IP address. |
| Step 6 | `set PORTS 8000` | Specifies the target port to scan. |
| Step 7 | `show options` | Verifies the configured module settings. |
| Step 8 | `run` | Executes the TCP port scan. |

LAB C - File Analysis and Scanning Result

Question 1 - Packet Analysis Using Wireshark (packet1.pcap)

A. Findings

1. Open the packet1.pcap file using Wireshark.
2. Apply the display filter icmp to display only ICMP traffic.
3. Locate Frame 37 in the packet list.
4. Select Frame 37 and inspect the Packet Details and Packet Bytes panes.
5. Examine the ICMP packet payload and identify the encoded string.
6. Decode the Base64 string to reveal the hidden flag.

B. Analysis

During the packet analysis, Frame 37 was identified as containing a Base64-encoded string within the ICMP payload.

The encoded string was: U1VDVEYyMDIze2FpX2lzX2Nvb2x9

The string was decoded using the following Linux command: echo 'U1VDVEYyMDIze2FpX2lzX2Nvb2x9' | base64 -d

The decoded output revealed the flag: SUCTF2023{ai_is_cool}
   

