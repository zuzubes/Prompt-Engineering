# Part 4, Iteration 2: Few-Shot & Chain-of-Thought (v3) vs. v1 Baseline

All tests run 15x at `temperature=0.0` against `gpt-4o-mini`. v1 numbers here are freshly re-measured in the same execution as v2/v3 (they drift slightly run-to-run — see prior files — so only compare numbers gathered in the same batch).

---

## Step 9: Sentiment Analysis — Few-Shot Examples (2a)

### v3 prompt (adds 3 worked examples to v2's single-word constraint)
```
Classify the sentiment of a customer message as exactly one word: Positive, Negative, or Neutral.

Message: "This is the worst purchase I've ever made, it broke in one day."
Sentiment: Negative

Message: "It's okay, does what it says, nothing special."
Sentiment: Neutral

Message: "Fast shipping and great quality, would buy again!"
Sentiment: Positive

Now classify this message. Respond with ONLY the single word (no "Sentiment:" label, no punctuation, no explanation):

Message: "I love this product! It's exactly what I needed."
```

### Results (15x)

| Version | Consistency | Unique | Output |
|---|---|---|---|
| v1 (zero-shot, free text) | 93.3% | 2/15 | Full sentence, minor wording drift |
| v2 (zero-shot + constraint) | 100% | 1/15 | `Positive` |
| **v3 (few-shot + constraint)** | **100%** | **1/15** | `Positive` |

**Verdict:** v3 matched v2's perfect 100% — few-shot didn't add anything measurable here because v2's constraint had already closed the gap completely. This confirms the lesson from Iteration 1: once a task's output space is narrowed to a small fixed set (3 labels), there's no headroom left for few-shot to improve. Few-shot is most valuable when the *desired format itself* is ambiguous from instructions alone; here it wasn't.

---

## Step 10: Data Extraction — Chain-of-Thought (2c)

### v3 prompt (adds step-by-step reasoning before a `FINAL ANSWER:`-marked JSON, on top of v2's schema)
```
Extract information from the following customer feedback.

Customer feedback: "I ordered item #12345 on March 15th. The delivery was fast but the packaging was damaged."

First, under a "Reasoning:" heading, think step by step: identify the order id, the order date, how the delivery speed should be classified, and how the packaging condition should be classified, briefly explaining how you determined each value from the text.

Then, on a new line, write "FINAL ANSWER:" followed by ONLY a valid JSON object with EXACTLY these fields: ...
```

Parsing strategy: split the response on the `FINAL ANSWER:` marker and only `json.loads()` the part after it — treating the reasoning text as narration, not data.

### Results (15x)

| Measurement | Consistency | Unique | Valid JSON |
|---|---|---|---|
| v1 (free text) | 100% | 1/15 | 0/15 (not JSON) |
| v2 (zero-shot JSON) | 100% | 1/15 | 15/15 |
| v3 CoT — **full raw response** | 20.0% | 11/15 | n/a (reasoning text isn't meant to be JSON) |
| v3 CoT — **JSON-only, after `FINAL ANSWER:` split** | **100%** | **1/15** | **15/15** |

**Verdict: exactly the expected outcome, plus a concrete demonstration of *why* CoT parsing needs a marker.** If you naively measured "consistency" on the full CoT response, it looks like a huge regression (100% → 20%) — but that's an artifact of comparing apples to oranges: the *reasoning prose* legitimately varies in phrasing every run (that's normal and fine for natural-language explanation, not a failure). Once you parse out just the final JSON answer using the `FINAL ANSWER:` marker, extraction accuracy is **exactly as perfect as v2**: 15/15 identical, 15/15 valid against the schema. All 15 reasoning traces also correctly identified all 4 fields with sound justification (e.g. explicitly noting the `#` was stripped from `#12345`), so CoT delivered the promised "improved reasoning quality" as a bonus, auditable trail — at zero cost to consistency, as long as the parser knows to look for the marker instead of assuming the whole response is data.

---

## Step 11: Product Description — Few-Shot + Structure (2b)

### v3 prompt (adds a fully worked example for a *different* product on top of v2's constraints)
```
Write a product description for a wireless mouse priced at $29.99, following the exact format shown in this example.

Example (for a different product, a wireless keyboard priced at $34.99):
Introducing the AeroType Wireless Keyboard for just $34.99.
- Low-profile keys for comfortable, quiet typing.
- Reliable 2.4GHz connection with minimal input lag.
- Battery life rated up to 6 months per charge.
Try the AeroType Wireless Keyboard today for effortless typing.

Now write the same style description for:
- Product name: "AeroClick Wireless Mouse" (use this exact name)
- Price: $29.99

Rules: [same structure/length/banned-word rules as v2]
```

### Results (15x)

| Version | Consistency | Unique | Notes |
|---|---|---|---|
| v1 (zero-shot, free text) | 33.3% | 9/15 | Bimodal name/template split ("SwiftClick" vs "Wireless Precision") |
| v2 (zero-shot + structure/name/length constraints) | 80.0% | 4/15 | Name & structure fixed; wording of feature bullets still drifted |
| **v3 (few-shot + structure)** | **100%** | **1/15** | **Byte-for-byte identical output on all 15 runs** |

### Constraint compliance (v3, 15x)
- **Exact product name used:** 15/15
- **Word count per run:** `51, 51, 51, 51, 51, 51, 51, 51, 51, 51, 51, 51, 51, 51, 51` — identical every single time, not just "under the cap"
- **Within 80-word limit:** 15/15
- **Banned hyperbole words present:** 0/15

**Verdict: exceeds the expected outcome ("high consistency" → achieved *perfect* consistency).** This is the clearest demonstration in the whole lab of few-shot's specific strength: v2's *written* structural rules got the model to follow the right shape (name, 3 bullets, length, banned words) but still left it to freely choose *which* words to fill that shape with, so wording drifted. Showing one concrete worked example, instead of describing the desired style in words, gave the model a template to pattern-match against almost verbatim — collapsing the last remaining source of variance (bullet phrasing) down to zero. The instruction-only v2 approach closed 80% of the gap; adding a single demonstration closed the rest.

---

## Overall Comparison Summary (v1 → v2 → v3)

| Prompt | v1 | v2 | v3 | Technique that closed the gap |
|---|---|---|---|---|
| 2a Sentiment | 93.3% | 100% | 100% (unchanged) | v2's single-word constraint already fully solved it; few-shot added nothing further because there was no gap left |
| 2b Product Description | 33.3% | 80.0% | **100%** | Structure constraints (v2) fixed *what* to say; a worked example (v3) fixed *how* to say it |
| 2c Data Extraction | 100% (unparseable) | 100% / 15/15 valid JSON | 100% / 15/15 valid JSON (after marker-based parsing) + auditable reasoning | CoT added transparency and didn't cost any accuracy, but required parsing discipline (split on `FINAL ANSWER:`, don't `json.loads()` the raw response) |

**Key lesson from Iteration 2:** few-shot and CoT are not universally "stronger" than zero-shot constraints — they solve *different* residual problems. Few-shot closes wording/style gaps that written rules can't fully specify (2b). CoT doesn't change output determinism at all by itself — it adds a reasoning trace *in addition to* the answer, and whether that "helps consistency" is entirely a question of whether your parsing code correctly separates the reasoning from the final answer (2c). Where a technique had nothing left to fix (2a), applying it anyway was a useful negative-control check, not a wasted step — it confirmed the earlier v2 fix was already complete rather than leaving that assumption untested.
