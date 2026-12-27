# Russell Lancaster

AI engineering, formal verification, and data engineering.

I build checks that decide whether a model-generated metric is safe to publish, and I train small LoRA adapters that sit behind those checks. The data engineering work underneath is mostly Python, dbt, and DuckDB.

## Selected work

- [metric-publication-evidence-public](https://github.com/rlancaster243/metric-publication-evidence-public): Lean 4 and TLA+ publication gate, plus a 4B LoRA benchmark on public NYC TLC trip data for 2021-2026. Across five sealed years, guarded System 1 scored 1,020/1,020, with 0 false publishes, 0 false holds, and 0 wrong-reason holds.
- [AI-Engineering-Lab](https://github.com/rlancaster243/AI-Engineering-Lab): five labs covering a RAG document assistant, a bilingual voice receptionist, invoice OCR, a grounded research assistant, and an offline evaluation platform.
- [api-engineering-lab](https://github.com/rlancaster243/api-engineering-lab): API engineering lab covering REST, async jobs, and hardening exercises with FastAPI, PostgreSQL, and pytest.
- [gutenberg-ngram-vs-transformer](https://github.com/rlancaster243/gutenberg-ngram-vs-transformer): a smoothed n-gram against a small Transformer and nanochat on 30 public-domain Gutenberg books. The n-gram won the pre-declared comparison.
- [Project-Ledger](https://github.com/rlancaster243/Project-Ledger): SEC/XBRL data engineering reference with fixture-first ingestion, dbt and DuckDB, CI, Docker, and an Airflow example.
- [Quant_Agent](https://github.com/rlancaster243/Quant_Agent): multi-agent trading analysis with a Streamlit UI. Indicator, pattern, and trend agents feed an LLM decision step.

## Models

- [MPE Run 14b-v2 LoRA](https://huggingface.co/rslancaster243/mpe-run14b-v2-qwen35-4b-lora): Qwen3.5-4B adapter for the Metric Publication Evidence evaluation.
- [System 1 Replication R1 LoRA](https://huggingface.co/rslancaster243/system1-replication-r1-qwen35-4b-lora): earlier Qwen3.5-4B adapter on synthetic rule-policy triage.

## Elsewhere

- Hugging Face: [rslancaster243](https://huggingface.co/rslancaster243)
- LinkedIn: [rlancaster243](https://www.linkedin.com/in/rlancaster243)
