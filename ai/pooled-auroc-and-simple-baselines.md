# Pooled AUROC Can Hide a Model That Isn't Working

**What:** AUROC asks "does a random attack sample score higher than a random benign one?"
If you pool several days together, a model can score well just by rating *attack-heavy days*
higher, without telling attack from benign *within* any day.

**Why it matters:** An alert has to pick the bad ten seconds out of today's traffic. Knowing
that Friday was worse than Tuesday doesn't help.

## Details

My attack forecasting model had a pooled AUROC of **0.80**. Broken down by test day:

| Test day | Model | Just counting flows |
|---|---|---|
| DoS | 0.989 | 0.992 |
| Web attacks | **0.500** | 0.516 |
| Infiltration | 0.778 | 0.621 |
| Mean of days | 0.755 | 0.709 |

Two checks explained it:

- **Replace every score with that day's average.** This removes all within-day skill, and
  pooled AUROC was *still* 0.715. Most of the 0.80 came from ranking days.
- **Compare with something trivial.** On the DoS day, one raw feature (`flow_count`, no
  training at all) matched the Transformer. In a separate leave-one-day-out test over seven
  other days, counting flows averaged 0.812 and the Transformer 0.744.

**It had learned a shortcut.** When I fixed `flow_count` at its average value, the DoS day
fell from 0.989 to **0.078**. The model had mostly learned "a lot of traffic means attack".

**Why the web attack day sat at 0.500:** a typical "attack" window there held about 2 attack
flows out of roughly 250. Totals over the window can't show that, so the limit was how I
defined the samples, not the network.

**What I do now:**
1. Report AUROC **per day** (or per host), then the unweighted mean.
2. Print the number of *independent* events. My 7,191 test samples were only 12 attack
   episodes over 3 days, too few to rank similar models.
3. Always include a one-line baseline and a default gradient-boosted tree.
4. Neutralise the strongest feature and see what's left.

## Source

Diagnosing my network attack forecasting project (CIC-IDS-2018). Related:
[Data Leakage](data-leakage-in-attack-splits.md).
