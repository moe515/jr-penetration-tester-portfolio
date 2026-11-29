# Cyber Kill Chain

## Room Summary

A theory room covering the Cyber Kill Chain, the framework Lockheed Martin introduced in 2011 to describe how an attack unfolds. It breaks an intrusion into seven stages, gives attacker examples for each stage, and pairs each one with defensive countermeasures.

The core lesson: the most damage happens in the last stage, but a defender only needs to break the chain at **any** earlier stage to stop the attack. For a pentester or red teamer, the same model is a map for running realistic attack simulations.

> These are my notes written in my own words. Room answers and the final flag are intentionally excluded.

![Room overview](./images/cyber-kill-chain/01-room-overview.png)

## Objectives

- Name and order the seven stages of the Cyber Kill Chain.
- Recognise common attacker techniques at each stage.
- Match each stage with defensive controls that can interrupt it.
- Understand how red teams use the model to emulate real adversaries.

## The Seven Stages at a Glance

| # | Stage | Attacker Goal | Key Defences |
|---|---|---|---|
| 1 | Reconnaissance | Learn about the target and find entry points | Limit public info exposure, WHOIS privacy, monitor for scans |
| 2 | Weaponisation | Build a payload tailored to the target's weaknesses | User training, disable macros, Group Policy hardening |
| 3 | Delivery | Get the payload to the target | Email and web filtering, WAF, awareness training |
| 4 | Exploitation | Trigger a vulnerability or abuse weak credentials | MFA, strong password policy, patching, IPS, WAF |
| 5 | Installation | Gain persistent access | EDR, process monitoring, baselines, application allowlisting |
| 6 | Command and Control (C2) | Open a covert channel to the compromised host | Firewall/IDS/IPS, DNS monitoring, TLS inspection, honeypots |
| 7 | Actions on Objectives | Achieve the real goal (theft, disruption, ransom) | DLP, backups, segmentation, least privilege, EDR |

## 1. Reconnaissance

Gathering information about the target to find weaknesses and possible ways in.

| Type | Description | Examples |
|---|---|---|
| **Passive** | No direct interaction with the target, makes no "noise" | OSINT, WHOIS lookups, DNS queries, crawling and scraping websites, social media research, Google Dorking |
| **Active** | Interacts with the target, so it can be detected | Network port scanning, vulnerability scanning, social engineering staff, physical visits to the premises |

**Defences:** reduce what is published on websites, social media, and DNS records; use a registrar privacy service for WHOIS; monitor network traffic and service logs to catch scanning.

## 2. Weaponisation

Turning recon findings into a deliverable malicious file. The attacker can use a ready-made exploit, modify one, or write one from scratch.

- **Exploit kits:** automated platforms bundling exploits for many vulnerabilities, making it easy to package a payload.
- **Malicious macros:** the most common way to weaponise MS Office documents. If macros are enabled, the code runs when the document opens.
- **Evasion:** obfuscation and encryption make the code hard to analyse, and hiding it inside an innocent-looking Word or PDF file lowers suspicion.

**Defences:** continuous user security training (especially around unexpected attachments and encrypted zips sent with their password); disable unnecessary features, software, and browser plugins; disable macros or allow only signed, trusted ones, enforced through Windows Group Policy to shrink the attack surface.

## 3. Delivery

Choosing the best way, based on recon, to get the payload in front of the target.

| Method | How It Works |
|---|---|
| Phishing emails | Malicious attachment or link; deceptive names like `invoice.pdf.exe` |
| Spear phishing | Targeted email spoofing a trusted sender, such as the recipient's manager |
| Malicious web links | Exploit kits hosted on sites, hidden with domain spoofing or URL shorteners |
| File-sharing platforms | Abuses trust in well-known file-sharing services |
| Malvertising | Ads on legitimate sites redirecting to malicious pages |
| Smishing | SMS messages with malicious links |
| Social engineering | Convincing a user to download and run the program |
| Physical delivery | USB drives left in reachable places, or a mailed DVD with a believable pretext |

**Defences:** security awareness training, email and web filtering, Web Application Firewalls, network monitoring, and patch management.

## 4. Exploitation

The payload runs and abuses a weakness, which can be a software vulnerability, a weak or default password, or a misconfiguration.

