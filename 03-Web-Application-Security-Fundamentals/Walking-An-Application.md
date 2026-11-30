# Walking An Application

## Room Summary

The first room of the Web Application Security Fundamentals module. The goal is to review a web application for security issues by hand, using **only the browser's built-in tools**: no scanners, no proxies, no wordlists. The target is "Acme IT Support", a small helpdesk site with news articles, a contact form, and a customer portal.

The core lesson: automated tools miss a lot. Walking through the site like a normal user, reading the page source, and using the four main Developer Tools panels (Inspector, Debugger, Network, Storage) already exposed hidden pages, a misconfigured directory, an outdated framework with default admin credentials, a client-side paywall, and insecure session cookies.

> These are my notes written in my own words. All screenshots are from my own machine (Kali, Firefox, connected to the TryHackMe network over OpenVPN). Flags are redacted.

![Room overview](./images/walking-an-application/01-room-overview.png)

## Objectives

- View the human-readable source code of a website.
- Inspect page elements and change them to reveal blocked content.
- Inspect and control the flow of a page's JavaScript.
- Identify the network requests a page makes.
- Identify data the website stores locally in the browser.

## 1. Walking the Application (Mapping)

Before attacking anything, a tester clicks through the whole site as a normal user and writes down every page, what it does, and where the user can send input. Input points (forms, URL parameters, uploads) are where most vulnerabilities live.

![Acme IT Support homepage](./images/walking-an-application/02-acme-homepage.png)

| Feature | Endpoint | Why it matters |
|---|---|---|
| Home | `/` | Company summary |
| News list | `/news` | Links to articles by numeric ID |
| News article | `/news/article?id=1` | User-controlled `id` parameter; some articles are "premium only" |
| Contact | `/contact` | Form with name, email, message |
| Customer login | `/customers/login` | Authentication |
| Customer signup | `/customers/signup` | Account creation |
| Password reset | `/customers/reset` | Account recovery logic |
| Dashboard | `/customers` | Lists the user's tickets |
| Create ticket | `/customers/ticket/new` | Text input **and file upload** |
| Account | `/customers/account` | Edit username, email, password |
| Logout | `/customers/logout` | Session handling |

## 2. Viewing the Page Source

`Right click → View Page Source`, or prefix the URL with `view-source:`. The source is what the server sent before any JavaScript ran.

![Page source of the homepage](./images/walking-an-application/03-page-source.png)

Four findings from one file:

**a) Developer comment (line 2).** An HTML comment left by the developer: `This page is temporary while we work on the new homepage @ /new-home-beta`. Comments are never shown on the page but are sent to every visitor. Visiting `/new-home-beta` returned a flag.

**b) Hidden link (line 41).** The word "to" in the welcome sentence is an anchor pointing to `/secret-page`. It is not styled as a link, so a normal visitor never notices it. Searching the source with `Ctrl+F` for `href` finds it immediately.

