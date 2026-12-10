# Host & Network Penetration Testing: The Metasploit Framework CTF 2

**Tools:** Nmap, Metasploit Framework, rsync

---

## Step 1 - Recon target1 with Nmap

> **Hint:** Enumerate the open port using Metasploit, and inspect the RSYNC banner closely; it might reveal something
> interesting

```bash
nmap -sC -sV target1.ine.local
```

<img width="940" height="351" alt="image" src="https://github.com/user-attachments/assets/cec33532-9624-4c38-a1a6-a15e85d180f7" />


**What's actually happening here:** port 873 is specifically for **rsync daemon protocol** (`rsyncd`), which is a
distinct mode of operation from the far more common "rsync over SSH" setup. in daemon mode, rsync runs as its own
standalone network service with its own lightweight authentication and access-control system defined entirely in a
config file (`/etc/rsyncd.conf`), completely independent of OS user accounts or SSH. This is an important diction:
because its not SSH, theres no OS login involved at all - access is governed purely by what the daemon's config file
defines as available "modules" and whether each modules requires a password.

## Step 2 - Flag 1: Enumerate the rsync module list

```bash
rsync rsync://target1.ine.local
```

**Why omitting a module name triggers listing:** the rsync daemon protocol defines a specific behavior - connecting to
`rsync://host/` with an empty path (no module specified) causes the daemon to respond with its full **module list**
rather than any file content. This is by design, intended for legitimate discovery (so a user can see what's available
before picking a module), This is by design, but it becomes a recon goldmine when the administrator has put sensitive
information into a module's description/comment filed, not realizing that field is visible to literally anyone who
connnects without even authenticating.

<img width="940" height="208" alt="image" src="https://github.com/user-attachments/assets/e52b0dbb-a3b6-420b-935d-8d93711ebda4" />


This flag required **zero file access** — it was exposed purely through the metadata returned by the most basic,
no-credential-required interaction possible with the service: simply asking "what do you have?"

## Step 3 - Flag 2: pull down the files from the `hackupwscohen` share

> **Hint:** The files on the RSYNC server hold valuable information. Explore the contents to find the flag.

```bash
rsync -av rsync://target1.ine.local/backupwscohen/ .
```

<img width="834" height="376" alt="image" src="https://github.com/user-attachments/assets/ed103407-e086-41ac-928b-08c9f55ec14b" />



**Flag semantics:** `-a` ("Archive mode") is itself a bundle of several other flags(`-rlptgoD`) that together mean:
recurse into subdirectories, preserve symbolic links as links(don't follow them). preserve file permissions, preserve
modification timestamps, preserve group and owner, preserve device/special files. This is precisely the flag combination
for real backup jobs, because it round-trips a directory tree faithfully rather than just copying raw file bytes. `-v`
adds per-file verbose output so you can see exactly what was transferred.


**Why this is exploitable at all:** a properly configured rsync module would set `auth users = someuser` plus a
`secret file` in `rsyncd.conf`, requiring a password before any file transfer is permitted. This module had neither its
an **anonymous, unauthenticated** share, meaning literally anyone who can reach port 873 on this host can pull a
complete copy of its entire contents, no credentials, no logging in step, nothing. This mirrors a disturbingly common
real-world misconfiguration where internal "backup" or "staging" rsync share are setup quickly for convenience and never
locked down afterward.

Inspecting the downloaded files:

```bash
cat pii_data.xlsx
```

<img width="940" height="168" alt="image" src="https://github.com/user-attachments/assets/6911c2ca-b45e-4f7b-be3d-286324a5c9d5" />



## Step 4 - Recon target2 with Metasploit (db_nmap)

```
workspace -a LInuxx
db_nmap -sC -sV target2.ine.local
```

<img width="940" height="633" alt="image" src="https://github.com/user-attachments/assets/cb66a976-c6cc-4adc-b557-3a08bfbc5585" />


**What is ROXY-WI:** an open-source web-based front-end for managing load-balancer/proxy software - specifcally HAProxy,
Nginx and Keepalived

**The vulnerability class:** Roxy-WI has had multiple discloded CVEs involving \*Unauthenticated OS command
injection\*\* in specific API endpoints - Where a parameter that's supposed to be a simple value (like a service name, a
config section identifier, or similar) is passed, insufficiently validated, into a function that ultimately builds and
executes a shell command string (commonly via Python's `subprocess` with `shell=True` or similar patterns in ehaterver
backed language is used) Because certain vulnerable endpoints were reachable without any session/authentication token,
an attacker doesnt need any valid Roxy-WI login at all. A raw unauthenticated HTTP request is enough to reach the
vulnerable code path.

