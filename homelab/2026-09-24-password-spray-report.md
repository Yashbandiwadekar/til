# SOC Homelab Report: SSH Password Spray

| | |
|---|---|
| **Date** | 2026-09-24, times in UTC |
| **Verdict** | True positive: two accounts compromised |
| **Severity** | High |
| **Environment** | Isolated Docker network, my own machine, throwaway accounts |

**What:** A real password spray against an SSH server in my homelab, followed from
the first port scan to the case records.

**Why it matters:** It tests the whole chain (attack, log, detection, response, case)
with real traffic instead of sample logs. That is how I found a logging fault that no
sample file would have shown.

## Lab setup

| Part | Role |
|---|---|
| Ubuntu 22.04 container, OpenSSH | Victim with 10 accounts |
| Alpine container | Attacker: `nmap`, `sshpass` |
| Linux auth-log analyzer | Detection and correlation |
| FastAPI responder | Enrichment, response actions, case writing |
| Elasticsearch and Kibana in Docker | Case storage |

The attack network had no route to the internet or to the host's other networks.

## Timeline

| Time | Event |
|---|---|
| 12:50:02 | Port scan and SSH banner grab |
| 12:50:45 | Spray starts: 10 users, 5 passwords, 3 s apart |
| 12:55:42 | Login succeeds for `svance` |
| 12:55:45 | Login succeeds for `dlee` |
| 12:55:49 | Spray ends: 50 attempts, 48 failed |

## Detection

| Alert | Count | Severity |
|---|---|---|
| Failed SSH login | 48 | Low |
| Successful SSH login | 2 | Informational |
| Password spray | 1 | High |
| Success after multiple failures | 2 | High |

**Why it's a true positive:** one source tried every account, each account saw only 5
attempts, and the same source then logged in to two of them.

## Response

The three high alerts were forwarded and each became a case.

| Step | Result |
|---|---|
| Enrich | Ran, but returned nothing: no other log source was connected |
| Find the host's forensic agent | Failed as expected: Velociraptor wasn't deployed |
| Forensic triage | Skipped, reason recorded |
| Isolate the host | Skipped, reason recorded |
| Write the case | Done for all three, confirmed by querying Elasticsearch directly |

## ATT&CK mapping

| Technique | Where |
|---|---|
| T1595 Active Scanning | Port scan |
| T1110.003 Password Spraying | The attack |
| T1078 Valid Accounts | The two successful logins |

## Root cause and fixes

Two accounts shared a weak seasonal password. The eight with unique random passwords
were never at risk from this list.

1. Reset both accounts, end their sessions and review what they did after login.
2. Require MFA or key-only SSH.
3. Block common and seasonal passwords.
4. Alert on many usernames failing from one source, not only on lockouts.

## What went wrong

The first run gave **zero alerts**. The victim's `sshd` ran with `-e`, so its login
messages never reached `auth.log`. I removed the flag and repeated the whole exercise.
Details: [Silent Detection Failures](../dfir/silent-detection-failures.md).

## Limits

- Triage and isolation have not been proven on a live host.
- The victim had no EDR agent, so Elastic's own detection rules were not tested.
- One attacker address. A spray from many addresses would be harder to correlate.

## Source

My SIEM/EDR/DFIR automation project. The concept behind the detection is in
[Password Spray: Why Lockout Misses It](../dfir/password-spray-correlation.md).
