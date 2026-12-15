# HackTheBox: Meow — Very Easy

**Category:** Starting Point / Telnet
**Machine Link:** https://app.hackthebox.com/machines/Meow

## TL;DR

An exposed Telnet service on port `23/tcp` allows passwordless login as `root`. Connecting directly with a Telnet client and submitting `root` with a blank password grants immediate root shell access and the flag.

## Recon

Verify host reachability (TTL 63 indicates a Linux target):

```bash
ping <TARGET_IP> -c4
```

![ping reachability check against target](../assets/meow/meow-01-ping-check.png)

Scan open TCP ports and service versions:

```bash
nmap -sV <TARGET_IP>
```

Open ports discovered:
- `23/tcp` — `telnet` (`Linux telnetd`)

![nmap service scan showing open telnet port 23](../assets/meow/meow-02-nmap-scan.png)

## Enumeration

1. Only port `23/tcp` (`Linux telnetd`) is open among the top 1,000 TCP ports.
2. Connect to the Telnet service to inspect the login banner and test common default credentials (`admin`, blank username):

```bash
telnet <TARGET_IP> 23
```

Both `admin` and blank logins return `Login incorrect`.

![telnet connection banner and initial login attempts](../assets/meow/meow-03-telnet-login.png)

## Exploitation

1. Connect to the Telnet service on port 23:

```bash
telnet <TARGET_IP> 23
```

2. At the `Meow login:` prompt, enter `root` and press Enter without a password.

3. Confirm the root shell (`root@Meow:~#`), list the current directory, and read `flag.txt`:

```bash
ls
```

```bash
cat flag.txt
```

Flag obtained.

![root shell via telnet displaying flag.txt](../assets/meow/meow-04-root-flag.png)

## Privilege Escalation

No privilege escalation is required; the Telnet misconfiguration grants immediate `root` access upon login.

## Key Takeaway

Legacy unencrypted protocols like Telnet should not be exposed on the network, and administrative accounts must never allow blank passwords. Replace Telnet with hardened SSH using key-based authentication and disabled root login.
