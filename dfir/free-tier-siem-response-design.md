# Automated Response on Free-Tier Tools

**What:** Two paid-only features shaped my SIEM + EDR + DFIR design, and working
around each gave a design I'd now pick anyway: **push alerts out instead of polling
for them**, and **isolate hosts with the DFIR tool instead of the EDR**.

**Why it matters:** The obvious design (a SOAR calls the SIEM's API, then tells the
EDR to isolate) doesn't work on the free tiers I used. Check which *actions* are
licensed before drawing the architecture, not just which products are free.

## Details

| What I wanted | The catch | What I did |
|---|---|---|
| SOAR reads alerts from Security Onion | External access to its API needs a Pro licence | ElastAlert 2 **pushes** each match to a webhook |
| EDR isolates the host | Elastic Defend's response actions need a paid tier | Velociraptor's quarantine artifact |

```
telemetry -> Elasticsearch -> detection -> ElastAlert 2
                                              | http_post2 webhook
                                              v
                                          responder
                       enrich -> triage -> contain (gated) -> write case
```

**Why push is better here:** it is event-driven, there is no polling delay, and the
responder doesn't need a login to the SIEM's console. The cost is that the webhook
becomes a sensitive endpoint, since anyone who can post to it can trigger
collections. It needs a shared secret at minimum, plus a firewall rule.

**Why quarantine from the DFIR tool is better here:** Velociraptor applies a Windows
IPsec policy that blocks everything *except* its own server. The host is cut off, but
I can still collect evidence from it.

**Raw events need labels.** Raw Windows events carry no rule name, severity or ATT&CK
technique, so the responder can't route them. ElastAlert can add those fields itself:

```yaml
http_post2_static_payload:
  rule.name: "Kerberoasting Detected"
  event.severity: "medium"
  threat.technique.id: "T1558.003"
http_post2_all_values: true     # still forward the original event
```

**Size it early.** Security Onion Standalone documents a 24 GB RAM minimum. With a
victim VM and the response tools, my design needed about 40 GB on a 31 GB machine.
I ended up running Elastic Stack in Docker instead, in about 4.5 GB.

**Tested so far:** alert to responder to case record worked against a real attack.
Velociraptor wasn't deployed for that run, so triage and quarantine are designed and
unit-tested but not yet proven on a live host.

## Source

Building my SIEM/EDR/DFIR automation project. Licence limits are as I found them in
2026, so re-check the vendor pages before relying on them.