**c) Directory listing on `/assets/`.** CSS, JS, and images are all loaded from `/assets/`. Requesting the folder itself, instead of a 403 or blank page, returned an auto-generated **Index of /assets/** page listing every file, including a `flag.txt` that is not referenced anywhere in the site.

![Directory listing on /assets/](./images/walking-an-application/04-directory-listing.png)

In a real engagement this is where backup files, source code, or configuration files are often found.

**d) Framework fingerprinting (line 51).** The last comment reveals the framework and version: `Page Generated ... using the THM Framework v1.2`, with a link to the framework's website.

## 3. From a Version Number to Two Findings

Following the framework link and reading its documentation turned one comment into two separate issues.

**Outdated software.** The changelog shows the latest version is **1.3**, and its release note admits that the backup process in 1.2 left a `/tmp.zip` file readable in the web directory.

![Framework changelog](./images/walking-an-application/05-framework-changelog.png)

Acme still runs 1.2, so the file should still be there. Requesting `http://MACHINE_IP/tmp.zip` downloaded the archive, and it contained a flag:

```bash
unzip tmp.zip
cat flag.txt
```

![Extracting tmp.zip (flag redacted)](./images/walking-an-application/08-tmp-zip-redacted.png)

**Default credentials (extra finding, not required by the room).** The documentation page states that the admin portal lives at `/thm-framework-login` and ships with `admin` / `admin`, with a note to change the password.

![Framework documentation](./images/walking-an-application/06-framework-documentation.png)

I tried it on the Acme site and the default credentials were still active, which gave access to the framework's admin area and a bonus flag.

![Framework admin login on the target](./images/walking-an-application/07-framework-admin-login.png)

**Lesson learned:** a version string is a lead, not just trivia. Changelogs, release notes, and public documentation of the exact version often describe the vulnerability and where to find it.

## 4. Developer Tools: Inspector

The Inspector shows the **live DOM**, i.e. the page as it exists right now after CSS and JavaScript changed it, and allows editing it in place.

The third news article ("3 Tips for keeping your printer working") is covered by a "This Article Is For Our Premium Customers" box: a **paywall**.

![Paywall element in the Inspector](./images/walking-an-application/09-inspector-paywall.png)

The box is a `<div class="premium-customer-blocker">` styled with `display: block` and `position: absolute` on top of the article. Changing `display: block` to `display: none` (I unticked the element's rules in the Rules pane) removed the overlay and revealed the full article and the flag.

![Paywall removed client-side (flag redacted)](./images/walking-an-application/10-paywall-bypassed-redacted.png)

**Why this works:** the server sends the premium content to everyone and only hides it with CSS. The access control is purely client-side. The correct fix is to check the subscription on the server and never send premium content to non-premium users. Changes made in the Inspector are local and disappear on refresh.

## 5. Developer Tools: Debugger

The Debugger (called **Sources** in Chrome) lets you read, pause, and step through a page's JavaScript.

On `/contact`, a red box flashes on screen for a fraction of a second. The code responsible is `assets/flash.min.js`, which is:

- **Minified:** all whitespace removed, the whole file on one line.
- **Obfuscated:** variable names like `_0x3801f3` to make it hard to read.

The **Pretty Print** button (`{ }`) restores the formatting. At the bottom of the file, line 110 runs `flash['remove']()` inside a `setTimeout`, which deletes the box 5 ms after it is created.

Clicking the line number sets a **breakpoint** on it:

![Breakpoint on line 110](./images/walking-an-application/11-debugger-breakpoint.png)

After a refresh, execution paused right before the `remove()` call, so the red box stayed on screen with the flag inside it.

![Execution paused on the breakpoint (flag redacted)](./images/walking-an-application/12-debugger-paused-redacted.png)

| Control | What it does |
|---|---|
| Resume | Continue until the next breakpoint |
| Step Over | Run the current line, move to the next |
| Step In | Enter the function being called |
| Step Out | Finish the current function and return |
| Scopes pane | Shows variable values at the paused moment |

In real tests the same technique is used to pause client-side validation, read secrets or endpoints built at runtime, and understand what obfuscated code actually does.

## 6. Developer Tools: Network

The Network tab records every request the page makes, with its method, status, headers, and response body.

Even static file requests leaked information: the response headers for `jquery.min.js` include `Server: nginx/1.18.0 (Ubuntu)`, revealing the web server, its exact version, and the OS.

![Response headers revealing the server version](./images/walking-an-application/13-network-headers.png)

Submitting the contact form does not reload the page; it sends a **POST** request to `/contact-msg` in the background via **AJAX** (shown with type `xhr`). The browser only displays a "Contact Form Sent" alert, but the JSON response contains more than the page shows:

```json
{ "msg": "Message Received", "flag": "THM{...}" }
```

![AJAX response containing extra data (flag redacted)](./images/walking-an-application/14-network-ajax-response-redacted.png)

**Lesson learned:** the UI is not the full story. API responses often carry fields the front end never renders, such as internal IDs, emails, roles, or tokens.

| Term | Meaning |
|---|---|
| `GET` | Request data from the server |
| `POST` | Send data to the server |
| `200` | Success |
| `404` | Not found |
| Headers tab | Request and response metadata |
| Request tab | The data I sent |
| Response tab | What the server actually returned |

## 7. Developer Tools: Storage

The Storage tab (called **Application** in Chrome) shows data the site keeps in the browser.

| Storage | Behaviour |
|---|---|
| Local Storage | Persists after the browser is closed |
| Session Storage | Cleared when the tab is closed |
| Cookies | Small values set by the server, usually including the session ID |
| Cache Storage | Cached scripts, images, and API responses |

After creating an account at `/customers/signup`, the site set a single `session` cookie:

![Session cookie and its flags (value redacted)](./images/walking-an-application/15-storage-cookie-redacted.png)

| Attribute | Value | Risk |
|---|---|---|
| `HttpOnly` | `false` | JavaScript can read the cookie (`document.cookie`), so any XSS can steal the session |
| `Secure` | `false` | The cookie is sent over plain HTTP and can be sniffed on the network |
| `SameSite` | `None` | No protection against cross-site request forgery (CSRF) |

The session value is a 32-character hex string, the same length as an MD5 hash. If it were derived from something predictable (like the username), another user's session could be calculated. Whoever holds this value is logged in as me, with no password needed (**session hijacking**).

## Findings Summary

Written as if reporting to Acme IT Support:

| # | Finding | Location | Severity (my estimate) |
|---|---|---|---|
| 1 | Sensitive information in HTML comments | `/` source, line 2 | Low |
| 2 | Unlinked "secret" page reachable by anyone | `/secret-page` | Low |
| 3 | Directory listing enabled | `/assets/` | Medium |
| 4 | Outdated framework (THM Framework 1.2) exposing a backup archive | `/tmp.zip` | High |
| 5 | Default admin credentials (`admin`/`admin`) | `/thm-framework-login` | Critical |
| 6 | Client-side only access control on premium content | `/news/article?id=3` | Medium |
| 7 | Extra data returned in API responses | `POST /contact-msg` | Low |
| 8 | Web server version disclosure | `Server` response header | Low |
| 9 | Session cookie missing `HttpOnly`, `Secure`, `SameSite` | `session` cookie | Medium |

## Defender Perspective

- Strip HTML comments and framework version strings from production builds.
- Disable directory listing (`autoindex off;` in nginx, `Options -Indexes` in Apache).
- Hide the server version (`server_tokens off;` in nginx).
- Keep frameworks and dependencies patched; follow vendor changelogs.
- Change every default credential before going live, and restrict admin panels by IP or VPN.
- Enforce access control on the server, never with CSS or JavaScript.
- Return only the fields the client actually needs from APIs.
- Set cookies with `HttpOnly; Secure; SameSite=Lax` (or `Strict`) and serve the site over HTTPS only.

## Quick Reference

| Purpose | How |
|---|---|
| View page source | `Ctrl+U` or `view-source:http://MACHINE_IP` |
| Open DevTools | `F12` or `Ctrl+Shift+I` |
| Find text in source | `Ctrl+F` (search for `<!--`, `href`, `secret`, `admin`, `api`) |
| Hide an element | Inspector → Rules → `display: none` |
| Delete an element | Inspector → right click → Delete Node |
| Read minified JS | Debugger → Pretty Print `{ }` |
| Pause JS | Debugger → click a line number |
| Watch requests | Network tab, then reload or submit the form |
| Read cookies | Storage → Cookies, or `document.cookie` in the Console |

## Key Takeaways

1. **Walk the app first.** Map every page and input point before testing anything.
2. **Everything sent to the browser is readable**, including comments, hidden links, and content hidden by CSS.
3. **Versions are leads.** One comment led to a changelog, a backup file, and default admin credentials.
4. **Client-side controls are not security.** If the browser enforces it, the user can undo it.
5. **The Network tab shows the truth** about what the server returns.
6. **Cookie flags matter.** Missing `HttpOnly`, `Secure`, and `SameSite` turn other bugs into account takeover.

## References

- TryHackMe: Walking An Application (Jr Penetration Tester path, Web Application Security Fundamentals module)
- [OWASP WSTG: Review Webpage Content for Information Leakage](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/05-Review_Webpage_Content_for_Information_Leakage)
- [OWASP WSTG: Testing for Cookie Attributes](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes)
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)
- [Firefox DevTools User Docs](https://firefox-source-docs.mozilla.org/devtools-user/)