<img width="940" height="361" alt="image" src="https://github.com/user-attachments/assets/37a01a41-c323-4225-a792-452f7eb3f8ae" />


**What Autocheck is doing befroe the real exploit fires:** `Autocheck` sends a harmless side-effect probe (here, likely
a benign test command like `id` or `echo` injected through the same vulnerable parameter) specifically to confirm the
targetis actually vulnerable _before_ commiting to sending a full payload stage. This avoids wasting time/noise against
a patched or non-matching target, and is good practice generally since a failed full-exploit attempt against a
non-vulnerable target can sometimes crash the service or leave more obvious log traces than a lightweight check does.

Once confirmed vulnerable, the module sends the actual payload through the same injection point, and because the Roxy-WI
web application process executing the injected command runs as the low-privilege `www-data` user (the conventional
default account Apache/Web app worker processes run as Debian/ubuntu systems,deliberately unprivileged so that a
compromised web app doesn't automatically mean full root compromise). The resulting meterpreter session inherits exactly
the same limited privilege level.

Dropping to a shell as `www-data`:

```bash
cd /
ls
cat flag.txt
```

<img width="940" height="614" alt="image" src="https://github.com/user-attachments/assets/b88fea35-4046-45cc-adad-f344b73508ef" />


## Step 6 - Flag 4: Scheduled cron job

```bash
cd /etc/cron.d/
ls -al
```


**Reading the cron.d directory listing itself as evidence:** `e2scrub_all` is a legitimate, standard Ubuntu system
file(Used for periodic ext4 filesystem consistency checking). It's old, stock `Jan 8 2022` timestamp establishes a
baseline of "this is what a unmodified cron.d normally conatains." `www-data-cron`, by contrast, has a recent timestamp
(`Nov 16 08:44`, matching the lab's build time) and an unusual name referencing the web server's own service account.
Both strong tells that it was deliberately planted for this challenge rather being a genuine system file.

```bash
cat www-data-cron
```

<img width="940" height="421" alt="image" src="https://github.com/user-attachments/assets/ebe9a43e-a2f1-4bb6-9920-1fc40ad23bb5" />


**Decoding the cron syntax:** the standard crontab line format is
`minute hour day-of-month month day-of-week user command`. Five asterisks in a row (`*****`) each mean "every possible
value of this field".So collectively, "every minute of every hour of every day of evry month on every weekday" ie. This
job fires once every single minute, indefinitely. The sixth filed(`www-data`) is present specifically because files
inside `/etc/cron.d/`(unlike a regular user's own `crontab -e` file) must explicitly specify which user account the job
runs as, since this directory is meant or system-wide jobs that could run as any account.

---

## Summary of Flags

| Flag | Value                              | Found via                                                                       |
| ---- | ---------------------------------- | ------------------------------------------------------------------------------- |
| 1    | `0a9971501765450c883f1797900db41d` | rsync module/share listing banner on target1                                    |
| 2    | `c4b1d6432ffd4c80aca307b8574b8b77` | `pii_data.xlsx` inside the `backupwscohen` rsync share                          |
| 3    | `23dc375b35fa4e438b9143f9361c239e` | Meterpreter shell via `exploit/linux/http/roxy_wi_exec` on target2, `/flag.txt` |
| 4    | `463860cc290e43fdbbdb5a0a94fe4122` | `/etc/cron.d/www-data-cron` scheduled job                                       |
