<p align="center">
  <img src="https://raw.githubusercontent.com/miladsaraf/miladsaraf/main/assets/profile-banner.webp" alt="Milad Saraf — Applied AI built for production" width="100%" />
</p>

<p align="center">
  <a href="https://pypi.org/project/llm-pii-shield/"><img src="https://img.shields.io/pypi/v/llm-pii-shield?color=3776ab&label=pypi" alt="pypi"></a>
  <a href="https://pypi.org/project/agent-approval/"><img src="https://img.shields.io/pypi/v/agent-approval?color=3776ab&label=pypi" alt="pypi"></a>
  <a href="https://pypi.org/project/pqc-cbom-scan/"><img src="https://img.shields.io/pypi/v/pqc-cbom-scan?color=3776ab&label=pypi" alt="pypi"></a>
  <a href="https://pypi.org/project/rag-grounding-gate/"><img src="https://img.shields.io/pypi/v/rag-grounding-gate?color=3776ab&label=pypi" alt="pypi"></a>
  <a href="https://pypi.org/project/llm-edge-runtime/"><img src="https://img.shields.io/pypi/v/llm-edge-runtime?color=3776ab&label=pypi" alt="pypi"></a>
  <a href="https://pypi.org/project/enterprise-ai-compliance-harness/"><img src="https://img.shields.io/pypi/v/enterprise-ai-compliance-harness?color=3776ab&label=pypi" alt="pypi"></a>
</p>

