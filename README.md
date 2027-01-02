<p align="center">
  <img src="https://raw.githubusercontent.com/miladsaraf/miladsaraf/main/assets/profile-banner.webp" alt="Milad Saraf — Applied AI built for production" width="100%" />
</p>

### Milad Saraf

**Forward-Deployed AI Developer · Founder & Principal AI Developer at [Datanito](https://datanito.com)**

Python · RAG · LangGraph · LLM Agents · FastAPI · English (C2)

I design and ship production AI that is **private, grounded, and accountable**: RAG systems, LangGraph agents, and human-in-the-loop guardrails wired into real business operations (CRM, ERP, internal APIs). Building AI products since 2018. Datanito registered in Istanbul in 2022. **25+ production chatbots and agents** and **100+ client systems** delivered.

<p align="center">
  <a href="https://pypi.org/project/enterprise-ai-compliance-harness/"><img src="https://img.shields.io/pypi/v/enterprise-ai-compliance-harness?color=3776ab&label=harness" alt="PyPI: enterprise-ai-compliance-harness"></a>
  <a href="https://pypi.org/project/llm-edge-runtime/"><img src="https://img.shields.io/pypi/v/llm-edge-runtime?color=3776ab&label=runtime" alt="PyPI: llm-edge-runtime"></a>
  <a href="https://pypi.org/project/llm-pii-shield/"><img src="https://img.shields.io/pypi/v/llm-pii-shield?color=3776ab&label=pii-shield" alt="PyPI: llm-pii-shield"></a>
  <a href="https://pypi.org/project/rag-grounding-gate/"><img src="https://img.shields.io/pypi/v/rag-grounding-gate?color=3776ab&label=rag-gate" alt="PyPI: rag-grounding-gate"></a>
  <a href="https://pypi.org/project/agent-approval/"><img src="https://img.shields.io/pypi/v/agent-approval?color=3776ab&label=approval" alt="PyPI: agent-approval"></a>
  <a href="https://pypi.org/project/pqc-cbom-scan/"><img src="https://img.shields.io/pypi/v/pqc-cbom-scan?color=3776ab&label=pqc" alt="PyPI: pqc-cbom-scan"></a>
</p>

<p align="center">
  <a href="https://miladsaraf.com/projects">Website</a> ·
  <a href="https://datanito.com">Datanito</a> ·
  <a href="https://www.linkedin.com/in/miladsaraf/">LinkedIn</a> ·
  <a href="https://x.com/miladsaraf">X</a> ·
  <a href="https://huggingface.co/miladsaraf">Hugging Face</a> ·
  <a href="mailto:info@miladsaraf.com">info@miladsaraf.com</a>
</p>

---

### Flagships

**Enterprise AI Compliance Harness** — self-hosted EU AI Act (Regulation (EU) 2024/1689) and GDPR runtime gateway for any OpenAI-compatible model. Policy as code, human approval, reversible PII redaction, RAG gates, hash-chained audit, signed checkpoints and evidence packs.

<p align="center">
  <a href="https://github.com/miladsaraf/enterprise-ai-compliance-harness"><img src="https://raw.githubusercontent.com/miladsaraf/enterprise-ai-compliance-harness/main/docs/assets/console-overview-dark.png" alt="Executive Compliance Console: scorecard, audit chain and adapter health" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/miladsaraf/enterprise-ai-compliance-harness"><b>GitHub</b></a> ·
  <a href="https://miladsaraf.github.io/enterprise-ai-compliance-harness/">Docs</a> ·
  <a href="https://miladsaraf.github.io/enterprise-ai-compliance-harness/playground/">Live playground</a> ·
  <a href="https://pypi.org/project/enterprise-ai-compliance-harness/">PyPI</a>
</p>

**LLM Edge Runtime** — private local AI workstation by Datanito. Chat with persistent memory, vision, permission-gated file tools, grounded web search, and any OpenAI-compatible provider. Runs locally on macOS, Linux and Windows.

<p align="center">
  <a href="https://github.com/miladsaraf/llm-edge-runtime"><img src="https://raw.githubusercontent.com/miladsaraf/llm-edge-runtime/main/assets/demo.gif" alt="LLM Edge Runtime demo: local chat, agent tools, web search and themes" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/miladsaraf/llm-edge-runtime"><b>GitHub</b></a> ·
  <a href="https://huggingface.co/datanito/Datanito-OSS-1-1.5B">Datanito-OSS-1 1.5B model</a> ·
  <a href="https://pypi.org/project/llm-edge-runtime/">PyPI</a>
</p>

---

### Datanito Open-Source Guardrail Stack

Zero-dependency, CI-tested Python packages that keep LLM systems private, grounded, and accountable.

| Layer | Package | What it does |
| :-- | :-- | :-- |
| 1 · Privacy | [`llm-pii-shield`](https://github.com/miladsaraf/llm-pii-shield) · [playground](https://huggingface.co/spaces/datanito/pii-shield-playground) | Redacts PII and API keys before text leaves your server; restores the real values afterwards |
| 2 · Grounding | [`rag-eval-gate`](https://github.com/miladsaraf/rag-eval-gate) · [playground](https://huggingface.co/spaces/datanito/rag-eval-gate-playground) | CI gate for citations, numeric grounding, URL grounding and prompt injection |
| 3 · Oversight | [`agent-approval`](https://github.com/miladsaraf/agent-approval) · [playground](https://huggingface.co/spaces/datanito/agent-approval-playground) | Human sign-off for agent tool calls with a SHA-256/HMAC hash-chained audit log |
| 4 · Compliance | [`enterprise-ai-compliance-harness`](https://github.com/miladsaraf/enterprise-ai-compliance-harness) · [playground](https://miladsaraf.github.io/enterprise-ai-compliance-harness/playground/) | EU AI Act and GDPR runtime enforcement gateway with signed evidence |
| Companion | [`pqc-cbom-scan`](https://github.com/miladsaraf/pqc-cbom-scan) · [playground](https://huggingface.co/spaces/datanito/pqc-cbom-scan-playground) | Post-quantum cryptography inventory (CBOM) and NIST IR 8547 readiness scanner |
| Runtime | [`llm-edge-runtime`](https://github.com/miladsaraf/llm-edge-runtime) | Local AI workstation: memory, vision, agent tools, web search, any provider |

[Datanito Playgrounds hub](https://huggingface.co/spaces/datanito/playgrounds) · [Hugging Face: datanito](https://huggingface.co/datanito) · [All playgrounds](https://huggingface.co/spaces/datanito/playgrounds)

---

### Highlights

- **2027:** Enterprise AI Compliance Harness 2.0.0: shared Redis rate limits, signed audit checkpoints, persistent webhook delivery log, sync + async + streaming Python SDK, PostgreSQL 16 and browser-smoke CI
- **2026:** LLM Edge Runtime 1.0.0 and the Datanito-OSS-1 1.5B open-weight model on Hugging Face
- **Before:** 25+ production AI systems, B2B industrial platforms, and an early conversational chatbot built in 2018

### What I Build

- **Applied AI & Guardrails:** LangGraph, LangChain, RAG assistants, human-in-the-loop approvals, deterministic PII and eval gates, hosted and local open-weight LLMs
- **Backend & Integration:** Python, FastAPI, PHP / Laravel, MySQL, REST APIs, CRM / ERP integrations
- **Frontend & Mobile:** TypeScript, React, React Native, Tailwind CSS
- **Infrastructure:** Docker, Linux, GitHub Actions CI/CD, pytest, security and observability

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776ab?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/Open%20Source-MIT%20%26%20Apache--2.0-green?style=flat-square" alt="MIT and Apache-2.0">
  <img src="https://img.shields.io/badge/Zero%20runtime%20dependencies-brightgreen?style=flat-square" alt="Zero runtime dependencies">
</p>
