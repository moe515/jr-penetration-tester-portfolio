# Protocols and Servers

## Room Summary

This room covers six classic protocols: Telnet, HTTP, FTP, SMTP, POP3, and IMAP. Instead of using a graphical client, I spoke to each server by hand using the `telnet` client, which shows what a GUI client sends under the hood.

The core lesson: every one of these protocols sends data in **cleartext** by default, including usernames and passwords. Anyone with access to the network path can read them. Each protocol has an encrypted alternative, but the cleartext versions still show up on legacy systems, internal networks, IoT devices, and misconfigured servers, which is why recognising them is a core pentesting skill.

> These are my notes written in my own words. All terminal output and screenshots are from my own machine (Kali on WSL, connected to the TryHackMe network over OpenVPN). Flags are redacted. The `frank` credentials are lab credentials published in the room itself.

![Room overview](./images/protocols-and-servers/01-room-overview.png)

## Objectives

- Understand how Telnet, HTTP, FTP, SMTP, POP3, and IMAP work at the protocol level.
- Use the `telnet` client to talk to any text-based TCP service manually.
- Read server responses (status codes, banners, capabilities) for recon value.
- Understand why cleartext authentication is a serious risk and what the secure alternatives are.

## 1. Telnet (TCP 23)

Telnet gives remote terminal access to another machine. Authentication is a simple username and password prompt, and **everything is sent unencrypted**. The room's Wireshark capture ("Follow TCP Stream") showed the password `D2xc9CgD` sitting in the stream in plain text.

SSH replaced it for remote administration, but Telnet still appears on old network devices (routers, switches), embedded/IoT devices, and internal networks. **Finding port 23 open during an assessment is a finding in itself.**

Even where the Telnet service is gone, the Telnet **client** stays useful: it opens a raw TCP connection to any port so you can type protocol commands yourself. That is how the rest of this room works. With no port given, `telnet` connects to **port 23**.

## 2. HTTP (TCP 80)

HTTP is how a browser requests pages, images, and files from a web server. HTTPS is the exact same protocol wrapped in TLS, so learning plain HTTP also explains what tools like Burp Suite show after decrypting HTTPS traffic.

Requesting a page by hand:

```bash
telnet 10.65.132.166 80
GET /index.html HTTP/1.1
host: telnet
# press Enter twice: the empty line ends the request
```

![HTTP over telnet: index.html and flag.thm (flag redacted)](./images/protocols-and-servers/02-http-telnet-redacted.png)

What I read from my output:

- **`HTTP/1.1 200 OK`**: both files exist.
- **`Server: nginx/1.18.0 (Ubuntu)`**: web server, version, and OS leaked in one header. Each of these is a lead for CVE research.
- **`Connection: keep-alive`**: the server kept the TCP connection open, so I sent the second request (`GET /flag.thm`) on the same connection without reconnecting.
- **`Content-Type`** changed from `text/html` (rendered by a browser) to `application/octet-stream` (a generic file a browser would download).
- **`Content-Length: 39`** matches the exact byte size of the flag file.

Common web servers: **Nginx**, **Apache**, **IIS** (Microsoft), plus LiteSpeed, Caddy, and Node.js. Version notes: HTTP/1.1 is text and can be typed by hand; HTTP/2 is binary; HTTP/3 runs over QUIC on UDP.

## 3. FTP (TCP 21)

FTP is built for file transfer, and it sends commands, credentials, and file contents in cleartext.

**FTP uses two channels:**

| Channel | Purpose |
|---|---|
| **Control channel** (TCP 21) | Commands and replies |
| **Data channel** (separate connection) | Every file transfer and every directory listing |

| Mode | Who opens the data connection |
|---|---|
| **Active** | The server connects back to the client (from port 20); usually blocked by client firewalls |
| **Passive** | The client connects to a high port the server announces; the modern default |

I tested both ways side by side: raw commands over `telnet` on the left, the real `ftp` client on the right.

![FTP via telnet (left) and the ftp client (right)](./images/protocols-and-servers/03-ftp-telnet-vs-client.png)

**Over telnet:** `USER`, `PASS`, `SYST` (`UNIX Type: L8`), `TYPE A` (ASCII), `STAT`, and `QUIT` all work, but `LIST` and file downloads do not, because they need a data channel that telnet cannot open. The `STAT` reply itself admits the problem: `Control connection is plain text` and `Data connections will be plain text`.

**With the ftp client:**

```bash
ftp 10.65.132.166      # login: frank
ls
get ftp_flag.thm
get README.txt
quit
cat ftp_flag.thm
```

