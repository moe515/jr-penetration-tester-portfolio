# Active Reconnaissance

## Room Summary

The second room of the Network Reconnaissance module. Where passive recon only reads public sources, active recon talks to the target directly: loading its web pages, pinging it, tracing the route to it, and connecting to its ports. The room covers five basic tools: the web browser with Developer Tools, `ping`, `traceroute`/`mtr`, `telnet`, and `netcat`.

The core lesson: these simple tools, used in the right order, already build a clear picture of a target (is it alive, what OS, how far away, which services and versions) before any advanced scanner like Nmap is involved. The trade-off is that every probe leaves traces in logs, IDS alerts, and WAF events.

> These are my notes written in my own words. All terminal output and screenshots are from my own machine (Kali on WSL, connected to the TryHackMe network over OpenVPN) and browser. Flags are redacted.

![Room overview](./images/active-reconnaissance/01-room-overview.png)

## Objectives

- Use a web browser and its Developer Tools to inspect headers, JavaScript sources, storage, and certificates.
- Use `ping` to test reachability and infer the operating system from TTL values.
- Use `traceroute` and `mtr` to map the network path and intermediate hops.
- Use `telnet` for legacy banner grabbing and understand why modern tools are preferred.
- Use `netcat` (`nc`) for banner grabbing, simple port probing, and client-server communication.

## Passive vs Active, and the Rules

| | Passive | Active |
|---|---|---|
| **Traffic to target** | None | Packets, connections, service probes |
| **Leaves traces** | No | Yes: log entries, IDS alerts, WAF blocks, honeypot triggers |
| **Example tools** | WHOIS, DNS via public resolvers, crt.sh, Shodan | Browser, ping, traceroute, telnet, netcat |

**Critical rule:** active recon is only performed with explicit, signed authorisation (a pentest contract or a bug bounty scope). Unauthorised probing is illegal in most jurisdictions.

Modern environments make active recon noisier than ever: CDNs and WAFs (Cloudflare, Akamai), zero-trust models, ICMPv4 filtering, and SIEM/EDR detection. From the red team side, the goal is to blend in with normal traffic (realistic User-Agent strings, slow timing). From the blue team side, the same probes show up in access logs, firewall logs, WAF events, and IDS alerts.

## 1. Web Browser and Developer Tools

A browser is the quietest active recon tool: its traffic looks the same as thousands of legitimate visitors.

