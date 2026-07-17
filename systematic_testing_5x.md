# Systematic Testing: 5x Consistency Check

All three prompts run with identical parameters (`temperature=0.0, max_tokens=200, top_p=1.0, frequency_penalty=0.0, presence_penalty=0.0`), model `gpt-4o-mini`, 5 iterations each.

## 2a — Sentiment Analysis

Prompt: `Classify this customer message: "I love this product! It's exactly what I needed."`

| Run | Response |
|---|---|
| 1 | This customer message can be classified as **Positive Feedback** or **Customer Satisfaction**. |
| 2 | The customer message can be classified as **Positive Feedback** or **Customer Satisfaction**. |
| 3 | This customer message can be classified as **Positive Feedback** or **Customer Satisfaction**. |
| 4 | This customer message can be classified as **Positive Feedback** or **Customer Satisfaction**. |
| 5 | This customer message can be classified as **Positive Feedback** or **Customer Satisfaction**. |

**Observations:**
- **Format:** Identical across all 5 runs — single sentence, same two bolded labels in the same order.
- **Content:** Identical classification every time ("Positive Feedback" / "Customer Satisfaction").
- **Variation:** Only a single-word lexical swap ("This" vs "The") in 1 of 5 runs — cosmetic, not substantive. Near-perfect determinism.

## 2b — Product Description

Prompt: `Create a product description for a wireless mouse that costs $29.99.`

| Run | Product Name | Structure | Notes |
|---|---|---|---|
| 1 | Wireless Precision Mouse | `**Product Description: [Name]**` intro paragraph → Key Features bullets | 4 feature bullets: Connectivity, Ergonomic Design, Precision Tracking, Battery Life |
| 2 | SwiftClick Wireless Mouse | `**Product Name:** / **Price:** / **Product Description:**` header block → Key Features bullets | Same 4 feature categories, different wording |
| 3 | Wireless Precision Mouse | `**Product Description: [Name]**` intro paragraph → Key Features bullets | Same 4 categories, reworded |
| 4 | Wireless Precision Mouse | `**Product Description: [Name]**` intro paragraph → Key Features bullets | Near-identical to Run 1 |
| 5 | SwiftClick Wireless Mouse | `**Product Name:** / **Price:** / **Product Description:**` header block → Key Features bullets | Near-identical to Run 2 |

**Observations:**
- **Format:** *Not* consistent. Two distinct output templates appear (3/5 runs use the "Product Description: [Name]" style, 2/5 use a "Product Name / Price / Product Description" header style), even though every parameter — including `temperature=0.0` — was held constant.
- **Content:** The product is given a *different invented name* depending on which template comes up ("Wireless Precision Mouse" vs "SwiftClick Wireless Mouse"). The underlying feature set (wireless connectivity, ergonomics, tracking precision, battery life) is stable across all 5 runs, but exact wording, ordering of adjectives, and framing differ every time.
- **Variation type:** This is a **mode-collapse-adjacent split** — the model seems to have two roughly equally likely "templates" it draws from for this prompt, and `temperature=0.0` (which should pick the single highest-probability token at each step) doesn't fully collapse to one, because ties/near-ties in the token distribution plus the OpenAI API's non-determinism (batching, hardware) still let it drift between them.
- This was the **least consistent** of the three prompts — likely because it's the most *open-ended* (no fixed schema or fixed set of valid answers), giving the model more surface area to vary on.

## 2c — Data Extraction

Prompt: `Extract information from this customer feedback: "I ordered item #12345 on March 15th. The delivery was fast but the packaging was damaged."`

| Run | Response |
|---|---|
| 1 | Order Number: #12345 / Order Date: March 15th / Delivery Speed: Fast / Packaging Condition: Damaged |
| 2 | Order Number: #12345 / Order Date: March 15th / Delivery Speed: Fast / Packaging Condition: Damaged |
| 3 | Order Number: #12345 / Order Date: March 15th / Delivery Speed: Fast / Packaging Condition: Damaged |
| 4 | Order Number: #12345 / Order Date: March 15th / Delivery Speed: Fast / Packaging Condition: Damaged |
| 5 | Order Number: #12345 / Order Date: March 15th / Delivery Speed: Fast / Packaging Condition: Damaged |

**Observations:**
- **Format:** Perfectly identical across all 5 runs — same 4-field bullet list, same field labels, same order.
- **Content:** Byte-for-byte identical every run.
- **Variation:** None observed. This prompt is fully deterministic at `temperature=0.0` in this sample.
- Note: an earlier single ad-hoc run of this same prompt (before this 5x test) produced "Item Number" instead of "Order Number" — so it is *not* perfectly deterministic across all time, just very stable within this batch of 5 back-to-back calls.

## Cross-Prompt Summary

| Prompt | Consistency | Why |
|---|---|---|
| 2c Data Extraction | Highest — identical every run | Answer is a fixed, bounded set of facts pulled directly from the input text; little room for the model to choose between phrasings. |
| 2a Sentiment Analysis | High — one cosmetic word swap | Answer is a short classification with an implicit small label space, so few degrees of freedom. |
| 2b Product Description | Lowest — 2 distinct templates, varying product names & wording | Open-ended generative task with no fixed answer or schema, so the model has many roughly-equally-good outputs to sample among. |

**Takeaway:** `temperature=0.0` does not guarantee determinism, especially for open-ended generation tasks. Consistency is driven more by how *constrained* the task is (fixed extraction fields, small label sets) than by temperature alone. For tasks like 2b where consistent branding/format matters, the prompt itself needs tighter constraints (e.g., specify the exact section headers and product name to reduce the model's degrees of freedom).
