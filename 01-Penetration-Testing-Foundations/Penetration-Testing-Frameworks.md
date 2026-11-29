# Penetration Testing Frameworks

## Room Summary

A theory room on the methodologies that structure a penetration test. Without a framework, a pentest turns into a pile of random checks: attack surfaces get missed, documentation gets skipped, findings are hard for the client to act on, and the tester may even touch systems that were never in scope.

The room walks through five core frameworks (OSSTMM, OWASP WSTG, NIST SP 800-115, PTES, ISSAF), introduces MITRE ATT&CK as a complementary knowledge base, surveys five specialised frameworks, and finishes with practice on choosing the right framework for a given engagement.

> These are my notes written in my own words. Room answers and the final flag are intentionally excluded.

![Room overview](./images/penetration-testing-frameworks/01-room-overview.png)

## Objectives

- Describe the purpose and structure of the major pentest frameworks.
- Compare frameworks by scope, methodology, and intended use.
- Select an appropriate framework (or combination) for an engagement.
- Explain how MITRE ATT&CK complements traditional pentest methodologies.

## Why Frameworks Matter

Like a building inspector working through a code-compliance checklist, a framework makes sure every element is evaluated against a known standard. Four benefits:

| Benefit | What It Means |
|---|---|
| **Thoroughness** | Critical areas (network mapping, scoping) are not skipped |
| **Consistency** | Different testers on the same team produce comparable results |
| **Compliance** | The assessment lines up with regulatory requirements (e.g. HIPAA) |
| **Communication** | Clients, auditors, and stakeholders can trust a recognised process |

## 1. OSSTMM

**Open Source Security Testing Methodology Manual**, by ISECOM (currently v3). Its philosophy is *metrics over opinions*: results should be quantifiable, verifiable, and repeatable.

**Five security channels** — security is not just a network problem:

| Channel | Covers |
|---|---|
| HUMSEC | Human security: social engineering, human-factor weaknesses |
| PHYSSEC | Physical security: badge readers, tailgating, lock bypass |
| SPECSEC | Wireless: Wi-Fi, Bluetooth, RFID, other signals |
| COMSEC | Telecommunications: phones, VoIP, fax, modems |
| DATASEC | Data networks: services, firewalls, application protocols |

Perfect firewall rules mean nothing if an attacker can tailgate into the server room or social-engineer a password reset.

**Risk Assessment Values (RAVs)** measure the balance between attack surface and the controls protecting it. A positive RAV means residual risk; near zero means controls match exposure.

**Four phases:**

| Phase | Focus |
|---|---|
| Induction | Enumeration and verification: map what exists and confirm it is live |
| Interaction | Qualification and quantification: probe assets and measure exposure |
| Inquiry | Privilege escalation and verification escalation: can exposure become access? |
| Intervention | Quarantine, audit, enticement: contain, look for similar flaws, deploy canary tokens to test detection |

Deliverables use the **STAR** (Security Test Audit Report) format.

- **Strength:** auditable, comparable results.
- **Limitation:** steep learning curve, time-consuming, fewer experienced practitioners.

![OSSTMM channel exercise](./images/penetration-testing-frameworks/02-osstmm-channels.png)

## 2. OWASP WSTG

**Web Security Testing Guide.** Goes far deeper than the OWASP Top Ten: 90+ numbered test cases across 12 categories (information gathering, configuration, identity, authentication, authorisation, session management, input validation, error handling, cryptography, business logic, client-side, API testing). Test IDs look like `WSTG-INPV-01` (reflected XSS) or `WSTG-ATHN` (authentication).

It is risk-based and aligns testing with the **five phases of the SDLC**:

| Phase | Example |
|---|---|
| 1. Before development | Define security and regulatory requirements (e.g. PCI DSS) |
| 2. Definition and design | Threat-model the architecture before code exists |
| 3. Development | Code review against WSTG test cases |
| 4. Deployment | Pentest the staged app: default creds, TLS, debug endpoints |
| 5. Maintenance and operations | Re-run relevant tests after every update |

- **Strength:** exhaustive, practical, community-maintained.
- **Limitation:** full coverage is heavy for small teams, and it can encourage a *checklist mentality*.

## 3. NIST SP 800-115

**Technical Guide to Information Security Testing and Assessment.** Not a pentest framework in the narrow sense: it covers the whole range from document review and log analysis up to full penetration testing. Three objectives: identify vulnerabilities, validate security controls, assess exploitability.

| Phase | Content |
|---|---|
| Planning | Objectives, scope, exclusions, rules of engagement, emergency stop conditions; ends with a signed test plan |
| Execution | Four technique categories (below) |
| Post-Testing | Prioritise by severity, map to bypassed controls, give **actionable** remediation |

Execution techniques, from passive/low impact to active/high impact:

1. **Review techniques** — documentation, policies, firewall rules, ACLs.
2. **Target identification and analysis** — live hosts, open ports, services.
3. **Target vulnerability validation** — confirm scanner findings are real, not false positives.
4. **Penetration testing** — chain findings to show real depth of compromise.

- **Strength:** federal credibility; flexible technique categories rather than specific tools.
- **Limitation:** guidance only, no enforced audit frequency or penalties; needs a broad skill set.

## 4. PTES

