# Content Discovery

## Room Summary

The second room of the Web Application Security Fundamentals module. **Content discovery** is the process of finding content on a web server that was not meant to be public or is not linked anywhere obvious: staff portals, old versions of the site, backup files, log files, admin panels, and configuration files.

The room covers the three main approaches and shows how they feed each other:

- **Manual:** files every web server exposes by convention, HTTP headers, and framework fingerprinting.
- **OSINT:** information the target has already published somewhere else (search engines, archives, code repositories, cloud storage).
- **Automated:** brute-forcing directories, subdomains, and virtual hosts with Gobuster and a wordlist.

The target is again "Acme IT Support", the same helpdesk site used in [Walking An Application](./Walking-An-Application.md).

> These are my notes written in my own words. All screenshots are from my own machine (Kali on WSL, Firefox, connected to the TryHackMe network over OpenVPN) rather than the AttackBox, which changed a few commands; those differences are noted below. Flags are redacted.

![Room overview](./images/content-discovery/01-room-overview.png)

## Objectives

- Discover hidden content manually using `robots.txt`, `sitemap.xml`, favicons, HTTP headers, and framework analysis.
- Use OSINT sources: Google dorking, Wappalyzer, the Wayback Machine, GitHub, and S3 bucket enumeration.
- Use Gobuster to brute-force directories, subdomains, and virtual hosts.
- Apply a structured content discovery methodology in a penetration test.

## 1. Manual Discovery: Common Files

### robots.txt

`robots.txt` tells search engine crawlers which pages they may index. Site owners often list sensitive paths here so they do not show up in search results, which hands a tester a ready-made list of interesting locations.

![robots.txt on the target](./images/content-discovery/02-robots-txt.png)

```
User-agent: *
Allow: /
Disallow: /staff-portal
```

| Line | Meaning |
|---|---|
| `User-agent: *` | Rules apply to every crawler |
| `Allow: /` | The whole site may be crawled... |
| `Disallow: /staff-portal` | ...except this path |

**Key point:** `robots.txt` is a polite request to bots, not a security control. A disallowed path is still reachable by anyone who types it into the browser.

### sitemap.xml

The opposite of `robots.txt`: a list of pages the owner **wants** indexed. Sitemaps are often generated once and forgotten, so they can include staging pages, old content, or URLs that are not linked from the live site.

![sitemap.xml on the target](./images/content-discovery/03-sitemap-xml.png)

What the sitemap revealed:

| Path | Why it matters |
|---|---|
| `/news`, `/contact` | Normal public pages |
| `/news/article?id=1`, `2`, `3` | A user-controlled `id` **parameter**, which is an input point worth testing later (IDOR, SQLi) |
| `/customers/login` | Authentication endpoint |
| `/s3cr3t-area` | A page not linked anywhere on the site |

## 2. Manual Discovery: Headers and Framework Stack

### HTTP Headers

Every server response includes headers that the browser does not display. Headers such as `Server` and `X-Powered-By` often reveal the web server, the OS, and the framework. `curl -v` prints the full request and response, including headers:

```bash
curl http://MACHINE_IP -v
```

![Response headers from curl (flag redacted)](./images/content-discovery/04-curl-headers-redacted.png)

| Header | Value | What it tells me |
|---|---|---|
| `Server` | `nginx/1.18.0 (Ubuntu)` | Web server, exact version, and OS |
| `X-Powered-By` | `THM-Framework` | The framework the app is built on |
| `X-FLAG` | *(redacted)* | A custom header: developers sometimes leave debug values here |

Lines starting with `>` are what I sent; lines starting with `<` are what the server returned. The HTML body also contained the same developer comment and footer seen in the previous room (`/new-home-beta`, `/secret-page`, and `THM Framework v1.2`).

### Framework Stack

Once the framework is known, the next step is reading the **vendor's own documentation**, which often describes default paths, admin panels, and default credentials.

The footer comment in the page source links to the framework's website:

![THM Web Framework website](./images/content-discovery/05-framework-site.png)

Two things stood out:

1. The site advertises **Current Version 1.3**, while Acme runs **1.2**. An outdated version means the changelog is worth reading for fixed vulnerabilities that may still be present on the target.
2. The Documentation page states where the admin portal lives and what the default login is:

