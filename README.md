# Lohith Kumar Neerukonda

### Software engineer running empirical studies of AI coding agents

I study how LLM coding agents work with code that already exists: whether they reuse what a repository provides, how far a single benchmark run can be trusted, and what a developer needs to check before accepting an agent's change. I am applying for PhD positions in software engineering and AI agents for 2027. By day I am a Full Stack Engineer at Marvel Technologies, building the weekly grower-payment platform for Mastronardi Produce.

[Portfolio](https://lohithkumar.com/) · [LinkedIn](https://www.linkedin.com/in/lknnerukonda/) · [ORCID](https://orcid.org/0009-0007-0217-7036)

## Research

### [reuse-aware-agent](https://github.com/squid-beast/reuse-aware-agent): do coding agents reuse existing code?
I gave Claude Haiku 5.5 (in mini-swe-agent) a list of five retrieved repository functions on 30 SWE-bench Verified tasks. The metrics and pass rules were fixed before any run, and every patch was graded by the official SWE-bench harness.

- Mean reuse recall went from 0.72 to 0.65, which was not statistically significant (exact sign test, p = 0.625). The list cost about 20% more input tokens per task.
- Three baseline runs on the same five tasks gave reuse recall from 0.32 to 0.72, so the next round runs each variant three times per task.
- Code, saved runs, analysis and a [working paper](https://github.com/squid-beast/reuse-aware-agent/blob/main/paper/PAPER.md) (not peer reviewed) are public. CI rebuilds every reported number from the saved runs.

## Engineering projects

- **[Contract Validator AI](https://github.com/squid-beast/Contract-Validator-AI):** FastAPI contract review with hybrid keyword and pgvector retrieval, LLM-assisted checklist review and clause-level evidence. Built to support traceable review, with the legal judgment left to people.
- **[Friday](https://github.com/squid-beast/friday):** a local-first voice assistant for macOS in Python, LangGraph and LiveKit, with persistent memory, multi-provider LLM routing and approval-gated actions.
- **[SWAMP](https://github.com/squid-beast/swamp):** a spreadsheet-to-database app in Next.js, TypeScript and Supabase with linked records, formulas, access controls and webhooks.
- **[Receivly](https://github.com/squid-beast/Receivly):** a Spring Boot and React/TypeScript invoicing app with payment tracking and reminder workflows.

## Tools

- **Research:** Python, pytest, scikit-learn, sentence-transformers, Hugging Face datasets, DuckDB, mini-swe-agent, the SWE-bench harness, GitHub Actions CI.
- **Engineering:** FastAPI, Java and Spring Boot, TypeScript and React, PostgreSQL, Kafka, Docker, AWS.

## How I work

- Write down the question, the metrics and the pass rules before running anything.
- Report a negative result as it came out.
- Check AI output against evidence before trusting it.
