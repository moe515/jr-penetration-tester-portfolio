# Jr Penetration Tester — Learning Portfolio

Write-ups and progress log from the TryHackMe Jr Penetration Tester learning path. This repo documents methodology, tools, findings, and remediation for each room. Flags and direct room answers are intentionally excluded (in line with TryHackMe's terms of service).

## About Me

Aspiring penetration tester building hands-on offensive skills in reconnaissance, web application testing, exploitation, and professional reporting through TryHackMe's Jr Penetration Tester path.

## Progress

| # | Module | Room | Status | Notes |
|---|--------|------|--------|-------|
| 1 | Penetration Testing Foundations | [Guided Pentest: Web](./01-Penetration-Testing-Foundations/Guided-Pentest-Web.md) | Done | Recon, IDOR, weak password reset, upload filter bypass, web shell to reverse shell |
| 2 | Penetration Testing Foundations | [Guided Pentest: Infrastructure](./01-Penetration-Testing-Foundations/Guided-Pentest-Infrastructure.md) | Done | Nmap, Searchsploit, UnrealIRCd backdoor (CVE-2010-2075) via Metasploit, plaintext root password to SSH |
| 3 | Penetration Testing Foundations | [Dive Into Pentesting](./01-Penetration-Testing-Foundations/Dive-Into-Pentesting.md) | Done | Pentest vs malicious hacking, web and network focus areas, Vulnerability x Threat = Risk, root causes, mindset, ethics |
| 4 | Penetration Testing Foundations | [Cyber Kill Chain](./01-Penetration-Testing-Foundations/Cyber-Kill-Chain.md) | Done | Lockheed Martin's 7 attack stages, attacker techniques per stage (OSINT, macros, phishing, LOLBins, DGA, Fast Flux) and matching defences |
| 5 | Penetration Testing Foundations | [Penetration Testing Frameworks](./01-Penetration-Testing-Foundations/Penetration-Testing-Frameworks.md) | Done | OSSTMM, OWASP WSTG, NIST SP 800-115, PTES, ISSAF, MITRE ATT&CK mapping, specialised frameworks (MASTG, PCI DSS, CSA CCM, CBEST) and framework selection |
| 6 | Network Reconnaissance | [Passive Reconnaissance](./02-Network-Reconnaissance/Passive-Reconnaissance.md) | Done | WHOIS and RDAP, DNS records with dig/nslookup, subdomain discovery via DNSDumpster and crt.sh (CT logs), Shodan filters |
| 7 | Network Reconnaissance | [Active Reconnaissance](./02-Network-Reconnaissance/Active-Reconnaissance.md) | Done | Browser DevTools, ping and TTL-based OS guessing, traceroute/mtr path mapping, banner grabbing with telnet and netcat, nc listeners |
| 8 | Network Reconnaissance | [Protocols and Servers](./02-Network-Reconnaissance/Protocols-and-Servers.md) | Done | Manual Telnet, HTTP, FTP, SMTP, POP3, and IMAP sessions over telnet, FTP control vs data channels, banner grabbing and fingerprinting, email spoofing, cleartext credentials |
| 9 | Network Reconnaissance | [Protocols and Servers 2](./02-Network-Reconnaissance/Protocols-and-Servers-2.md) | Done | CIA vs DAD, sniffing with tcpdump/Wireshark, MITM techniques and HSTS/CT defences, TLS versions and handshake, implicit TLS vs STARTTLS, SSH/SCP, Hydra against IMAP and false positives |
| 10 | Web Application Security Fundamentals | [Walking An Application](./03-Web-Application-Security-Fundamentals/Walking-An-Application.md) | Done | Manual app mapping, page source review, directory listing, outdated framework to default admin creds, client-side paywall bypass, JS breakpoints, AJAX responses, cookie flags |
| 11 | Web Application Security Fundamentals | [Content Discovery](./03-Web-Application-Security-Fundamentals/Content-Discovery.md) | Done | robots.txt and sitemap.xml, HTTP headers, framework docs to default admin creds, Google dorking, Wappalyzer, Wayback Machine, GitHub and S3 OSINT, Gobuster dir/dns/vhost |

## Tools

Nmap, Gobuster, cURL, Firefox DevTools, Netcat, Searchsploit, Metasploit, SSH, whois, RDAP, dig, nslookup, jq, DNSDumpster, crt.sh, Shodan, ping, traceroute, mtr, telnet, OpenSSL, Wappalyzer, ftp, tcpdump, Wireshark, scp, Hydra, unzip, SecLists, Google Dorking, Wayback Machine

## Related

- [SOC Level 1 Portfolio](https://github.com/moe515/soc-level-1-portfolio)
- [Cybersecurity Portfolio](https://github.com/moe515/Cybersecurity-Portfolio)
- [Hack The Box Security Reports](https://github.com/moe515/HTB-Reports)
