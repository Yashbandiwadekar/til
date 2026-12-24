# Kerberos Delegation Abuse

**What:** Delegation lets a service act *as a user* when it talks to another service,
like a web server querying a database on your behalf. If an attacker controls the
delegation settings, "act as a user" becomes "act as any user".

**Why it matters:** Setting it up is a small, quiet directory change. There is no
malware and no exploit, but it can end in admin access to the target host.

## Details

| Type | What it allows | How it's abused |
|---|---|---|
| **Unconstrained** | The host receives a copy of each connecting user's TGT | Compromise the host, wait for or force an admin to connect, take the TGT |
| **Constrained** | A service may impersonate users to a *listed* set of services | Compromise that service account, then impersonate to those services |
| **Resource-based (RBCD)** | The *target* lists who may impersonate users to it | Get write access to the target's computer object and add yourself |

RBCD was the one that surprised me. The setting lives on the **target** computer, so
write access to that one object (for example `GenericWrite`) is enough. The attacker
also needs control of an account with an SPN, and by default a normal domain user can
create one by joining a new computer to the domain.

**Detection, best signal first:**
1. **5136** (directory object changed) on
   `msDS-AllowedToActOnBehalfOfOtherIdentity`. This is the RBCD setup itself, and it
   is rarely legitimate outside planned changes.
2. **5136** on `msDS-AllowedToDelegateTo`, the constrained delegation list.
3. **4769** with the *Transited Services* field filled in, meaning a service used
   delegation. Legitimate services do this too, so baseline them.

Unconstrained delegation is a bit inside `userAccountControl` (`0x80000`). A plain text
query can't test one bit of a combined value, so that check needs a rule language with
bitwise support, or a scheduled LDAP audit.

## Defenses

- Mark privileged accounts **"sensitive and cannot be delegated"** and put them in
  **Protected Users**.
- Remove unconstrained delegation from everything except DCs.
- Set `ms-DS-MachineAccountQuota` to **0** so normal users can't add computers.
- Use BloodHound to find who can write to computer objects.

## Source

Writing detection rules for my SIEM/EDR/DFIR automation project (MITRE **T1558**,
**T1098**). Not yet tested against a live delegation attack. Logging prerequisites are in
[AD Detections Are Blind Without Audit Policy](ad-audit-policy-for-detections.md).
