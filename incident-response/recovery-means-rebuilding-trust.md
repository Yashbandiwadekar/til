# Recovery Means Rebuilding Trust, Not Just Restoring Files

**What:** After a serious compromise, the old environment can't vouch for itself.
Recovery means building identity, devices and data back up from sources the attacker
never controlled, and checking each layer before the next one relies on it.

**Why it matters:** "Restore and reconnect" is the fast answer, and it can restore the
attacker too. A clean laptop joined to a compromised domain isn't clean.

## Details

**The order matters, because each layer trusts the one before it:**

```
containment confirmed
   -> isolated recovery network + clean admin workstations
      -> identity
         -> servers and endpoints
            -> validated data
               -> production, with monitoring already on
```

**Use gates, not dates.** Before each step there is a question that needs evidence:

| Before I... | I need to know |
|---|---|
| Wipe anything | The evidence has been captured |
| Build identity | The attacker's access and persistence are gone |
| Rebuild in bulk | A small pilot worked |
| Release data | It was scanned, opens correctly, and its owner accepts it |
| Go live | Monitoring works and a backup has been restored in a test |

A failed gate stops that piece of work. Skipping it to hit a date is how reinfection
happens.

**Active Directory: recover or start again?**

| | Recover the forest | Build a new forest |
|---|---|---|
| Needs | A known-good backup from before the compromise | Verified user and group records |
| Main risk | Hidden persistence: ACLs, GPOs, SIDHistory, extra admins | Effort: every device has to rejoin |
| Choose when | Investigators can show the backup is clean | Nobody can show that |

When recovering, reset **`krbtgt` twice**, because AD remembers its previous password
and forged tickets keep working until it is flushed. Microsoft's guidance differs on
the gap: its ransomware playbook says in rapid succession, while Defender for Identity
says wait at least 10 hours. The first cuts an attacker off faster, the second avoids
breaking valid tickets.

When starting again, don't import old GPOs, delegations or admin accounts. That
carries the problem across.

**Data goes through quarantine:** copy to new storage, scan, check it opens and the
record counts match, let the business owner review it, then release it. Tell owners
plainly what is partial or lost.

**Don't forget the people.** Recovery takes much longer than containment. One owner per
workstream and real rest breaks prevent the tired mistake that loses evidence.

## Source

Microsoft, [AD forest recovery](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-perform-initial-recovery)
and [ransomware response approach](https://learn.microsoft.com/en-us/security/ransomware/incident-response-playbook-dart-ransomware-approach);
NIST [SP 800-61r3](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r3.pdf).
Related: [DCSync](../active-directory/dcsync.md),
[containment gates](../dfir/containment-gate-design.md). 2026-12-24.
