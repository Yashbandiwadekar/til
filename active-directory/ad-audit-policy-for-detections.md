# AD Detections Are Blind Without Audit Policy

**What:** Most Active Directory detections match Windows Security events, and many of
those events are only written if the right **audit subcategory** is enabled. No audit
setting means no event, and the rule can never fire.

**Why it matters:** A rule with nothing to match is worse than no rule, because it
looks like coverage on a dashboard.

## Details

| Attack | Event ID | Audit subcategory | Logged on |
|---|---|---|---|
| Kerberoasting | 4769, RC4 (`0x17`) | Kerberos Service Ticket Operations | DC |
| Added to a privileged group | 4728 / 4732 / 4756 | Security Group Management | DC |
| DCSync | 4662 with a replication GUID | Directory Service Access | DC |
| Delegation or template tampering | 5136 | Directory Service Changes | DC |
| Certificate logon | 4768 with a certificate thumbprint | Kerberos Authentication Service | DC |
| Anonymous or guest share access | 4624, 5140, 5145 | Logon, File Share, Detailed File Share | File host |

The three group events differ by scope: 4728 is global, 4732 is local, 4756 is
universal.

```cmd
auditpol /set /subcategory:"Kerberos Service Ticket Operations" /success:enable
auditpol /set /subcategory:"Security Group Management"          /success:enable
auditpol /set /subcategory:"Directory Service Changes"          /success:enable
auditpol /get /category:*
```

**Things that catch people out:**
- **The DC needs a log agent too.** Nearly every row above lives in the DC's Security
  log. If only workstations ship logs, none of these rules can fire.
- **4662 and 5136 also need a SACL** (an audit entry) on the object. The subcategory
  alone isn't enough.
- **Set it with a GPO**, not host by host, so it survives a rebuild.
- **5145 is very noisy** on a busy file server. Budget for the volume.
- **The sensitive group may be a custom one.** In a lab I studied, the path to domain
  admin ran through a custom `IT-SUPPORT` group. A rule that only lists built-in groups
  like Domain Admins would have missed it. BloodHound helps find yours.

## Source

Writing the AD rules for my SIEM/EDR/DFIR automation project. Related:
[Kerberoasting](kerberoasting.md), [DCSync](dcsync.md),
[Silent Detection Failures](../dfir/silent-detection-failures.md).
