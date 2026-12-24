# Ransomware: The First Hours

**What:** The opening moves of a ransomware response: cut the spread, keep the
evidence, and avoid the "helpful" actions that make recovery harder.

**Why it matters:** Early mistakes are the permanent ones. A wiped machine can't be
investigated, and a repair tool run on the only copy of the data can finish the
attacker's job.

## Details

**Order of work**

1. **Isolate, don't power off.** Pull the network cable, drop the Wi-Fi, or cut the
   switch port. If many systems are hit, take the network segment down. Powering off
   loses what's in memory, so keep it for machines you can't disconnect.
2. **Stop everything that copies data.** Pause sync, replication and scheduled backup
   jobs. Otherwise encrypted files can overwrite good copies.
3. **Protect the surviving backups.** Take them offline before checking them.
4. **Talk out of band.** Assume email and chat are being read. Use the phone.
5. **Preserve evidence**, most short-lived first (table below).
6. **Scope it.** Sort machines into infected, suspected and clean. "Suspected" is the
   default until something proves otherwise.
7. **Get legal advice early.** Some reporting deadlines are counted in hours.

**What to save before anything is wiped**

| Evidence | Why |
|---|---|
| Memory from a few affected machines | Running processes, connections, sometimes keys |
| Security, firewall, VPN and DNS logs | Entry point and data theft; these roll over |
| Ransom note and sample encrypted files | Identifies the family |
| Disk images of representative machines | Persistence and timeline |
| The encrypted data itself | A decryptor may be released later |

Hash each item, and log who collected it, when, from where and where it is stored.

**Easy mistakes**

- Reimaging quickly to get people working, before finding how the attacker got in.
- Repairing files in place. Work on a copy, always.
- Logging in to infected machines with a domain admin account, which hands over the
  credential.
- Trusting the extension or the note to name the family. Confirm it, then check
  [No More Ransom](https://www.nomoreransom.org) for a legitimate decryptor.
- Treating payment as the plan. It doesn't guarantee a working decryptor, remove the
  attacker's access or prove stolen data was deleted.

**Two questions, not one:** "Can we get the files back?" and "Was data stolen?" are
separate. Good backups answer only the first.

## Source

CISA, [#StopRansomware Guide](https://www.cisa.gov/sites/default/files/2025-03/StopRansomware-Guide%20508.pdf)
(response checklist), and general incident response study, 2026-12-24.
