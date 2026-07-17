# Systematic Testing: 10x and 15x Consistency & Failure Analysis

Continuation of `systematic_testing_5x.md`. Same fixed parameters throughout (`temperature=0.0, max_tokens=200, top_p=1.0, frequency_penalty=0.0, presence_penalty=0.0`, model `gpt-4o-mini`). Consistency % = exact-string match rate of the most common response.

---

## Step 4: 10-Run Test vs. 5-Run Baseline

| Prompt | 5x Consistency | 5x Unique | 10x Consistency | 10x Unique | Did more runs reveal anything new? |
|---|---|---|---|---|---|
| 2a Sentiment | 100% | 1/5 | 90% | 2/10 | Yes — the "This" vs "The" opener swap (seen once in the 5x batch too) shows up again at roughly the same ~10% rate. Confirms it's a real, low-frequency variant rather than a one-off fluke. |
| 2b Product Description | 20% | 5/5 | 30% | 5/10 | Confirms the 5x result wasn't a small-sample artifact — inconsistency is a stable property of this prompt, not noise. Both the "Wireless Precision Mouse" and "SwiftClick Wireless Mouse" templates reappear multiple times. |
| 2c Data Extraction | 100% | 1/5 | 100% | 1/10 | No new patterns — still perfectly deterministic across the whole 10-run batch. |

**Observations:**
- Doubling the sample size didn't uncover any *new* failure modes for 2a or 2c — it just confirmed the patterns already visible at n=5 (2a's rare lexical swap, 2c's total stability).
- For 2b, more runs made the inconsistency **easier to quantify but not any smaller** — consistency stayed in the 20-30% band, telling us this prompt has a persistent structural instability rather than random one-off noise.
- Takeaway so far: 5 runs is enough to *detect* whether a prompt is consistent or not, but you need closer to 10-15 runs to get a stable estimate of *how* inconsistent an unstable prompt actually is.

---

## Step 5: 15-Run Test + Comprehensive Failure Analysis

| Prompt | n | Exact-Match Consistency | Unique Responses | Consistency Verdict |
|---|---|---|---|---|
| 2a Sentiment Analysis | 15 | **93.3%** | 2 / 15 | High consistency |
| 2b Product Description | 15 | **26.7%** (exact) / **60%** (template-level, see below) | 10 / 15 | Low consistency |
| 2c Data Extraction | 15 | **100%** | 1 / 15 | Perfect consistency |

### Failure Pattern Detail

**2a — Sentiment Analysis**
- **Pattern:** Sentence-opener lexical substitution — "This customer message can be classified as..." vs "The customer message can be classified as...". Occurred on 1 of 15 runs.
- **Severity:** Cosmetic only. The actual classification output (`Positive Feedback` / `Customer Satisfaction`) never changed in any of the 15 runs.
- **Root cause:** Near-tied token probabilities at the very first token position; `temperature=0.0` picks the argmax token but doesn't fully suppress runner-up tokens when they're close in probability.

**2b — Product Description**
- **Pattern 1 — Product naming instability:** The model invents a different product name depending on the run: "Wireless Precision Mouse" (9/15 runs) vs "SwiftClick Wireless Mouse" (6/15 runs). The prompt never asked for a specific brand name, so the model has to invent one from scratch each time, and it isn't stable.
- **Pattern 2 — Structural/template split:** Tightly coupled to Pattern 1 — the "Wireless Precision Mouse" name always comes with an inline `**Product Description: [Name]**` header, while "SwiftClick" always comes with a `**Product Name: / Price: / Product Description:**` block header. This is effectively a **two-mode bimodal distribution**, roughly 60/40 split, not random per-token noise.
- **Pattern 3 — Wording drift within the same template:** Even restricting to the 9 "Wireless Precision Mouse" runs, no two are word-for-word identical — feature bullet phrasing, adjective choice, and sentence structure vary each time. Real determinism is closer to 0% at the sentence level; the 26.7% "exact match" number is mostly a couple of runs happening to land on identical phrasing by chance.
- **Pattern 4 — Truncation:** Every single run (all 15, both templates) gets cut off mid-sentence in the "Battery Life" bullet (e.g., "...boasts an impressive battery life, allowing" / "...allowing you"). This is a **consistent, 100%-reproducible failure** caused by `max_tokens=200` being too low for the model's natural completion length — this is a config bug, not a model non-determinism issue, and is trivially fixable by raising `max_tokens`.

**2c — Data Extraction**
- **Pattern:** None. All 15 runs returned byte-for-byte identical output (`Order Number: #12345`, `Order Date: March 15th`, `Delivery Speed: Fast`, `Packaging Condition: Damaged`).
- **Note:** An earlier ad-hoc single run (before any of the 5x/10x/15x batches, see `systematic_testing_5x.md`) produced "Item Number" instead of "Order Number" for the same field — so 100% is true *within this batch*, not an absolute guarantee across all time/model versions. Still, across 30 consecutive calls in this session (5+10+15) it never wavered once.

