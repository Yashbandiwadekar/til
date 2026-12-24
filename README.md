# TIL

> Today I Learned — short, focused notes on things I pick up while studying and
> building. One file per concept, kept concise on purpose.

I'm working through cybersecurity — SOC/blue-team, DFIR, and Active Directory
security — so many notes land there, next to coursework and what my own projects
teach me. Each entry is something I actually
learned and understood, written in my own words so I remember it.

## Entries

<!-- Add new entries here as you create them. -->

### Active Directory
- [Kerberoasting](active-directory/kerberoasting.md) — how attackers crack service-account passwords offline, and how to detect it
- [DCSync](active-directory/dcsync.md) — abusing replication rights to pull password hashes from a domain controller
- [AD Detections Are Blind Without Audit Policy](active-directory/ad-audit-policy-for-detections.md) — which audit setting feeds which event ID, and why the DC needs an agent too
- [ADCS Certificate Abuse](active-directory/adcs-certificate-abuse.md) — a misconfigured template lets a user log in as an admin, and a password reset doesn't undo it
- [Kerberos Delegation Abuse](active-directory/kerberos-delegation-abuse.md) — unconstrained, constrained and RBCD, and the directory change that gives each away

### DFIR & Automation
- [Why automated containment needs a human gate](dfir/containment-gate-design.md) — the asymmetry that makes some response actions safe to automate and others not
- [Silent Detection Failures](dfir/silent-detection-failures.md) — two real cases where "0 alerts" meant the rule could never fire
- [Password Spray: Why Lockout Misses It](dfir/password-spray-correlation.md) — a real spray in my lab, and how correlation turned 53 alerts into 3 that matter
- [Automated Response on Free-Tier Tools](dfir/free-tier-siem-response-design.md) — push alerts instead of polling, and isolate with the DFIR tool instead of the EDR

### Incident Response
- [Ransomware: The First Hours](incident-response/ransomware-first-hours.md) — isolate without powering off, stop sync jobs, and what to save before wiping anything
- [Recovery Means Rebuilding Trust](incident-response/recovery-means-rebuilding-trust.md) — why "restore and reconnect" can restore the attacker, and gates instead of dates
- [Backups That Survive Ransomware](incident-response/backups-that-survive-ransomware.md) — 3-2-1-1-0, and why sync is not backup
- [Playbook: Compromised Linux Account](incident-response/compromised-linux-account-playbook.md) — from "the password attack worked" to scope, contain and recover

### SOC Homelab Reports
- [SSH Password Spray, 2026-09-24](homelab/2026-09-24-password-spray-report.md) — a real attack in my lab from port scan to case records: timeline, triage, ATT&CK mapping and what failed

