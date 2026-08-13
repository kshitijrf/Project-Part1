
# Network Reconnaissance and Vulnerability Assessment

Student: Kshitij Srivastava

Target Scope: 192.168.56.0/24



## Executive Summary


A security assessment was conducted against the authorized lab network 192.168.56.0/24.
Passive reconnaissance, host discovery, port scanning, DNS enumeration, and vulnerability scanning activities were performed.

Multiple vulnerabilities were identified on the Metasploitable2 host, including critical and high-severity findings requiring remediation.



## Scope and Rules of Engagement



### Lab Setup
| VM Name | Purpose | IP Address |
|----------|----------|-----------|
| Kali Linux | Scanning Platform | 192.168.56.12 |
| Metasploitable2 | Vulnerable Target | 192.168.56.11 |
| Windows 11 | Additional Target | 192.168.56.10 |

### In Scope

- Passive OSINT
- Host Discovery
- Port Scanning
- Service Enumeration
- OS Fingerprinting
- DNS Enumeration
- Automated Vulnerability Scanning

### Out of Scope

- Exploitation
- Post-Exploitation
- Privilege Escalation
- Denial of Service
- Activities outside 192.168.56.0/24

### Rules of Engagement

- Testing restricted to 192.168.56.0/24
- No intentional service disruption
- Moderate scan rates used
- Findings documented only

## Methodology

### Pre-Engagement

- Scope Definition

### Intelligence Gathering

- Passive OSINT
- Active Host Discovery
- Port Scanning
- Service Enumeration
- DNS Enumeration

### Vulnerability Analysis

- Nessus Vulnerability Assessment

## Active Host Discovery Findings

Command Used:

sudo nmap -sn 192.168.56.0/24 -T4 -oN ping_sweep.txt

Live Hosts Discovered:

- 192.168.56.1
- 192.168.56.10
- 192.168.56.11
- 192.168.56.12
- 192.168.56.200

Host discovery was performed prior to port scanning to identify active systems and reduce unnecessary scanning traffic.

## Port Scanning and Service Enumeration

Target Host:

192.168.56.11

Operating System Identified:

Linux 2.6.x

Open Services:

- FTP (vsftpd 2.3.4)
- SSH (OpenSSH 4.7p1)
- Telnet
- SMTP (Postfix)
- DNS (BIND 9.4.2)
- HTTP (Apache 2.2.8)
- SMB (Samba)
- MySQL
- PostgreSQL

SYN scans are considered stealthier than TCP Connect scans because they do not complete the TCP three-way handshake.

## DNS Enumeration Findings

DNS Server:

BIND9

Domain:

lab.local

Configured Record Types:

- A Record
- MX Record
- NS Record
- TXT Record
- CNAME Record

Zone Transfer:

AXFR was enabled and successfully disclosed the contents of the DNS zone.

Security Impact:

An attacker could obtain all DNS records and map the environment more efficiently.

Reverse Lookup:

The reverse lookup returned NXDOMAIN because no PTR record was configured.

## Vulnerability Findings Table

| Vulnerability | CVE | CVSS | Severity |
|---------------|------|------|----------|
| Apache Tomcat AJP Connector Request Injection (Ghostcat) | CVE-2020-1938 | 9.8 | Critical |
| Samba Badlock Vulnerability | CVE-2016-2118 | 7.5 | High |
| NFS Shares World Readable | N/A | 7.5 | High |

## False Positive Analysis

Finding:

SSL Version 2 and 3 Protocol Detection

Reason:

Automated scanners occasionally report legacy SSL protocol support which requires manual validation using tools such as:

nmap --script ssl-enum-ciphers

or

openssl s_client

Conclusion:

Manual verification would be required before treating the finding as a confirmed vulnerability.

## Risk Heat Map

High Impact / High Likelihood

- Apache Tomcat Ghostcat

High Impact / Medium Likelihood

- Samba Badlock

Medium Impact / Medium Likelihood

- NFS Shares World Readable

## Remediation Priority List

1. Apache Tomcat Ghostcat (CVSS 9.8)
2. Samba Badlock (CVSS 7.5)
3. NFS Shares World Readable (CVSS 7.5)

## Conclusion

The assessment identified critical and high-risk vulnerabilities within the target environment. DNS enumeration revealed misconfigurations including successful zone transfer. Remediation and service hardening are recommended to reduce the overall attack surface

