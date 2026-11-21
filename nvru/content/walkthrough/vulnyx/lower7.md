+++
title = "Lower7 - Walkthrough"
date = "2026-11-03"
author = "nvru"
description = "Walkthrough for the VulNyx Lower7 machine."
tags = [
  "ctf",
  "walkthrough",
  "vulnyx",
  "linux",
  "ftp",
  "nodejs",
  "express",
  "file-upload",
  "reverse-shell",
  "shadow",
  "john-the-ripper",
  "password-cracking",
  "privilege-escalation",
  "easy"
]
draft = false
+++

## Overview

- **Platform**: `VulNyx`
- **Difficulty**: `Low`
- **OS**: `Linux`
- **Attacker IP:** `10.10.10.2`
- **Target Machine IP:** `10.10.10.11`

The objective was to enumerate the target, obtain initial access through FTP and a Node.js file upload, and escalate privileges to root using the shadow group.

---

## Port Scanning

### RustScan

I started with RustScan to identify the exposed ports and running services.

```bash
rustscan -a 10.10.10.11 -b 500 -- -sC -sV -A -oN nmap/init
```

### Results

```text
PORT     STATE SERVICE REASON  VERSION
21/tcp   open  ftp     syn-ack vsftpd 2.0.8 or later
3000/tcp open  http    syn-ack Node.js (Express middleware)
|_http-title: Site doesn't have a title (text/html; charset=utf-8).
| http-methods:
|_  Supported Methods: GET HEAD POST OPTIONS
```

Only two services were exposed:

- **21/tcp:** FTP (vsftpd).
- **3000/tcp:** HTTP (Node.js / Express).

FTP looked interesting, so I decided to investigate it first.

---

## FTP Enumeration

### Anonymous FTP Access

I tried connecting to the FTP service using anonymous authentication.

```bash
ftp anonymous@10.10.10.11
```

The server returned an interesting message containing a username:

```text
a.clark
```

![FTP anonymous message](/images/vulnyx/lower7/ftp_message.png)

### Discovering FTP Credentials

Since I had discovered a valid username, I investigated whether I could recover its password using a password wordlist.

The attempt was successful, and I obtained valid FTP credentials for `a.clark`.

![Hydra FTP credentials](/images/vulnyx/lower7/hydra_clark.png)

I successfully authenticated to FTP as `a.clark`.

![FTP login as a.clark](/images/vulnyx/lower7/ftp_clark.png)

---

## Initial Access

### Enumerating the Web Application

Next, I checked the website running on port 3000.

```text
http://10.10.10.11:3000
```

The website displayed a default page without any particularly useful information.

![HTTP website](/images/vulnyx/lower7/http.png)

### Investigating File Uploads

Since I already had FTP access as `a.clark`, I started investigating whether I could upload files that would be accessible through the web application.

I first tried uploading a simple HTML file.

However, the web application did not serve the uploaded HTML file as expected.

![HTML upload attempt](/images/vulnyx/lower7/upload_html.png)

I then experimented with JavaScript files.

Interestingly, JavaScript files were accepted and processed by the application, while HTML and PHP files were not.

![HTML file not accepted](/images/vulnyx/lower7/html_no.png)

This gave me a new direction.

![JavaScript work](/images/vulnyx/lower7/js.png)

By abusing the JavaScript upload functionality, I managed to obtain a reverse shell as `a.clark`.

![Reverse shell as a.clark](/images/vulnyx/lower7/rev_shell.png)

I now had initial access to the machine.

---

## Privilege Escalation

### Checking Sudo and Doas Permissions

After obtaining access as `a.clark`, I started the usual privilege-escalation enumeration.

First, I checked for sudo and doas permissions.

![Checking sudo and doas](/images/vulnyx/lower7/sudo_doas_no.png)

There were no useful permissions.

### Checking Other Users

Next, I checked the local user accounts.

```bash
cat /etc/passwd | grep sh$
```

![Checking local users](/images/vulnyx/lower7/no_users.png)

There were no other interesting user accounts besides `a.clark`.

### Discovering the Shadow Group

While checking the current user's group memberships, I noticed something interesting.

`a.clark` was a member of the `shadow` group.

![Shadow group membership](/images/vulnyx/lower7/shadow_group.png)

This was particularly interesting because members of this group can potentially read `/etc/shadow`, depending on the file permissions.

I checked the file and discovered that the password hashes were accessible.

![Reading /etc/shadow](/images/vulnyx/lower7/etc_shadow.png)

### Cracking the Root Password

Since I could access `/etc/shadow`, I extracted the root password hash and prepared it for offline password auditing.

I used John the Ripper with the RockYou wordlist.

The attempt successfully recovered the root password:

```text
bassman
```

![Cracking the root password](/images/vulnyx/lower7/root_crack.png)

### Obtaining Root Access

With the recovered password, I switched to the root account.

```bash
su root
```

The authentication was successful!

I now had root access to the machine.

![Root access](/images/vulnyx/lower7/root.png)

---

## Attack Path Summary

1. Enumerate the target and discover FTP and HTTP services.
2. Connect anonymously to FTP and discover the username `a.clark`.
3. Recover the FTP password.
4. Authenticate to FTP as `a.clark`.
5. Investigate the Node.js application and its file upload functionality.
6. Discover that JavaScript files are accepted.
7. Obtain a reverse shell as `a.clark`.
8. Enumerate sudo permissions, groups, and local users.
9. Discover that `a.clark` belongs to the `shadow` group.
10. Read `/etc/shadow` and recover the root password offline.
11. Switch to root using the recovered password.

---

## Key Takeaways

- Anonymous FTP access can disclose useful information, including usernames.
- Always investigate file upload functionality when interacting with web applications.
- Different file extensions may be handled differently by the application.
- Always check user group memberships during Linux privilege-escalation enumeration.
- Membership in the `shadow` group can expose sensitive password hashes.
- Weak passwords can make offline password recovery possible.
- Always check whether recovered credentials can be used with `su`.

This machine was a good example of how information disclosed through FTP can lead to initial access, while an interesting group membership can provide a path to root.

---

## Credentials

```text
a.clark: dragon
root:bassman
```

---

## Flags

```text
user:9f903b45d270a2d0b95c68b4f3aac03f
root:97b79229372dea359415afef3e350241
```
