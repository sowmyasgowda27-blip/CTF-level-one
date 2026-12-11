# Hash Cracking - Write-up

**Room:** TryHackMe - Hashing
**Objective:** Find and crack 5 hidden hash flags on the target machine, using network enumeration, FTP access, and password-cracking tools.

## Tools and Commands

- `nmap -sV TARGET_IP` - scans the target and identifies the service/version running on each open port.
- `ftp TARGET_IP` - connects to an FTP server to browse and download files.
- `hashid HASH_VALUE` - identifies the likely algorithm of a hash from its format and length.
- `john` (John the Ripper) - cracks hashes using a wordlist.

---

## Flag 1–5 - hash1.txt–hash5.txt (MD5, SHA-1, SHA-512, SHA-256, MD5)

**Where:** Text files found inside the `hash_to_crack` folder on the target's FTP service.
**How:** Logged into FTP (`ftp TARGET_IP`), downloaded all the files here including the wordlist with `mget *`, identified each one's algorithm by its character length, then cracked them:
```
john --format=Raw-MD5    --wordlist=wordlist.txt hash1.txt
john --format=Raw-SHA1   --wordlist=wordlist.txt hash2.txt
john --format=Raw-SHA512 --wordlist=wordlist.txt hash3.txt
john --format=Raw-SHA256 --wordlist=wordlist.txt hash4.txt
john --format=Raw-MD5    --wordlist=wordlist.txt hash5.txt
```
**Why look here:** FTP is a common place for CTF machines to stash extra material outside the website itself. Finding it required a port scan first, since nothing about it was visible from the web pages.

**Why the lengths matter:** Every hashing algorithm always produces output of a fixed length, no matter the input. Recognizing these lengths on sight is what makes picking the right `--format` possible:

| Length | Algorithm |
|---|---|
| 32 characters | MD5 |
| 40 characters | SHA-1 |
| 64 characters | SHA-256 |
| 128 characters | SHA-512 |

**What `--format=...` and `--wordlist=...` do:**
- `--format=...` tells John which algorithm to treat the hash as. This matters because John can't always guess correctly on its own for raw, unsalted hashes.
- `--wordlist=wordlist.txt` is the list of candidate passwords to try. Since a hash can't be reversed, John instead hashes every word in the list and checks for a match.

---

## Method Overview

**1. Recon with Nmap**
```
nmap -sV TARGET_IP
```
`-sV` detects the version of whatever service runs on each open port. This revealed **FTP (21)** and **SSH (22)** open on the target.

**2. FTP Enumeration**
```
ftp TARGET_IP
```
Found two folders: `flag` and `hash_to_crack`. Navigated into `hash_to_crack`, which contained `wordlist.txt` and the five hash files.

**![FTP login and directory listing](screenshots/ftp-enumeration.png)**

**3. Download and Organize**
```
mget *
```
`mget` (multi-get) downloads every file in the current FTP folder in one command instead of one `get` per file. Files were then organized into a dedicated folder for cracking.

**4. Crack with John the Ripper**
```
john --list=formats | grep -i raw
```
Lists every raw hash format John supports, confirming the exact format name to use before running the cracking commands shown above.

---

## Why This Matters

**Hashing is one-way by design** - there's no mathematical way to "reverse" a hash back into its original text. Cracking tools like John don't break the math, they exploit **human behavior**: people reuse short, guessable passwords, so hashing every word in a list and comparing it to the target is far faster than trying to defeat the algorithm itself.

**Why these hashes were crackable:** None of them use a **salt** (random data mixed in per password). Without a salt, the same password always produces the exact same hash everywhere, which is why wordlist attacks (and precomputed rainbow tables) work so well against raw MD5/SHA1/SHA256/SHA512.

**Not all algorithms are equally strong:**
- **MD5** - considered broken. It's fast to compute (bad for password security) and prone to collisions (two different inputs producing the same hash), so it's no longer trusted for anything security-related. Still seen everywhere in old or poorly maintained systems.
- **SHA-1** - also broken. Google demonstrated a real collision attack against it in 2017. Deprecated for certificates and signatures industry-wide.
- **SHA-256 / SHA-512** - currently considered strong and collision-resistant, part of the SHA-2 family. Widely used today for file integrity checks, blockchain, and TLS certificates. Still fast to compute though, which is exactly why they're a poor fit for storing passwords.
- **Why fast ≠ good for passwords:** A fast hash lets an attacker try billions of guesses per second. Purpose-built password hashing algorithms (bcrypt, scrypt, Argon2) are deliberately slow and resource-heavy, making large-scale cracking far more expensive even if the hash itself is strong.

---

## Result

All 5 hash flags recovered.

**![All hash flags marked correct](screenshots/all-flags-correct.png)**

---

## Summary

| # | File | Algorithm | Method |
|---|---|---|---|
| 1 | hash1.txt | MD5 | John the Ripper + wordlist |
| 2 | hash2.txt | SHA-1 | John the Ripper + wordlist |
| 3 | hash3.txt | SHA-512 | John the Ripper + wordlist |
| 4 | hash4.txt | SHA-256 | John the Ripper + wordlist |
| 5 | hash5.txt | MD5 | John the Ripper + wordlist |
