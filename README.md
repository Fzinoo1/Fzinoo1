# Fred Ilesanmi

I build AI agents and automation for regulated businesses. Most recently AI developer at
Obira (formerly ChatKYC), a KYC and AML compliance platform, where I shipped retrieval-grounded
compliance drafting with human review gates on Microsoft Copilot Studio and the Claude API,
and ran the adoption programmes that got 120+ staff using them. Before that, Make.com, n8n,
Power BI and Looker Studio builds for fintech and media clients through my own consultancy.

Based in London. Financial mathematics background.

## Builds

Five repositories, each written to close a specific gap on the AI engineering and platform
roles I apply for. All have CI; three run end to end from a clone.

| Repository | What it is |
|---|---|
| [kyc-compliance-agent-langgraph](https://github.com/Fzinoo1/kyc-compliance-agent-langgraph) | A LangGraph agent that researches a KYC case with tools, scores risk with deterministic rules (the model never sets the rating), drafts the memo, and pauses for human approval with state checkpointed to SQLite. 22 tests. |
| [rag-eval-service](https://github.com/Fzinoo1/rag-eval-service) | Hybrid retrieval (Chroma + BM25, reciprocal rank fusion) over UK renting guidance behind FastAPI, with an evaluation harness that scores retrieval, correctness, faithfulness and abstention. Claude vs an extractive baseline, numbers in the README. |
| [llm-gateway](https://github.com/Fzinoo1/llm-gateway) | A model gateway: apps ask for a tier, the gateway routes between Claude and OpenAI, falls back on failure behind a circuit breaker, prices every call from config, enforces per-key daily budgets and exports Prometheus metrics. Containerised; CI deploys it to a kind cluster. |
| [azure-ai-foundry-starter](https://github.com/Fzinoo1/azure-ai-foundry-starter) | Microsoft Foundry provisioned with Bicep (resource, project, model deployment, RBAC), deployed through GitHub Actions with OIDC, what-if on pull requests and an approval gate on main, plus a File Search agent on azure-ai-projects. |
| [power-platform-alm-starter](https://github.com/Fzinoo1/power-platform-alm-starter) | A Dataverse request-and-approval app (Canvas and Model-driven) with proper ALM: solution unpacked to source, managed builds, solution checker, dev to test to prod through GitHub Actions with a human approval before production. |

## Elsewhere

Portfolio site with live demo agents: [fzinoo1.github.io/loop-ai-studio](https://fzinoo1.github.io/loop-ai-studio)

LinkedIn: [linkedin.com/in/fredrick-ilesanmi](https://www.linkedin.com/in/fredrick-ilesanmi/)
