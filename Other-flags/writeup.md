# Other Hidden Flags - Write-up

**Room:** TryHackMe - Hidden Flags Challenge
**Objective:** Find flags tucked away outside the website itself, requiring system-level access and more exploration than browser inspection alone.

## Tools and Commands

- `ssh ctf@TARGET_IP` - logs into the target machine directly over SSH.
- `find / -iname "FILENAME" 2>/dev/null` - searches the entire filesystem for a file by name.
- `ls -la` - lists all files in a folder, including hidden ones, with full detail.
- `unzip -P 'password' file.zip` - unlocks a zip archive using a specific password directly, no interactive prompt.

---

## Flag 1 - SSH Login Banner

**Where:** Displayed immediately in the welcome message after logging in.
**How:** `ssh ctf@TARGET_IP` - the flag was printed as plain text in the banner, before running a single command.
**Why look here:** Login banners and message-of-the-day (MOTD) text are shown to every user automatically, worth reading in full rather than skipping straight to the prompt.

---

## Flag 2 - /srv/ftp/flag.txt

**Where:** `/srv/ftp/flag.txt`
**How:** `find / -iname "files.zip" 2>/dev/null` located `files.zip` at `/srv/ftp/`. Navigated there and ran `ls -la`, which revealed `flag.txt` sitting in the same folder, read with `cat flag.txt`.
**Why look here:** `/srv/ftp` is the actual folder the FTP service serves files from. Using `ls -la` instead of plain `ls` matters, it shows **all** files including hidden ones.

**![flag.txt and files.zip in /srv/ftp](screenshots/srv-ftp-flag.png)**

---

## files.zip Password

**Where:** Password protecting `/srv/ftp/files.zip`
**How:** The challenge hinted: "we have used it multiple times." That pointed to the machine's own hostname, visible in every terminal prompt throughout the session (`ctf@Masterschool`), rather than something needing to be cracked.
**Why this works:** Not every password needs brute-forcing, some are hidden in plain sight in something you've been looking at the whole session.

---

## John Flag

**Where:** `john_flag.txt`, inside `secret.zip` (extracted from `files.zip`)
**How:** Unzipping `files.zip` also revealed a second `wordlist.txt`. Tried passwords from that list directly against `secret.zip` until one worked:
```
unzip -P 'CTF_TIME' secret.zip
cat john_flag.txt
```
**Why this works:** Attacking a password-protected archive with a targeted wordlist is the same technique used against real-world leaked zip files.

---

## Why This Matters

A web application is only one entry point into a machine. Here, **SSH** and **FTP** each offered their own path to information, a login banner, a world-readable file in a service folder, and an archive protected by a weak, guessable password.

**Password reuse and predictable secrets** are a real-world weakness, not just a CTF trick: using the hostname as a password mirrors how actual breaches happen, through secrets that were hidden in an obvious or recycled place, not exotic exploits.

---

## Result

All 4 flags in this section recovered: 2 "Other Flag" answers, the files.zip password, and the John flag.

**![All correct flags](screenshots/other-flags.png)**