- **Password attacks:** default or weak passwords are easy to guess; phishing can trick users into handing them over.
- **Software vulnerabilities:** found in both client systems and network services. A **zero-day** exploit is used before the vendor even knows the flaw exists.
- **Other classes:** SQL injection, buffer overflow, and more, some of which need no credentials at all.

**Defences:** enforce password requirements and **MFA** (which blocks access even with valid credentials); patch servers and clients; run regular vulnerability scans; deploy an IPS to block known exploits and a WAF against SQLi, XSS, and CSRF.

## 5. Installation

Making access **persistent**, so the attacker can return without exploiting the system again.

- **Scheduled tasks** on Windows or **cron jobs** on Linux.
- Modified startup scripts or configuration files.
- New Windows **services** or Linux **daemons**.
- Malware, backdoors, and rootkits.
- **LOLBins** (living-off-the-land binaries): legitimate built-in Windows tools abused to blend in.
- **Web shells:** small server-side scripts that run OS commands through a browser, often hidden inside normal HTTPS traffic.

**Defences:** monitor new processes and services and analyse their parent process; use **EDR** to flag unusual process creation, changes in sensitive directories, and unexpected connections; audit systems against a secure baseline to catch new accounts or services; enforce **application allowlisting** so only approved software can run.

## 6. Command and Control (C2)

Setting up a reliable, covert channel between compromised hosts and the attacker's infrastructure.

- **Blending in:** using common protocols like HTTP, HTTPS, DNS, and SMTP.
- **Encryption:** HTTPS hides C2 content from network monitoring.
- **DNS tunnelling:** encoding data inside DNS queries to slip past firewalls.
- **Legitimate platforms:** social media DMs to command botnets, and cloud services such as Dropbox or Google Docs for exfiltration.
- **DGA (Domain Generation Algorithm):** generates thousands of domains; the attacker registers only a few, and malware cycles through the list until one answers.
- **Fast Flux:** one domain backed by hundreds or thousands of rapidly rotating IPs, with compromised devices (e.g. IoT) acting as proxies for the hidden C2 server.

**Defences:** firewalls, IDS, and IPS watching for unusual traffic and known-bad IPs; DNS monitoring for unusually long queries or heavy traffic to suspicious domains; web traffic monitoring and content filtering; TLS inspection to see inside encrypted C2; honeypots to detect and study attacker behaviour.

## 7. Actions on Objectives

The attacker finally carries out their original goal.

| Goal | Example |
|---|---|
| Destruction | Deleting or corrupting data to disrupt operations |
| Quick financial gain | Ransomware: encrypt files and demand payment for the key |
| Quiet financial theft | Unauthorised wire transfers and fraud |
| Espionage | **Data exfiltration** of sensitive files |
| Expanding access | **Lateral movement** to other systems on the network |
| Critical infrastructure | Manipulating Industrial Control Systems (ICS) |

**Defences:** Data Loss Prevention (DLP); reliable backup and recovery plans against ransomware; network segmentation to block lateral movement; strict access control and the **principle of least privilege**; user activity monitoring (e.g. DNS queries from a workstation after midnight); EDR to catch processes touching sensitive data, encrypting files, or opening unauthorised connections.

## Final Challenge

The room ends with a sorting exercise: drag each attacker action to the correct stage of the kill chain. The key question for each action is *"what is the attacker trying to achieve right now?"*

![Sorting challenge completed](./images/cyber-kill-chain/02-sorting-challenge-redacted.png)

## Key Takeaways

1. **Seven stages, one chain.** Recon, Weaponisation, Delivery, Exploitation, Installation, C2, Actions on Objectives.
2. **Break any link.** Defenders don't have to win at every stage; stopping one stops the attack.
3. **Passive vs active recon.** Passive leaves no trace; active is more useful but can be detected.
4. **Persistence and C2 hide in normal traffic.** LOLBins, web shells over HTTPS, and DNS tunnelling all try to look legitimate.
5. **Offence informs defence.** Red teams follow these steps so the organisation can test whether its controls and detection actually work.

## References

- TryHackMe: Cyber Kill Chain (Jr Penetration Tester path, Penetration Testing Foundations module)
- [Lockheed Martin: The Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)
- [MITRE ATT&CK](https://attack.mitre.org/)
