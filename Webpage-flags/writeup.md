# Webpage Flags — Write-up

**Room:** TryHackMe — Webpage Flags
**Objective:** Find 8 flags hidden across a target website, using browser inspection and web recon tools.

## Tools and Commands

**Browser (no command line needed, start here):**

- **View source:** `Ctrl+U` (Windows/Linux) or `Cmd+Option+U` (Mac) shows the raw HTML, including comments. Use `Ctrl+F` to search for "flag", `<!--`, "hidden" and "password".
- **Developer tools:** Press `F12`.
  - *Elements* shows the live HTML.
  - *Network* shows every request and response, including headers.
  - *Application/Storage* shows cookies and local storage.
  - *Sources* shows the JS and CSS files.

**Terminal:**

- `curl -s http://TARGET_IP | grep -i "flag"` — fetches the page's raw HTML quietly (`-s`) and searches it for the word "flag", ignoring case (`-i`).
- `gobuster dir -u http://TARGET_IP -w WORDLIST -x html,txt,php` — brute-forces directory and file names (explained in detail below).

---

## Flag 1 — Homepage

**Where:** `http://TARGET_IP` (the homepage itself)
**How:** Opened the page normally in the browser.
**Why look here:** Not every flag needs a special technique — always read the page itself first. Some challenges place an easy flag in plain sight just to confirm you've reached the right machine.

---

## Flag 2 — HTML Comment

**Where:** Page source, inside an HTML comment: `<!-- ...flag... -->`
**How:** Pressed `Ctrl+U` to view the page source, then searched for `<!--`.
**Why look here:** `Ctrl+U` shows the exact HTML the server sent, before the browser renders or hides anything. Comments are notes developers leave for themselves and are never meant to be seen by visitors, but the browser still receives them in full. Leaving secrets or debug notes in comments is a real-world mistake called **information disclosure** — anyone can read what was only meant for the development team.

---

## Flag 3 — robots.txt

**Where:** `http://TARGET_IP/robots.txt`
**How:** Opened the file directly in the browser, or via `curl http://TARGET_IP/robots.txt`.
**Why look here:** `robots.txt` tells search engines which pages *not* to index. Ironically, this makes it a map of pages the site owner considers sensitive — exactly what an attacker checks first. Being listed there doesn't protect or hide a page, it just keeps it out of Google.

---

## Flag 4 — index2.html

**Where:** `http://TARGET_IP/index2.html`
**How:** Tried the URL directly after noticing the naming pattern (`index` → `index2`).
**Why look here:** This page wasn't linked from the homepage. Spotting a naming pattern and testing it manually is a small-scale version of what gobuster automates at scale, below.

---

## Checked, No Flag Found

**Where:** JS/CSS files (F12 → Sources), cookies and local storage (F12 → Application/Storage), response headers (F12 → Network), `secrets.txt`
**Why check anyway:** These are common hiding spots in general — JS/CSS files can contain forgotten URLs or secrets, cookies can carry hidden values, and headers can leak server/technology info. On this machine none held a flag, but ruling them out shows thoroughness, and in a real engagement these are exactly where attackers look for leaked API keys or session tokens.

---

## Flags 5–8 — Directory Brute-Force with Gobuster

**Command:**

```
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt -x html,txt,php
```

**What each part does:**

- `gobuster dir` — runs gobuster in directory/file brute-force mode.
- `-u http://TARGET_IP` — the website to scan.
- `-w /usr/share/wordlists/dirb/common.txt` — a wordlist of common file and folder names; gobuster requests each one against the server to see if it exists.
- `-x html,txt,php` — also tries each wordlist entry with these file extensions, so it tests `hide.html`, `hide.txt`, `hide.php`, etc., not just `hide`.

**Results (status `200`/`301` = exists):**

```
/flag          (Status: 301) [Size: 313]
/hide.html     (Status: 200) [Size: 31963]
/index.html    (Status: 200) [Size: 35308]
/index2.html   (Status: 200) [Size: 10946]
/robots.txt    (Status: 200) [Size: 50]
/secret.txt    (Status: 200) [Size: 14]
```

**![Gobuster scan results](gobuster-scan.png)**

**What gobuster actually is:** a directory/file brute-forcing tool. Instead of guessing page names one at a time, it automatically tries thousands of common names in seconds and reports which ones exist.

**Why it matters in web security:** Developers often assume a page is "safe" simply because nothing on the site links to it. That assumption is false — the page is still live on the server and will respond to anyone who requests it by name, whether a human typed it or a tool guessed it. This mistake is called **security through obscurity**: hiding something instead of actually protecting it with authentication or access control. Gobuster (and tools like it) is exactly how real attackers find admin panels, backup files, and forgotten test pages that were never meant to be public.

**Results found:**

- **Flag 5 — `/hide.html`:** an unlinked page, found only through the scan.
- **Flags 6 & 7 — `/flag`:** a status `301` means this is a **directory**, not a file (it redirects into `/flag/`). Opening it revealed two separate flags inside.
- **Flag 8 — `/secret.txt`:** a small text file (14 bytes) containing a flag directly.

**Note:** `/index.html` also appeared in the scan, but it returned the same flag already found on the homepage — a useful reminder that a scan can resurface pages you've already seen, not just new ones.

**Why the flags were kept here:** to demonstrate that unlinked ≠ unreachable. Finding `hide.html`, the `/flag` directory, and `secret.txt` shows that a full scan, not just manual browsing, is needed to find everything a server is actually hosting.

---

## Result

All 8 flags found and submitted.

**![All flags correct](web-flags.png)**

---

## Summary

| # | Flag Location | Method |
|---|---|---|
| 1 | Homepage | Direct browsing |
| 2 | HTML comment | `Ctrl+U` view-source |
| 3 | `/robots.txt` | Direct URL / `curl` |
| 4 | `/index2.html` | Pattern guessing |
| 5 | `/hide.html` | Gobuster |
| 6–7 | `/flag` directory | Gobuster |
| 8 | `/secret.txt` | Gobuster |
