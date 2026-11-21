+++
title = "Lower5 - Walkthrough"
date = "2026-11-02"
author = "nvru"
description = "Walkthrough for the VulNyx Lower5 machine."
tags = [
  "ctf",
  "walkthrough",
  "vulnyx",
  "linux",
  "apache",
  "ssh",
  "lfi",
  "log-poisoning",
  "reverse-shell",
  "sudo",
  "gpg",
  "john-the-ripper",
  "privilege-escalation",
  "easy"
]
draft = false
+++

## Overview

- **Platform**: `Vulnyx`
- **Difficulty**: `Low`
- **OS**: `Linux`
- **Attacker IP:** `10.10.10.2`
- **Target Machine IP:** `10.10.10.8`

The objective was to enumerate the target, discover a Local File Inclusion (LFI) vulnerability, exploit Apache log poisoning to gain initial access, and escalate privileges through misconfigured sudo permissions and a password stored in the `pass` password manager.

---

## Port Scanning

### RustScan

```bash
rustscan -a 10.10.10.8 -b 500 -- -sC -sV -A -oN nmap/init
```

### Results

```text
PORT   STATE SERVICE REASON  VERSION
22/tcp open  ssh     syn-ack OpenSSH 9.2p1 Debian 2+deb12u5
80/tcp open  http    syn-ack Apache httpd 2.4.62 (Debian)
```

Two services were exposed:

- SSH on port 22
- HTTP (Apache) on port 80

SSH allowed password authentication, so I kept it in mind for later.

The web service looked more interesting, so I decided to investigate it first.

---

## Enumeration

### HTTP Enumeration

I started by visiting the website:

```text
http://10.10.10.8
```

The website was running a corporate multipurpose Bootstrap template.

![Website landing page](/images/vulnyx/lower5/http.png)

I also checked for a `robots.txt` file, but nothing useful was discovered.

### Discovering LFI

While browsing the website, I started inspecting its subpages.

The About page caught my attention because of the way it handled page requests.

My first thought was to test for Local File Inclusion (LFI).

![Testing the LFI vulnerability](/images/vulnyx/lower5/check_lfi.png)

The test was successful!

Not every file could be accessed, but I managed to retrieve some interesting files, including:

- `/etc/passwd`
- Apache access logs

![Checking accessible files through LFI](/images/vulnyx/lower5/lfi.png)

The ability to read Apache access logs was particularly interesting.

This opened the possibility of investigating log poisoning.

---

## Initial Access

### Apache Log Poisoning

Since the Apache access log was readable through the LFI vulnerability, I decided to investigate whether user-controlled HTTP headers were being recorded in the log.

The User-Agent header was particularly interesting because its value is commonly stored in Apache access logs.

I tested whether PHP code injected into this header could be interpreted when the log file was included through the vulnerable page parameter.

The test was successful.

I used this technique to execute a reverse shell payload that connected back to my attacker machine.

**Attacker IP:** `10.10.10.2`

![Apache access log poisoning](/images/vulnyx/lower5/apache_log.png)

After triggering the vulnerable page, I received a reverse shell.

The connection was established as `www-data`.

![Reverse shell as www-data](/images/vulnyx/lower5/rev_shell.png)

### Escalating from www-data to low

After obtaining access as `www-data`, I checked the available sudo permissions.

The user could execute `/usr/bin/bash` as `low` without providing a password.

![Sudo permissions for www-data](/images/vulnyx/lower5/www_data_sudo.png)

This provided a straightforward path to move from `www-data` to `low`.

I used the permitted sudo configuration and successfully obtained a shell as `low`.

![Switching from www-data to low](/images/vulnyx/lower5/www_data_to_low.png)

---

## Privilege Escalation

### Checking Sudo Permissions

Now that I had access as `low`, I started investigating the available privilege escalation options.

I checked the sudo permissions again.

The output revealed another interesting configuration:

`low` could execute `/usr/bin/pass` as root without a password.

![Sudo permissions for low](/images/vulnyx/lower5/low_sudo.png)

### Investigating the Password Manager

The `pass` utility is a command-line password manager that stores encrypted passwords using GPG.

Since I could execute it as root, I investigated the available password entries.

I discovered an entry named:

```text
root/password
```

![Checking the recovered root password](/images/vulnyx/lower5/check_root_pass.png)

I attempted to retrieve its contents using the permitted root execution.

```bash
sudo -u root /usr/bin/pass show root/password
```

However, the password manager requested a GPG passphrase.

![GPG passphrase required](/images/vulnyx/lower5/need_pass.png)

This meant I needed to recover the passphrase before I could access the stored password.

### Cracking the GPG Passphrase

I investigated the encrypted password store and extracted the relevant information for offline password recovery.

I then used John the Ripper to attempt to recover the GPG passphrase.

![John the Ripper password recovery](/images/vulnyx/lower5/john.png)

The attempt successfully recovered the passphrase.

With the passphrase available, I could access the stored root password.

### Obtaining Root Access

After recovering the root password, I used it to authenticate as root.

```bash
su root
```

The authentication was successful, and I obtained a root shell.

![Switching to root](/images/vulnyx/lower5/su_root.png)

![Successful root access](/images/vulnyx/lower5/root.png)

---

## Privilege Escalation Summary

The attack path was straightforward:

1. Enumerate SSH and HTTP services.
2. Discover an LFI vulnerability in the website.
3. Identify that Apache access logs could be read through LFI.
4. Investigate Apache log poisoning through the User-Agent header.
5. Obtain initial access as `www-data`.
6. Discover that `www-data` could execute Bash as `low` through sudo.
7. Enumerate the sudo permissions of `low`.
8. Discover unrestricted sudo access to the `pass` utility as root.
9. Find the encrypted `root/password` entry.
10. Recover the GPG passphrase using John the Ripper.
11. Retrieve the root password and authenticate as root.

The machine combined multiple weaknesses: LFI, Apache log poisoning, overly permissive sudo rules, and an encrypted password store with a recoverable passphrase.

---

## Key Takeaways

- Always inspect how web applications handle page parameters.
- LFI vulnerabilities can expose sensitive local files and application logs.
- Apache access logs may become dangerous when combined with an LFI vulnerability.
- Always inspect sudo permissions after obtaining initial access.
- Password management utilities should never be granted unrestricted root execution without careful consideration.
- Encrypted password stores still depend on the strength of their GPG passphrases.

This machine was a great example of how multiple seemingly unrelated vulnerabilities can be chained together to achieve complete system compromise.

## Credentials

```text
www-data: Initial access through Apache log poisoning
low: Obtained through sudo permissions
root: r00tP@zzW0rD123
```

## Flags

```text
user:30a7b18992fef054ca6d904769fac413
root:008cdc7563e1d5afbcac3a241eba4db8
```