---

## Cross-Step Summary

| Prompt | 5x | 10x | 15x | Trend |
|---|---|---|---|---|
| 2a Sentiment | 100% | 90% | 93.3% | Stable, ~90-100% band; low-frequency cosmetic variant |
| 2b Product Description | 20% | 30% | 26.7% | Stable, ~20-30% band; genuinely bimodal, not converging toward 100% no matter how many runs |
| 2c Data Extraction | 100% | 100% | 100% | Perfectly deterministic across 30 total calls |

**Conclusions:**
1. **More runs mainly improve the *precision* of the consistency estimate, not the outcome itself.** None of the three prompts changed classification (stable ↔ unstable) between 5, 10, and 15 runs — an unstable prompt at n=5 stayed unstable at n=15.
2. **2b's instability is structural, not statistical noise.** It's a genuine two-template bimodal output distribution plus continuous wording drift, driven by the prompt being open-ended (no fixed brand name, no fixed output schema).
3. **The single biggest, most fixable failure found across all testing was the `max_tokens=200` truncation on 2b** — a 100%-reproducible bug independent of temperature or sampling, worth fixing before drawing further conclusions about "content" consistency for that prompt.
4. **Recommended next step:** tighten prompt 2b with explicit constraints (fixed product name, explicit output schema/section headers) and raise `max_tokens`, then re-run the 15x test to see whether consistency improves — this isolates whether the instability was a prompt-design problem (fixable) vs. inherent model randomness (not fixable via prompting alone).

---

## Step 6: Retest 2b with `max_tokens=500` (Truncation Fix)

Before retesting, the natural (un-truncated) response length was measured directly via the API's `response.usage.completion_tokens` field (not the `len(text)//4` approximation): three test calls at `max_tokens=500` all finished with `finish_reason='stop'` and used **355, 361, and 414 completion tokens**. So `max_tokens=200` was cutting every response off at roughly the halfway point. `max_tokens=500` was chosen to give headroom above the observed range.

### Consistency: original (truncated) vs. fixed (`max_tokens=500`)

| Batch | Original (max_tokens=200) | Fixed (max_tokens=500) |
|---|---|---|
| 5x consistency | 60.0% (3 unique / 5) | 20.0% (5 unique / 5) |
| 10x consistency | 40.0% (6 unique / 10) | 20.0% (9 unique / 10) |
| 15x consistency | 26.7% (10 unique / 15) | **6.7% (15 unique / 15 — every single run different)** |

(Note: the "original" numbers above come from a fresh execution of this notebook and differ slightly from the first Step 4/5 pass — see Cross-Step Summary above — which itself demonstrates that exact-match consistency for this prompt is noisy run-to-run even before touching `max_tokens`.)

### Template-level split (ignoring exact wording), 15x fixed batch
- "SwiftClick Wireless Mouse" (header-block template): **7/15**
- "Wireless Precision Mouse" (inline-header template): **8/15**
- Roughly the same ~50/50 bimodal split observed in the original truncated tests.

### Truncation check, 15x fixed batch
All 15 responses were checked for a clean ending. Two were initially flagged by a naive "ends in `.`/`!`/`?`" check, but manual inspection showed both actually end in a bolded call-to-action (e.g. `...where comfort meets convenience!**`) — the trailing `**` markdown, not truncation, tripped the heuristic. **Confirmed: 0/15 responses were actually cut off** — every run now ends with a complete closing sentence/CTA. The truncation bug is fully fixed.

### Conclusion: did fixing truncation fix consistency?

**No — if anything, exact-string consistency got *worse* (26.7% → 6.7%).** This is the key finding: truncation and content-instability were **two independent problems**, not the same problem:

1. **Truncation** (fixed): was a deterministic, 100%-reproducible config bug — `max_tokens=200` was simply too low. Fixing it was straightforward and worked completely.
2. **Content instability** (not fixed by `max_tokens`): the bimodal product-naming/template split persisted at almost the same rate (~50/50) whether truncated or not. Longer, complete responses actually gave the model *more* room to vary wording (extra sentences, different closing CTAs, reordered features), which is why the exact-match percentage dropped even further at 15x.

This confirms the instability in 2b is a genuine **prompt-design problem**, not a token-budget artifact: the prompt gives the model no fixed product name and no fixed output schema, so it has to invent both from scratch on every call, and `temperature=0.0` doesn't collapse that to a single consistent choice. The fix for *that* would be tightening the prompt itself (e.g., "Use the exact product name 'X'. Use exactly these four section headers in this order: ...") — not adjusting `max_tokens`.
