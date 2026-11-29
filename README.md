 Week 4 – DNS Reconnaissance & DNSSEC Analysis

 Project Overview

This project documents practical learning in DNS reconnaissance and DNS Security Extensions (DNSSEC) using Kali Linux.

The objective was to understand how DNS records work, interpret DNS responses, and identify publicly available domain information through basic DNS queries.

Platform: Kali Linux  
Tools: `dig`, Firefox  
Practice domain:** `example.com` (reserved documentation domain)

 Learning Objectives

- Understand DNS and its purpose.
- Identify different DNS record types.
- Perform forward and reverse DNS lookups.
- Understand DNS delegation and authoritative nameservers.
- Explore DNSSEC records and the chain of trust.
- Interpret DNS response codes and query results.

 Practical Exercises

 1. A Record – IPv4

Command:

bash
dig www.example.com A +short


Observed addresses:

text
104.20.23.154
172.66.147.243


Learning: A records map hostnames to IPv4 addresses.

 2. AAAA Record – IPv6

Command:

bash
dig www.example.com AAAA +short


Observed addresses:

text
2606:4700:10::ac42:93f3
2606:4700:10::6814:179a


Learning: AAAA records provide IPv6 addresses.

 3. MX Record – Mail Exchange

Command:

bash
dig example.com MX +short


Observed result:

text
0 .


Learning: This is a Null MX record, indicating that the domain does not accept email.

 4. TXT Record

Command:

bash
dig example.com TXT +short


Observed results:

text
"v=spf1 -all"
"_k2n1y4vw3qtb4skdx9e7dxt97qrmmq9"


Learning: TXT records store text-based DNS information. The SPF policy indicates that no sending server is authorised by this policy.

The purpose of the second TXT value was not independently established.

 5. CNAME Record

Command:

bash
dig www.example.com CNAME


Observed result:

text
status: NOERROR
ANSWER: 0
AUTHORITY: 1


Learning: No CNAME answer was returned. The SOA record appeared in the authority section.

 6. NS Record

Command:

bash
dig example.com NS +short


Observed nameservers:

text
elliott.ns.cloudflare.com.
hera.ns.cloudflare.com.


Learning: NS records identify the authoritative nameservers for a DNS zone.

 7. SOA Record

Command:

```bash
dig example.com SOA
```

Learning: SOA records provide DNS zone administration information, including the primary nameserver, serial number and timing parameters.

 8. DNSSEC Analysis

Commands used:

```bash
dig example.com DNSKEY
dig example.com DS
dig example.com A +dnssec
dig +trace example.com
```

Learning:

- DNSKEY contains public DNSSEC keys.
- DS connects a child zone to its parent zone.
- RRSIG contains DNSSEC digital signatures.
- DNSSEC helps authenticate DNS data and protect its integrity.

 9. Reverse DNS Lookup

Command:

```bash
dig -x 104.20.23.154
```

Observed result:

```text
status: NXDOMAIN
ANSWER: 0
```

Learning: No PTR record was returned for this reverse DNS query. NXDOMAIN does not mean the IP address itself is invalid.

 Tools and Technologies

- Kali Linux
- Domain Information Groper (`dig`)
- DNS
- DNSSEC
- Firefox Developer Tools

 Scope and Limitations

This repository documents DNS learning exercises performed using the reserved `example.com` documentation domain.

It does not represent a completed penetration test of Mediroza General Hospital. No claims of unauthorised access, confidential data extraction, password cracking, or confirmed vulnerabilities are made.

No private patient or employee information was accessed or collected.

 Conclusion

This practical exercise improved my understanding of DNS architecture, DNS record types, reverse DNS, and DNSSEC validation.

It also strengthened my ability to use Kali Linux command-line tools and interpret technical network outputs.

Project Status: DNS reconnaissance learning exercises completed.

---

Author: Ayeesha  
Project: Week 4 Cybersecurity Learning Project
