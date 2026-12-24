# Backups That Survive Ransomware

**What:** A backup only counts if the attacker can't reach it. The **3-2-1-1-0** rule
adds that to the older 3-2-1 rule.

**Why it matters:** Ransomware crews look for backups and try to delete or encrypt them
first. Whether one copy was out of reach often decides if recovery is a restore or a
rebuild.

## Details

| Digit | Meaning | What it protects against |
|---|---|---|
| **3** | Three copies of the data | One copy failing |
| **2** | Two types of storage | A fault shared by one type |
| **1** | One copy off site | Fire, theft, site loss |
| **1** | One copy offline or immutable | **An attacker with admin rights** |
| **0** | Zero errors in a restore test | Finding out too late |

**Sync is not backup.** Sync and replication copy *changes*, and encryption is a change.
They protect against a dead disk, not against a bad write. The same goes for RAID.

**Snapshots help only if the attacker can't delete them.** If the storage admin account
can remove them, so can whoever steals it.

**What makes a copy out of reach**

- Separate credentials that aren't in the domain, with MFA.
- Immutability that even an administrator can't shorten.
- Backup management on its own network segment.
- An alert when a job is disabled, retention is cut or snapshots are deleted. That is
  often an early warning of the attack (ATT&CK **T1490**, Inhibit System Recovery).

**Test the restore, not the job.** "Backup completed" says a file was written. A real
test restores a system to somewhere isolated, opens the data and times it. Compare that
time with what the business can tolerate (**RTO**), and the age of the data with how
much it can lose (**RPO**).

**Question to ask of any setup:** if someone had our top admin account for a week, which
copy would still exist?

## Source

CISA, [#StopRansomware Guide](https://www.cisa.gov/sites/default/files/2025-03/StopRansomware-Guide%20508.pdf)
(offline, encrypted, tested backups), and general study, 2026-12-24.
