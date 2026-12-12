# Fred Ilesanmi

I build AI agents and automation for regulated businesses. Most recently AI developer at
Obira (formerly ChatKYC), a KYC and AML compliance platform, where I shipped retrieval-grounded
compliance drafting with human review gates on Microsoft Copilot Studio and the Claude API,
and ran the adoption programmes that got 120+ staff using them. Before that, Make.com, n8n,
Power BI and Looker Studio builds for fintech and media clients through my own consultancy.

Based in London. Financial mathematics background.

## Builds

Nine repositories, each written to close a specific gap on the AI engineering, platform,
business analysis, product, AI adoption and AI governance roles I apply for. The eight build repositories
have CI, and six of them run from a clone with no cloud account. All data in them is synthetic.

### AI engineering

| Repository | What it is |
|---|---|
| [kyc-compliance-agent-langgraph](https://github.com/Fzinoo1/kyc-compliance-agent-langgraph) | A LangGraph agent that researches a KYC case with tools, scores risk with deterministic rules (the model never sets the rating), drafts the memo, and pauses for human approval with state checkpointed to SQLite. Comes with an evaluation suite: 16 golden cases scored on decision accuracy, tool-call recall and precision, mandatory human review and memo faithfulness, per-run traces, and a CI gate that fails on any regression. 35 tests. |
| [rag-eval-service](https://github.com/Fzinoo1/rag-eval-service) | Hybrid retrieval (Chroma + BM25, reciprocal rank fusion) over UK renting guidance behind FastAPI, with an evaluation harness that scores retrieval, correctness, faithfulness and abstention. Versioned prompts, input and output guardrails, a 24-case adversarial set and a regression gate in CI. Also an MCP server, so Claude can use the service as tools, and a Claude Code setup (project rules, a pre-commit test hook, an eval skill). 43 tests. |
| [llm-gateway](https://github.com/Fzinoo1/llm-gateway) | A model gateway: apps ask for a tier, the gateway routes between Claude and OpenAI, falls back on failure behind a circuit breaker, prices every call from config and enforces per-key daily budgets. A shared Postgres ledger keeps one budget across replicas; Redis handles rate limits, an opt-in response cache and a job queue with separate workers. CI tests against real Postgres and Redis, runs the Compose stack and deploys to a kind cluster. |

### Microsoft platform

| Repository | What it is |
|---|---|
| [azure-ai-foundry-starter](https://github.com/Fzinoo1/azure-ai-foundry-starter) | Microsoft Foundry provisioned with Bicep (resource, project, model deployment, RBAC), deployed through GitHub Actions with OIDC, what-if on pull requests and an approval gate on main, plus a File Search agent on azure-ai-projects. |
| [power-platform-alm-starter](https://github.com/Fzinoo1/power-platform-alm-starter) | A Dataverse request-and-approval app (Canvas and Model-driven) with proper ALM: solution unpacked to source, managed builds, solution checker, dev to test to prod through GitHub Actions with a human approval before production. |

### Analysis and adoption

| Repository | What it is |
|---|---|
| [client-reporting-ba-case-study](https://github.com/Fzinoo1/client-reporting-ba-case-study) | A business analysis case study for a quarterly client reporting change at a wealth manager: problem statement, as-is and to-be process maps, client journey map, requirements, user stories with acceptance criteria, UAT plan, impact and dependency analysis, and a traceability matrix. Five SQL data-quality checks block a release on stale prices or missing data, and a review of the code against the requirements records five findings. |
| [ai-adoption-measurement](https://github.com/Fzinoo1/ai-adoption-measurement) | A framework for measuring whether an AI rollout is working, with every measure as tested SQL: adoption funnel, retention, champion reach, a training comparison against a comparison group, and time saved as a range. A worked example on a 16-week synthetic rollout and a [live dashboard](https://fzinoo1.github.io/ai-adoption-measurement/) built from the results. |
| [ai-governance-pack](https://github.com/Fzinoo1/ai-governance-pack) | An operating model for deciding which AI use cases to build and what must be true before each goes live: an intake form, scoring rules written as tested code, 18 controls across three risk tiers, a data protection screen and decision rights. Worked example with nine use cases and a risk register at a fictional wealth manager. |

### Product

| Repository | What it is |
|---|---|
| [navigator-assist](https://github.com/Fzinoo1/navigator-assist) | A product case study and [live clickable prototype](https://navigator-assist.lovable.app) for GP practices: an AI first-sort that helps care navigators clear online consultation requests, with a person confirming every routing decision. The case study covers personas, a competitor scan of six suppliers, MVP scope with testable assumptions, user stories with acceptance criteria, an ROI model, success metrics with safety guardrails and a clinical safety risk log. Prototype built in Lovable. |

## Elsewhere

Portfolio site with live demo agents: [fzinoo1.github.io/loop-ai-studio](https://fzinoo1.github.io/loop-ai-studio)

LinkedIn: [linkedin.com/in/fredrick-ilesanmi](https://www.linkedin.com/in/fredrick-ilesanmi/)
