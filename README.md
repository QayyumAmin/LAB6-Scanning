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

<img width="1920" height="982" alt="Screenshot_2026-12-03_01_23_56" src="https://github.com/user-attachments/assets/85a5bcad-ca44-49e6-928e-8c618b7c8e9e" />

The encoded string was: U1VDVEYyMDIze2FpX2lzX2Nvb2x9

The string was decoded using the following Linux command: echo 'U1VDVEYyMDIze2FpX2lzX2Nvb2x9' | base64 -d

The decoded output revealed the flag: SUCTF2023{ai_is_cool}

<img width="497" height="205" alt="Screenshot 2026-12-02 034635" src="https://github.com/user-attachments/assets/3b50f04c-d5f2-4624-8bd5-407ff0bbb526" />

Question 2 - Analysis of packet2.pcap

A. Tool used

- wireshark
- Pigpen Cipher Decoder
- Web Browser

B. Analysis

Step 1: Open the PCAP File

The packet2.pcap file was opened using Wireshark to examine the captured network traffic. The capture contained communication between the client (172.24.20.31) and the FTP server (171.64.20.62).

Step 2: Identify FTP Traffic

The display filter ftp was applied to identify FTP communication. The analysis revealed that the client successfully logged in to the FTP server using an anonymous account.

The following FTP commands were identified:

- USER anonymous : The client attempted to log in using an anonymous account.
- 230 Login OK : The FTP server accepted the login.
- RETR global_thermonuclear_war.gamerules.txt : The client requested to download a text file.
- 226 Transfer complete : The server confirmed that the file transfer was completed.
<img width="1920" height="983" alt="Screenshot_2026-12-02_04_10_33" src="https://github.com/user-attachments/assets/c3d4d928-ee50-4a05-ae6d-01834b570a31" />

Step 3: Identify the FTP Data Port

The FTP server responded with a passive mode connection:

227 Entering Passive Mode (171,64,20,62,147,65)

The data port was calculated using the FTP passive mode formula:

147 × 256 + 65 = 37697

Therefore, the Wireshark display filter was applied:

tcp.port == 37697

Packet 216 showed an FTP data packet containing 29 bytes of transferred data.

Step 4: Extract the Hidden URL

The TCP stream and packet data were examined. The transferred data revealed the following URL:

https://tinyurl.com/yr5zprz4

The URL was opened in a web browser, which displayed an image containing Pigpen cipher symbols.
<img width="1920" height="982" alt="Screenshot_2026-12-03_01_23_56" src="https://github.com/user-attachments/assets/7514e74b-20ca-44c3-8440-78c208dfcd0f" />
<img width="1042" height="388" alt="Screenshot 2026-12-02 042916" src="https://github.com/user-attachments/assets/2faf45f7-ac9f-43d2-a7c5-a67a25c093bb" />

Step 5: Decode the Pigpen Cipher

The image obtained from the URL contained a sequence of Pigpen cipher symbols. A Pigpen cipher decoder was used to translate the symbols into readable text.

The decoded plaintext was: EXMACHINAAVA.

This plaintext was recorded as the result of the cipher decoding.

6. Flag / Decoded Result

The Pigpen cipher image was successfully decoded, producing the plaintext: EXMACHINAAVA

Question 3 - Interpret an Nmap Output

1. What can an attacker do with each port?

| Port | Service | Possible Attacker Activities |
|---|---|---|
| 21/tcp | FTP (vsftpd 2.3.4) | Attempt anonymous login, access exposed files, or exploit vulnerable FTP services. |
| 22/tcp | SSH (OpenSSH 5.3p1) | Attempt password guessing, stolen credential usage, or exploit outdated SSH software. |
| 80/tcp | HTTP (Apache 2.2.8) | Identify website vulnerabilities, SQL injection, directory traversal, or outdated web components. |
| 139/tcp | NetBIOS-SSN | Enumerate network shares, identify computers, and collect network information. |
| 445/tcp | Microsoft-DS (Windows 7 SP1) | Enumerate shared folders, exploit vulnerable SMB services, and attempt unauthorized access. |

2. What vulnerabilities are likely present based on the version?

| Service / Version | Potential Vulnerability |
|---|---|
| vsftpd 2.3.4 | Known backdoor vulnerability (CVE-2011-2523). |
| OpenSSH 5.3p1 | Outdated SSH version with potential security weaknesses. |
| Apache 2.2.8 | Multiple known vulnerabilities due to outdated web server software. |
| NetBIOS-SSN | Information disclosure and unauthorized network enumeration. |
| Windows 7 SP1 / SMB | Potential SMB vulnerabilities, including MS17-010 if unpatched. |

3. Which one is the highest risk and why?

vsftpd 2.3.4 (Port 21) is a major concern because this version is associated with the backdoor vulnerability CVE-2011-2523.
If the vulnerable version is genuinely present and unpatched, an attacker may gain unauthorized remote command execution.
Port 445 is also a serious concern because vulnerable SMB services can expose an entire Windows system to remote attacks.

4. What attack path can be built from this?

Reconnaissance - Service Enumeration - Vulnerability Assessment - Initial Access - Further System Compromise

5. What should be the remediation?

- Upgrade vsftpd to a secure, supported version.
- Upgrade OpenSSH and disable weak authentication methods.
- Upgrade Apache HTTP Server to a supported version.
- Disable unnecessary NetBIOS services.
- Apply Windows security updates and verify SMB patches.
- Restrict access to ports 21, 22, 80, 139 and 445 using firewall rules.
- Use strong passwords and monitor suspicious network activities.

Question 4 - Identify the OS (OS Fingerprinting) – TTL

Image 1 - Linux / Unix-based operating system.

Image 2 - Cisco network device / network equipment is a likely identification.

Image 3 - Windows operating system.

Question 5 - Analyse the Nessus file

Question 1: What is the affected port number?

The affected port number is 8009. This port is used by the Apache Tomcat AJP connector to communicate with other web servers.

Question 2: What is the affected protocol?

The affected protocol is TCP, and the service running on this port is AJP13 (Apache JServ Protocol).

Question 3: What is the CVSS score of the vulnerability found?

The Ghostcat vulnerability is commonly assigned a CVSS v3.1 score of 9.8 (Critical).
This indicates that the vulnerability has a very high security impact because it can potentially be exploited remotely without authentication.

Question 4: Can you find any exploit related to this vulnerability?

Yes. The Nessus scan confirms that the vulnerability was successfully tested.
The plugin output contains an AJP request targeting: /WEB-INF/web.xml
This demonstrates that the scanner was able to access a protected application configuration resource through the vulnerable AJP connector.
The vulnerability may allow attackers to read sensitive files from the affected server. Under certain configurations, it may also lead to remote code execution.

Question 5: Find CVE for this vulnerability.

The CVE associated with the Ghostcat vulnerability is: CVE-2020-1938
It affects Apache Tomcat's AJP connector and may expose sensitive application files to unauthorized users.
   

