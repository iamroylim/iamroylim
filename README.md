<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Roy Lim — Durable Agent Runtimes, Verifiable Harnesses & Growth Infrastructure" src="./assets/banner-dark.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://iamroylim.github.io"><strong>Blog</strong></a> ·
  <a href="https://iamroylim.github.io/series/"><strong>Agent Runtime Series (9 Parts)</strong></a> ·
  <a href="https://github.com/iamroylim/tiny-agent"><strong>tiny-agent</strong></a> ·
  <a href="https://iamroylim.github.io/about/"><strong>About</strong></a>
</p>

Full-stack & AI Agent engineer building **durable Agent Runtimes**, **verifiable Agent Harnesses**, and **growth infrastructure**.
I care about one practical question: *can the system produce evidence that the work actually happened?*

---

### Featured Systems

| System | Scope & Architecture | Verification |
| :--- | :--- | :--- |
| **[tiny-agent](https://github.com/iamroylim/tiny-agent)** | Lightweight, durable, inspectable **TypeScript Agent Runtime** — Control/Worker zero-RPC decoupling, PostgreSQL `SKIP LOCKED` + monotonic `epoch` fencing, immutable S3/OSS checkpoints, zero-hold HITL, 4-tier context budgeting & layered sandboxing. | `160+ tests` · `20 fault evals` · `5 ADRs` |
| **[iamroylim.github.io](https://iamroylim.github.io)** | Personal engineering blog & **9-part series** *Building an Industrial Agent Runtime from Scratch* — architecture diagrams, cross-process protocols, state storage, context budgeting & fault verification. | `12 posts` · `Astro + GH Pages` |
| **[growth-skills](https://github.com/iamroylim/growth-skills)** | Installable, testable **Agent Skills** for SEO surface audits, trend discovery, measurement contracts & privacy-safe attribution links. | `v0.2.0` · `47 tests` · `CI` |
| **[event-contracts](https://github.com/iamroylim/event-contracts)** | Offline Python CLI & typed API for catching analytics schema drift and PII leakage in CI before production. | `v0.1.0` · `56 tests` · `Py 3.12–3.14` |
| **[auto-redirect](https://github.com/iamroylim/auto-redirect)** | Config-driven edge short links and privacy-minimized first-party click attribution on Cloudflare Workers. | `v0.1.0` · `28 tests` |
| **[seo-playbook](https://github.com/iamroylim/seo-playbook)** | Practical, opinionated technical SEO handbook for AI tools, SaaS products & multi-product site matrices. | `Open handbook` |

---

### Selected Writing · *Industrial Agent Runtime Series* (ZH)

- `01` · [Macro Topology: Why an Industrial Agent Isn't a `while` Loop](https://iamroylim.github.io/posts/tiny-agent-architecture/)
- `02` · [Cross-Process Protocol: Redis Bellringer, Streaming Deltas & Resumable SSE](https://iamroylim.github.io/posts/agent-realtime-sse-and-redis-bellringer/)
- `03` · [Runtime Core: `runLoop` State Machine, Doom-Loop Guardrails & Zero-Hold HITL](https://iamroylim.github.io/posts/durable-agent-runtime-notes/)
- `04` · [Git-Style Sessions: Immutable S3/OSS Checkpoints & Non-Destructive Undo](https://iamroylim.github.io/posts/agent-git-session-and-snapshot-storage/)
- `05` · [Context Engineering: Stable KV-Cache Prefixes & 4-Tier Deterministic Budgeting](https://iamroylim.github.io/posts/context-budgeting-for-long-agents/)
- `09` · [Multi-Agent Read-Only Orchestration, Observability & 20 Fault-Injection Evals](https://iamroylim.github.io/posts/agent-orchestration-observability-and-fault-eval/)

→ [Browse all 9 chapters on iamroylim.github.io/series](https://iamroylim.github.io/series/)

---

### Focus & Stack

```toml
[focus]
runtime   = ["durable execution", "epoch fencing", "zero-hold HITL"]
harness   = ["CLI / MCP surfaces", "versioned verifiers", "sandboxing"]
growth    = ["edge attribution", "event contracts", "programmatic SEO"]

[stack]
languages = ["TypeScript", "Go", "Python"]
data      = ["PostgreSQL", "Redis", "S3 / OSS", "Kafka"]
edge_web  = ["Cloudflare Workers", "React", "Astro"]
```
