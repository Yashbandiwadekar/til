# ADCS Certificate Abuse

**What:** Active Directory Certificate Services (ADCS) issues certificates that can be
used to log in. If a certificate template is misconfigured, a low-privileged user can
get a certificate that authenticates **as someone else**, including a domain admin.

**Why it matters:** The certificate **survives a password reset**. The usual response
of resetting the account doesn't remove the attacker, who can keep requesting Kerberos
tickets until the certificate expires or is revoked.

## Details

Three of the known paths, by their common names:

| Name | What's wrong |
|---|---|
| **ESC1** | The template lets the *requester* choose the subject name, allows client authentication, and low-privileged users can enrol |
| **ESC4** | A low-privileged user can edit the template, and so can turn it into ESC1 |
| **ESC8** | The web enrolment page accepts relayed NTLM logins |

The ESC1 flow:

```
normal user -> requests a cert, names "Administrator" in it
            -> CA signs it
            -> cert is used for Kerberos login (PKINIT)
            -> ticket as Administrator
```

**What to look for:**
- **4768** (TGT request) with a certificate thumbprint, for an account that doesn't
  normally use a smartcard. This is the most useful one.
- **4887** (certificate issued) where the requested name differs from the requester.
- **5136**, **4899** or **4900**: a template or its permissions changed.
- Tool names like Certipy or Certify are only a backstop, since renaming a file is
  trivial.

4768 with a certificate also fires on every legitimate smartcard logon, so baseline
those users first. The CA has its own audit switch, separate from the DC's:

```cmd
certutil -setreg CA\AuditFilter 127
net stop certsvc && net start certsvc
```

It also needs the "Certification Services" audit subcategory enabled on the CA.

## Defenses

- Remove "supply in the request" from any template that allows authentication, or
  require manager approval.
- Restrict who can enrol and who can edit templates.
- Turn off web enrolment if unused. Otherwise require HTTPS with Extended Protection.
- **In an incident, revoke the certificate and publish the CRL**, as well as resetting
  the password.

## Source

Writing detection rules for my SIEM/EDR/DFIR automation project (MITRE **T1649**). I
wrote the rule from the event documentation and haven't yet run it against a live
ADCS lab.
