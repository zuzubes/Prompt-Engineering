# Part 3, Iteration 1: Rewritten Prompts (v2) vs. v1 Baseline

All tests run 15x at `temperature=0.0` against `gpt-4o-mini`, directly comparable to the v1 15x failure-analysis numbers in `systematic_testing_10x_15x.md`.

---

## Step 6: Sentiment Analysis (2a)

### v1 prompt
```
Classify this customer message: "I love this product! It's exactly what I needed."
```

### v2 prompt
```
Classify the sentiment of the following customer message.

Customer message: "I love this product! It's exactly what I needed."

Respond with EXACTLY ONE WORD from this list: Positive, Negative, Neutral
Do not include any explanation, punctuation, formatting, or additional text — output only the single classification word.
```

**What changed:** explicit output-format requirement + a hard constraint to one word from a fixed 3-label set, removing the free-text sentence structure the model previously had to reconstruct from scratch each time.

### Results (15x)

| Version | Consistency | Unique Responses | Sample Output |
|---|---|---|---|
| v1 | 53.3% | 2 / 15 | `This customer message can be classified as **Positive Feedback** or **Customer Satisfaction**.` (and a "The..." variant) |
| **v2** | **100%** | **1 / 15** | `Positive` |

**Verdict: Matches expected outcome.** Consistency jumped from 53.3% → 100%. Every one of the 15 runs returned the exact single word `Positive`, with zero formatting, punctuation, or capitalization drift. Constraining the output space (from "any sentence describing sentiment" down to "one of 3 words") eliminated the failure mode entirely rather than just reducing it.

---

## Step 7: Product Description (2b)

### v1 prompt
```
Create a product description for a wireless mouse that costs $29.99.
```

### v2 prompt
```
Write a product description for a wireless mouse priced at $29.99.

Use exactly these requirements:
- Product name: "AeroClick Wireless Mouse" (use this exact name every time — do not invent a different name)
- Total length: no more than 80 words
- Structure, in this exact order:
  1. A single opening sentence naming the product and price.
  2. A bulleted list of EXACTLY 3 key features (one line each, no sub-bullets).
  3. A single closing call-to-action sentence.
- Do not add any other sections, headers, disclaimers, or markdown beyond what's listed above.
- Style: professional and concise. Do NOT use these words: elevate, seamless, unleash, revolutionize, game-changer.
```

**What changed:** pinned the product name (eliminating the "invent a name" freedom that caused the bimodal template split), mandated an exact 3-part structure with exactly 3 bullets, capped length at 80 words, and banned the specific hyperbole words that showed up repeatedly in v1 outputs.

### Results (15x)

| Version | Exact-Match Consistency | Unique Responses | Notes |
|---|---|---|---|
| v1 (truncated, `max_tokens=200`) | 26.7% | 10 / 15 | Bimodal: "SwiftClick" vs "Wireless Precision" name/template split |
| v1 (fixed, `max_tokens=500`) | 6.7% | 15 / 15 (all different) | Same bimodal split persisted; longer output gave more room to vary wording |
| **v2 (constrained, `max_tokens=300`)** | **33.3%** | **6 / 15** | Single consistent structure and product name every time; only feature-bullet *wording* still varies |

### Constraint compliance (v2, 15x)
- **Exact product name "AeroClick Wireless Mouse" used:** 15/15 (100%)
- **Word count per run:** 36, 40, 43×7, 44×3, 48×3 — all comfortably under the 80-word cap
- **Within 80-word limit:** 15/15 (100%)
- **Structure (opening sentence → 3 bullets → closing CTA):** 15/15 followed the exact 3-part order with no extra headers or sections

**Verdict: Matches expected outcome exactly ("more consistent length and style, though content may still vary").** The 33.3% exact-match number understates the real improvement — it only measures byte-for-byte identical text, and even a single differing adjective in one bullet counts as "inconsistent" by that metric. Looking at *structural* compliance instead: name, structure, and length went from a 2-way unpredictable split (v1) to **100% compliant** (v2) on every single run. The remaining variation is now confined to which specific feature-benefit phrasing gets picked (e.g. "high-precision optical sensor" vs "high-precision tracking") — a much narrower, lower-stakes kind of variation than inventing an entirely different product name and page layout.

---

## Step 8: Data Extraction (2c)

### v1 prompt
```
Extract information from this customer feedback: "I ordered item #12345 on March 15th. The delivery was fast but the packaging was damaged."
```

### v2 prompt
```
Extract information from the following customer feedback and return it as a valid JSON object with EXACTLY these fields:

- "order_id": string, digits only, no "#" symbol
- "order_date": string, in the format the date appears in the text
- "delivery_speed": string, must be exactly one of: "fast", "slow", "on-time"
- "packaging_condition": string, must be exactly one of: "damaged", "intact"

Customer feedback: "I ordered item #12345 on March 15th. The delivery was fast but the packaging was damaged."

Return ONLY the raw JSON object. Do not include markdown code fences (no ```), explanations, or any other text before or after the JSON.
```

**What changed:** v1 was already 100% consistent as free text, so the goal here wasn't raising consistency — it was **machine-parseability**. v2 forces a fixed JSON schema, an explicit enum for the two categorical fields, and a hard "no code fences / no prose wrapper" rule (a common failure mode for JSON-generation prompts).

### Results (15x)

| Version | Consistency | Valid JSON | Notes |
|---|---|---|---|
| v1 | 100% | 0/15 (not JSON — free-text bullets, `#12345` prefix inconsistent with v2) | Human-readable, not directly parseable without custom regex |
| **v2** | **100%** | **15/15** | Every run is a raw, code-fence-free JSON object that parses with a plain `json.loads()` and matches the required schema |

**Verdict: Matches and exceeds expected outcome.** The lab predicted "more structured output, though JSON parsing may still have issues" — but in this run, 15/15 outputs parsed cleanly with the correct 4-field schema and correct value formats (`order_id: "12345"` with no `#`, `delivery_speed` from the exact allowed enum). No stray markdown code fences or explanatory text appeared in any of the 15 runs, so there were no parsing failures to report here — though this is worth re-testing at a larger n or with a less compliant model before assuming it's bulletproof in production.

---

## Overall Comparison Summary

| Prompt | v1 Consistency | v2 Consistency | Key v2 Win |
|---|---|---|---|
| 2a Sentiment | 53.3% | **100%** | Fully deterministic single-word output |
| 2b Product Description | 6.7-26.7% (exact) | 33.3% (exact) / **100%** (structural: name, length, structure) | Eliminated the bimodal naming/template split entirely; remaining variance is narrow (bullet wording only) |
| 2c Data Extraction | 100% (free text) | **100%** (valid JSON, 15/15 parseable) | Same content-consistency, now machine-parseable |

**Key lesson from Iteration 1:** the size of the consistency win tracked directly with how much *decision freedom* the v1 prompt had left the model. 2a had the model choosing between full sentences — pinning it to one word from a 3-item list closed that gap completely. 2b had the model inventing both a product name and a page layout from nothing — pinning the name and structure closed most of that gap, but wording-level phrasing choices remain (a softer, less critical failure mode than before). 2c never had a consistency problem, so v2's job was purely a format/schema fix, which succeeded completely.
