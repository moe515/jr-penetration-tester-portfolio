# Protocols and Servers 2

## Room Summary

The first [Protocols and Servers](./Protocols-and-Servers.md) room showed that Telnet, HTTP, FTP, SMTP, POP3, and IMAP send everything in cleartext. This room looks at what an attacker does with that: **sniffing**, **man-in-the-middle (MITM)**, and **password attacks**, and how TLS, SSH, and modern authentication defend against them.

> These are my notes written in my own words. All terminal output and screenshots are from my own machine, connected to the TryHackMe network over OpenVPN. Direct room answers are redacted. The `frank` and `mark` credentials are lab credentials published in the room itself.

![Room overview](./images/protocols-and-servers-2/01-room-overview.png)

## Objectives

- Map each attack to the security property it breaks (CIA vs DAD).
- Capture cleartext credentials with `tcpdump` and Wireshark.
- Understand how MITM positioning works and how HTTPS defences stop it.
- Understand TLS: versions, the handshake, certificates, and implicit TLS vs STARTTLS.
- Use SSH and SCP for secure remote access and file transfer.
- Run a dictionary attack against IMAP with Hydra and interpret the results correctly.

## 1. CIA vs DAD

| Protected (CIA) | Attacked (DAD) | Attack in this room |
|---|---|---|
| Confidentiality | Disclosure | Sniffing |
| Integrity | Alteration | MITM |
| Availability | Destruction | DoS (out of scope here) |

A successful password attack also leads to disclosure. Different organisations weight these differently: an intelligence agency cares most about confidentiality, a bank about integrity, a trading platform about availability.

## 2. Sniffing Attack

A packet capture tool reads everything crossing the network path. If the protocol is unencrypted, credentials and message contents are readable.

**Where sniffing still works today:** internal corporate networks, legacy systems, misconfigured services where TLS exists but is not enforced, IoT devices, wireless networks, and any traffic an attacker has already redirected with a MITM.

| Tool | Notes |
|---|---|
| `tcpdump` | CLI capture, available on almost every Linux system |
| Wireshark | GUI with deep protocol dissection |
| `tshark` | Wireshark's CLI version |

Capturing requires elevated privileges (`sudo`). The room's example captured a POP3 login:

```bash
sudo tcpdump port 110 -A     # -A prints the payload as ASCII
```

The `USER` and `PASS` lines appear in plain text. In Wireshark, the display filter `pop` shows the same exchange.

**Useful filters:**

```bash
sudo tcpdump port 23                  # Telnet only
sudo tcpdump host 10.10.38.140        # traffic to/from one host
sudo tcpdump -w capture.pcap          # save for later analysis
tcpdump -r capture.pcap               # read a saved capture
```

**Mitigation:** encrypt with TLS (HTTPS, FTPS, SMTPS, POP3S, IMAPS) or SSH. Supporting controls: network segmentation, 802.1X port authentication, switch port security, and monitoring for ARP spoofing.

## 3. Man-in-the-Middle (MITM)

The victim believes it is talking to the real server but every message passes through the attacker, who can read and change it. The room's example: a request to transfer $20 is changed to $2000 in transit, and both sides see `OK`. MITM works whenever the two parties do not verify **authenticity** and **integrity**.

**How attackers get in the middle:**

| Technique | How it works |
|---|---|
| ARP spoofing | Forged ARP replies map the gateway's IP to the attacker's MAC (local network) |
| DNS spoofing | Fake DNS answers send the victim to an attacker server |
| Rogue access point | A Wi-Fi network named like a real one (e.g. `Airport_WiFi_Free`) |
| BGP hijacking | False route announcements redirect traffic at internet scale |

**Tools:** Bettercap (modern, actively maintained), Ettercap (older), mitmproxy (interactive HTTPS proxy), and **Responder**, which answers Windows LLMNR / NBT-NS broadcast lookups and captures authentication attempts. Responder is a standard tool in internal Active Directory assessments.

**Attacks on encrypted traffic:**

- **SSL stripping:** the attacker talks HTTPS to the server and plain HTTP to the victim.
- **Fake certificates:** works only if the victim clicks through the browser warning.
- **Compromised or rogue CA:** a trusted CA under attacker control can issue valid certificates for any domain.

**Modern defences:** HTTPS by default, **HSTS** (and the HSTS preload list) against SSL stripping, **Certificate Transparency** logs, **certificate pinning** in apps, and **DANE** (certificate data published in DNSSEC-signed DNS records).