![Framework documentation](./images/content-discovery/06-framework-documentation.png)

Visiting `/thm-framework-login` on the Acme site:

![Admin portal on the target](./images/content-discovery/07-admin-portal-login.png)

![Logging in with the documented defaults](./images/content-discovery/08-default-credentials.png)

The default `admin` / `admin` credentials had never been changed, which gave access to the admin portal and the flag.

**Lesson learned:** a framework name in a header or a comment is enough to go from zero to admin access, without any exploit. Public documentation is part of the attack surface.

## 3. OSINT: Search Engines and Web Tools

### Google Dorking

Google's advanced operators filter results to surface content that was indexed by accident.

| Operator | Example | Returns |
|---|---|---|
| `site:` | `site:tryhackme.com` | Results from one domain only |
| `inurl:` | `inurl:admin` | Pages with the word in the URL |
| `filetype:` | `filetype:pdf` | A specific file type |
| `intitle:` | `intitle:admin` | Pages with the word in the title |
| `intext:` | `intext:password` | Pages with the word in the body |
| `cache:` | `cache:tryhackme.com` | Google's cached copy (Google retired this operator in 2024; the Wayback Machine is the practical replacement) |

Operators can be combined, for example `site:tryhackme.com filetype:pdf` lists every indexed PDF on the domain.

### Wappalyzer

A browser extension and online tool that identifies the technologies behind a site: framework, CMS, web server, CDN, analytics, payment processor, and often **version numbers**. A version number is the starting point for searching known vulnerabilities (CVEs).

## 4. OSINT: Repositories and Archives

### Wayback Machine

