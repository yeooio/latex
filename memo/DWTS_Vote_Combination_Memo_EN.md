# Internal Email: Recommendations on Combining Judge Scores and Audience Votes in DWTS (Based on Our Replay Analysis and Robust Rule Design)

To: DWTS Producers (Executive Producers / Showrunners)  
Date: 2026-02-02  
Purpose: To strike a more robust and explainable balance between “technical credibility (judges)” and “audience engagement (votes)”, while reducing controversy risk in high-disagreement weeks.

---

## Key Takeaways
- **Main rule**: Recommend **Percentage (share-based weighted fusion)**, with judge weight around **40%** (our compromise recommendation: $\alpha\approx 0.4018$).
- **Bottom-2**: Recommend *not* using it as a routine “override” (our replays show it would rewrite eliminations in **28.7%** of weeks).
- **Robustness add-on (optional, as an “insurance policy”)**: To handle extreme uncertainty, consider a **low-frequency, auditable** safety valve.
  - Recommended robust parameters: $(\alpha_0,\gamma,I)=(0.35,0.05,1)$.
  - Judges’ weight adapts only mildly: $\alpha_{s,w}\in[0.35,0.40]$ (mean about 0.3796).
  - Safety-valve trigger rate: 1/261 (about **0.38%**); trigger threshold $Z_{th}=1.645$.

---

## 1) Background: Why a More Robust Fusion Rule Is Needed
Bottom line: **in weeks where judges and audience strongly disagree, the fusion rule itself can change outcomes**, so we should prioritize rules that are *explainable, predictable, and auditable*.

Based on our study of 34 seasons using weekly-slice replay and counterfactual comparisons, two key findings are:
- In “high-controversy weeks” (834 samples), **switching the fusion mechanism flips the weekly winner 20.7% of the time (173/834)**.
- If Bottom-2 is treated as a routine procedure, **28.7% (75/261)** of weeks would involve an intervention that “rewrites elimination”.

---

## 2) How the Two Fusion Mechanisms Differ (Percentage vs Rank)
For communication purposes, it helps to think of them as:
- **Percentage**: weighted sum of *shares*; overall it leans more toward the judge signal.
- **Rank**: convert to *rank points* and then weight; overall it leans more toward audience preference.

Under the baseline comparison at $\alpha=0.5$ (34 seasons):
- **Percentage aligns more with judges**: median judge-alignment (within-season weekly mean Spearman) is about **0.677**; audience alignment is near 0 and more volatile.
- **Rank aligns more with audiences**: median audience-alignment is about **0.375**, while still maintaining moderate judge-alignment (median about **0.548**).

---

## 3) Recommended Official Main Rule

### 3.1 Main Rule
Our Task 2 Pareto search yields the following compromise recommendation:
- Mechanism: **Percentage**
- Weight: **$\alpha\approx 0.4018$ (about 40% judges / 60% audience)**
- Bottom-2: **Off by default (I=False)**

Suggested internal/external phrasing:
- “Judges are about 40% to preserve technical credibility; the audience is about 60% to preserve participation and representation.”
- “Keep the rule stable and predictable; avoid frequent ‘exception overrides’.”

### 3.2 If Bottom-2 Must Be Kept: How to Avoid an ‘Opaque Override’ Perception
We recommend shifting it from a “routine rescue mechanism” to a “low-frequency insurance policy,” with three key design points:
- **Only act within Bottom-2**: swap the two Bottom-2 positions only; leave all other ranks unchanged.
- **Publish the threshold**: use a clear threshold like $Z_{th}=1.645$ (one-sided 95%) and specify trigger conditions.
- **Publish end-of-season stats**: report trigger counts/rates each season; target <1% (our replay shows 0.38%).

---

## 4) Additional Finding: Judges and Audiences Are Not Necessarily ‘Fundamentally Opposed’
Our study also tests whether judges and audiences systematically diverge in feature-driven preferences. On the observed feature set (age, industry, region, partner category):
- **No statistically significant coefficient-level divergence is detected** (none of 68 terms satisfy |Zdiff|>1.96); coefficient correlation is about **0.900**.

Implication: part of the conflict is more plausibly driven by **rule amplification + weekly noise/uncertainty**, rather than completely opposing preferences.

---

## 5) Risk Notes
- High-disagreement weeks are especially sensitive: in the high-controversy sample, mechanism switching corresponds to a **20.7%** winner-flip rate, so we should prioritize “explainable and predictable”.
- If Bottom-2 becomes routine, it becomes high-frequency intervention: our replay rate is **28.7%**, which may weaken trust in voting.
- Adaptation should remain mild: recommended $\alpha_{s,w}$ moves only within 0.35–0.40.

---

## 6) Recommendation Summary
Recommend adopting **Percentage** as the main rule with judge weight at **about 40%**, and keeping **Bottom-2 overrides off by default**. If extreme uncertainty is a concern, add a **public-threshold, Bottom-2-only safety valve with <1% trigger frequency** (about 0.38% in our replay).

—  
(Based on our study: weekly-slice replay, counterfactual comparisons, and robust rule design)
