# Final Evaluation Report — v1 → v2 → v3 Prompt Engineering Journey

Comprehensive final comparison across all three tasks, all measured 15x at `temperature=0.0` on `gpt-4o-mini`. This consolidates every prior document (`systematic_testing_5x.md`, `systematic_testing_10x_15x.md`, `iteration1_v2_prompts.md`, `iteration2_v3_prompts.md`, `task_variations_step12.md`) into one final scorecard.

---

## Headline Results

| Task | v1 (baseline) | v2 (constrained) | v3 (final: few-shot / CoT) | Net Improvement |
|---|---|---|---|---|
| **2a Sentiment Analysis** | 93.3% consistency (free-text classification, minor wording drift) | 100% consistency (single-word constraint) | **100% consistency** (few-shot, confirmed generalizes to 5 held-out message types incl. sarcasm) | **+6.7 pts**, plus verified generalization |
| **2b Product Description** | 20.0% consistency (bimodal product-name/template split — model invented 2 different names) | 80.0% consistency (pinned name + structure; wording still drifted) | **100% consistency** (few-shot worked example; byte-identical across all 15 runs) | **+80.0 pts** |
| **2c Data Extraction** | 100% consistency, but **0/15 machine-parseable** (free-text bullets) | 100% consistency, **15/15 valid JSON** | **100% consistency, 15/15 valid JSON**, plus auditable step-by-step reasoning trail (CoT) | **0 → 15/15 parseable**, +interpretability |

*(Baseline percentages above are drawn from the same-session final comparison cell — see note in `iteration1_v2_prompts.md`/`iteration2_v3_prompts.md` on run-to-run drift in the v1 free-text baseline; the *direction and scale* of improvement was consistent and reproducible across every measurement batch taken throughout this lab.)*

---

## What Changed at Each Iteration

### 2a Sentiment Analysis
- **v1 → v2:** Removed the model's freedom to phrase a full sentence around the classification by forcing exactly one word from a 3-item enum. This alone closed the gap to 100%.
- **v2 → v3:** Added 3 few-shot examples. No further gain possible (already at ceiling), but confirmed the fix wasn't fragile — few-shot didn't destabilize a prompt that zero-shot constraints had already solved.
- **Step 12 generalization check:** v3 held 100% consistency and 100% enum-compliance across 5 stress-test variations, including a sarcastic message with surface-positive wording and a genuinely ambiguous mixed-sentiment message. No further tuning needed.

### 2b Product Description
- **v1 → v2:** Pinned the product name and mandated an exact 3-part structure + 80-word cap + banned hyperbole words. This fixed *what* the response had to contain, raising consistency from 20% to 80% — but exact wording still drifted because the model was free to choose *how* to phrase each feature bullet.
- **v2 → v3:** Added one fully worked example (a different product, same format) so the model had a concrete pattern to match rather than only written rules. This closed the remaining gap completely — all 15 runs on the original mouse task were byte-for-byte identical, down to an identical 51-word count every time.
- **Step 12 generalization check:** structural compliance (name, length, banned words) held 100% across 4 new product categories and price tiers ($9.99–$199.99). But exact-wording consistency dropped back to 66.7% for feature-rich products (headphones, USB-C hub) that have more than 3 legitimate features to choose from — revealing that the fix generalizes for *simple* products but needs one more constraint (pin the specific features, not just the count) for *complex* ones.

### 2c Data Extraction
- **v1 → v2:** Was already 100% consistent as free text, so the fix here was purely a format change: force a fixed JSON schema with an explicit enum for the two categorical fields. Result: 100% consistency retained, and went from 0/15 to 15/15 machine-parseable.
- **v2 → v3:** Added Chain-of-Thought reasoning before the JSON answer, using a `FINAL ANSWER:` marker to separate reasoning prose (which legitimately varies in wording) from the structured answer (which shouldn't). Result: 15/15 valid JSON preserved, plus a full auditable reasoning trace for every extraction.
- **Step 12 generalization check:** confirmed all previously-untested enum values (`slow`, `on-time`, `intact`) trigger correctly, and the schema handles two edge cases (missing packaging info, ambiguous dual order IDs) with deterministic — but not necessarily *correct* — default behavior. This surfaced the one real gap in this task: no "not specified" option means missing data gets silently resolved to a plausible guess rather than flagged as missing.

---

## Cross-Cutting Lessons from the Full Lab

1. **Consistency gains track how much decision freedom is removed from the model**, not how strongly worded the instruction is. 2a improved fully and immediately once the answer space shrank to 3 words. 2b improved partially with rules (removing *what* freedom) and only fully with a worked example (removing *how* freedom).
2. **A prompt is never "fixed" in the abstract — only fixed for the inputs you tested.** v3's product-description prompt looked perfect (100%) until Step 12 tested it against feature-rich products, which reintroduced the exact failure mode "solved" in Iteration 1, just at a smaller scale. Any consistency claim needs to state which input distribution it was measured on.
3. **CoT and few-shot solve different problems and aren't interchangeable.** Few-shot fixes ambiguity in *style/wording* that written rules can't fully specify (2b). CoT doesn't inherently change output determinism — it adds an *additional* reasoning artifact alongside the answer, and whether that "improves consistency" is entirely a matter of whether your parsing logic correctly separates the two (2c).
4. **Fixing one failure mode can unmask another.** Raising `max_tokens` on 2b (Part 3, Step 6) fixed a 100%-reproducible truncation bug but *increased* apparent wording inconsistency, because the model now had room to add more varying content. Two independent problems were stacked on top of each other, and fixing the more obvious one didn't fix the other.
5. **Forced enums trade parseability for silent inference.** 2c's fixed schema is what made it 100% machine-parseable — but that same rigidity means the model *must* pick a value even when the source text doesn't support one, and it does so via plausible-sounding but unverifiable reasoning. High consistency and high correctness are not the same guarantee; Step 12 is what caught the difference.

---

## Recommended Next Steps (Beyond This Lab)
- **2b:** extend v3 to accept an explicit list of features to include per product (or a lookup/retrieval step) so consistency holds for feature-rich products, not just simple ones.
- **2c:** add a `"not specified"` enum value for `delivery_speed` and `packaging_condition`, with an explicit instruction to use it rather than infer a default when the source text is silent on that field.
- **All three:** the entire evaluation here used exact-string matching as the primary consistency metric, which is a reasonable proxy but conflates "structurally correct, wording varies" (usually fine) with "actually wrong" (not fine) — a production-grade eval would score against the *specific* constraints that matter (schema validity, enum membership, banned-word absence, name/length compliance) rather than relying on aggregate byte-for-byte match rates alone.