[web.archive.org](https://web.archive.org/) has archived snapshots of websites going back to the late 1990s. Older snapshots can reveal pages that were removed from the live site but may still exist on the server: old login forms, forgotten API endpoints, or content that was published briefly.

![Wayback Machine](./images/content-discovery/09-wayback-machine.png)

### GitHub

Git tracks every change made to a file, so **deleting a secret in a new commit does not remove it from history**. Developers regularly commit API keys, credentials, configuration files, and `.env` files before realising a repo is public.

Method: search GitHub for the company name or domain, then review the **commit history**, not only the current files.

### S3 Buckets

Amazon S3 buckets follow the URL format:

```
https://{name}.s3.amazonaws.com
```

Permissions are set by the owner, and misconfigured public buckets are common. Bucket names usually follow predictable patterns, so a tester tries the company name with common suffixes:

```
{company}-assets
{company}-backup
{company}-www
{company}-dev
```

Bucket URLs also leak in page source and in GitHub repositories, which is a good example of how one OSINT source leads to the next.

## 5. Automated Discovery: Gobuster dir Mode

Manual work and OSINT only go so far. Automated discovery sends thousands of requests using a **wordlist** (a text file of common directory and file names) and reports which ones exist.

| Flag | Purpose |
|---|---|
| `-u` | Target URL (required) |
| `-w` | Wordlist path (required) |
| `-t` | Concurrent threads (default 10) |
| `-o` | Save results to a file |
| `-x` | File extensions to append, e.g. `-x .php,.txt,.bak` |
| `-s` | Only show certain status codes, e.g. `-s 200,301` |
| `-r` | Follow redirects |
| `-k` | Skip TLS certificate verification |
| `--delay` | Wait between requests (useful against rate limiting) |

**Kali vs AttackBox:** the room uses `/usr/share/wordlists/SecLists/`. On my Kali install SecLists lives at `/usr/share/wordlists/seclists/` (lowercase). If it is missing, `sudo apt install seclists` installs it.

```bash
gobuster dir -w /usr/share/wordlists/seclists/Discovery/Web-Content/common.txt -u http://MACHINE_IP
```

![Gobuster dir results](./images/content-discovery/10-gobuster-dir.png)

| Path | Status | Notes |
|---|---|---|
| `assets` | 301 | Redirect to `/assets/`, a directory (directory listing was enabled here in the previous room) |
| `contact` | 200 | Public page |
| `customers` | 302 | Redirects to `/customers/login`, so it is protected by authentication |
| `development.log` | 200 | **Log file exposed to the public** |
| `monthly` | 200 | Unlinked page |
| `news` | 200 | Public page |
| `private` | 301 | A directory called `private` that responds at all is worth a look |
| `robots.txt`, `sitemap.xml` | 200 | Already reviewed manually |

**Reading status codes:**

| Code | Meaning |
|---|---|
| `200` | Exists and returned content |
| `301` | Moved permanently, usually a directory (adds a trailing `/`) |
| `302` | Temporary redirect, often to a login page |
| `404` | Not found (hidden by Gobuster by default) |

**Tip:** the `Size` column matters. `development.log` (27 bytes) and `monthly` (28 bytes) are tiny, so they are quick wins to read with `curl`.

Gobuster v3.8.2 on Kali prints paths without the leading `/`, unlike the v3.6 output shown in the room. The results are the same.

## 6. Automated Discovery: Subdomains and Virtual Hosts

A company's main domain may be well patched while a forgotten subdomain is not, so both need enumerating.

| Concept | Resolved by | Example |
|---|---|---|
| **Subdomain** | DNS: its own record pointing to an IP | `blog.example.thm` |
| **Virtual host (vhost)** | The web server: several sites on one IP, chosen by the `Host:` header | `admin.acmeitsupport.thm` on the same IP as the main site |

Gobuster has a separate mode for each: `dns` and `vhost`.

### Preparing the Environment (Kali on WSL)

The room's instructions edit `/etc/resolv-dnsmasq`, which is specific to the AttackBox. On my own machine I did **not** change system DNS settings. Instead:

1. Added one line to the end of `/etc/hosts` so the lab domain resolves to the machine:

```
10.66.181.231 example.thm
```

![Edited /etc/hosts](./images/content-discovery/11-etc-hosts.png)

2. For `dns` mode, pointed Gobuster directly at the target's DNS server with `-r MACHINE_IP:53` instead of changing the system resolver.

WSL regenerates `/etc/hosts` automatically (see the comment at the top of the file), so the line is cleaned up on restart; otherwise it should be removed manually after the room, since the lab IP changes every time.

### dns Mode

```bash
gobuster dns -d example.thm -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt -r MACHINE_IP:53
```

| Flag | Purpose |
|---|---|
| `-d` / `--domain` | Target domain (required) |
| `-i` / `--show-ips` | Show the IPs subdomains resolve to |
| `-r` / `--resolver` | Use a specific DNS server |
| `--wildcard` | Continue even if wildcard DNS is detected |

### vhost Mode

`vhost` mode does not use DNS at all. It sends HTTP requests to the target IP and changes the `Host:` header for every word in the list.

```bash
gobuster vhost -u "http://MACHINE_IP" --domain acmeitsupport.thm \
  -w /home/kali/Seclists/Discovery/DNS/subdomains-top1million-5000.txt \
  --append-domain --exclude-length 250-320
```

| Flag | Purpose |
|---|---|
| `--domain` | Base domain to append to each word |
| `--append-domain` | Test `word.acmeitsupport.thm` instead of just `word` |
| `--exclude-length` | Hide responses of a given size (the default "not found" page) to remove false positives |

![Gobuster vhost results](./images/content-discovery/12-gobuster-vhost.png)

My first run used `example.thm`, as in the room's example, and returned nothing. Re-running against the company's own domain, `acmeitsupport.thm`, found three virtual hosts responding with `200`:

| Virtual host | Size |
|---|---|
| `blog.acmeitsupport.thm` | 58 |
| `admin.acmeitsupport.thm` | 66 |
| `shop.acmeitsupport.thm` | 58 |

**Lesson learned:** an empty result is information too, but it is also a reason to check the input. The domain you enumerate has to be the one the target actually uses.

Virtual hosts that are not in DNS can still be visited by sending the header manually:

```bash
curl -H "Host: admin.acmeitsupport.thm" http://MACHINE_IP
```

## Findings Summary

Written as if reporting to Acme IT Support:

| # | Finding | Location | Severity (my estimate) |
|---|---|---|---|
| 1 | Sensitive paths disclosed in `robots.txt` | `/robots.txt` | Info |
| 2 | Unlinked pages disclosed in `sitemap.xml` | `/sitemap.xml` | Low |
| 3 | Web server and framework version disclosure | `Server`, `X-Powered-By` headers | Low |
| 4 | Debug value left in a custom response header | `X-FLAG` header | Low |
| 5 | Outdated framework (THM Framework 1.2, current 1.3) | Whole application | Medium |
| 6 | Default admin credentials (`admin`/`admin`) | `/thm-framework-login` | Critical |
| 7 | Application log file publicly readable | `/development.log` | Medium |
| 8 | Additional virtual hosts reachable, including an admin host | `admin.acmeitsupport.thm` and others | Medium (needs further testing) |

## Defender Perspective

- Never rely on `robots.txt` to hide anything. Protect sensitive paths with authentication, and keep them out of `robots.txt` entirely.
- Generate `sitemap.xml` from the live site and review it before publishing.
- Remove `X-Powered-By` and custom debug headers; set `server_tokens off;` in nginx.
- Patch frameworks and follow vendor changelogs.
- Change every default credential before deployment; restrict admin portals by IP or VPN.
- Keep log files outside the web root.
- Inventory every virtual host and subdomain, and decommission ones that are not in use.
- Scan your own GitHub history for secrets (e.g. gitleaks, trufflehog) and rotate anything that was ever committed.
- Audit S3 bucket policies and enable "Block Public Access".

## Methodology Checklist

What I will run against every web target from now on, before moving to exploitation:

1. `robots.txt`, `sitemap.xml`, `favicon.ico`
2. `curl -v` for response headers
3. Page source: comments, links, framework and version strings
4. Framework docs and changelog for default paths, default credentials, and fixed bugs
5. Wappalyzer for the tech stack and versions
6. Google dorks (`site:`, `filetype:`, `inurl:`)
7. Wayback Machine for removed pages
8. GitHub search and commit history for leaked secrets
9. S3 bucket name guessing
10. `gobuster dir` (then again with `-x` for extensions)
11. `gobuster dns` and `gobuster vhost`
12. Manually open every interesting result and record it

## Quick Reference

| Purpose | Command |
|---|---|
| Show headers | `curl -v http://MACHINE_IP` |
| Directory brute force | `gobuster dir -u http://MACHINE_IP -w <wordlist>` |
| With extensions | `gobuster dir -u http://MACHINE_IP -w <wordlist> -x .php,.txt,.bak` |
| Subdomains | `gobuster dns -d <domain> -w <wordlist> -r MACHINE_IP:53` |
| Virtual hosts | `gobuster vhost -u http://MACHINE_IP --domain <domain> -w <wordlist> --append-domain` |
| Visit a vhost | `curl -H "Host: <vhost>" http://MACHINE_IP` |
| Map a lab domain | `echo "MACHINE_IP <domain>" \| sudo tee -a /etc/hosts` |
| Install SecLists | `sudo apt install seclists` |

## Key Takeaways

1. **Start with the free wins.** `robots.txt` and `sitemap.xml` take seconds and often point straight at sensitive paths.
2. **Headers talk.** One `curl -v` revealed the web server, OS, and framework.
3. **Documentation is attack surface.** The vendor's own docs gave the admin path and the default password.
4. **OSINT sources chain together.** GitHub can leak a bucket name, the Wayback Machine can leak an old endpoint.
5. **Wordlists find what nobody linked.** Gobuster found a public log file and directories missing from the sitemap.
6. **Enumerate the right domain.** The vhost scan only worked once I used the company's real domain.

## References

- TryHackMe: Content Discovery (Jr Penetration Tester path, Web Application Security Fundamentals module)
- [OWASP WSTG: Review Webserver Metafiles for Information Leakage](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/03-Review_Webserver_Metafiles_for_Information_Leakage)
- [OWASP WSTG: Fingerprint Web Application Framework](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/08-Fingerprint_Web_Application_Framework)
- [OWASP WSTG: Enumerate Applications on Webserver](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/04-Enumerate_Applications_on_Webserver)
- [Gobuster](https://github.com/OJ/gobuster)
- [SecLists](https://github.com/danielmiessler/SecLists)
- [Wayback Machine](https://web.archive.org/)
