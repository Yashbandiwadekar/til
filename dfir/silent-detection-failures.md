# Silent Detection Failures

**What:** A detection can run without errors and still be unable to fire, because
the data it needs never reaches it. The output, "0 alerts", looks exactly like a
clean network.

**Why it matters:** I hit this in two separate projects. Both times the rule logic
was fine or nobody had questioned it, and nothing crashed. Only feeding it input
that *had* to trigger an alert exposed the gap.

## Details

**Case 1: one `sshd` flag emptied the log.** In my lab I ran a real password spray
against an SSH container and got **zero alerts**. The container started sshd with
`-e`, which sends sshd's own messages (`Failed password`, `Accepted password`) to
stderr instead of syslog. PAM logs separately, so `auth.log` still had content and
looked healthy. It was only missing the lines the analyzer parses.

```bash
/usr/sbin/sshd -D -e    # sshd's messages go to stderr, not auth.log
/usr/sbin/sshd -D       # foreground, still logs to syslog
```

After removing `-e`, the same attack produced 53 alerts.

**Case 2: certificate checks that could never fire.** In a team project that
analyses mail-server TLS from PCAPs, two things were wrong:
- The code asked `tshark` for X.509 field names that the installed version doesn't
  have. `tshark` exited with an error, an `except` turned that into an empty list,
  and all four certificate checks saw "no certificates" on every capture.
- The weak-cipher check searched for `"RC4"` in the cipher name, but `tshark` reports
  the cipher as a hex code such as `0x000a`. The string could never match.

Fixing the certificate extraction took one deliberately bad capture from 3 findings to 6.

**Habits I took from this:**
1. **Test with a known positive**, end to end. A rule that has never fired is
   unproven, not quiet.
2. **Schedule a canary**, such as a fake failed login, and alert if its detection
   does *not* arrive.
3. **Check for the specific lines the rule needs**, not just that the log file
   exists and is growing.
4. **Never turn a collector error into an empty result.** "Could not look" and
   "looked and found nothing" need different outputs.
5. Check field names against the installed tool: `tshark -G fields`.

## Source

The attack run in my SIEM/EDR/DFIR automation project (2026-09-24), and the bug log
of SecureMailScope, a team project.
