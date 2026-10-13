# Task 1: Linux Basics — User and File Management

Created a user account with the correct privilege level, then located four
hidden flags using targeted `find` and `grep` searches.

## What I did

- Connected via `ssh ctf@<target_IP>` — first flag was in the login banner.
- `sudo useradd soclab` was refused (`ctf` has limited `sudo` rights).
  `sudo -l` showed `ctf` can only run `adduser`, so used
  `sudo adduser soclab` instead — a good example of least privilege in
  practice.
- Switched to the new user with `su - soclab`, then created a folder and
  file to confirm the account worked (`mkdir CTF`, `echo "..." >
  Textfile.txt`, verified with `cat`).
- Found the remaining three flags:
  - Two by searching file **content** for the flag pattern:
    `grep -rIE '\{[A-Za-z0-9_]+\}' /home /root /opt /tmp /srv 2>/dev/null`
  - One by searching file **names** with `find -iname *.txt`, which
    turned up a flag hidden behind a deliberately nested,
    one-letter-per-folder path.

![Terminal walkthrough: sudo useradd denied, sudo -l showing adduser is permitted, soclab user created with CTF folder and file, and locating find_flag.txt](System-flag-search.png)

## SOC relevance

Checking account privileges (`sudo -l`) is a real hardening check.
Grepping for a known pattern instead of trusting file names is the same
method analysts use to find files an attacker renamed or hid after a
compromise.