![Downloading and reading the flag file (flag redacted)](./images/protocols-and-servers/04-ftp-client-redacted.png)

What I read from my output:

- **`220 (vsFTPd 3.0.5)`**: the banner leaks the server software and version.
- **`229 Entering Extended Passive Mode (|||64045|)`**: the number is the port opened for the data channel. Each command got a different port (64045, 27031, 21283), which proves **every transfer opens a new data connection**.
- **Reply codes:** `220` ready, `331` need password, `230` login OK, `150` opening data connection, `226` transfer complete, `221` goodbye.
- **`Maildir`** in frank's home directory: a hint that the same user has a mailbox, which the POP3 and IMAP tasks use with the same password.

Anonymous FTP (`anonymous` with an empty or email password) is worth testing on every FTP server: look for sensitive files and check whether uploads are allowed. Common servers: vsftpd, ProFTPD, Pure-FTPd, FileZilla Server.

## 4. SMTP (TCP 25)

Email delivery has four components:

| Component | Role |
|---|---|
| **MUA** (Mail User Agent) | The email client: Outlook, Thunderbird, webmail |
| **MSA** (Mail Submission Agent) | Accepts the message from the MUA and checks it |
| **MTA** (Mail Transfer Agent) | Routes the message to the recipient's mail server |
| **MDA** (Mail Delivery Agent) | Stores the message in the recipient's mailbox |

SMTP sends mail (MUA to MSA, MTA to MTA); POP3 and IMAP retrieve it (MUA from MDA).

| Port | Use |
|---|---|
| 25 | Server-to-server relay; often blocked by ISPs for home users |
| 587 | Submission from clients, with authentication and STARTTLS |
| 465 | SMTPS, TLS from the start |

![SMTP banner grab (flag redacted)](./images/protocols-and-servers/05-smtp-banner-redacted.png)

The flag for this task was in the **banner** itself, before I typed anything. This is **banner grabbing**: the greeting `220 bento.localdomain ESMTP Postfix` reveals the hostname and the MTA software (Postfix).

**Mistake I made:** `mail from:` with an empty value returned `501 5.5.4 Syntax: MAIL FROM:<address>`. The address must be in angle brackets:

```text
helo telnet
mail from:<test@example.com>
rcpt to:<frank@bento.localdomain>
data
subject: test
Hello Frank
.
quit
```

A single `.` on its own line ends the message, and `250 2.0.0 Ok: queued` confirms delivery.

**Why email spoofing works:** the `MAIL FROM` address is typed by the client and the server accepts it without checking. SMTP was designed for trusted networks and has no built-in sender verification. Modern defences (SPF, DKIM, DMARC) are covered in Protocols and Servers 2.

## 5. POP3 (TCP 110)

POP3 downloads messages from the MDA to the client. Its default model is **download and delete**: mail ends up on one device only. Port 995 is POP3 over TLS.

```text
telnet 10.65.132.166 110
USER frank
PASS D2xc9CgD
STAT
LIST
RETR 1
QUIT
```

![POP3 session over telnet](./images/protocols-and-servers/06-pop3-telnet.png)

| Command | Meaning |
|---|---|
| `STAT` | Number of messages and total size |
| `LIST` | Each message with its size |
| `RETR n` | Retrieve message n |
| `DELE n` | Mark message n for deletion (removed only on `QUIT`) |
| `RSET` | Undo deletion marks |
| `QUIT` | End session and apply deletions |

What I read from my output:

- **`+OK 0 0`**: zero messages, zero bytes. The mailbox was empty (my test email from the SMTP task was never sent because of the syntax error above).
- **`POP3 clients that break here, they violate STD53.`**: this is not an error. It is a message the **Dovecot** server sends for an empty list (STD53 is the POP3 standard). The greeting `+OK Hello there.` hid the software, but this response still identified it. That is **fingerprinting** by behaviour rather than by banner.
- **`-ERR Invalid message number.`**: expected, since message 1 does not exist.

## 6. IMAP (TCP 143)

IMAP keeps mail on the server and **synchronises** it across devices: read status, flags, folders, and deletions apply everywhere. Port 993 is IMAP over TLS. Every IMAP command must start with a unique **tag** (`c1`, `c2`, ...) so replies can be matched to commands.

```text
telnet 10.65.132.166 143
c1 LOGIN frank D2xc9CgD
c2 LIST "" "*"
c3 EXAMINE INBOX
c4 LOGOUT
```

![IMAP session over telnet](./images/protocols-and-servers/07-imap-telnet.png)

