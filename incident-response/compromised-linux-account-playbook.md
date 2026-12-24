# Playbook: Compromised Linux Account

**What:** What to do after an alert says a password attack on SSH *worked*. I wrote it
as the follow-up to my [password spray lab](../homelab/2026-09-24-password-spray-report.md),
where two accounts fell.

**Why it matters:** The alert is the start. The question that decides severity is
**what did they do after logging in?**

## Details

**1. Confirm it.** Did the login come from the attacking source, after its failures?

```bash
grep 'Accepted' /var/log/auth.log
grep '<source-ip>' /var/log/auth.log | grep -c 'Failed password'
```

**2. Scope it.** Search every host for that source, and for those accounts from any
source. Someone who sprayed one server probably tried others.

**3. Capture before you cut.** Killing the session destroys this:

```bash
who; last -F | head            # sessions
ss -tnp                        # live connections
ps auxf                        # process tree
```

**4. Contain.**

```bash
sudo usermod --lock --expiredate 1 <user>   # lock alone still allows SSH keys
sudo pkill -KILL -u <user>                  # end what is already running
```

Then block the source. Isolating the whole server is a bigger decision, so it gets a
[human gate](../dfir/containment-gate-design.md).

**5. Look for what they left behind.**

| Check | Where |
|---|---|
| Added SSH keys | `~/.ssh/authorized_keys`, for every user |
| Scheduled jobs | `crontab -l -u <user>`, `/etc/cron*`, `systemctl list-timers` |
| New users or sudo rights | `/etc/passwd`, `/etc/sudoers.d/`, `useradd` in `auth.log` |
| Privilege use | `sudo` and `su` lines in `auth.log` |
| Recently changed files | `find /etc /home /tmp -newermt '<login time>'` |

**6. Recover.** Reset the password, remove added keys, and move to MFA or key-only SSH.
If they reached root, rebuild the host instead of cleaning it.

**What my lab showed:** the log had both sessions opening and closing within the same
second, which fits a script testing passwords. But `auth.log` records the login, not
the commands run over it. "No activity seen" there means "not logged", so I'd want
`auditd` or an EDR agent before calling it harmless.

**Not tested yet:** I ran the attack and detection for real, but steps 3 to 6 are a
written procedure I haven't run against a live intruder.

## Source

My SIEM/EDR/DFIR lab, 2026-09-24. ATT&CK **T1110.003**, **T1078**, **T1098.004** (SSH
Authorized Keys).
