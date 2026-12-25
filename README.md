# Cyber Attack and Hacking Methods Taxonomy

> A structured educational reference for cybersecurity, threat modeling, security research, and defensive awareness.

## Table of Contents

1. [About and How to Read This Taxonomy](#about-and-how-to-read-this-taxonomy)
2. [Reconnaissance and Information Gathering](#reconnaissance-and-information-gathering)
3. [Initial Access and Social Engineering](#initial-access-and-social-engineering)
4. [Credential and Authentication Attacks](#credential-and-authentication-attacks)
5. [Network and Wireless Attacks](#network-and-wireless-attacks)
6. [Web, API, and Browser Attacks](#web-api-and-browser-attacks)
7. [Memory Corruption and Software Exploitation](#memory-corruption-and-software-exploitation)
8. [Operating System, Identity, and Privilege Escalation](#operating-system-identity-and-privilege-escalation)
9. [Malware and Payload Types](#malware-and-payload-types)
10. [Persistence, Defense Evasion, and Stealth](#persistence-defense-evasion-and-stealth)
11. [Cloud, Containers, and Virtualization](#cloud-containers-and-virtualization)
12. [Database Attacks](#database-attacks)
13. [Mobile, IoT, and Embedded Device Attacks](#mobile-iot-and-embedded-device-attacks)
14. [Cryptographic and Side-Channel Attacks](#cryptographic-and-side-channel-attacks)
15. [Physical and Hardware Attacks](#physical-and-hardware-attacks)
16. [Discovery, Collection, and Data Exfiltration](#discovery-collection-and-data-exfiltration)
17. [Denial of Service and Impact](#denial-of-service-and-impact)
18. [AI and Machine Learning Attacks](#ai-and-machine-learning-attacks)
18. [Further References](#further-references)

## About and How to Read This Taxonomy

This taxonomy is arranged in a broadly attack-lifecycle-oriented order: reconnaissance, initial access, credential access, network and application exploitation, software and privilege exploitation, payloads, persistence, infrastructure-specific attacks, collection and exfiltration, and impact. Some topics naturally span multiple phases, so categories are organizational rather than mutually exclusive.

**Scope note:** No finite list can contain every known or future attack. Techniques evolve, overlap, and appear under different names. This is a broad taxonomy, not an exhaustive catalog of every exploit or sub-technique. Entries are names and classifications, not instructions for carrying out attacks.

## Attack Methods

### 01. Reconnaissance and Information Gathering

- Open Source Intelligence (OSINT)
- Passive Reconnaissance
- Active Reconnaissance
- DNS Enumeration
- Subdomain Enumeration
- Domain Enumeration
- WHOIS Information Gathering
- Metadata Analysis
- Technology Fingerprinting
- Service Enumeration
- Network Mapping
- Social Media Intelligence
- Public Repository Analysis
- Credential Exposure Discovery
- Attack Surface Discovery
- Employee Information Gathering

### 02. Initial Access and Social Engineering

- Phishing
- Spear Phishing
- Whaling
- Clone Phishing
- Smishing
- Vishing
- Quishing
- Business Email Compromise
- Pretexting
- Baiting
- Quid Pro Quo
- Impersonation
- Authority Manipulation
- Urgency Manipulation
- Fear-Based Manipulation
- Trust Exploitation
- Romance Scams
- Tech Support Scams
- Help Desk Manipulation
- MFA Fatigue
- Consent Manipulation
- Deepfake Impersonation
- Email Spoofing
- Caller ID Spoofing
- Watering Hole Social Engineering
- Watering Hole Attacks
- Drive-By Downloads
- Malvertising
- Compromised Software Updates
- Third-Party Vendor Compromise
- Software Supply Chain Compromise
- Dependency Confusion
- Typosquatting
- Malicious Package Injection
- Build Pipeline Compromise
- CI/CD Pipeline Abuse
- Hardware Supply Chain Compromise
- Open Source Dependency Compromise
- Compromised Developer Accounts
- Package Repository Poisoning

### 03. Credential and Authentication Attacks

- Brute Force
- Dictionary Attack
- Password Spraying
- Credential Stuffing
- Password Guessing
- Default Credential Abuse
- Credential Theft
- Credential Reuse
- Password Reset Abuse
- Account Enumeration
- Cookie Theft
- Token Theft
- OAuth Abuse
- SAML Abuse
- Kerberos Attacks
- Pass-the-Hash
- Pass-the-Ticket
- Golden Ticket Abuse
- Silver Ticket Abuse
- NTLM Relay
- Adversary-in-the-Middle
- MFA Bypass
- Authentication Downgrade
- Weak Recovery Mechanism Abuse
- SIM Swapping
- SMS Interception

### 04. Network and Wireless Attacks

- ARP Spoofing
- ARP Poisoning
- DNS Spoofing
- DNS Cache Poisoning
- DNS Hijacking
- IP Spoofing
- MAC Spoofing
- TCP Session Hijacking
- TCP Sequence Prediction
- ICMP Attacks
- Man-in-the-Middle
- Man-in-the-Browser
- Packet Sniffing
- Packet Injection
- Replay Attacks
- Network Eavesdropping
- Route Hijacking
- BGP Hijacking
- DHCP Starvation
- Rogue DHCP Server
- VLAN Hopping
- Network Segmentation Bypass
- Port Scanning
- Service Enumeration
- Protocol Downgrade
- Network Tunneling
- Evil Twin
- Rogue Access Point
- Wi-Fi Deauthentication
- Wi-Fi Authentication Attacks
- WPA Weakness Exploitation
- Wireless Packet Capture
- Bluetooth Attacks
- Bluetooth Pairing Abuse
- Bluetooth Impersonation
- Bluetooth Relay
- NFC Attacks
- RFID Cloning
- Wireless Jamming
- Rogue Hotspot
- Captive Portal Phishing
- Wireless Network Misconfiguration Abuse
- TCP SYN Flood
- UDP Flooding
- HTTP Flood
- ICMP Flood
- DNS Amplification
- NTP Amplification
- Memcached Amplification
- Slowloris
- Slow HTTP Attacks

### 05. Web, API, and Browser Attacks

- SQL Injection
- Blind SQL Injection
- Time-Based SQL Injection
- Union-Based SQL Injection
- Error-Based SQL Injection
- NoSQL Injection
- LDAP Injection
- XPath Injection
- XML Injection
- XML External Entity Attack
- Server-Side Template Injection
- Cross-Site Scripting (XSS)
- Stored XSS
- Reflected XSS
- DOM-Based XSS
- Cross-Site Request Forgery (CSRF)
- Server-Side Request Forgery (SSRF)
- Local File Inclusion
- Remote File Inclusion
- Directory Traversal
- Path Traversal
- OS Command Injection
- Code Injection
- HTTP Request Smuggling
- HTTP Response Splitting
- Host Header Injection
- CRLF Injection
- Open Redirect
- Clickjacking
- Mass Assignment
- Insecure Deserialization
- Prototype Pollution
- Race Condition
- Business Logic Abuse
- Parameter Tampering
- Cookie Manipulation
- Cache Poisoning
- Web Cache Deception
- WebSocket Attacks
- GraphQL Attacks
- API Abuse
- Browser Exploitation
- Malicious Browser Extensions
- Browser Session Theft
- Web Cache Poisoning
- DNS Rebinding
- Content Spoofing
- Clipboard Injection
- Client-Side Template Injection

### 06. Memory Corruption and Software Exploitation

- Stack-Based Buffer Overflow
- Heap-Based Buffer Overflow
- Stack Overflow
- Heap Overflow
- Buffer Underflow
- Integer Overflow
- Integer Underflow
- Signedness Errors
- Format String Vulnerability
- Use-After-Free
- Double Free
- Dangling Pointer Exploitation
- Out-of-Bounds Read
- Out-of-Bounds Write
- Memory Corruption
- Type Confusion
- Uninitialized Memory
- Race-Condition-Based Memory Corruption
- Return-Oriented Programming
- Jump-Oriented Programming
- Code-Reuse Attacks
- Heap Spraying
- Stack Pivoting
- Memory Disclosure
- Zero-Day Exploitation
- N-Day Exploitation
- Exploit Chaining

### 07. Operating System, Identity, and Privilege Escalation

- Local Privilege Escalation
- Remote Privilege Escalation
- Kernel Exploitation
- Driver Exploitation
- System Call Abuse
- DLL Hijacking
- DLL Injection
- Process Injection
- Process Hollowing
- Token Manipulation
- Permission Misconfiguration Abuse
- SUID Abuse
- Scheduled Task Abuse
- Service Misconfiguration Abuse
- Registry Manipulation
- Unsafe PATH Resolution
- Command Interpreter Abuse
- System Configuration Abuse
- Remote Service Abuse
- Remote Desktop Abuse
- SSH Credential Abuse
- Internal Phishing
- Shared Folder Abuse
- Remote Execution Abuse
- Trust Relationship Abuse
- Active Directory Lateral Movement
- Remote Management Abuse

### 08. Malware and Payload Types

- Computer Viruses
- Worms
- Trojan Horses
- Remote Access Trojans
- Ransomware
- Spyware
- Adware
- Rootkits
- Bootkits
- Keyloggers
- Information Stealers
- Banking Trojans
- Fileless Malware
- Polymorphic Malware
- Metamorphic Malware
- Wipers
- Botnets
- Cryptojacking Malware
- Backdoors
- Logic Bombs
- Dropper Malware
- Downloader Malware
- Firmware Malware
- Web Shells

### 09. Persistence, Defense Evasion, and Stealth

- Backdoor Installation
- Boot Persistence
- Registry Persistence
- Scheduled Task Persistence
- Service Persistence
- Account Persistence
- Firmware Persistence
- Rootkit Persistence
- Living Off the Land
- Log Tampering
- Event Log Clearing
- Process Masquerading
- Fileless Persistence
- Defense Evasion
- Security Tool Evasion
- Cloud Logging Evasion

### 10. Cloud, Containers, and Virtualization

- Cloud Account Takeover
- Cloud IAM Misconfiguration Abuse
- Exposed Storage Bucket Access
- Metadata Service Abuse
- Serverless Function Abuse
- Container Escape
- Kubernetes Misconfiguration Abuse
- Cloud Token Theft
- Cloud Credential Theft
- Cross-Account Access Abuse
- Cloud Privilege Escalation
- Cloud Resource Hijacking
- Insecure Cloud API Abuse
- Cloud Persistence
- Hypervisor Exploitation
- Virtual Machine Escape
- Container Image Poisoning
- Insecure Container Configuration Abuse
- Docker Socket Abuse
- Kubernetes API Abuse
- Container Privilege Escalation
- Virtual Machine Manipulation
- Cross-Container Attacks

### 11. Database Attacks

- Database Injection
- Database Credential Theft
- Database Privilege Escalation
- Database Misconfiguration Abuse
- Unauthorized Database Access
- Database Backup Theft
- Database Exfiltration
- Database Replication Abuse
- Stored Procedure Abuse
- Database Denial of Service

### 12. Mobile, IoT, and Embedded Device Attacks

- Mobile Malware
- Malicious Applications
- Insecure Data Storage Exploitation
- Mobile API Attacks
- Mobile Phishing
- Overlay Attacks
- Accessibility Service Abuse
- Jailbreak Exploitation
- Rooting Exploitation
- Mobile Session Hijacking
- Insecure Deep Link Abuse
- Default Password Abuse
- Insecure Firmware Exploitation
- Firmware Extraction
- Firmware Modification
- Insecure OTA Updates
- IoT Botnet Recruitment
- Debug Interface Exploitation
- Insecure Device APIs
- Hardware Side Channels
- Sensor Spoofing
- Device Impersonation
- Industrial Control System Attacks

### 13. Cryptographic and Side-Channel Attacks

- Brute Force Cryptanalysis
- Dictionary-Based Cryptanalysis
- Birthday Attack
- Collision Attack
- Chosen Plaintext Attack
- Chosen Ciphertext Attack
- Known Plaintext Attack
- Padding Oracle Attack
- Downgrade Attack
- Weak Random Number Exploitation
- Key Reuse Exploitation
- Side-Channel Analysis
- Timing Attack
- Power Analysis
- Fault Injection
- Hash Length Extension
- Rainbow Table Attack
- Cryptographic Implementation Weakness
- Certificate Validation Bypass
- Improper Key Management Abuse
- Cache Timing Attacks
- Electromagnetic Side Channels
- Acoustic Side Channels
- Voltage Glitching
- Clock Glitching
- Microarchitectural Attacks
- Spectre
- Meltdown
- Rowhammer

### 14. Physical and Hardware Attacks

- Unauthorized Physical Access
- Tailgating
- Piggybacking
- Shoulder Surfing
- Dumpster Diving
- USB Drop Attacks
- Malicious USB Devices
- Hardware Implantation
- Device Theft
- Hardware Tampering
- Cold Boot Attacks
- JTAG Exploitation
- Debug Interface Abuse
- BIOS Tampering
- Physical Port Abuse
- Badge Cloning
- Lock Bypass
- Hardware Trojan Insertion

### 15. Discovery, Collection, and Data Exfiltration

- Database Exfiltration
- Email Exfiltration
- Cloud Storage Exfiltration
- DNS Tunneling
- Covert Channel Exfiltration
- Removable Media Exfiltration
- Network Transfer Exfiltration
- Encrypted Channel Exfiltration
- Screenshot-Based Data Theft
- Clipboard Data Theft
- Browser Data Theft
- Credential Database Theft

### 16. Denial of Service and Impact

- Denial of Service (DoS)
- Distributed Denial of Service (DDoS)
- Application Layer DoS
- Resource Exhaustion
- Algorithmic Complexity Attacks
- Permanent Denial of Service
- Distributed Resource Exhaustion
- Destructive Cyber Operations
- Ransomware Operations
- Cryptojacking
- Cyber Espionage
- Hacktivism
- Insider Threats
- Insider Collusion
- Advanced Persistent Threats (APTs)
- Multi-Stage Attacks
- Island Hopping
- Supply Chain Chaining
- Privilege Escalation Chains

### 17. AI and Machine Learning Attacks

- Prompt Injection
- Indirect Prompt Injection
- Training Data Poisoning
- Model Poisoning
- Adversarial Examples
- Model Extraction
- Model Inversion
- Membership Inference
- Data Leakage
- Embedding Attacks
- Vector Database Poisoning
- AI Supply Chain Attacks
- Model Denial of Service
- Agent Tool Abuse
- Retrieval-Augmented Generation (RAG) Data Poisoning

## Further References

- [MITRE ATT&CK](https://attack.mitre.org/techniques/) — adversary tactics and techniques, including sub-techniques.
- [MITRE CAPEC](https://capec.mitre.org/) — common attack pattern enumeration and classification.
- [MITRE CWE](https://cwe.mitre.org/) — common software weakness enumeration.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — prominent web application security risks.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — web security testing guidance.

## Terminology and Notes

- **Stack overflow** commonly describes excessive call-stack use; **stack-based buffer overflow** describes writing beyond a stack-allocated buffer.
- A **vulnerability** is a weakness; an **exploit** is a way of taking advantage of a weakness; an **attack** is the broader activity or sequence of actions.
- Categories overlap. For example, phishing may lead to credential theft, which may then enable privilege escalation or lateral movement.
- Only perform security testing on systems you own or have explicit authorization to assess.
