# Phishing Datasets That Give Away the Answer

**What:** The usual recipe for a phishing detector is a phishing feed for the bad class and a
top-sites list for the good class. The two lists are *formatted* differently, so a model can
score very well just by spotting which list a name came from.

**Why it matters:** That model has learned nothing about phishing and fails on real links.
After fixing the data my numbers were modest, but I could believe them.

## Details

**The giveaways I found:**

| Giveaway | Phishing feed | Top-sites list |
|---|---|---|
| Has a subdomain | 39% | about 0% (lists registered names only) |
| Sits on free hosting (`pages.dev`, `duckdns.org`) | 33% | about 0% |
| Still resolves in DNS | 27% | 89% |

The first two let a model win by counting dots. The third is a **time leak**: phishing names
stop resolving *because* they were caught and taken down, which nobody knows at the moment of
detection.

**Fixes:**
1. Compare both classes as **registered names** (`example.co.uk`), using the Public Suffix List
   including its private section, so `x.pages.dev` counts as someone's free-hosted site.
2. Test free-hosting names separately.
3. Take benign names from **deep** in the ranking, and never use the rank as a feature.
4. Drop names already deleted from the registry.
5. Test on a **different feed** from the one used to build the dataset.

**What honest numbers looked like** for my rule-based scorer on an unseen feed: AUC 0.79, with
only 62 live phishing names, so the uncertainty is wide.

**Then the base rate bites.** Suppose 1 in 100 links checked is phishing:

| Alert level | Catches | False alarm rate | Alerts that are really phishing |
|---|---|---|---|
| HIGH | 19.4% | 0.6% | about 25% |
| MEDIUM and up | 48.4% | 11.2% | about 4% |

`precision = (recall x p) / (recall x p + FPR x (1 - p))`, with p = 0.01.

A balanced 50/50 test set hides this completely.

**One feature that held up:** on the live feed, 39% of phishing names were registered in the last
30 days, against 0.1% of benign names. On the stale snapshot the same rules were useless
(AUC 0.49), because the names still alive were mostly older sites.

## Source

Building [PhishScope](https://github.com/Yashbandiwadekar/PhishScope), my OSINT mini project. It
uses passive lookups only and never visits the site.
