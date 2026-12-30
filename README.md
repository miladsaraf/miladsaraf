<p align="center">
  <img src="assets/profile-banner.webp" alt="Milad Saraf — Applied AI built for production" width="100%" />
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

---

### Flagship — LLM Edge Runtime `v1.0.0`

<p align="center"><img src="https://raw.githubusercontent.com/miladsaraf/llm-edge-runtime/main/assets/demo.gif" alt="LLM Edge Runtime demo: local chat, agent file creation, grounded web search and theme switching" width="100%"></p>

**[LLM Edge Runtime](https://github.com/miladsaraf/llm-edge-runtime)** is a private local AI workstation by Datanito: chat with persistent memory, vision, permission-gated agent file tools, grounded web search, and any OpenAI-compatible provider — local or remote. Zero runtime dependencies on macOS, Linux, and Windows; the bundled 1.5B model runs at ~40 tok/s median (measured 37–44 tok/s, Apple Silicon, 16 GB).

- **Model:** [Datanito-OSS-1 1.5B on Hugging Face](https://huggingface.co/datanito/Datanito-OSS-1-1.5B) — IQ4_XS GGUF + vision projector, Apache-2.0. Larger sizes are planned, not released.
- **Hugging Face:** [Milad Saraf](https://huggingface.co/miladsaraf) · [Datanito](https://huggingface.co/datanito)
- **Evaluation dataset:** [gdpr-pii-guardrail-eval](https://huggingface.co/datasets/datanito/gdpr-pii-guardrail-eval) — synthetic multilingual PII guardrail evaluation dataset (80 samples)
- **Live playground:** [PII Shield Playground](https://huggingface.co/spaces/datanito/pii-shield-playground) — interactive, in-browser PII Shield demo (100% client-side)
- **Try it:**

```bash
curl -fsSL [https://raw.githubusercontent.com/miladsaraf/llm-edge-runtime/main/install.sh](https://raw.githubusercontent.com/miladsaraf/llm-edge-runtime/main/install.sh) | sh
llm-edge up --backend llamacpp --endpoint [http://127.0.0.1:8080](http://127.0.0.1:8080) --model datanito-oss-1:1.5b-iq4_xs
