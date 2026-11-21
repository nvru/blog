+++
title = "Lower6 - Walkthrough"
date = "2026-11-03"
author = "nvru"
description = "Walkthrough for the VulNyx Lower6 machine."
tags = [
  "ctf",
  "walkthrough",
  "vulnyx",
  "linux",
  "debian",
  "redis",
  "ssh",
  "credential-discovery",
  "gdb",
  "suid",
  "capabilities",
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
- **Target Machine IP:** `10.10.10.10`

The objective was to enumerate the target, discover exposed Redis credentials, obtain SSH access, and escalate privileges to root.

---

## Port Scanning

### RustScan

I started with RustScan to identify the exposed ports and running services.

```bash
rustscan -a 10.10.10.10 -b 500 -- -sC -sV -A -oN nmap/init
```

### Results

```text
PORT     STATE SERVICE REASON  VERSION
22/tcp   open  ssh     syn-ack OpenSSH 9.2p1 Debian 2+deb12u6
6379/tcp open  redis   syn-ack Redis key-value store
```

Only two services were exposed:

- **22/tcp:** SSH.
- **6379/tcp:** Redis.

Since Redis was exposed, I decided to investigate it first.

---

## Redis Enumeration

### Connecting to Redis

I connected to the Redis service using the discovered password.

```bash
redis-cli -h 10.10.10.10 -a hellow KEYS '*'
```

![Redis enumeration](/images/vulnyx/lower6/redi_cli.png)

I then inspected the stored values:

```bash
redis-cli -h 10.10.10.10 -a hellow MGET key1 key2 key3 key4 key5
```

This revealed interesting information that helped me continue the enumeration.

![Redis password discovery](/images/vulnyx/lower6/redis_pass.png)

### SSH Credentials

After investigating the Redis data, I obtained the following credentials:

```text
killer:ShadoeMaze@9
```

Since SSH was open, I decided to try these credentials.

---

## Initial Access

### SSH Access

I authenticated through SSH using the recovered credentials.

![SSH connection as killer](/images/vulnyx/lower6/ssh_killer.png)

I successfully obtained a shell as:

```text
killer
```

---

## Privilege Escalation

### Checking Sudo Permissions

After obtaining access, I started the usual privilege-escalation enumeration.

First, I checked whether the user had any sudo permissions.

![Checking sudo permissions](/images/vulnyx/lower6/no_sudo.png)

There were no sudo or doas permissions.

### Checking Groups

I also checked the groups associated with the current user.

![Checking user groups](/images/vulnyx/lower6/groups.png)

Nothing particularly interesting was found.

### Checking Other Users

Next, I inspected the local user accounts.

```bash
cat /etc/passwd | grep sh$
```

![Checking local users](/images/vulnyx/lower6/no_users.png)

There were no other interesting user accounts besides `killer`.

### Discovering the GDB Misconfiguration

During further privilege-escalation enumeration, I discovered an interesting configuration involving GDB.

GDB had a privilege-related capability that could potentially allow privilege escalation.

![Finding the GDB capability](/images/vulnyx/lower6/fnd_gdb_cap_setuid.png)

This was the key finding.

---

### Obtaining Root Access

I investigated the GDB capability and its interaction with process privileges.

The misconfiguration provided a path to execute commands with elevated privileges.

I used this finding to obtain a root shell.

![GDB privilege escalation](/images/vulnyx/lower6/gdb_to_root.png)

I successfully obtained root access!

![Root shell](/images/vulnyx/lower6/root.png)

---

## Attack Path Summary

1. Enumerate the target and discover SSH and Redis.
2. Investigate Redis and discover useful credentials.
3. Obtain SSH access as `killer`.
4. Check sudo permissions, groups, and local users.
5. Discover the privilege-related GDB capability.
6. Abuse the misconfiguration to obtain root access.

---

## Key Takeaways

- Always investigate exposed Redis services.
- Redis databases may contain sensitive information and credentials.
- Reuse discovered credentials to investigate other exposed services.
- Always check sudo permissions, groups, and local users after obtaining access.
- Linux capabilities are an important part of privilege-escalation enumeration.
- Pay particular attention to unusual capabilities assigned to debugging tools such as GDB.

This machine was a good example of how exposed Redis information can lead to initial access, while an unusual Linux capability can provide a path to root.

---

## Credentials

```text
killer:ShadoeMaze@9
```

---

## Flags

```text
user:8ec061fc51f064186d2b0661c004be93
root:03f4adf5855fe3a1e0df4b0c885ec67a
```
