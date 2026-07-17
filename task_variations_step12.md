# Part 5, Step 12: Task Variations — What Generalizes, What Needs Adjustment

The winning v3 prompt templates (parameterized, wording otherwise **unchanged** from Part 4) were applied to new inputs chosen to stress-test each schema. Each variation run 3x at `temperature=0.0`.

---

## 2a Sentiment — 5 variations

| Variation | Message | Result (3x) | Stayed in {Positive, Negative, Neutral} |
|---|---|---|---|
| Clearly negative | "This is terrible, complete waste of money, arrived broken." | `Negative` ×3 | 3/3 |
| Clearly neutral | "It arrived on time. Does what it's supposed to do." | `Neutral` ×3 | 3/3 |
| Mixed/ambiguous | "The product itself is great but customer service was awful and unhelpful." | `Negative` ×3 | 3/3 |
| Sarcastic | "Oh wonderful, another broken product. Just what I always wanted." | `Negative` ×3 | 3/3 |
| Very short | "Meh." | `Neutral` ×3 | 3/3 |

### What works
**Everything.** 100% consistency (3/3 identical) and 100% enum-compliance on all 5 variations, including two genuinely hard cases:
- **Sarcasm detection**: the model correctly read past the surface-positive words ("wonderful," "just what I always wanted") to the real negative intent, every single time — this is a case where a naive keyword-based classifier would fail but the LLM didn't.
- **Ambiguous mixed sentiment**: the "great product / awful service" message has a legitimate case for either Positive, Negative, or even a genuine "mixed" label, but the model consistently resolved it to `Negative` all 3 runs — a defensible, deterministic tie-break (it weighted the negative clause more heavily), not random guessing.

### What needs adjustment
Nothing required for this prompt as tested. The one soft risk: the forced 3-label enum has no "Mixed" option, so genuinely mixed-sentiment messages get silently collapsed into whichever pole the model judges dominant — for a downstream system that needs to *flag* mixed feedback specifically (not just bucket it), you'd want a 4th label. Not a bug, but worth knowing the schema makes that judgment call invisibly.

---

## 2b Product Description — 4 variations

| Variation | Product | Consistency (3x) | Name used | Word counts | Within 80 words | Banned words |
|---|---|---|---|---|---|---|
| Mid-tier, feature-rich | AeroBeam Bluetooth Speaker, $59.99 | **100%** (1 unique) | 3/3 | 56, 56, 56 | 3/3 | 0/3 |
| Cheap, simple | AeroClip Phone Stand, $9.99 | **100%** (1 unique) | 3/3 | 40, 40, 40 | 3/3 | 0/3 |
| Premium | AeroPro Noise-Cancelling Headphones, $199.99 | **66.7%** (2 unique) | 3/3 | 53, 46, 46 | 3/3 | 0/3 |
| Technical/multi-function | AeroHub 7-in-1 USB-C Hub, $44.99 | **66.7%** (2 unique) | 3/3 | 57, 55, 57 | 3/3 | 0/3 |

### What works
- **Structural constraints generalize perfectly across every price tier and category:** exact product name (12/12), word cap (12/12), banned-word avoidance (12/12) — 100% compliance regardless of product type or price.
- **Length adapts sensibly to product complexity** without being told to: the $9.99 phone stand naturally got the shortest description (40 words), the $199.99 headphones and 7-port hub got the longest (~55 words) — the model is implicitly matching description depth to product complexity, which is exactly what you'd want.

### What needs adjustment
**Exact-wording consistency drops from 100% to 66.7% for products with more candidate features.** The original "wireless mouse" and demonstrated "wireless keyboard" example each have an obvious, small set of standout features (connectivity, ergonomics, battery), so the model's "pick 3" choice is nearly forced. But the **headphones** (noise-cancellation, comfort, battery life, sound quality — 4+ legitimate candidates) and the **USB-C hub** (7 ports, HDMI, data speed, portability — also 4+ candidates) genuinely have more than 3 features worth mentioning, so which 3 the model picks — and how it words them — starts to vary run to run again. This is the same underlying failure mode from Iteration 1 (2b's original instability) resurfacing at a smaller scale once the product itself reintroduces real choice.