What I read from my output:

- **`CAPABILITY`** list in the greeting: `IMAP4rev1`, `STARTTLS` (can upgrade to TLS), `IDLE` (push notifications), `ACL` (access control lists). The banner also names **Courier-IMAP** and its copyright years (1998-2018).
- **`[ALERT] Filesystem notification initialization error`**: a server-side configuration warning, not related to my login. `c1 OK LOGIN Ok.` confirms success.
- **`LIST`** exposed the mailbox structure: INBOX, Trash, Drafts, Templates, Sent.
- **`0 EXISTS`**: empty INBOX, consistent with the POP3 result, since both read the same mailbox.
- **`[READ-ONLY]`**: because I used `EXAMINE`. `SELECT` opens the folder read-write.
- **`MYRIGHTS "acdilrsw"`**: my ACL rights on the mailbox (e.g. `r` read, `w` write, `d` delete).
- I reused tag `c1` twice. The server accepted it, but unique tags are the correct practice.

| Command | Meaning |
|---|---|
| `LOGIN user pass` | Authenticate |
| `LIST "" "*"` | List all folders |
| `SELECT folder` / `EXAMINE folder` | Open read-write / read-only |
| `FETCH n BODY[]` | Retrieve message n |
| `SEARCH criteria` | Search messages |
| `STORE n +FLAGS (\Seen)` | Mark message n as read |
| `LOGOUT` | End session |

**Why IMAP credentials are high-value:** mail stays on the server, so a stolen password gives ongoing access to new mail and the full archive, enables password resets on other services, business email compromise, and lateral movement using information found in the mailbox.

## Recon Summary of the Lab Target

| Port | Service | Software found | How |
|---|---|---|---|
| 80 | HTTP | nginx 1.18.0 (Ubuntu) | `Server` header |
| 21 | FTP | vsFTPd 3.0.5 | `220` banner |
| 25 | SMTP | Postfix, host `bento.localdomain` | `220` banner |
| 110 | POP3 | Dovecot | Empty `LIST` response (fingerprinting) |
| 143 | IMAP | Courier-IMAP | Greeting banner |

The same password worked on FTP, POP3, and IMAP, and appeared in the Telnet capture: **credential reuse** turns one sniffed password into access to every service.

## Protocol Reference

| Protocol | Port | Use | Secure alternative | Secure port |
|---|---|---|---|---|
| FTP | 21 | File transfer | FTPS / SFTP | 990 / 22 |
| HTTP | 80 | Web | HTTPS | 443 |
| IMAP | 143 | Email retrieval (MDA) | IMAPS | 993 |
| POP3 | 110 | Email retrieval (MDA) | POP3S | 995 |
| SMTP | 25 | Email sending (MTA) | SMTPS / STARTTLS | 465 / 587 |
| Telnet | 23 | Remote access | SSH | 22 |

![Protocol reference from the room summary](./images/protocols-and-servers/08-protocol-reference.png)

## Defender Perspective

- Disable Telnet and plain FTP; use SSH and SFTP.
- Require TLS for mail: IMAPS (993), POP3S (995), and submission on 587 with STARTTLS and authentication.
- Suppress version banners (`server_tokens off` in nginx, custom banners in vsftpd/Postfix).
- Disable anonymous FTP unless it is required, and never allow anonymous uploads.
- Publish SPF, DKIM, and DMARC records to limit email spoofing, and make sure the MTA is not an open relay.
- Enforce unique passwords per service and MFA where possible.

## Key Takeaways

1. **Cleartext protocols expose credentials** to anyone on the network path.
2. **The telnet client speaks any text protocol**, which makes it a universal manual testing tool.
3. **Banners and responses leak software and versions**, sometimes even when the greeting is generic (Dovecot).
4. **FTP needs a separate data channel**, which is why `LIST` fails over a raw telnet connection.
5. **SMTP does not verify the sender**, which is the root of email spoofing.
6. **POP3 downloads and deletes; IMAP synchronises**, which makes IMAP credentials more valuable to an attacker.
7. **Credential reuse** multiplies the impact of a single captured password.

## References

- TryHackMe: Protocols and Servers (Jr Penetration Tester path, Network Security module)
- [RFC 854: Telnet Protocol Specification](https://www.rfc-editor.org/rfc/rfc854)
- [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959)
- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321)
- [RFC 1939: Post Office Protocol Version 3](https://www.rfc-editor.org/rfc/rfc1939)
- [RFC 9051: IMAP Version 4rev2](https://www.rfc-editor.org/rfc/rfc9051)
