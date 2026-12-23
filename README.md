# Barbaros Yildiz

**AI Data Platform Engineer in Berlin.** I build the data, evaluation and guardrail layers that take AI from demo to production.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-barbaros--yildiz-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/barbaros-yildiz/)
[![Featured: Nightwatch](https://img.shields.io/badge/Featured-Nightwatch_offline_AI_agent-F5B547)](https://github.com/barbarosydev/nightwatch-agent)
[![Models on Hugging Face](https://img.shields.io/badge/Hugging_Face-4_distilled_SLMs-FFD21E?logo=huggingface&logoColor=000)](https://huggingface.co/barbarosydev/nightwatch-r3-gguf)

Senior Data Engineer at **CARIAD (Volkswagen Group)**, where I run ADAS data ingestion, validation and storage on Azure, AKS, Databricks, Airflow and Terraform. I have 12+ years across data platforms, Kubernetes IaC and security by design. My focus now is **small language models**, **LLM evaluation** and **local-first AI agents**.

### What I bring to AI teams

- **Small language models, end to end:** distilled four task-specific SLMs (Qwen3 0.6B up to Gemma 4 E2B) from `36` seed examples into `1,513` verified training rows for `$7.28`. I quantized them to GGUF and shipped them on Hugging Face. The `610 MB` model got `36` of `40` locked held-out incidents right, one more than an untuned Gemma 4 12B.
- **Evaluation before deployment:** locked held-out sets, LLM-as-judge scoring, eval suites with planted mistakes, and OpenTelemetry + Arize Phoenix tracing.
- **Agent infrastructure:** durable Temporal workflows, typed and validated model output, human approval for risky steps, and fail-closed guardrails.
- **Data platforms for ML:** self-service ingestion and validation for automated-driving fleet data. I delivered production AKS platforms as Terraform and Helm IaC, including the CARIAD + Bosch **Mender OTA** platform and the **Big Loop** on-road data-collection backend. Before that I built Ultimate's GCP data platform from scratch, growing the team from 1 to 4 before its acquisition by Zendesk.
- **Security and compliance by design:** NIST 800-53 and IT-Sec approvals, zero-trust networking, policy-as-code, PII redaction, and tamper-evident audit trails.

### Featured projects

<a href="https://github.com/barbarosydev/nightwatch-agent"><img src="https://raw.githubusercontent.com/barbarosydev/nightwatch-agent/main/site/assets/img/og-image.png" alt="Nightwatch: edge incidents, fixed on the edge. 97.5% held-out accuracy, 203 ms median latency, 610 MB smallest model, 0 B raw logs sent" width="100%"></a>

| Project | What it shows | Stack |
| --- | --- | --- |
| **[Nightwatch](https://github.com/barbarosydev/nightwatch-agent)**<br><sub>Big Berlin Hack · distil labs track</sub> | Offline AI on-call agent for edge machines. The 3.46 GB distilled model gets `39` of `40` held-out incidents right, in ~200 ms each. Guardrails and a YAML policy check every proposed fix, risky ones need a 2FA code, and a hash-chained audit trail records it all. The fixes themselves are simulated for now. [Demo](https://youtu.be/U0MDC8NO8RQ) · [Site](https://barbarosydev.github.io/nightwatch-agent/) | Go, Ollama, distil labs, Gemma 4 / Qwen GGUF, ClickHouse chDB, Vonage |
| **[ai-software-factory](https://github.com/barbarosydev/ai-software-factory)** | Turns a GitHub issue into a tested website pull request. Four agents on local models plan, write, edit and review; code checks their output, and a person approves every page. Runs on Kubernetes on one Mac, installed with Terraform | Python, Pydantic AI, Temporal, Terraform, k3d, LiteLLM, Ollama, Arize Phoenix |
| **[ai-factory-websites](https://github.com/barbarosydev/ai-factory-websites)** | The factory's requests and its output: eight sites, each checked in a real browser for WCAG 2.1 AA, layout and broken links | Playwright, axe-core, GitHub Actions |

### Toolbox

- **AI & LLMOps:** small language models · knowledge distillation · GGUF quantization · Ollama · LiteLLM · Pydantic AI · Arize Phoenix · OpenTelemetry
- **Data:** Databricks · Apache Airflow · Apache Beam / Dataflow · BigQuery · Kafka · ClickHouse · PostgreSQL
- **Platform & security:** Azure · GCP · AWS · Kubernetes (AKS / k3d) · Terraform · Helm · Temporal · Go · Python · zero-trust · NIST 800-53

Let's talk on [LinkedIn](https://www.linkedin.com/in/barbaros-yildiz/).