### Milad Saraf
**Forward-Deployed AI Developer · Founder & Principal AI Developer at [Datanito](https://datanito.com)**  
Python · RAG · LangGraph · LLM Agents · FastAPI · English (C2)

I design and ship production AI that is **private, grounded, and accountable** — RAG pipelines, LangGraph agents, and human-in-the-loop guardrails wired directly into real business operations (CRM, ERP, internal APIs) with global privacy, security, and compliance standards built in.

Building AI products since 2018 (Datanito registered in Istanbul in 2022): **25+ production chatbots and AI agents** and **100+ end-to-end client systems** delivered.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776ab?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/RAG%20%C2%B7%20LangGraph%20%C2%B7%20LLM%20Agents-111827?style=flat-square" alt="RAG, LangGraph and LLM agents">
  <img src="https://img.shields.io/badge/Open%20Source-MIT%20%26%20Apache--2.0-green?style=flat-square" alt="MIT and Apache-2.0 open source">
  <img src="https://img.shields.io/badge/Zero%20runtime%20dependencies-brightgreen?style=flat-square" alt="Zero runtime dependencies">
</p>

### Showreel

<p align="center">
  <a href="assets/showreel.mp4" title="Play the 40-second showreel with sound">
    <img src="https://raw.githubusercontent.com/miladsaraf/miladsaraf/main/assets/showreel.gif" alt="Showreel preview loop — click to watch the 40-second film with sound" width="100%">
  </a>
</p>

<p align="center"><sub>▶ <a href="assets/showreel.mp4"><b>Tap to play the 40-second showreel with sound</b></a> · 40 seconds · LLM Edge Runtime → LLM-PII-Shield → RAG-Eval-Gate → Agent-Approval → PQC-CBOM-Scan</sub></p>

<details>
<summary>Or play it inline on this page</summary>

https://github.com/user-attachments/assets/973fee96-5bd4-4b8f-a3c1-934528bd2c46

</details>

---

### Flagship — Enterprise AI Compliance Harness `v2.0.0`

<p align="center"><img src="https://raw.githubusercontent.com/miladsaraf/enterprise-ai-compliance-harness/main/docs/assets/console-overview-dark.png" alt="Executive Compliance Console dark theme: live scorecard, audit chain and adapter health" width="100%"></p>

**[Enterprise AI Compliance Harness](https://github.com/miladsaraf/enterprise-ai-compliance-harness)** is a self-hosted runtime enforcement and evidence gateway for the EU AI Act (Regulation (EU) 2024/1689) and GDPR. It sits in front of any OpenAI-compatible model endpoint and produces signed, tamper-evident runtime evidence.

- **Live playground:** [Interactive Compliance Demo](https://miladsaraf.github.io/enterprise-ai-compliance-harness/playground/) — zero-server EU AI Act classifier, reversible PII redaction and a tamper-evident SHA-256 audit chain.
- **Documentation:** [miladsaraf.github.io/enterprise-ai-compliance-harness](https://miladsaraf.github.io/enterprise-ai-compliance-harness/)
- **New in v2.0.0:** Redis rate limits, signed audit checkpoints, persistent webhook delivery log, sync + async + streaming Python SDK, PostgreSQL 16 and browser-smoke CI, and a five-language console with light and dark themes.
- **Try it:**

```bash
pip install enterprise-ai-compliance-harness
ai-harness demo   # console at http://127.0.0.1:8080/console/
```

### Flagship — LLM Edge Runtime `v1.0.0`

<p align="center"><img src="https://raw.githubusercontent.com/miladsaraf/llm-edge-runtime/main/assets/demo.gif" alt="LLM Edge Runtime demo: local chat, agent file creation, grounded web search and theme switching" width="100%"></p>

**[LLM Edge Runtime](https://github.com/miladsaraf/llm-edge-runtime)** is a private local AI workstation by Datanito: chat with persistent memory, vision, permission-gated agent file tools, grounded web search, and any OpenAI-compatible provider — local or remote. Zero runtime dependencies on macOS, Linux, and Windows; the bundled 1.5B model runs at ~40 tok/s median (measured 37–44 tok/s, Apple Silicon, 16 GB).

- **Model:** [Datanito-OSS-1 1.5B on Hugging Face](https://huggingface.co/datanito/Datanito-OSS-1-1.5B) — IQ4_XS GGUF + vision projector, Apache-2.0. Larger sizes are planned, not released.
- **Hugging Face:** [Milad Saraf](https://huggingface.co/miladsaraf) · [Datanito](https://huggingface.co/datanito)
- **Evaluation dataset:** [gdpr-pii-guardrail-eval](https://huggingface.co/datasets/datanito/gdpr-pii-guardrail-eval) — synthetic multilingual PII guardrail evaluation dataset (80 samples)
- **Live playground:** [PII Shield Playground](https://huggingface.co/spaces/datanito/pii-shield-playground) — interactive, in-browser PII Shield demo (100% client-side)
- **Try it:**

```bash
curl -fsSL https://raw.githubusercontent.com/miladsaraf/llm-edge-runtime/main/install.sh | sh
llm-edge up --backend llamacpp --endpoint http://127.0.0.1:8080 --model datanito-oss-1:1.5b-iq4_xs
```

### Datanito Open-Source Guardrail Stack

Zero-dependency, CI-tested Python packages that sit around an LLM and keep it safe, grounded, and accountable:

| Package | PyPI | Latest | Focus |
| :--- | :--- | :---: | :--- |
| 1 · Privacy | [llm-pii-shield](https://github.com/miladsaraf/llm-pii-shield) | [![PyPI v0.5.0](https://img.shields.io/pypi/v/llm-pii-shield)](https://pypi.org/project/llm-pii-shield/) | PII & secret redaction before prompts leave your server |
| 2 · Grounding | [rag-eval-gate](https://github.com/miladsaraf/rag-eval-gate) | [![PyPI v0.5.0](https://img.shields.io/pypi/v/rag-eval-gate)](https://pypi.org/project/rag-eval-gate/) | CI gate for citation, numeric grounding, and prompt-injection checks |
| 3 · Oversight | [agent-approval](https://github.com/miladsaraf/agent-approval) | [![PyPI v0.5.0](https://img.shields.io/pypi/v/agent-approval)](https://pypi.org/project/agent-approval/) | Human-in-the-loop sign-off for agent tool calls, hash-chained audit log |
| 4 · EU AI Act Compliance | [enterprise-ai-compliance-harness](https://github.com/miladsaraf/enterprise-ai-compliance-harness) | [![PyPI v2.0.0](https://img.shields.io/pypi/v/enterprise-ai-compliance-harness)](https://pypi.org/project/enterprise-ai-compliance-harness/) | Runtime enforcement gateway for EU AI Act (Regulation (EU) 2024/1689) and GDPR |
| Companion | [pqc-cbom-scan](https://github.com/miladsaraf/pqc-cbom-scan) | [![PyPI v0.3.0](https://img.shields.io/pypi/v/pqc-cbom-scan)](https://pypi.org/project/pqc-cbom-scan/) | Post-quantum cryptography inventory (CBOM) & NIST IR 8547 readiness |
| Runtime | [llm-edge-runtime](https://github.com/miladsaraf/llm-edge-runtime) | [![PyPI v1.0.0](https://img.shields.io/pypi/v/llm-edge-runtime)](https://pypi.org/project/llm-edge-runtime/) | Local AI workstation: memory, vision, agent tools, any provider |

<details>
<summary>Latest Releases (Auto-Updated)</summary>

<!-- RELEASES:START -->
| Repository | Version | Date | Summary |
| :--- | :---: | :---: | :--- |
| [enterprise-ai-compliance-harness](https://github.com/miladsaraf/enterprise-ai-compliance-harness) | [`v2.0.0`](https://github.com/miladsaraf/enterprise-ai-compliance-harness/releases/tag/v2.0.0) | 2027-01-02 | Self-hosted EU AI Act & GDPR runtime compliance gateway — OpenAI-compatible API, CLI, Python SDK, and hash-... |
| [llm-pii-shield](https://github.com/miladsaraf/llm-pii-shield) | [`v0.6.0`](https://github.com/miladsaraf/llm-pii-shield/releases/tag/v0.6.0) | 2026-12-31 | Zero-dependency GDPR/DSGVO PII & secret redaction for LLM prompts |
| [llm-edge-runtime](https://github.com/miladsaraf/llm-edge-runtime) | [`v1.0.0`](https://github.com/miladsaraf/llm-edge-runtime/releases/tag/v1.0.0) | 2026-12-14 | Local AI workstation v1.0.0 — memory, vision, agent tools, grounded search, external providers |
| [pqc-cbom-scan](https://github.com/miladsaraf/pqc-cbom-scan) | [`v0.3.0`](https://github.com/miladsaraf/pqc-cbom-scan/releases/tag/v0.3.0) | 2026-12-13 | Post-quantum crypto inventory (CBOM) & NIST IR 8547 readiness scanner |
| [agent-approval](https://github.com/miladsaraf/agent-approval) | [`v0.5.0`](https://github.com/miladsaraf/agent-approval/releases/tag/v0.5.0) | 2026-12-12 | Human-in-the-loop approval + hash-chained audit log for agent tool calls |
| [rag-eval-gate](https://github.com/miladsaraf/rag-eval-gate) | [`v0.5.0`](https://github.com/miladsaraf/rag-eval-gate/releases/tag/v0.5.0) | 2026-12-11 | CI gate for RAG grounding, numeric hallucination & prompt injection |
<!-- RELEASES:END -->

</details>

### What I Build
- **Applied AI & Guardrails:** LangGraph, LangChain, RAG knowledge assistants, human-in-the-loop approvals, deterministic PII & eval gates, hosted & local open-weight LLMs
- **Backend & Integration:** Python, FastAPI, PHP / Laravel, MySQL, REST APIs, CRM / ERP integrations
- **Frontend & Mobile:** TypeScript, React, React Native (iOS & Android), Tailwind CSS
- **Infrastructure & Delivery:** Docker, Linux, GitHub Actions CI/CD, pytest, Security & Observability

### Selected Highlights
- **Jan 2027:** Released [Enterprise AI Compliance Harness 2.0.0](https://github.com/miladsaraf/enterprise-ai-compliance-harness/releases/tag/v2.0.0) — Redis rate limits, signed audit checkpoints, persistent webhook delivery log, full sync/async/streaming Python SDK, PostgreSQL 16 and browser-smoke CI
- **Dec 2026:** Shipped [LLM Edge Runtime 1.0.0](https://github.com/miladsaraf/llm-edge-runtime/releases/tag/v1.0.0) and the [Datanito-OSS-1 1.5B](https://huggingface.co/datanito/Datanito-OSS-1-1.5B) open-weight model (Hugging Face)
- **Datanito AI Stack:** Built 100% of the core platform and client AI automations, including an approval-gated workflow that cut manual team work by ~50%
- **B2B Industrial Systems:** Website operations and technical SEO for [Doruk Endüstri / PROVAL](https://dorukendustri.com) (exporting to 90+ countries)
- **Quanta (2024):** Mobile AI assistant (100+ task-focused bots, STT/TTS, vision) entered in Google's Gemini API Developer Competition
- **[Dino](https://github.com/miladsaraf/Dino) (2018):** Early conversational chatbot built prior to modern LLM APIs
- **English:** C2 Proficient — [EF SET 87/100](https://cert.efset.org/W3oqZu)

---

[miladsaraf.com/projects](https://miladsaraf.com/projects) · [datanito.com](https://datanito.com) · [LinkedIn](https://www.linkedin.com/in/miladsaraf/) · [X](https://x.com/miladsaraf) · [Hugging Face](https://huggingface.co/miladsaraf) · `info@miladsaraf.com`