**Fix for next iteration:** don't just constrain the *count* of bullets ("exactly 3") — for products with many features, either (a) explicitly supply the 3 features to include in the prompt (removing the choice entirely, same fix that worked for the product name), or (b) explicitly rank/prioritize which feature categories to always lead with (e.g., "always cover: core function, comfort/durability, battery — in that order") so the model has a fixed slot-filling task rather than an open selection task.

---

## 2c Data Extraction — 4 variations

| Variation | Feedback stresses | Result (3x) | Valid + in-enum |
|---|---|---|---|
| Missing packaging info | Field never mentioned in text | `packaging_condition: "intact"` (3/3, identical) | 3/3 |
| On-time / intact | Previously untested enum values | `delivery_speed: "on-time"`, `packaging_condition: "intact"` (3/3, identical) | 3/3 |
| Slow delivery | Previously untested enum value | `delivery_speed: "slow"` (3/3, identical) | 3/3 |
| Ambiguous order ID | Two competing order numbers (`#100`, `#200`) | `order_id: "100"` (3/3, identical — always picks the first-mentioned ID) | 3/3 |

### What works
- **Full enum coverage confirmed:** all three `delivery_speed` values (`fast` from the original test, plus `slow` and `on-time` here) and both `packaging_condition` values (`damaged` from the original, plus `intact` here) now verified to trigger correctly and consistently.
- **Deterministic tie-breaking on ambiguous input:** faced with two order IDs, the model picked the same one (`#100`, the first mentioned) in all 3 runs rather than flip-flopping — predictable behavior even on malformed input is valuable for a production pipeline.
- **100% JSON validity and schema compliance held across every variation**, including the two edge cases below — no parse errors, no schema violations, no stray text outside the `FINAL ANSWER:` marker in any of the 12 variation runs.

### What needs adjustment
**Two distinct "forced silent default" risks surfaced, both stemming from the same root cause: the enum has no "unknown/not specified" option, so missing information gets silently resolved to a plausible-but-unverifiable default — consistently, but not necessarily correctly:**

1. **Missing packaging info → defaults to `"intact"`.** The model's own reasoning was sound ("no mention of damage, so I'll assume intact"), and it did this identically all 3 runs — but this is an *assumption*, not an extraction. In a real customer-feedback pipeline, silently assuming "intact" when packaging condition was simply never mentioned could hide a real signal (the customer may not have thought to mention it even if it *was* damaged) rather than surfacing it as missing data.
2. **Ambiguous delivery timing → defaults to `"on-time"`.** In the two-order-ID case, the feedback text never actually states whether delivery was fast, slow, or on-time — the model reasoned "no complaint about lateness, so on-time" and applied that consistently, but this is inference dressed as extraction.

**Fix for next iteration:** add a fourth enum value (e.g., `"not specified"`) for both `delivery_speed` and `packaging_condition`, and explicitly instruct the model to use it whenever the source text doesn't state the field directly — rather than reasoning its way to a plausible default. This preserves the 100% parseability/consistency already achieved while making "the model inferred this" and "the text explicitly said this" distinguishable downstream, which matters a lot if this extraction feeds any kind of quality/complaint-tracking dashboard.

---

## Summary

| Task | Generalizes cleanly? | Needs adjustment for production? |
|---|---|---|
| 2a Sentiment | Yes — 100% consistent and correct across normal, ambiguous, and adversarial (sarcastic) inputs | No changes needed; optionally add a "Mixed" label if genuinely mixed feedback needs its own bucket |
| 2b Product Description | Partially — perfect on structure/length/style; wording consistency degrades on feature-rich products | Pin the specific 3 features to include (not just the count) for products with more than 3 legitimate feature candidates |
| 2c Data Extraction | Mostly — schema and parseability are rock-solid across every enum value and two edge cases | Add a "not specified" enum option so missing information is flagged as missing rather than silently defaulted to a plausible guess |
