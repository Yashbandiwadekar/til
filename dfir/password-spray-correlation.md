# Password Spray: Why Lockout Misses It

**What:** A brute force tries many passwords on one account. A **spray** tries one
password across *many* accounts, then moves to the next password. Each account sees
only a few failures, so per-account controls stay quiet.

**Why it matters:** The signal isn't in any single account. It only appears when you
group failures by *source* and count how many different users were tried.

## Details

I ran one for real, inside an isolated Docker network with an attacker container and
an SSH victim:

| | |
|---|---|
| Accounts x passwords | 10 x 5 = 50 attempts, 3 s apart, about 5 minutes |
| Most attempts any one account saw | 5 |
| Result | 48 failures, 2 successes (two accounts shared a weak seasonal password) |

The loop order is what makes it a spray:

```
for password in passwords:      # outer loop
    for user in users:          # each user gets one try per round
        try_login(user, password)
```

**What the analyzer reported (53 alerts):**

| Alert | Count | Severity |
|---|---|---|
| Failed SSH login | 48 | Low |
| Successful SSH login | 2 | Informational |
| **Password spray** (many users, one source) | 1 | High |
| **Success after multiple failures** | 2 | High |

Only the last two rows are worth waking someone for. Correlation turned 53 events
into 3 alerts, and those 3 told the whole story: a campaign happened, and these two
accounts fell.

**The correlation idea:**

```
group failed logins by source IP over a time window
alert if distinct usernames >= N
raise priority if the same source then logs in successfully
```

**Where this breaks:** a spray spread across many source IPs defeats grouping by
source. Then look for a jump in distinct accounts failing across the whole estate,
or the same client fingerprint. A slow spray also needs a longer window.

## Defenses

- **MFA**, so a correct guess isn't enough on its own.
- **Ban common and seasonal passwords.** The eight accounts with unique random
  passwords were never at risk from this list.
- **Key-only SSH** where possible.
- Keep lockout for brute force, but don't count on it for sprays.

## Source

Attack exercise in my SIEM/EDR/DFIR automation project, 2026-09-24. MITRE
**T1110.003** (Password Spraying); the logins that worked map to **T1078**.
