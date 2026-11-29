# Passive Reconnaissance

## Room Summary

The first room of the Network Reconnaissance module. It covers how to collect intelligence about a target using only public sources, without ever sending a packet to the target's own systems. The room walks through WHOIS and its modern replacement RDAP, DNS lookups with `nslookup` and `dig`, subdomain discovery through DNSDumpster and Certificate Transparency logs, and exposed-service research with Shodan.

The core lesson: passive recon is the quietest phase of an engagement. It triggers no alerts on the target, yet it regularly uncovers forgotten subdomains, outdated software versions, and misconfigurations that shape everything that follows.

> These are my notes written in my own words. All terminal output and screenshots are from my own machine (Kali on WSL) and browser. Room answers and the flag are intentionally excluded.

![Room overview](./images/passive-reconnaissance/01-room-overview.png)

## Objectives

- Query domain registration details with `whois` and RDAP.
- Query DNS records with `dig` (and `nslookup` for compatibility).
- Understand why querying public WHOIS and DNS servers counts as passive.
- Discover subdomains with DNSDumpster and Certificate Transparency logs (crt.sh).
- Research exposed services with Shodan.io.

## Passive vs Active Reconnaissance

| | Passive | Active |
|---|---|---|
| **Contact with target** | None; only public sources and third parties | Direct engagement with the target's systems or people |
| **Detection risk** | Essentially none | Can be logged, detected, or blocked (IDS/IPS, WAF, logs) |
| **Authorisation** | Still keep it within scope | Requires explicit written authorisation |
| **Analogy** | Watching the territory through binoculars | Walking up to doors and windows to test the locks |
| **Examples** | DNS lookups via public resolvers, crt.sh, job postings, press releases, Shodan/Censys, public GitHub repos | Ping sweeps, ARP, port scanning (Nmap, masscan), fuzzing, directory brute-forcing, phishing/vishing, tailgating |

An important edge case: talking to an employee of the target counts as **active** recon, even though no packets are involved. Asking someone at a social event about their company's tech stack is direct engagement with the organisation.

## 1. WHOIS and RDAP

WHOIS (RFC 3912) is a query/response protocol on **TCP port 43** that returns domain registration data held by the domain registrar.

```bash
whois tryhackme.com
```

![WHOIS lookup](./images/passive-reconnaissance/02-whois.png)

Useful fields in the output:

| Field | Why it matters |
|---|---|
| Registrar | Which company the domain is registered through |
| Creation / Updated / Expiry dates | Domain age; a days-old domain is a classic phishing indicator |
| Name servers | Reveals the DNS and hosting provider (here, Cloudflare) |
| Domain status | `clientTransferProhibited` means the domain is locked against unauthorised transfers |
| Abuse contact | Where to report misuse |
| DNSSEC | `unsigned` means the zone's records are not cryptographically signed |

The `whois` client queried two layers: first the **registry** (VeriSign, for `.com`) for the core record, then the **registrar's** WHOIS server for registrant details. Since GDPR (2018), most registrant data is replaced by a privacy service, as seen below.

![Registrant data redacted by a privacy service](./images/passive-reconnaissance/03-whois-privacy.png)

**RDAP** (Registration Data Access Protocol) is the modern successor that ICANN adopted for generic TLDs. It runs over HTTPS and returns structured JSON, which makes it easy to parse in scripts.

```bash
curl -s https://rdap.verisign.com/com/v1/domain/tryhackme.com | jq .

# pull a single field, e.g. the name servers
curl -s https://rdap.verisign.com/com/v1/domain/tryhackme.com | jq '.nameservers[].ldhName'
```

![RDAP JSON output](./images/passive-reconnaissance/04-rdap-json.png)

The same data appears in both formats (registrar handle `1068`, NameCheap), but RDAP's JSON is the better choice for automation.

## 2. DNS Lookups: nslookup and dig

These tools ask **public resolvers** about the domain, not the target's servers, so the activity stays passive.

| Record | Returns |
|---|---|
| `A` / `AAAA` | IPv4 / IPv6 addresses |
| `CNAME` | Alias pointing one name to another |
| `MX` | Mail servers, each with a priority (lower number = higher priority) |
| `SOA` | Primary name server, admin email, zone serial number |
| `TXT` | Free text: SPF, DKIM, DMARC, domain verification tokens |

