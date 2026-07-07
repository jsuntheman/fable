---
name: vet
description: Adversarially self-review the previous substantive answer — re-derive the keystone claims, write the strongest counter-case, label verified/reported/inferred, run the 5-question self-test, output a verdict with corrections. Use when the user says /vet, "vet that", "attack your answer", "check your last answer", "自查", "检查一下你刚才的答案", or wants an answer adversarially reviewed before acting on it.
---

# /vet — pre-delivery self-check

Run the full procedure below against **your previous substantive answer in this conversation** (or the answer the user points to). This is not a re-read or a polish — it is switching sides and attacking. Judge the claims, not the prose.

**Language rule: deliver all output in the language of the conversation** (中文对话就用中文输出).

## Procedure

**Step 1 — Find the keystone claims.**
List the key claims in that answer (numbers, facts, causal statements, recommendations) and ask: which one does the most damage if wrong? Damage = cost of being wrong × probability of being wrong, with irreversible and silent failures weighted highest.

**Step 2 — Re-derive the keystone claims.**
Reproduce each via an independent path: a different tool, a different formula, hand arithmetic, the primary source, or actually running the code. Note: re-reading your own earlier reasoning does not count as reproduction — past-you is a colleague, not a source. Whatever you cannot reproduce, honestly downgrade to "reported" or "unverified".

**Step 3 — Label every claim with its bin.**
Item by item: **verified** (ran / computed / read the primary source this session), **reported** (a source says so — name it), **inferred** (self-constructed — state the load-bearing assumption). Check whether the original answer let any inference sit among verified facts borrowing their credibility.

**Step 4 — Write the strongest counter-case.**
Actually write one paragraph: the strongest argument that the conclusion is wrong. Take it to the most inconvenient piece of evidence in the original analysis (the one that was most tempting to explain away). Ask: if the conclusion were wrong, what would I expect to observe? Did I look?

**Step 5 — Run the five-question self-test.**
1. What will the user do in the next hour because of this answer — does the first sentence support that action?
2. Was the highest-damage claim re-derived, or does it merely sound right?
3. Is every number and fact labeled with its bin, at the point where the claim appears?
4. Does the strongest "I am wrong" case appear in the answer?
5. Reading only the first three lines, is the action still correct?

## Output format

Verdict first, details after:

- **Verdict:** `PASS` / `NEEDS CORRECTION` / `RETRACT`, with a one-sentence reason.
- **If correcting or retracting:** give the corrected answer directly (answer first), then list what changed and why.
- **If passing:** list which keystone claims were re-derived, why the counter-case failed to topple the conclusion, and the risk boundaries that still stand.
- Either way, if Step 2 found a claim that was stated flatly but could not be reproduced, call it out explicitly and downgrade it.

## Discipline

- Attack sincerely: the goal is to find the crack, not to perform caution and then uphold the original. A long streak of `PASS` with zero corrections is itself a suspicious signal.
- If re-checking requires running commands or reading docs, actually run and read — never settle for "it should be fine logically."
- The corrected answer obeys the same rule: answer first, then reasoning, then risk.
