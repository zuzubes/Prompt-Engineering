# Prompt Engineering Lab

Prompt engineering lab notebook exercising `gpt-4o-mini` on three task types (sentiment analysis, product description, data extraction) through iterative rewrites: zero-shot baseline (v1) → constrained (v2) → few-shot/Chain-of-Thought (v3), plus systematic consistency testing and generalization checks.

For the narrative summary and per-task technique findings, see [`lab_summary.md`](lab_summary.md).

## How to Run

**Requirements:** Python environment with `openai`, `python-dotenv`, and `jupyter`/`nbconvert` installed.

```bash
pip install openai python-dotenv jupyter nbconvert
```

**Setup:** create a `.env` file in this directory (already gitignored) with:
```
OPENAI_API_KEY=your-key-here
```

**Run interactively:** open `prompt_engineering_lab.ipynb` in Jupyter/VS Code and run cells top to bottom — later cells depend on variables defined earlier (prompts, `params` dicts, helper functions).

**Run end-to-end from the command line:**
```bash
jupyter nbconvert --to notebook --execute --inplace prompt_engineering_lab.ipynb
```

Note: the notebook makes real OpenAI API calls (100+ across a full run) and will incur API cost each time it's executed.

## File Map

| File | Contents |
|---|---|
| `prompt_engineering_lab.ipynb` | The lab notebook — all prompt versions (v1/v2/v3), helper functions (`call_openai_with_params`, `run_n_times`, `summarize_responses`), and every test run (5x/10x/15x depth tests, task variations, final report), in execution order. |
| `lab_summary.md` | Narrative summary and notes on which techniques worked best per task type. |
| `README.md` | This file. |
| `systematic_testing_5x.md` | Part 2 — first 5x consistency pass on all three v1 prompts; initial failure-pattern observations. |
| `systematic_testing_10x_15x.md` | Part 2 (cont.) — 10x/15x depth tests, the `max_tokens` truncation bug found in prompt 2b, and the retest confirming that fix didn't touch the separate content-consistency issue. |
| `iteration1_v2_prompts.md` | Part 3 — v2 (constrained) prompt rewrites for all three tasks, with 15x results compared against v1. |
| `iteration2_v3_prompts.md` | Part 4 — v3 (few-shot / Chain-of-Thought) prompt rewrites, with 15x results compared against v1 and v2. |
| `task_variations_step12.md` | Part 5, Step 12 — v3 prompts tested against new/harder input variations per task, with "what generalizes" vs. "what needs adjustment" findings. |
| `final_evaluation_report.md` | Part 5, Step 13 — consolidated final v1→v3 comparison, improvement metrics, and cross-cutting lessons across the whole lab. |
| `output_comparison.md` | Early temperature-sweep scratch notes (0 / 0.1 / 0.5) from before the systematic testing phase began. |
| `.env` | Local secrets (OpenAI API key) — gitignored, not committed. |
| `.gitignore` | Excludes `.env` from version control. |