```bash
nslookup -type=A tryhackme.com 1.1.1.1
nslookup -type=MX tryhackme.com
dig @1.1.1.1 tryhackme.com MX
```

![nslookup and dig output](./images/passive-reconnaissance/05-nslookup-dig.png)

What I noticed in my own output:

- **The A records differ from the room's example.** The domain sits behind Cloudflare anycast, so IPs rotate over time. Recon data should always be recorded with the date it was collected, and in a real engagement these Cloudflare IPs must be checked against the scope before being touched.
- **Default resolver leak.** The second `nslookup` had no server specified, so it used my machine's default resolver (`10.255.255.254`, the WSL gateway forwarding to my ISP). Specifying a resolver like `1.1.1.1`, ideally over DoH/DoT, keeps queries away from the ISP.
- **MX priorities.** The records come back unordered, but priority `1` (`aspmx.l.google.com`) is primary, then `5`, then `10`. The organisation uses Google Workspace for email.
- **"Non-authoritative answer"** means the reply came from a caching resolver, not the domain's authoritative name server.
- **`status: NOERROR`** in `dig` means the query succeeded; `NXDOMAIN` would mean the name does not exist, which is useful when testing subdomain guesses.

`dig` is the preferred tool: cleaner output, shows TTLs, and is more reliable for scripting. `+short` prints just the answer:

```bash
dig tryhackme.com A +short
```

TXT records can leak a lot (verification tokens reveal which SaaS providers a company uses). In this room, the TXT record of `thmlabs.com` held the flag:

```bash
dig @1.1.1.1 thmlabs.com txt
```

![TXT record lookup (flag redacted)](./images/passive-reconnaissance/06-dig-txt-redacted.png)

## 3. Subdomain Enumeration

Standard DNS lookups only resolve names you already know. Subdomains matter because they often expose forgotten or weaker assets: outdated CMS installs, dev and staging panels, admin portals, and shadow IT.

### DNSDumpster

DNSDumpster aggregates public DNS data (search engine caches, certificate records, historical datasets). It does **not** brute-force names, so it stays fully passive. It returns subdomains with IPs, ASN and hosting provider, open services and banners, and a relationship graph.

![DNSDumpster results](./images/passive-reconnaissance/07-dnsdumpster.png)

![DNSDumpster relationship graph](./images/passive-reconnaissance/08-dnsdumpster-graph.png)

My observations from the results:

- **Service banners expose versions.** Most hosts report `nginx/1.29.1`, but a few still report `nginx/1.29.0`. In a real assessment, version mismatches are the first thing to check against known CVEs.
- **Multi-cloud hosting.** Assets are spread across AWS (CloudFront), Cloudflare, and Google. CDN IPs hide the real origin servers.
- **High-interest subdomains** (from an attacker's prioritisation point of view):
  - `admin.`, `auth.`, `setup.auth.`: authentication and administration surfaces
  - `remote.`, `guacaworker.`, `novnc.*.vm.`: remote access infrastructure (likely what powers in-browser lab machines)
  - `cdn-images-staging.`: staging environments are often less hardened than production
  - `proxy.lb-architect.`, `insights-proxy-worker.`: names that reveal internal architecture

### Certificate Transparency (crt.sh)

Since around 2015, publicly trusted CAs log every SSL/TLS certificate they issue. Each certificate's **Subject Alternative Name (SAN)** field lists the names it covers, so searching these logs reveals subdomains without touching the target. The room calls this the most effective passive subdomain discovery method.

Search on [crt.sh](https://crt.sh) with a wildcard:

```
%.tryhackme.com
```

![crt.sh results](./images/passive-reconnaissance/09-crtsh.png)

crt.sh surfaced names that DNSDumpster missed (for example `labs.`, `lp.`, `click.`, `resources.`, `costra.vm.`), confirming the room's point that CT logs often find far more than aggregators. The *Issuer Name* column also shows which CAs the organisation uses (Google Trust Services, Let's Encrypt, Sectigo, Amazon, Certainly). If crt.sh returns a 502/503, wait and retry, or use Censys as an alternative front end.

Other passive options: SecurityTrails and command-line aggregators such as Subfinder:

```bash
subfinder -d tryhackme.com
```

## 4. Shodan

Shodan is a search engine for internet-connected **devices**, not web pages. It continuously scans the internet and indexes the banners returned by open ports. Searching it reads Shodan's existing data, so no traffic reaches the target.

A host's detail view shows IP and ASN, hosting organisation, geolocation, open ports with service banners, and tags such as `cdn`, `vuln`, or `pqc` (post-quantum cryptography support).

Useful filters:

```
hostname:tryhackme.com
org:"TryHackMe"
port:443 country:US
http.component:"wordpress"
product:Apache
product:nginx
```

![Shodan search for "tryhackme.com" without a filter](./images/passive-reconnaissance/10-shodan.png)

**Lesson learned:** a plain-text search without a filter matches text *inside* the banners, not just hostnames. None of my results belonged to TryHackMe; this one is a third party whose `Content-Security-Policy` header merely mentions `tryhackme.com`. TryHackMe's own hosts sit behind Cloudflare, so Shodan sees Cloudflare edges instead. Filters like `hostname:` (free account required) or searching the resolved IPs give precise results. The same host also advertises **TLSv1 and TLSv1.1**, deprecated protocol versions that would be a reportable finding in a real assessment.

For the product questions, searching `product:Apache` / `product:nginx` and reading the **Top Countries** and **Top Ports** panels on the left gives global statistics. Ports 80, 443, and 8080 dominate; alternate ports like 8080 are always worth a closer look because they often host dev services or admin panels.

[Censys](https://search.censys.io) offers similar host and certificate data and is useful for cross-referencing.

## Defender Perspective

- Set Shodan/Censys alerts for your own IP ranges and domains to catch rogue servers and forgotten test machines.
- Watch CT logs for unexpected certificates issued for your domains.
- Monitor DNS for unexpected changes (new MX records, odd TXT entries) and for **dangling records** pointing at decommissioned services, which carry subdomain takeover risk.
- Keep WHOIS privacy enabled and limit what job postings and public repos reveal about the tech stack.

## Command Quick Reference

| Purpose | Command |
|---|---|
| WHOIS record | `whois tryhackme.com` |
| RDAP record (JSON) | `curl -s https://rdap.verisign.com/com/v1/domain/tryhackme.com \| jq .` |
| A records (legacy) | `nslookup -type=A tryhackme.com` |
| MX records via a specific resolver (legacy) | `nslookup -type=MX tryhackme.com 1.1.1.1` |
| TXT records (legacy) | `nslookup -type=TXT tryhackme.com` |
| A records (recommended) | `dig tryhackme.com A` |
| MX records via a specific resolver (recommended) | `dig @1.1.1.1 tryhackme.com MX` |
| TXT records (recommended) | `dig tryhackme.com TXT` |
| Answer only | `dig tryhackme.com A +short` |
| Subdomains from CT logs | Search `%.tryhackme.com` on crt.sh |
| Subdomains from multiple passive sources | `subfinder -d tryhackme.com` |

## Key Takeaways

1. **Passive means no packets to the target.** Public resolvers, registries, CT logs, and Shodan's index are all third parties.
2. **WHOIS is mostly redacted now**, but dates, registrar, and name servers still carry value. RDAP is the modern, script-friendly replacement.
3. **`dig` over `nslookup`**, and specify a private resolver to keep your own queries out of ISP logs.
4. **CT logs beat everything** for passive subdomain discovery.
5. **Filters matter in Shodan.** Unfiltered searches match banner text and return unrelated hosts.
6. **Recon data goes stale.** IPs rotate and subdomains come and go, so record when the data was collected.
7. **Passive still needs scope.** Every finding here belongs to TryHackMe and is only observed, never tested. Anything active requires authorisation.

## References

- TryHackMe: Passive Reconnaissance (Jr Penetration Tester path, Network Reconnaissance module)
- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912)
- [ICANN Lookup (RDAP)](https://lookup.icann.org/)
- [crt.sh Certificate Search](https://crt.sh)
- [DNSDumpster](https://dnsdumpster.com)
- [Shodan Search Query Fundamentals](https://help.shodan.io/the-basics/search-query-fundamentals)
