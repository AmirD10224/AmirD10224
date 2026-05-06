## Amir Dhibi

Engineer in Paris. About 8 years on production systems. Mostly backend / full-stack; the last couple of years on AI and LLM applications.

### What I'm building

- **[docs-rag](https://github.com/AmirD10224/docs-rag)**. RAG over a PDF or URL. Every claim has to cite a chunk we actually retrieved; if it cites something we didn't, one repair pass, then refuse. 50-question eval set runs on every PR and blocks merge on a >3pt regression.

- **[inbox-agent](https://github.com/AmirD10224/inbox-agent)**. Customer-support agent. Three Sonnet calls (classify, draft, escalate) through Anthropic tool-use. Per-call dollar cost from the API's `usage` field. Eval gate in CI.

- **[ops-agent](https://github.com/AmirD10224/ops-agent)**. Multi-step B2B research agent. 7-node LangGraph DAG with a parallel fan-out (news / people / stack) and a critic that can retry the synthesizer once. SSE-streams per-node state to the UI as it runs.

- **[eval-kit](https://github.com/AmirD10224/eval-kit)**. Small open-source Python library for LLM evals: calibrated LLM-as-judge, taxonomy-based synthetic data, regression diff that fails the PR, and a GitHub Action that wires it together.

### Stack I reach for

Python, FastAPI, Anthropic Claude, LangGraph, Voyage embeddings, pgvector, Postgres, Modal, Langfuse, Next.js, Tailwind.

### Quality bar

mypy strict, ruff, pytest with a coverage gate (75–93% depending on the project), per-call cost tracking, structlog, and a golden-set eval running in CI for the projects that have one. `make ci` runs clean from a fresh clone.

### Reach me

[amir10.dhibi@gmail.com](mailto:amir10.dhibi@gmail.com). Open to senior contracts in RAG, agent development, and LLM eval/quality engineering.
