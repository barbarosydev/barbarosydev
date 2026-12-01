# Barbaros Yildiz

**AI Data Platform Engineer in Berlin.** I build the data, evaluation and guardrail layers that take AI from demo to production.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-barbaros--yildiz-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/barbaros-yildiz/)
[![Featured: Nightwatch](https://img.shields.io/badge/Featured-Nightwatch_offline_AI_agent-F5B547)](https://github.com/barbarosydev/nightwatch-agent)
[![Models on Hugging Face](https://img.shields.io/badge/Hugging_Face-4_distilled_SLMs-FFD21E?logo=huggingface&logoColor=000)](https://huggingface.co/barbarosydev/nightwatch-r3-gguf)

Senior Data Engineer at **CARIAD (Volkswagen Group)**, where I run ADAS data ingestion, validation and storage on Azure, AKS, Databricks, Airflow and Terraform. I have 12+ years across data platforms, Kubernetes IaC and security by design. My focus now is **small language models**, **LLM evaluation** and **local-first AI agents**.

### What I bring to AI teams

- **Small language models, end to end:** distilled four task-specific SLMs (Qwen3 0.6B up to Gemma 4 E2B) from `36` seed examples into `1,513` verified training rows for `$7.28`. I quantized them to GGUF and shipped them on Hugging Face. The `610 MB` model beats an untuned 12B model on a locked held-out set.
- **Evaluation before deployment:** locked held-out sets, LLM-as-judge scoring, Promptfoo eval suites, and OpenTelemetry + Arize Phoenix tracing, so every model change is measured rather than guessed.
- **Agent infrastructure that survives production:** durable Temporal workflows, sandboxed tool execution, human-in-the-loop approvals, and fail-closed guardrails.
- **Data platforms for ML:** self-service ingestion and validation for automated-driving fleet data. I delivered production AKS platforms as Terraform and Helm IaC, including the CARIAD + Bosch **Mender OTA** platform and the **Big Loop** on-road data-collection backend. Before that I built Ultimate's GCP data platform from scratch, growing the team from 1 to 4 before its acquisition by Zendesk.
- **Security and compliance by design:** NIST 800-53 and IT-Sec approvals, zero-trust networking, policy-as-code, PII redaction, and tamper-evident audit trails.

### Featured projects

<a href="https://github.com/barbarosydev/nightwatch-agent"><img src="https://raw.githubusercontent.com/barbarosydev/nightwatch-agent/main/site/assets/img/og-image.png" alt="Nightwatch: edge incidents, fixed on the edge. 97.5% held-out accuracy, 203 ms median latency, 610 MB smallest model, 0 B raw logs sent" width="100%"></a>

| Project | What it shows | Stack |
| --- | --- | --- |
| **[Nightwatch](https://github.com/barbarosydev/nightwatch-agent)**<br><sub>Big Berlin Hack · distil labs track</sub> | Offline AI on-call agent for edge machines. Distilled SLMs find the root cause in ~200 ms (`97.5%` held-out accuracy), while guardrails, a YAML policy and 2FA gate every fix and a hash-chained audit trail records it. [Demo](https://youtu.be/U0MDC8NO8RQ) · [Site](https://barbarosydev.github.io/nightwatch-agent/) | Go, Ollama, distil labs, Gemma 4 / Qwen GGUF, ClickHouse chDB, Vonage |
| **[ai-factory](https://github.com/barbarosydev/ai-factory)** | Durable multi-agent software factory: PM, developer, tester and reviewer agents turn GitHub issues into pull requests, using sandboxed tools and eval gates | Go, Temporal, PydanticAI, Promptfoo, OpenTelemetry, Docker |
| **[ai-factory-infra](https://github.com/barbarosydev/ai-factory-infra)** | The factory's platform as code: local Kubernetes with zero-trust NetworkPolicies, write-only secrets and 77 automated health checks | Terraform, Helm, k3d, CloudNativePG, LiteLLM, Arize Phoenix, Ollama |
| **[ai-factory-websites](https://github.com/barbarosydev/ai-factory-websites)** | Websites the factory builds and ships autonomously, each verified by 9 Playwright + WCAG 2.1 AA gates | Playwright, axe-core, GitHub Actions |

### Toolbox

- **AI & LLMOps:** small language models · knowledge distillation · GGUF quantization · Ollama · LiteLLM · PydanticAI · Promptfoo · Arize Phoenix · OpenTelemetry
- **Data:** Databricks · Apache Airflow · Apache Beam / Dataflow · BigQuery · Kafka · ClickHouse · PostgreSQL
- **Platform & security:** Azure · GCP · AWS · Kubernetes (AKS / k3d) · Terraform · Helm · Temporal · Go · Python · zero-trust · NIST 800-53

Let's talk on [LinkedIn](https://www.linkedin.com/in/barbaros-yildiz/).