**Penetration Testing Execution Standard** ([pentest-standard.org](http://www.pentest-standard.org/)). Focuses on *how the engagement flows* from first client call to final report — the closest match to real-world pentest work.

| # | Phase | Key Points |
|---|---|---|
| 1 | Pre-Engagement Interactions | Scope, testing windows, emergency contacts, authorisation letter. Unclear scope is the #1 source of legal disputes |
| 2 | Intelligence Gathering | Passive (LinkedIn, certificate transparency, job postings) and active (DNS enumeration, scanning) |
| 3 | Threat Modeling | Identify high-value assets and likely attack paths |
| 4 | Vulnerability Analysis | Automated scanning plus manual verification |
| 5 | Exploitation | Purposeful: show business impact, not just "pop boxes" |
| 6 | Post-Exploitation | Pivoting, credential harvesting, lateral movement; translate access into business risk |
| 7 | Reporting | Executive summary for leadership, technical report for IT |

- **Strength:** practical end-to-end playbook, excellent for junior testers.
- **Limitation:** not formally updated in years; no quantitative metrics like OSSTMM.

## 5. ISSAF

**Information Systems Security Assessment Framework.** No longer maintained, but one of the clearest models of adversary progression, in nine steps:

| Group | Steps |
|---|---|
| Recon and analysis | 1. Information gathering · 2. Network mapping · 3. Vulnerability identification |
| Active compromise | 4. Penetration · 5. Gaining access and privilege escalation · 6. Enumerating further · 7. Compromise remote users/sites |
| Persistence and stealth | 8. Maintaining access · 9. Covering tracks |

![ISSAF sequencing exercise](./images/penetration-testing-frameworks/03-issaf-sequence.png)

## 6. MITRE ATT&CK

**Adversarial Tactics, Techniques, and Common Knowledge.** Not a testing methodology but a knowledge base of real-world adversary behaviour. It answers the client question frameworks can't: *"How does our exposure compare to what real attackers do?"*

- **Columns = Tactics** — the attacker's goal (*why*). The Enterprise matrix has 14, from Reconnaissance to Impact.
- **Rows = Techniques** — the method (*how*), e.g. Phishing `T1566`, Exploit Public-Facing Application `T1190`, Valid Accounts `T1078`.
- **Sub-techniques** — e.g. Spearphishing Attachment `T1566.001`.

Analogy: PTES is the diagnostic procedure, ATT&CK is the medical dictionary. Mapping findings to technique IDs shifts the conversation from "fix this bug" to "can we detect this class of behaviour?"

| Finding | Tactic | Technique |
|---|---|---|
| Phishing email delivered payload | Initial Access | `T1566.001` |
| Exploited vulnerable public web server | Initial Access | `T1190` |
| Dumped cached domain credentials | Credential Access | `T1003` |
| Moved to file server with stolen creds | Lateral Movement | `T1550` |
| Read patient records database | Collection | `T1213` |
| Encrypted database, systems unavailable | Impact | `T1486` |

![ATT&CK mapping exercise](./images/penetration-testing-frameworks/04-attack-mapping.png)

## 7. Other Notable Frameworks

| Framework | Domain | Type | Use When |
|---|---|---|---|
| WASC Threat Classification | Web apps | Historical taxonomy (superseded by OWASP) | Legacy references |
| CSA Cloud Controls Matrix | Cloud | Governance/compliance controls (17 domains) | Cloud posture assessments, not pentests |
| OWASP MASTG (+ MASVS) | Android/iOS apps | Testing guide | Mobile app testing |
| PCI DSS Pentest Guidelines (Req. 11.4, v4.0) | Payment card environments | Regulatory mandate: annual + after major changes, external + internal, segmentation checks | Any cardholder data |
| CBEST | UK financial sector | Threat-intel-led pentesting, Bank of England | UK banks and insurers |

## Choosing the Right Framework

Four selection criteria:

1. **Scope and target type** — web → WSTG, mobile → MASTG, full network → PTES/OSSTMM.
2. **Regulatory requirements** — card data → PCI DSS, UK finance → CBEST, US federal → NIST. Regulation overrides preference.
3. **Need for repeatable, comparable results** — OSSTMM's RAVs.
4. **Team expertise and resources** — PTES is the practical default for smaller teams.

Real engagements usually combine a **primary** framework with **supplementary** ones:

| Scenario | Primary | Supplementary |
|---|---|---|
| Regional hospital (HIPAA, no card data), portal + internal network, board summary | PTES | OWASP WSTG + ATT&CK mapping |
| London bank, UK regulation, intel-led | CBEST | OWASP WSTG for web components |
| SaaS platform, two firms compared over two years | OSSTMM | OWASP WSTG |
| Fintech iOS/Android apps handling cards | OWASP MASTG | PCI DSS |

![Framework router exercise](./images/penetration-testing-frameworks/05-framework-router.png)

## Final Challenge

An interactive "Operator's Dossier" with four drills: identify all five OSSTMM channels on an office floor plan, order ISSAF's nine steps, map engagement findings to ATT&CK tactics, and route three client scenarios to a primary filter, primary framework, and supplementary frameworks. Completed every drill on the first attempt.

![Debrief](./images/penetration-testing-frameworks/06-debrief-redacted.png)

## Key Takeaways

1. **Frameworks prevent expensive mistakes** — missed surfaces, out-of-scope testing, unusable reports.
2. **Each has a niche.** OSSTMM measures, WSTG covers web, NIST satisfies government, PTES mirrors real engagements, ISSAF models the attack arc.
3. **ATT&CK complements, never replaces.** It gives a shared vocabulary for findings from any framework.
4. **Context drives selection.** Industry, regulation, platform, and jurisdiction decide the framework.
5. **Primary + supplementary** is the norm in real engagements.

## References

- TryHackMe: Penetration Testing Frameworks (Jr Penetration Tester path, Penetration Testing Foundations module)
- [ISECOM OSSTMM](https://www.isecom.org/OSSTMM.3.pdf)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final)
- [PTES](http://www.pentest-standard.org/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)