**Transport basics:** HTTP uses TCP 80, HTTPS uses TCP 443, and HTTP/3 runs over QUIC on **UDP 443** (shown as `h3` in the Network tab's Protocol column). Services on non-standard ports are reached by adding the port to the URL, e.g. `https://target.com:8443`.

Open DevTools with `Ctrl+Shift+I` (Linux/Windows) or `Option+Command+I` (macOS).

| Tab | Recon value |
|---|---|
| **Network** | Request and response headers such as `Server`, `X-Powered-By`, and `Content-Security-Policy` reveal the tech stack |
| **Console** | Run JavaScript in the page context and read errors |
| **Sources** | Client-side JS often holds hard-coded API endpoints, directory structures, internal service names, and developer comments |
| **Application / Storage** | Cookies, Local Storage, Session Storage; sometimes session tokens or API keys are exposed |
| **Security** | Certificate issuer, validity, and Subject Alternative Names (SANs), which can reveal extra subdomains |

Useful extensions: **FoxyProxy** (switch between proxies like Burp Suite, ZAP, SOCKS), **User-Agent Switcher and Manager** (appear as a mobile device or another browser), and **Wappalyzer** (identifies CMS, web server, JS frameworks, CDN, analytics). BuiltWith, WhatRuns, and Library Detector are alternatives.

For the exercise, I explored a quiz-style web page with DevTools. The Performance panel listed every element I interacted with (`div#answer_1_alice`, `div#answer_3_bob`, ...), which exposed the page's structure, and the flag was rendered in the page itself:

![DevTools on the exercise page (flag redacted)](./images/active-reconnaissance/02-devtools-redacted.png)

**Lesson learned:** reading the page's JavaScript in the **Sources** tab is the faster route for this kind of question. Questions and answers are usually defined in the client-side code as an array or JSON, so everything can be counted at once. Anything sent to the browser can be read by the visitor.

## 2. ping

`ping` sends an **ICMP Echo Request (type 8)** and waits for an **ICMP Echo Reply (type 0)**.

```bash
ping -c 5 10.66.178.26        # Linux/macOS: send 5 packets
ping -n 5 10.66.178.26        # Windows equivalent
ping -4 -c 5 10.66.178.26     # force IPv4
ping -6 -c 5 MACHINE_IPV6     # force IPv6 (or ping6)
```

Without `-c`, Linux `ping` runs until stopped with `Ctrl+C`. The `-s` option sets the size of the data carried by the echo request.

![ping against the target and tryhackme.com](./images/active-reconnaissance/03-ping.png)

What I read from my own output:

- **`56(84) bytes of data`** is the packet anatomy: 56 bytes of data + **8 bytes ICMP header** + 20 bytes IP header = 84.
- **0% packet loss** and ~13-40 ms RTT: the target is alive and reachable through the VPN.
- **`ttl=62` from the target.** Linux/macOS start at TTL 64 and Windows at 128. 62 is closest to 64, so the target is most likely **Linux**, sitting **2 hops** away. A lower TTL means hops in between, not a different OS.
- **`ttl=247` from tryhackme.com** points to a starting value of 255, typical of network devices and some CDN edges, so TTL-based OS guessing is a hint, not proof.

When `ping` gets no reply, it does **not** mean the host is down: Windows Firewall blocks ICMP echo by default, and cloud providers (AWS, Azure, GCP) and CDNs often filter it.

| Result | Most likely meaning | Next step |
|---|---|---|
| Fast replies, no loss | Host is up and allows ICMP | Move to port probing |
| `Destination Host Unreachable` | Host is down or no route | Check the host is powered on |
| 100% loss, no error | ICMP is filtered | Try TCP/UDP discovery with Nmap |
| High latency or heavy loss | Congestion, distance, or filtering | Investigate the path with `traceroute` |

## 3. traceroute and mtr

`traceroute` reveals the routers (hops) between you and the target by exploiting the **TTL** field. It sends probes with TTL 1, 2, 3, and so on; each router that decrements the TTL to 0 drops the packet and returns an **ICMP Time-to-Live Exceeded** message, revealing its IP. Each TTL is probed three times, so a line can show three times and sometimes three different IPs (load balancing).

```bash
traceroute 10.66.178.26        # Linux/macOS (UDP probes by default)
tracert 10.66.178.26           # Windows
traceroute -T 10.66.178.26     # TCP probes, useful when UDP is filtered
traceroute -I 10.66.178.26     # ICMP probes
traceroute -6 MACHINE_IPV6     # IPv6 (or traceroute6)
mtr 10.66.178.26               # live traceroute + ping statistics per hop
```

Routes are not fixed: dynamic routing (BGP, OSPF), load balancing, and anycast mean two consecutive runs can take different paths. In the room's two example runs, the same domain was 14 hops away in one and 26 in the other.

![traceroute to the target and to tryhackme.com](./images/active-reconnaissance/04-traceroute-redacted.png)

| Hop | Address | Meaning |
|---|---|---|
| 1 | `192.168.128.1` | TryHackMe VPN gateway |
| 2 | `* * *` | Router that does not return Time Exceeded messages |
| 3 | `10.66.178.26` | The target |

This confirms the `ping` result from a different angle: 2 routers in between, and 64 - 2 = the observed TTL of 62.

The trace to `tryhackme.com` went `* * *` from hop 5 all the way to 30. The default UDP probes were most likely filtered on the way, which is exactly the case where `-T` (TCP) or `-I` (ICMP) mode should be tried.

![mtr against the target](./images/active-reconnaissance/05-mtr.png)

`mtr` made the silent hop clearer: hop 2 shows `???` with **100% loss**, while the target itself has **0% loss**. Loss at an intermediate hop with a healthy destination means the router is forwarding traffic fine and only refusing to answer probes aimed at itself, so it is not a real problem.

## 4. telnet (Legacy Banner Grabbing)

TELNET (1969, default **TCP 23**) sends everything in **cleartext**, including usernames and passwords, which is why SSH replaced it. The client is still useful for recon because it can open a TCP connection to **any** port and show what the service sends back: **banner grabbing**.

```bash
telnet 10.66.178.26 80
GET / HTTP/1.1
host: telnet
# then press Enter twice
```

![telnet banner grab on port 80, plus HTTPS attempts](./images/active-reconnaissance/06-telnet-banner.png)

What I got from a single request:

- **`HTTP/1.1 408 Request Timeout`**: I was too slow and sent only the request line. HTTP/1.1 requires a `Host` header followed by an empty line, so the server gave up waiting. The useful part: **even the error page leaked the banner**.
- **`Server: Apache/2.4.61 (Debian)`**: web server, version, and OS (consistent with the TTL-based Linux guess).
- **`ip-10-66-178-26.ec2.internal`** in the error page footer: an internal hostname that shows the host runs on **AWS EC2**.
- **`curl --head https://...` and `openssl s_client` failed with "Connection refused" (errno 111)**: port 443 is closed, so there is no HTTPS service on this host. (My `openssl` command also had a typo, port `44` instead of `443`.)

Versions found this way are cross-referenced against vulnerability databases such as **CVE** and **Exploit-DB**. The same method works for any TCP service: FTP (21) sends its banner immediately on connect, while SMTP/POP3 need protocol-specific commands.

telnet cannot speak TLS. For encrypted services, use:

```bash
curl --head https://10.66.178.26
openssl s_client -connect 10.66.178.26:443
ncat --ssl 10.66.178.26 443
```

## 5. netcat (nc)

Netcat supports TCP and UDP and works as both a **client** (connect to a port) and a **server** (listen on a port). That makes it useful for banner grabbing, port probing, simple file transfer, and basic communication. The modern `ncat` from the Nmap project adds IPv6 and SSL support.

Task 6 used a different VM running an FTP service on port 21. Connecting with `nc` was enough; the FTP server sent its banner immediately without any input:

```bash
nc 10.65.168.95 21
```

![netcat listener and FTP banner grab](./images/active-reconnaissance/07-netcat-ftp-banner.png)

The banner `220 ... FTP server (Version 6.4/OpenBSD/Linux-ftpd-0.17) ready.` gives the reply code `220` (service ready), the software (`Linux-ftpd`, a port of the OpenBSD ftpd 6.4 code base) and its version, plus another `ec2.internal` hostname.

**Listening mode** (left pane above): one side listens and the other connects; anything typed on one side appears on the other.

```bash
nc -lvnp 1234                 # server
nc 10.66.178.26 1234          # client
```

| Option | Meaning |
|---|---|
| `-l` | Listen mode |
| `-p` | Port number (must come directly before the port) |
| `-n` | Numeric only, no DNS resolution |
| `-v` / `-vv` | Verbose / very verbose output |
| `-k` | Keep listening after the client disconnects |

Ports below 1024 require root to listen on. Use `-6` for IPv6, and `ncat --ssl` or `stunnel` when the traffic needs encryption. This exact listener pattern is the basis of catching a **reverse shell** later in the path.

## Recon Summary of the Lab Targets

Putting the five tools together produced a small recon picture without any scanner:

| Target | Finding | Tool |
|---|---|---|
| `10.66.178.26` | Alive, likely Linux (TTL 62) | `ping` |
| `10.66.178.26` | 2 hops away; hop 2 silently drops probes | `traceroute`, `mtr` |
| `10.66.178.26` | Apache 2.4.61 on Debian, port 80 | `telnet` |
| `10.66.178.26` | Port 443 closed, no HTTPS | `curl`, `openssl` |
| `10.66.178.26` | Hosted on AWS EC2 (internal hostname leak) | `telnet` |
| `10.65.168.95` | Linux-ftpd 0.17 on port 21 | `nc` |

## Defender Perspective

- Suppress or genericise version banners (`ServerTokens Prod` and `ServerSignature Off` in Apache), including on error pages.
- Do not leak internal hostnames in error pages or headers.
- Keep secrets, API keys, and internal endpoints out of client-side JavaScript and browser storage.
- Retire cleartext services such as Telnet and plain FTP in favour of SSH and SFTP.
- Alert on recon patterns: sweeps of ICMP or TTL-incrementing probes, rapid connections across ports, and unusual User-Agent strings.

## Command Quick Reference

| Purpose | Command |
|---|---|
| Ping, Linux/macOS | `ping -c 10 MACHINE_IP` |
| Ping, Windows | `ping -n 10 MACHINE_IP` |
| Ping over IPv6 | `ping -6 MACHINE_IPV6` or `ping6 MACHINE_IPV6` |
| Traceroute, Linux/macOS | `traceroute MACHINE_IP` |
| Traceroute, Windows | `tracert MACHINE_IP` |
| Traceroute with TCP / ICMP probes | `traceroute -T MACHINE_IP` / `traceroute -I MACHINE_IP` |
| Live path monitoring | `mtr MACHINE_IP` |
| Banner grab (legacy) | `telnet MACHINE_IP PORT` |
| Banner grab / client | `nc MACHINE_IP PORT` |
| Listener | `nc -lvnp PORT` |
| HTTP headers | `curl -I http://MACHINE_IP` |
| TLS service | `openssl s_client -connect MACHINE_IP:443` |
| DevTools | `Ctrl+Shift+I` (Linux/Windows), `Option+Command+I` (macOS) |

## Key Takeaways

1. **Active recon leaves footprints.** Only do it with written authorisation.
2. **Order matters:** `ping` to confirm the host is up, `traceroute` to understand the path, then `nc`/`curl` to identify services.
3. **TTL tells two stories:** the likely OS (64 vs 128) and the hop count. `ping` and `traceroute` confirmed each other here.
4. **No reply is not proof of a dead host.** ICMP and UDP are commonly filtered; switch probe types.
5. **Banners and error pages leak versions, OS, and hosting details.** Every version is a lead for CVE research.
6. **Anything sent to the browser is readable.** Check JS sources, storage, and certificates.
7. **Understanding these tools by hand** makes it clear what Nmap automates in the next rooms.

## References

- TryHackMe: Active Reconnaissance (Jr Penetration Tester path, Network Reconnaissance module)
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 854: Telnet Protocol Specification](https://www.rfc-editor.org/rfc/rfc854)
- [Ncat Reference Guide](https://nmap.org/ncat/guide/)
- [Apache ServerTokens Directive](https://httpd.apache.org/docs/2.4/mod/core.html#servertokens)