## 4. TLS

| Version | Status |
|---|---|
| SSL 2.0 / 3.0 | Broken, never use |
| TLS 1.0 / 1.1 | Deprecated in 2021 |
| TLS 1.2 | Still common, secure when configured well |
| TLS 1.3 | Current standard |

**Ports before and after TLS:**

| Protocol | Port | With TLS | Port |
|---|---|---|---|
| HTTP | 80 | HTTPS | 443 |
| FTP | 21 | FTPS | 990 |
| SMTP | 25 | SMTPS | 465 |
| POP3 | 110 | POP3S | 995 |
| IMAP | 143 | IMAPS | 993 |

DNS can be encrypted too: **DoT** (DNS over TLS, port 853) and **DoH** (DNS over HTTPS, port 443).

**Implicit TLS vs STARTTLS:**

| Method | Behaviour |
|---|---|
| Implicit TLS | Dedicated port, encrypted from the first byte |
| STARTTLS | Starts in cleartext on the standard port, then upgrades after the `STARTTLS` command |

STARTTLS is vulnerable to **downgrade attacks**: a MITM can strip the `STARTTLS` command so the session stays in cleartext. Implicit TLS avoids this.

**HTTPS adds one step** between the TCP connection and the HTTP requests: the TLS handshake.

| Handshake step | What happens |
|---|---|
| ClientHello | Client offers TLS versions, cipher suites, and a random value |
| ServerHello | Server picks the parameters and sends its certificate |
| Key exchange | Both sides derive a shared secret |
| Finished | Handshake verified; everything after is encrypted |

TLS 1.3 improvements: a 1-RTT handshake, **forward secrecy** by default (a later key compromise cannot decrypt recorded sessions), no weak cipher suites, and an encrypted handshake.

**Certificates:** the key fields are *Issued To*, *Issued By* (the CA), and the *validity period*. Let's Encrypt (free certificates) pushed HTTPS adoption past 95% of web traffic, short-lived certificates limit damage from key theft, and **ACME** (e.g. Certbot) automates renewal.

**Testing TLS configurations:**

```bash
testssl.sh target.com
nmap --script ssl-enum-ciphers -p 443 target.com
```

Other options: `sslyze` and SSL Labs (for public sites). Common findings: TLS 1.0/1.1 still enabled, weak ciphers, no forward secrecy, and certificate problems.

## 5. SSH and SCP (TCP 22)

SSH replaced Telnet for remote administration. I logged in as `mark` and checked the kernel release, one of the first commands to run on any Linux host because old kernels can mean privilege escalation exploits. I then downloaded a file with `scp`.

![SSH login, uname -r, and scp download (answers redacted)](./images/protocols-and-servers-2/02-ssh-scp-redacted.png)

What I read from my output:

- **Host key prompt:** on the first connection SSH shows the server's `ED25519` fingerprint and stores it in `known_hosts`. If that fingerprint ever changes, SSH warns loudly, which is exactly the protection against MITM from section 3.
- **`connection is not using a post-quantum key exchange algorithm`:** my newer OpenSSH client warning that the old server cannot do post-quantum key exchange, so recorded traffic could be decrypted in the future ("store now, decrypt later"). Not a problem for the lab, but a valid observation on a real assessment.
- **The login banner** leaked the OS (Ubuntu 20.04.6 LTS), kernel, and IP. `ls` showed `book.txt`, `document.txt`, and `Maildir`.

**Mistakes I made with `scp`:**

1. `scp document.txt mark@IP:/home/mark` failed with `No such file or directory`. This syntax **uploads** a local file, and `document.txt` only existed on the server. I had the direction reversed.
2. `scp mark@IP:/home/mark/book.txt` printed the usage message because I gave a source but no destination.

The rule is always `scp SOURCE DESTINATION`:

```bash
scp mark@10.66.178.96:/home/mark/book.txt .     # download into the current folder
scp file.txt mark@10.66.178.96:/home/mark/      # upload
```

## 6. Password Attacks

**Authentication factors:** something you **know** (password, PIN), something you **have** (phone, security key), something you **are** (fingerprint, face). This room targets the first.

| Attack | Description |
|---|---|
| Password guessing | Guesses based on knowledge of the target (pets, birthdays, teams) |
| Dictionary attack | Words from a wordlist |
| Brute force | Every possible combination; impractical against long passwords |
| Credential stuffing | Leaked username/password pairs tried on other services |
| Password spraying | A few common passwords against many accounts, avoiding lockouts |
| Hybrid | Wordlist entries with patterns (`Summer2024`, `P@ssw0rd`) |