### AI & LLMs
- [Wiring LLM providers into an app (Claude / Gemini)](ai/swappable-llm-providers.md) — swappable AI backends, and the API gotchas: a constructed client isn't working auth, dated model names 404, "thinking" models return empty output, and free tiers need retries
- [Data Leakage: When the Test Set Has Already Been Seen](ai/data-leakage-in-attack-splits.md) — how my F1 went from 0.917 to 0.481 on an honest split
- [Pooled AUROC Can Hide a Model That Isn't Working](ai/pooled-auroc-and-simple-baselines.md) — 0.80 overall, 0.50 on one day, and a flow counter that matched my Transformer
- [A Zero-Knowledge Proof Can Prove the Wrong Thing](ai/zk-watermark-ownership-forgery.md) — forging model ownership without a prior commitment, and the committed-seed fix

### Network & Web
- [TLS 1.3 Says It's TLS 1.2](network/tls13-version-field.md) — the obvious version field is frozen, so read `supported_versions`
- ["Only Localhost Can Call This" Breaks Behind a Tunnel](network/loopback-trust-behind-a-tunnel.md) — every visitor arrives from 127.0.0.1

### OSINT
- [Phishing Datasets That Give Away the Answer](osint/phishing-dataset-bias.md) — list formatting, takedowns and base rates that inflate detector scores

### Git & Tooling
- [Making GitHub contributions actually count](git/make-contributions-count.md) — why real commits sometimes don't show on the graph

### Exploitation
- [Stack Buffer Overflow](exploitation/stack-buffer-overflow.md) — same bug, two payoffs: overwrite an adjacent variable vs hijack the saved return address
- [TryHackMe Buffer Overflow — Command Cheat Sheet](exploitation/thm-buffer-overflow-cheatsheet.md) — copy-paste recon, offset-finding and payload commands (no python3, printf/perl)
- [SQL Injection](exploitation/sql-injection.md) — it all lives at the unescaped quote: auth bypass, UNION extraction, and blind boolean/time-based

### Social Engineering
- [Phishing Awareness Demo](social-engineering/phishing-awareness-demo.md) — how to demo phishing without building a harvester, and the red flags that give a fake login away
- [Phishing Email Analysis](social-engineering/phishing-email-analysis.md) — the SOC triage flow: headers and SPF/DKIM/DMARC, link and attachment inspection, safe tooling, then respond and prevent

### MLBC (Machine Learning & Blockchain Technology)
- [K-Means Clustering](mlbc/k-means-clustering.md) — the assign/update loop, and why the distance table matters more than the final clusters
- [Decision Tree Splitting Criteria](mlbc/decision-tree-splitting-criteria.md) — entropy + Information Gain (maximize) vs Gini Index (minimize), and why mixing them up costs marks
- [Bagging vs Boosting](mlbc/bagging-vs-boosting.md) — parallel/independent vs sequential/corrective, the one distinction behind every Random Forest/AdaBoost/Gradient Boosting comparison
- [Ridge, Lasso, and Elastic Net](mlbc/ridge-lasso-elasticnet.md) — Ridge shrinks, Lasso selects, Elastic Net does both with separate lambdas
- [What Bias Actually Does in a Perceptron](mlbc/perceptron-bias.md) — how one constant moves the decision threshold off zero
- [Naive Bayes: Which Variant for Which Data](mlbc/naive-bayes-variants.md) — Bernoulli (binary), Multinomial (counts), Gaussian (continuous)
- [PCA: Compressing Correlated Features](mlbc/pca-dimensionality-reduction.md) — eigenvalue = how much variance, eigenvector = which direction
- [Merkle Tree: Building the Root and Proving a Transaction](mlbc/merkle-tree-and-proof.md) — pair-wise hashing up to the root, and why a proof needs only log2(n) hashes
- [PoW vs PoS vs PoET](mlbc/pow-pos-poet-consensus.md) — work, stake, wait: how each picks the block creator, its energy cost and its main limitation
- [How Blocks Are Linked, and Why That Beats a Central Ledger](mlbc/block-linking-and-decentralisation.md) — previous-hash chaining with real SHA-256 values, and what breaks when one block is edited
- [Smart Contract Example: Crowdfunding](mlbc/smart-contract-crowdfunding.md) — Kickstarter logic as a compiled Solidity contract, plus the immutability challenge
- [Blockchain for Patient Records](mlbc/blockchain-patient-records.md) — hash on-chain, encrypted data off-chain, patient holds the key; the erasure-vs-immutability privacy concern
- [Accuracy, Precision, Recall and F1](mlbc/confusion-matrix-metrics.md) — four formulas from TP/TN/FP/FN, and the 2TP/(2TP+FP+FN) shortcut for F1
- [AdaBoost: The Weight-Update Loop](mlbc/adaboost-weight-update.md) — error, alpha, normaliser Z, re-weighting, and what eps = 0 or eps > 0.5 does
- [Gradient Boosting: Learning the Residuals](mlbc/gradient-boosting-residuals.md) — mean as base model, trees on residuals, and why the learning rate stays small
- [Nash Equilibrium via the Prisoner's Dilemma](mlbc/nash-equilibrium-prisoners-dilemma.md) — why both confessing is stable even though both denying is better
- [Byzantine Generals' Problem](mlbc/byzantine-generals-problem.md) — agreement with traitors, n >= 3f + 1, and Nakamoto consensus as Bitcoin's fix
- [Normalisation vs Standardisation](mlbc/normalisation-vs-standardisation.md) — min-max into [0,1] vs z-score to mean 0, sd 1, and when each fits
- [Handling Missing Data](mlbc/missing-data-handling.md) — delete vs impute, with the trade-off of each technique
- [Linear Regression: Residuals, MSE and the Best-Fit Line](mlbc/regression-cost-function-intuition.md) — what 'cost' means, least squares worked on four houses, and why huge weights signal overfitting
- [Why a Penalty Shrinks Weights, and Why Only Lasso Hits Zero](mlbc/regularisation-penalty-intuition.md) — the leash/budget picture, one slope vs λ for Ridge/Lasso/ElasticNet, circle vs diamond
- [PCA Worked End to End (Her 10-Point Example)](mlbc/pca-worked-example-teacher-method.md) — covariance, eigenvalues, unit eigenvector, raw vs mean-centred projection
- [MLBC Numericals Drill](mlbc/numericals-drill-practice-set.md) — one recipe plus a self-test question and answer for every numerical type: K-means, metrics, Naive Bayes, PCA, CART/ID3, AdaBoost, least squares, Ridge/Lasso, scaling, Merkle, PoW nonce, PoS odds, PoET/BFT, SHA-256 padding, Nash

---

## How I add a new entry

```bash
./new.sh <category> <slug>      # e.g. ./new.sh active-directory asreproast
```

That scaffolds a dated file from the template; I fill it in and commit.

## Format

Every entry follows the same shape:
- **What** — the concept in one or two sentences
- **Why it matters** — why I'd care about this in practice
- **Details** — the actual mechanics, commands, or gotchas
- **Source** — where I learned it

_Count: 50 entries_
