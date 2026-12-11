# System Flags - Write-up

**Room:** TryHackMe - Linux Basics: User and File Management
**Objective:** Create a user account with the correct privilege level, then locate 4 hidden flags using targeted Linux search commands.

## Tools and Commands

- `ssh ctf@TARGET_IP` - logs into the target machine directly over SSH.
- `sudo -l` - lists what a user is actually allowed to run with `sudo`.
- `sudo adduser soclab` / `su - soclab` - creates a new user account and switches into it.
- `grep -rIE 'PATTERN' /path 2>/dev/null` - recursively searches file **contents** for a pattern across multiple folders.
- `find -iname "*.txt"` - searches for files by **name**, ignoring case.

---

## Flag 1 - SSH Login Banner

**Where:** Displayed immediately in the welcome message after logging in.
**How:** `ssh ctf@TARGET_IP` - the flag was printed as plain text in the banner, before running a single command.
**Why look here:** Login banners and message-of-the-day (MOTD) text are shown to every user automatically, worth reading in full rather than skipping straight to the prompt.

---

## Flags 2-3 - Found by Searching File Content

**Where:** Scattered across system folders (`/home`, `/root`, `/opt`, `/tmp`, `/srv`), inside ordinary-looking files.
**How:**
```
grep -rIE '\{[A-Za-z0-9_]+\}' /home /root /opt /tmp /srv 2>/dev/null
```
- `-r`: search recursively, through every subfolder.
- `-I`: skip binary files, so it doesn't waste time scanning non-text data.
- `-E`: enables extended regex, needed for the pattern below.
- `'\{[A-Za-z0-9_]+\}'`: matches anything shaped like `{letters_numbers_underscores}`, the flag format itself, rather than searching for the word "flag."
- `2>/dev/null`: hides "permission denied" errors so only real matches show.

**Why look here:** These flags weren't in files named anything obvious. Searching by **content** rather than filename is the only way to catch a flag sitting inside a file with an unrelated or misleading name.

---

## Flag 4 - Found by Searching File Names

**Where:** Hidden behind a deliberately nested path, one letter per folder.
**How:**
```
find -iname "*.txt"
```
`-iname "*.txt"` matches any file ending in `.txt`, ignoring case, searching through every subfolder from the current location downward.

**Why look here:** Unlike the previous two flags, this one wasn't findable by content search alone, discovering it depended on finding the right *file* first, buried several folders deep. This is a small-scale version of the same lesson as directory brute-forcing in the web rooms: depth and obscurity aren't protection, a broad enough search still reaches it.

**![Terminal walkthrough showing user creation and flag search](screenshots/System-flag-search.png)**

---

## Method Overview

**1. Create a User with the Correct Privilege Level**

```
sudo useradd soclab
```
This was refused, the `ctf` account doesn't have full `sudo` rights.

```
sudo -l
```
This lists exactly what commands the current user is allowed to run with `sudo`. It showed `ctf` can only run `adduser`, nothing broader like `useradd` directly.

```
sudo adduser soclab
```
Used instead, since it was actually permitted.

**2. Switch to the New Account and Confirm It Works**

```
su - soclab
mkdir CTF
echo "test" > Textfile.txt
cat Textfile.txt
```
`su -` switches to the new user with a fresh login environment. Creating and reading back a file confirms the account has a working home directory and normal permissions.

---

## Why This Matters

**Least privilege in practice:** `sudo -l` revealing that `ctf` could only run `adduser`, not the more powerful `useradd`, is a real example of least-privilege access control. A properly configured system grants each account only the specific commands it needs, nothing more. If `ctf` had been compromised by an attacker, the damage it could do as `sudo` is deliberately limited.

**Content search vs. filename search:** Flags 2-3 and Flag 4 required two different search strategies. `grep -r` finds something by what's *inside* a file; `find -iname` finds something by what a file is *called*. Real investigations often need both, a malicious script might have an innocent-looking name but suspicious content, or vice versa.

**Obfuscation through depth:** Flag 4's path, one letter per folder, has no real security value, anyone can run a recursive search. It's the same lesson as `robots.txt` or an unlinked webpage: hiding something is not the same as protecting it.

---

## Result

All 4 system flags recovered, plus a working low-privilege user account created along the way.

![All flags are correct](screenshots/system-flags.png)

---

## Summary

| # | Flag Location | Method |
|---|---|---|
| 1 | SSH login banner | Reading the login message |
| 2-3 | Various system folders | `grep -rIE` content search |
| 4 | Nested one-letter folders | `find -iname "*.txt"` |
