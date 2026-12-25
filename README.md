# Cyber Attack and Hacking Methods: A Defined Taxonomy

> A structured educational reference for cybersecurity, threat modeling, security research, and defensive awareness.

## Table of Contents

- [About and How to Read This Taxonomy](#about-and-how-to-read-this-taxonomy)
- [Attack Lifecycle Overview](#attack-lifecycle-overview)
- [01. Reconnaissance and Information Gathering](#01-reconnaissance-and-information-gathering)
- [02. Initial Access and Social Engineering](#02-initial-access-and-social-engineering)
- [03. Credential and Authentication Attacks](#03-credential-and-authentication-attacks)
- [04. Network and Wireless Attacks](#04-network-and-wireless-attacks)
- [05. Web, API, and Browser Attacks](#05-web-api-and-browser-attacks)
- [06. Memory Corruption and Software Exploitation](#06-memory-corruption-and-software-exploitation)
- [07. Operating System, Identity, and Privilege Escalation](#07-operating-system-identity-and-privilege-escalation)
- [08. Malware and Payload Types](#08-malware-and-payload-types)
- [09. Persistence, Defense Evasion, and Stealth](#09-persistence-defense-evasion-and-stealth)
- [10. Cloud, Containers, and Virtualization](#10-cloud-containers-and-virtualization)
- [11. Database Attacks](#11-database-attacks)
- [12. Mobile, IoT, and Embedded Device Attacks](#12-mobile-iot-and-embedded-device-attacks)
- [13. Cryptographic and Side-Channel Attacks](#13-cryptographic-and-side-channel-attacks)
- [14. Physical and Hardware Attacks](#14-physical-and-hardware-attacks)
- [15. Discovery, Collection, and Data Exfiltration](#15-discovery-collection-and-data-exfiltration)
- [16. Denial of Service and Impact](#16-denial-of-service-and-impact)
- [17. AI and Machine Learning Attacks](#17-ai-and-machine-learning-attacks)
- [Further References](#further-references)
- [Terminology and Notes](#terminology-and-notes)

## About and How to Read This Taxonomy

This document defines the attack methods and security concepts listed in each category. It is organized broadly around a common intrusion lifecycle: reconnaissance, initial access, credential access, network and application activity, exploitation and privilege escalation, payload execution, persistence, specialized environments, collection and exfiltration, and impact.

**Scope:** No finite document can enumerate every known or future technique. Names and boundaries vary across security frameworks, and techniques can overlap. This is a broad educational taxonomy, not a claim of literal completeness. Definitions describe concepts at a high level and do not provide instructions for compromising systems.

## Attack Lifecycle Overview

1. **Reconnaissance:** learn about the target and its exposed environment.
2. **Initial access:** obtain an initial foothold, often through deception, exposed services, or a compromised supplier.
3. **Credential access:** obtain or misuse authentication material.
4. **Discovery and movement:** identify internal resources and move between systems or accounts.
5. **Exploitation and privilege escalation:** take advantage of weaknesses to execute unintended actions or gain additional permissions.
6. **Execution, persistence, and evasion:** run code, retain access, and attempt to avoid detection.
7. **Collection and exfiltration:** gather and transfer information.
8. **Impact:** disrupt operations, destroy data, commit fraud, or otherwise affect the target.

These phases are a guide, not a mandatory sequence. Real incidents may skip, repeat, or reorder them.

## 01. Reconnaissance and Information Gathering

### Open Source Intelligence (OSINT)

The collection and analysis of information from publicly accessible sources to understand a person, organization, domain, or environment.

### Passive Reconnaissance

Information gathering that avoids directly interacting with the target's systems, such as reviewing public records, search engines, and public DNS data.

### Active Reconnaissance

Information gathering that directly interacts with target infrastructure, such as making network requests or probing exposed services; it requires authorization.

### DNS Enumeration

The process of collecting DNS records and related naming information to understand domains and their internet-facing infrastructure.

### Subdomain Enumeration

Identifying hostnames that exist beneath a parent domain, for example portal.example.com beneath example.com.

### Domain Enumeration

Collecting information about domain names, their registration, naming structure, DNS configuration, and related assets.

### WHOIS Information Gathering

Reviewing domain-registration records, where available, for registrar, registration dates, nameservers, and registrant-related details.

### Metadata Analysis

Examining embedded information in files and digital assets, such as author, timestamps, software, geolocation, or document properties.

### Technology Fingerprinting

Inferring the software, platforms, frameworks, services, or device types used by a system from observable characteristics.

### Service Enumeration

Identifying network services and gathering details about their protocols, versions, configuration, and exposed functions.

### Network Mapping

Building a representation of network devices, address ranges, connections, and reachable segments.

### Social Media Intelligence

Using publicly visible social-media content to understand people, roles, relationships, interests, and organizational details.

### Public Repository Analysis

Reviewing publicly accessible source-code repositories and their history for project details, exposed information, dependencies, and configuration clues.

### Credential Exposure Discovery

Finding indications that usernames, passwords, API keys, tokens, or other authentication secrets have been exposed.

### Attack Surface Discovery

Identifying the systems, applications, interfaces, accounts, and services that could be exposed to security risk.

### Employee Information Gathering

Collecting publicly available information about an organization's workforce, roles, contact patterns, and reporting structure.

## 02. Initial Access and Social Engineering

### Phishing

A deceptive message or communication designed to persuade a recipient to reveal information, click a harmful link, or perform an unsafe action.

### Spear Phishing

Phishing tailored to a particular person or small group using details relevant to the intended recipient.

### Whaling

A form of targeted phishing aimed at senior executives or other high-impact individuals.

### Clone Phishing

A deceptive message that imitates a legitimate previously received message but replaces a link or attachment with a malicious one.

### Smishing

Phishing conducted through SMS or other text messaging services.

### Vishing

Phishing conducted through voice calls or voice messages.

### Quishing

Phishing that uses QR codes to direct people to deceptive websites or actions.

### Business Email Compromise

A fraud scheme in which an attacker impersonates or takes over a business email account to manipulate payments, data sharing, or business processes.

### Pretexting

Creating a fabricated identity or scenario to persuade someone to disclose information or take an action.

### Baiting

Offering something appealing, such as a file or device, to entice a person into an unsafe action.

### Quid Pro Quo

A social-engineering approach that offers a promised benefit or service in exchange for information or an action.

### Impersonation

Pretending to be a trusted person, organization, service, or authority to gain access or influence a decision.

### Authority Manipulation

Using a claimed position of power or expertise to pressure someone into complying with a request.

### Urgency Manipulation

Creating artificial time pressure so a person acts before checking whether a request is legitimate.

### Fear-Based Manipulation

Using threats, alarming claims, or anticipated negative consequences to influence a person's behavior.

### Trust Exploitation

Abusing an existing relationship or perceived familiarity to make a deceptive request seem credible.

### Romance Scams

Fraud that builds a false romantic relationship to manipulate a victim into sending money, credentials, or sensitive information.

### Tech Support Scams

Impersonating technical support to persuade someone to grant access, install software, disclose secrets, or make payments.

### Help Desk Manipulation

Deceiving an organization's support staff into resetting credentials, changing account settings, or granting access.

### MFA Fatigue

Repeatedly sending multi-factor authentication prompts in the hope that a user will approve one out of annoyance, confusion, or pressure.

### Consent Manipulation

Tricking a person into approving an authorization request or granting permissions they do not understand.

### Deepfake Impersonation

Using synthetic or altered audio, video, or imagery to impersonate a real person.

### Email Spoofing

Forging email header information so a message appears to come from a different sender or domain.

### Caller ID Spoofing

Falsifying the caller-identification information displayed by a phone service.

### Watering Hole Social Engineering

Luring members of a target group to a website or online resource they are likely to trust or visit.

### Watering Hole Attacks

Compromising or manipulating a website frequently visited by a target group to expose its visitors to malicious content.

### Drive-By Downloads

Unwanted downloads that occur when a user visits a compromised or deceptive website, sometimes without an obvious action.

### Malvertising

Using malicious or deceptive online advertisements to expose users to scams, harmful sites, or malware.

### Compromised Software Updates

Abusing a software update mechanism or distributing a tampered update to deliver unauthorized code.

### Third-Party Vendor Compromise

Gaining an indirect path into an organization by compromising a supplier, service provider, or business partner.

### Software Supply Chain Compromise

Compromising software, dependencies, build systems, distribution channels, or update processes before software reaches its users.

### Dependency Confusion

A package-management weakness in which a package manager may retrieve an unintended package because of ambiguous internal and public package names.

### Typosquatting

Registering or publishing names that closely resemble legitimate domains, packages, or accounts to exploit typing mistakes or confusion.

### Malicious Package Injection

Introducing a harmful or deceptive package into a software repository or dependency ecosystem.

### Build Pipeline Compromise

Tampering with the systems or processes that compile, test, sign, or package software.

### CI/CD Pipeline Abuse

Misusing continuous integration or continuous delivery systems, permissions, secrets, or workflows to affect software or deployments.

### Hardware Supply Chain Compromise

Tampering with hardware components, firmware, manufacturing, shipping, or distribution before a device reaches its intended owner.

### Open Source Dependency Compromise

Compromising an open-source library or component so that downstream projects inherit unwanted behavior.

### Compromised Developer Accounts

Taking over or misusing a developer's account to alter code, releases, repositories, or development infrastructure.

### Package Repository Poisoning

Publishing or modifying repository content so users or build systems retrieve unsafe or misleading packages.

## 03. Credential and Authentication Attacks

### Brute Force

Repeatedly trying possible secrets or combinations until a valid one is found or the attempt is stopped.

### Dictionary Attack

Trying candidate passwords or keys drawn from wordlists or predictable patterns.

### Password Spraying

Trying a small set of commonly used passwords across many accounts rather than many guesses against one account.

### Credential Stuffing

Trying previously exposed username-and-password pairs against other services, relying on password reuse.

### Password Guessing

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Default Credential Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Credential Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Credential Reuse

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Password Reset Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Account Enumeration

A recognized cybersecurity technique or attack pattern. It focuses on identifying systems, services, accounts, configurations, or other characteristics of the environment.

### Cookie Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Token Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### OAuth Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### SAML Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Kerberos Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Pass-the-Hash

An authentication abuse technique that uses a password hash as an authentication substitute where the protocol or configuration permits it.

### Pass-the-Ticket

An identity attack that reuses Kerberos ticket material to access services as an authenticated principal.

### Golden Ticket Abuse

Abuse of forged Kerberos ticket-granting-ticket material in an Active Directory environment.

### Silver Ticket Abuse

Abuse of forged Kerberos service-ticket material to impersonate access to a particular service.

### NTLM Relay

Forwarding NTLM authentication exchanges to another service to misuse a victim's authentication where protections are absent.

### Adversary-in-the-Middle

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### MFA Bypass

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Authentication Downgrade

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Weak Recovery Mechanism Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### SIM Swapping

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### SMS Interception

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

## 04. Network and Wireless Attacks

### ARP Spoofing

Sending misleading Address Resolution Protocol information so devices associate an IP address with an unintended hardware address.

### ARP Poisoning

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### DNS Spoofing

A recognized cybersecurity technique or attack pattern. In this case, the defining feature is falsifying an identity, source, or system attribute so it appears to be something else.

### DNS Cache Poisoning

Corrupting cached DNS data so a name resolves to an unintended destination.

### DNS Hijacking

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### IP Spoofing

A recognized cybersecurity technique or attack pattern. In this case, the defining feature is falsifying an identity, source, or system attribute so it appears to be something else.

### MAC Spoofing

A recognized cybersecurity technique or attack pattern. In this case, the defining feature is falsifying an identity, source, or system attribute so it appears to be something else.

### TCP Session Hijacking

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### TCP Sequence Prediction

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### ICMP Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Man-in-the-Middle

An attack in which an intermediary positions itself between communicating parties to observe or alter their traffic.

### Man-in-the-Browser

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Packet Sniffing

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Packet Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Replay Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Network Eavesdropping

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Route Hijacking

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### BGP Hijacking

Improperly announcing internet routing information so traffic may be diverted from its intended route.

### DHCP Starvation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Rogue DHCP Server

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### VLAN Hopping

An attack class that attempts to cross network virtual-LAN boundaries contrary to intended segmentation.

### Network Segmentation Bypass

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Port Scanning

A recognized cybersecurity technique or attack pattern. It focuses on identifying systems, services, accounts, configurations, or other characteristics of the environment.

### Service Enumeration

Identifying network services and gathering details about their protocols, versions, configuration, and exposed functions.

### Protocol Downgrade

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Network Tunneling

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Evil Twin

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Rogue Access Point

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Wi-Fi Deauthentication

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to mobile, radio, wireless, or connected-device environments.

### Wi-Fi Authentication Attacks

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to mobile, radio, wireless, or connected-device environments.

### WPA Weakness Exploitation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Wireless Packet Capture

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to mobile, radio, wireless, or connected-device environments.

### Bluetooth Attacks

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to mobile, radio, wireless, or connected-device environments.

### Bluetooth Pairing Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Bluetooth Impersonation

A recognized cybersecurity technique or attack pattern. In this case, the defining feature is falsifying an identity, source, or system attribute so it appears to be something else.

### Bluetooth Relay

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to mobile, radio, wireless, or connected-device environments.

### NFC Attacks

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to mobile, radio, wireless, or connected-device environments.

### RFID Cloning

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to mobile, radio, wireless, or connected-device environments.

### Wireless Jamming

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

### Rogue Hotspot

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Captive Portal Phishing

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Wireless Network Misconfiguration Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### TCP SYN Flood

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

### UDP Flooding

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

### HTTP Flood

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

### ICMP Flood

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

### DNS Amplification

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### NTP Amplification

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Memcached Amplification

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Slowloris

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Slow HTTP Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

## 05. Web, API, and Browser Attacks

### SQL Injection

An injection flaw in which untrusted input changes the meaning of a database query.

### Blind SQL Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Time-Based SQL Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Union-Based SQL Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Error-Based SQL Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### NoSQL Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### LDAP Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### XPath Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### XML Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### XML External Entity Attack

An XML parser weakness in which external entity references can cause unintended access to local or remote resources.

### Server-Side Template Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Cross-Site Scripting (XSS)

A web vulnerability that allows attacker-controlled script content to execute in another user's browser in the context of a site.

### Stored XSS

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Reflected XSS

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### DOM-Based XSS

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Cross-Site Request Forgery (CSRF)

An attack that causes a user's browser to submit an unwanted request to a site where the user is authenticated.

### Server-Side Request Forgery (SSRF)

A flaw that causes a server to make requests to destinations chosen or influenced by an untrusted party.

### Local File Inclusion

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Remote File Inclusion

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Directory Traversal

A path-handling flaw that allows a request to refer to files or directories outside an intended location.

### Path Traversal

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### OS Command Injection

A flaw in which untrusted input is interpreted as part of an operating-system command.

### Code Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### HTTP Request Smuggling

A disagreement between HTTP intermediaries about request boundaries that can cause requests to be interpreted inconsistently.

### HTTP Response Splitting

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Host Header Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### CRLF Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Open Redirect

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Clickjacking

A user-interface deception technique that tricks a person into clicking controls different from the ones they believe they are selecting.

### Mass Assignment

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Insecure Deserialization

Unsafe processing of serialized data that can allow tampering, unexpected object creation, or unintended code paths.

### Prototype Pollution

A JavaScript object-handling flaw in which an attacker-controlled property modifies an object's prototype and may affect application behavior.

### Race Condition

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Business Logic Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Parameter Tampering

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Cookie Manipulation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Cache Poisoning

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Web Cache Deception

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### WebSocket Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### GraphQL Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### API Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Browser Exploitation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Malicious Browser Extensions

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Browser Session Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Web Cache Poisoning

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### DNS Rebinding

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Content Spoofing

A recognized cybersecurity technique or attack pattern. In this case, the defining feature is falsifying an identity, source, or system attribute so it appears to be something else.

### Clipboard Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Client-Side Template Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

## 06. Memory Corruption and Software Exploitation

### Stack-Based Buffer Overflow

A memory-safety flaw in which data written to a stack-allocated buffer exceeds its bounds and may corrupt adjacent stack data.

### Heap-Based Buffer Overflow

A memory-safety flaw in which data written to a heap-allocated buffer exceeds its allocated bounds and may corrupt nearby heap objects.

### Stack Overflow

An error caused when a program exhausts its call stack, commonly through excessive or unbounded nested calls.

### Heap Overflow

A broad term for corrupting data in dynamically allocated memory; it is often used to describe a heap-based buffer overflow.

### Buffer Underflow

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Integer Overflow

A calculation produces a value outside the range representable by an integer type, potentially causing an unintended wrapped or truncated result.

### Integer Underflow

An integer calculation falls below the minimum representable value, potentially producing an unintended result.

### Signedness Errors

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Format String Vulnerability

A flaw in which untrusted input is treated as a formatting instruction, potentially exposing memory or corrupting program state.

### Use-After-Free

A memory-safety flaw in which a program continues to use an object after its memory has been released.

### Double Free

A memory-management error in which the same allocation is released more than once.

### Dangling Pointer Exploitation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Out-of-Bounds Read

A program reads memory outside the valid bounds of an object or buffer.

### Out-of-Bounds Write

A program writes to memory outside the valid bounds of an object or buffer.

### Memory Corruption

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Type Confusion

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Uninitialized Memory

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Race-Condition-Based Memory Corruption

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Return-Oriented Programming

A code-reuse technique that chains short instruction sequences already present in a program or its libraries.

### Jump-Oriented Programming

A code-reuse technique that chains instruction sequences using indirect jump-oriented control flow.

### Code-Reuse Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Heap Spraying

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Stack Pivoting

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Memory Disclosure

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Zero-Day Exploitation

Exploitation of a vulnerability for which the affected vendor or defender has no available fix at the time of exploitation.

### N-Day Exploitation

Exploitation of a publicly known or previously disclosed vulnerability, often after a patch or mitigation exists.

### Exploit Chaining

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

## 07. Operating System, Identity, and Privilege Escalation

### Local Privilege Escalation

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Remote Privilege Escalation

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Kernel Exploitation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Driver Exploitation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### System Call Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### DLL Hijacking

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### DLL Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Process Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Process Hollowing

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Token Manipulation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Permission Misconfiguration Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### SUID Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Scheduled Task Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Service Misconfiguration Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Registry Manipulation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Unsafe PATH Resolution

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Command Interpreter Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### System Configuration Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Remote Service Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Remote Desktop Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### SSH Credential Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Internal Phishing

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Shared Folder Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Remote Execution Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Trust Relationship Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Active Directory Lateral Movement

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Remote Management Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

## 08. Malware and Payload Types

### Computer Viruses

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Worms

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Trojan Horses

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Remote Access Trojans

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Ransomware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Spyware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Adware

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Rootkits

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Bootkits

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Keyloggers

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Information Stealers

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Banking Trojans

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Fileless Malware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Polymorphic Malware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Metamorphic Malware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Wipers

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Botnets

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Cryptojacking Malware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Backdoors

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Logic Bombs

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Dropper Malware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Downloader Malware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Firmware Malware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Web Shells

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

## 09. Persistence, Defense Evasion, and Stealth

### Backdoor Installation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Boot Persistence

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Registry Persistence

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Scheduled Task Persistence

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Service Persistence

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Account Persistence

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Firmware Persistence

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Rootkit Persistence

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Living Off the Land

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Log Tampering

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Event Log Clearing

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Process Masquerading

A recognized cybersecurity technique or attack pattern. In this case, the defining feature is falsifying an identity, source, or system attribute so it appears to be something else.

### Fileless Persistence

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Defense Evasion

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Security Tool Evasion

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Cloud Logging Evasion

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

## 10. Cloud, Containers, and Virtualization

### Cloud Account Takeover

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Cloud IAM Misconfiguration Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Exposed Storage Bucket Access

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Metadata Service Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Serverless Function Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Container Escape

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to cloud-hosted or virtualized infrastructure and its management boundaries.

### Kubernetes Misconfiguration Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Cloud Token Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Cloud Credential Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Cross-Account Access Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Cloud Privilege Escalation

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Cloud Resource Hijacking

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Insecure Cloud API Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Cloud Persistence

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Hypervisor Exploitation

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to cloud-hosted or virtualized infrastructure and its management boundaries.

### Virtual Machine Escape

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to cloud-hosted or virtualized infrastructure and its management boundaries.

### Container Image Poisoning

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Insecure Container Configuration Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Docker Socket Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Kubernetes API Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Container Privilege Escalation

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Virtual Machine Manipulation

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to cloud-hosted or virtualized infrastructure and its management boundaries.

### Cross-Container Attacks

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to cloud-hosted or virtualized infrastructure and its management boundaries.

## 11. Database Attacks

### Database Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Database Credential Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Database Privilege Escalation

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

### Database Misconfiguration Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Unauthorized Database Access

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Database Backup Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Database Exfiltration

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Database Replication Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Stored Procedure Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Database Denial of Service

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

## 12. Mobile, IoT, and Embedded Device Attacks

### Mobile Malware

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Malicious Applications

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Insecure Data Storage Exploitation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Mobile API Attacks

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to mobile, radio, wireless, or connected-device environments.

### Mobile Phishing

A recognized cybersecurity technique or attack pattern. It applies this attack pattern to mobile, radio, wireless, or connected-device environments.

### Overlay Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Accessibility Service Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Jailbreak Exploitation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Rooting Exploitation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Mobile Session Hijacking

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Insecure Deep Link Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Default Password Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Insecure Firmware Exploitation

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Firmware Extraction

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Firmware Modification

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Insecure OTA Updates

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### IoT Botnet Recruitment

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Debug Interface Exploitation

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Insecure Device APIs

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Hardware Side Channels

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Sensor Spoofing

A recognized cybersecurity technique or attack pattern. In this case, the defining feature is falsifying an identity, source, or system attribute so it appears to be something else.

### Device Impersonation

A recognized cybersecurity technique or attack pattern. In this case, the defining feature is falsifying an identity, source, or system attribute so it appears to be something else.

### Industrial Control System Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

## 13. Cryptographic and Side-Channel Attacks

### Brute Force Cryptanalysis

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Dictionary-Based Cryptanalysis

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Birthday Attack

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Collision Attack

A recognized cybersecurity technique or attack pattern. It targets cryptographic material, assumptions, algorithms, or their implementation.

### Chosen Plaintext Attack

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Chosen Ciphertext Attack

A recognized cybersecurity technique or attack pattern. It targets cryptographic material, assumptions, algorithms, or their implementation.

### Known Plaintext Attack

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Padding Oracle Attack

A recognized cybersecurity technique or attack pattern. It targets cryptographic material, assumptions, algorithms, or their implementation.

### Downgrade Attack

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Weak Random Number Exploitation

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Key Reuse Exploitation

A recognized cybersecurity technique or attack pattern. It targets cryptographic material, assumptions, algorithms, or their implementation.

### Side-Channel Analysis

A recognized cybersecurity technique or attack pattern. It derives information or influence from a system's physical implementation or unintended observable behavior rather than only its documented interface.

### Timing Attack

A recognized cybersecurity technique or attack pattern. It derives information or influence from a system's physical implementation or unintended observable behavior rather than only its documented interface.

### Power Analysis

A recognized cybersecurity technique or attack pattern. It derives information or influence from a system's physical implementation or unintended observable behavior rather than only its documented interface.

### Fault Injection

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Hash Length Extension

A recognized cybersecurity technique or attack pattern. It targets cryptographic material, assumptions, algorithms, or their implementation.

### Rainbow Table Attack

A recognized cybersecurity technique or attack pattern. It targets cryptographic material, assumptions, algorithms, or their implementation.

### Cryptographic Implementation Weakness

A recognized cybersecurity technique or attack pattern. It targets cryptographic material, assumptions, algorithms, or their implementation.

### Certificate Validation Bypass

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Improper Key Management Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Cache Timing Attacks

A recognized cybersecurity technique or attack pattern. It derives information or influence from a system's physical implementation or unintended observable behavior rather than only its documented interface.

### Electromagnetic Side Channels

A recognized cybersecurity technique or attack pattern. It derives information or influence from a system's physical implementation or unintended observable behavior rather than only its documented interface.

### Acoustic Side Channels

A recognized cybersecurity technique or attack pattern. It derives information or influence from a system's physical implementation or unintended observable behavior rather than only its documented interface.

### Voltage Glitching

A recognized cybersecurity technique or attack pattern. It derives information or influence from a system's physical implementation or unintended observable behavior rather than only its documented interface.

### Clock Glitching

A recognized cybersecurity technique or attack pattern. It derives information or influence from a system's physical implementation or unintended observable behavior rather than only its documented interface.

### Microarchitectural Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Spectre

A family of CPU speculative-execution vulnerabilities that can expose information across intended security boundaries.

### Meltdown

A CPU vulnerability class in which speculative execution can expose memory that should be isolated from an application.

### Rowhammer

A hardware disturbance phenomenon in which repeated memory activity can cause unintended bit changes in nearby DRAM cells.

## 14. Physical and Hardware Attacks

### Unauthorized Physical Access

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Tailgating

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Piggybacking

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Shoulder Surfing

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Dumpster Diving

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### USB Drop Attacks

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Malicious USB Devices

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Hardware Implantation

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Device Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Hardware Tampering

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Cold Boot Attacks

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### JTAG Exploitation

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Debug Interface Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### BIOS Tampering

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Physical Port Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Badge Cloning

A recognized cybersecurity technique or attack pattern. It involves physical devices, components, interfaces, or access controls rather than relying solely on a software-facing interface.

### Lock Bypass

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Hardware Trojan Insertion

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

## 15. Discovery, Collection, and Data Exfiltration

### Database Exfiltration

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Email Exfiltration

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Cloud Storage Exfiltration

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### DNS Tunneling

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Covert Channel Exfiltration

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Removable Media Exfiltration

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Network Transfer Exfiltration

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Encrypted Channel Exfiltration

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Screenshot-Based Data Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Clipboard Data Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Browser Data Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Credential Database Theft

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

## 16. Denial of Service and Impact

### Denial of Service (DoS)

An attempt to make a system or service unavailable to legitimate users.

### Distributed Denial of Service (DDoS)

A denial-of-service attack generated from multiple systems or sources.

### Application Layer DoS

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Resource Exhaustion

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

### Algorithmic Complexity Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Permanent Denial of Service

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

### Distributed Resource Exhaustion

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

### Destructive Cyber Operations

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Ransomware Operations

A recognized cybersecurity technique or attack pattern. The term names a software family distinguished by the behavior or purpose indicated by its name.

### Cryptojacking

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Cyber Espionage

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Hacktivism

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Insider Threats

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Insider Collusion

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Advanced Persistent Threats (APTs)

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Multi-Stage Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Island Hopping

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Supply Chain Chaining

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Privilege Escalation Chains

A recognized cybersecurity technique or attack pattern. It concerns extending access, retaining access, or moving from one part of an environment to another.

## 17. AI and Machine Learning Attacks

### Prompt Injection

An attack in which untrusted instructions are placed in input content to influence an AI system in ways that conflict with its intended instructions.

### Indirect Prompt Injection

Prompt injection delivered through external content that an AI system retrieves or processes, rather than directly through the user's message.

### Training Data Poisoning

Manipulating data used to train a model so its learned behavior or outputs are affected.

### Model Poisoning

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### Adversarial Examples

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Model Extraction

Inferring or reproducing a model's behavior or functionality through repeated access to its outputs.

### Model Inversion

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Membership Inference

An attack that attempts to determine whether a particular record was included in a model's training data.

### Data Leakage

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Embedding Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Vector Database Poisoning

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### AI Supply Chain Attacks

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Model Denial of Service

A recognized cybersecurity technique or attack pattern. It seeks to degrade or interrupt normal operation by overwhelming or obstructing a resource or communication channel.

### Agent Tool Abuse

A recognized cybersecurity technique or attack pattern. It works by taking control of, misusing, or circumventing a security mechanism or trusted function.

### Retrieval-Augmented Generation (RAG) Data Poisoning

A recognized cybersecurity technique or attack pattern. It involves introducing or altering input, data, or content so a system processes something unintended.

### [MITRE ATT&CK](https://attack.mitre.org/techniques/) — adversary tactics and techniques, including sub-techniques.

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### [MITRE CAPEC](https://capec.mitre.org/) — common attack pattern enumeration and classification.

A recognized cybersecurity technique or attack pattern. It focuses on identifying systems, services, accounts, configurations, or other characteristics of the environment.

### [MITRE CWE](https://cwe.mitre.org/) — common software weakness enumeration.

A recognized cybersecurity technique or attack pattern. It focuses on identifying systems, services, accounts, configurations, or other characteristics of the environment.

### [OWASP Top 10](https://owasp.org/www-project-top-ten/) — prominent web application security risks.

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — web security testing guidance.

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### **Stack overflow** commonly describes excessive call-stack use; **stack-based buffer overflow** describes writing beyond a stack-allocated buffer.

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### A **vulnerability** is a weakness; an **exploit** is a way of taking advantage of a weakness; an **attack** is the broader activity or sequence of actions.

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

### Categories overlap. For example, phishing may lead to credential theft, which may then enable privilege escalation or lateral movement.

A recognized cybersecurity technique or attack pattern. Its objective or effect is to obtain, reveal, or transfer information that should remain protected.

### Only perform security testing on systems you own or have explicit authorization to assess.

A recognized cybersecurity technique or attack pattern. The name describes the specific system component, trust relationship, or operation being targeted.

## Further References

- [MITRE ATT&CK](https://attack.mitre.org/techniques/) — a maintained knowledge base of adversary tactics and techniques.
- [MITRE CAPEC](https://capec.mitre.org/) — common attack pattern enumeration and classification.
- [MITRE CWE](https://cwe.mitre.org/) — common software weakness enumeration.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — prominent web application security risks.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — guidance for authorized web application security testing.

## Terminology and Notes

- **Threat:** a potential cause of harm to a system, organization, or person.
- **Vulnerability:** a weakness that could be exploited or triggered by a threat.
- **Exploit:** a method or piece of code that takes advantage of a vulnerability.
- **Attack:** an attempt or sequence of actions intended to compromise confidentiality, integrity, availability, or another security property.
- **Technique:** a general way of achieving an objective; a **sub-technique** is a more specific variant.
- **Stack overflow** usually means exhaustion of a program's call stack. A **stack-based buffer overflow** is a memory-safety flaw caused by writing beyond a stack-allocated buffer; these are related terms but not synonyms.
- **Reconnaissance** is information gathering; it does not necessarily mean a system has been accessed or compromised.
- **Enumeration** is the structured identification of specific assets, accounts, services, or properties.
- Categories overlap. For example, phishing may lead to credential theft, which may then enable privilege escalation or lateral movement.
- Only perform security testing on systems you own or have explicit authorization to assess.
