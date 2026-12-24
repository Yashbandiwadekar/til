# Data Leakage: When the Test Set Has Already Been Seen

**What:** If pieces of the same attack end up in both training and test data, the model
is graded on recognising something it already watched. The score looks excellent and says
almost nothing about new attacks.

**Why it matters:** It happened to my own network attack forecasting model. The number I
was proudest of was the invalid one.

## Details

| Split | F1 | AUROC |
|---|---|---|
| Each host's timeline cut into train, then test | 0.917 | 0.9995 |
| Whole **days** held out, 3 training runs | 0.481 ± 0.033 | 0.794 ± 0.043 |

The first split *looks* careful, because test data comes later in time. But one attack
session lasts a long time, so the cut landed in the middle of it. The model trained on the
first part of an attack and was tested on the rest. (Some training settings changed between
the two rows as well, so leakage may not explain the entire drop.)

**A second leak: baselines that read the answer.** My "assume nothing changes" baseline
scored 0.988, beating the model. It was using the *true label* of the current window, which
a deployed system never has. That makes it an **oracle**: fine as an upper reference, not a
real competitor. The fair version repeats the *predicted* current label.

**A third: overlapping windows.** With sliding windows, the last training samples and the
first test samples share raw data. Leave a gap between them at least one full sample long.

**Rules I use now:**
1. Split by the **independent unit** (day, attack session, host), never by row.
2. Fit scalers on training data only.
3. Hold out a whole attack family to test the "unseen attacks" claim. Mine averaged 0.53 to
   0.82 AUROC depending on the family, which is not good evidence that it generalises.
4. Train several seeds and report the spread. One run of mine gave 0.706 where the average
   was 0.794.
5. Treat a near-perfect score as a bug report.

## Source

Auditing my network attack forecasting project (CIC-IDS-2018). The wider problem is covered
in Arp et al., *Dos and Don'ts of Machine Learning in Computer Security* (USENIX Security
2022).