**Wordlists:** `rockyou.txt` (`/usr/share/wordlists/`), SecLists (`/usr/share/seclists/`), CrackStation, and breach compilations. A wordlist tailored to the target usually beats a generic one.

### Hydra against IMAP

```bash
hydra -l lazie -P /usr/share/wordlists/rockyou.txt 10.64.156.37 imap
```

| Option | Meaning |
|---|---|
| `-l` / `-L` | Single username / file of usernames |
| `-p` / `-P` | Single password / file of passwords |
| `-s PORT` | Non-default port |
| `-t n` | Parallel connections (default 16) |
| `-f` | Stop after the first valid credential |
| `-V` | Show every attempt |
| `-w n` | Wait time between connections |

![Hydra against IMAP (answer redacted)](./images/protocols-and-servers-2/04-hydra-imap-redacted.png)

What I read from my output:

- **First run failed:** `all children were disabled due too many connection errors`. The lab machine had restarted with a new IP and I was still attacking the old one. A connection error on the first step means: check the target IP first.
- **"16 valid passwords found"** on the second run. Only one is real; the other 15 are **false positives**. The count matches `max 16 tasks per 1 server` exactly, and the reported passwords are consecutive entries near the top of `rockyou.txt`. When the server accepted the correct password, the 16 parallel connections' responses were mixed up and Hydra counted all of them. The real password is the last one in that run.
- **How to avoid it:** fewer threads and stop on success:

  ```bash
  hydra -l lazie -P /usr/share/wordlists/rockyou.txt 10.64.156.37 imap -t 4 -f
  ```

- **Always verify manually** before reporting a credential, for example over IMAP: `telnet IP 143` then `a LOGIN lazie <password>`, and look for `a OK`.

**Other tools:** Medusa, Ncrack, **CrackMapExec / NetExec** (password spraying across SMB, WinRM, LDAP in Active Directory), Burp Suite Intruder (web login forms), and Hashcat / John the Ripper for offline hash cracking.

### Telnet: exiting a stuck session

While re-testing the POP3 login over telnet, the session did not close and `Ctrl+C` only printed `^C` characters.

![Stuck telnet session](./images/protocols-and-servers-2/03-telnet-escape.png)

Telnet passes `Ctrl+C` to the remote side. The way out is the escape character the client announces on connect (`Escape character is '^]'`): press `Ctrl+]`, then type `quit` at the `telnet>` prompt.

## Defender Perspective

- Use TLS 1.2 or 1.3 with strong cipher suites on every service; prefer implicit TLS over STARTTLS.
- Disable cleartext protocols (Telnet, FTP, HTTP) or isolate them on restricted networks.
- SSH: key-based authentication with password login disabled.
- Password policy per NIST SP 800-63B: favour length, block breached passwords, no forced periodic changes.
- Account lockout or rate limiting on every authentication endpoint, plus MFA on sensitive systems. Move toward passwordless (passkeys, hardware keys) where possible.
- HSTS on web applications, correct certificate validation in clients, and network segmentation to limit sniffing.
- Logging and monitoring for authentication anomalies (spraying patterns, impossible travel).

## Protocol Reference

![Protocol and port reference from the room summary](./images/protocols-and-servers-2/05-protocol-reference.png)

## Key Takeaways

1. **Sniffing breaks confidentiality, MITM breaks integrity.** Encryption plus authentication (TLS with valid certificates) defends against both.
2. **STARTTLS can be downgraded**; implicit TLS cannot.
3. **SSH host key fingerprints are MITM protection**, so a changed fingerprint is a warning, not an annoyance.
4. **`scp` is always source then destination.**
5. **Hydra results must be verified.** Parallel connections can produce false positives; use `-t` and `-f`, then confirm by hand.
6. **Encryption does not fix weak passwords.** Lockouts, rate limiting, MFA, and breached-password checks do.

## References

- TryHackMe: Protocols and Servers 2 (Jr Penetration Tester path, Network Reconnaissance module)
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 6797: HTTP Strict Transport Security](https://www.rfc-editor.org/rfc/rfc6797)
- [RFC 8314: Cleartext Considered Obsolete (Implicit TLS for email)](https://www.rfc-editor.org/rfc/rfc8314)
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [THC Hydra](https://github.com/vanhauser-thc/thc-hydra)
