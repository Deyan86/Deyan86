# Deyan Peshev — engineering showcase

**11+ years in enterprise IT, currently building AI infrastructure that runs on hardware I own.**

This repository is evidence without source. Thirteen systems, what each one actually does, the
numbers they report, and frames of the running interfaces. There is no code here on purpose: the
repositories carry internal hostnames, absolute paths and configurations covered by enterprise
support agreements, so they stay private. What I offer instead is a live walk-through — the running
system, its logs and the measurement artifacts, opened on a call.

- Portfolio with the full write-up: <https://deyan-peshev.vercel.app> (and `/benchmarks` for the measurement tables)
- Walk-through request: <mailto:deyan.peshev.cloud@gmail.com?subject=Code%20walk-through%20request>
- LinkedIn: <https://www.linkedin.com/in/deyan-peshev-4a25821a6>

![Local AI control plane, live](frames/ai-1.webp)

---

## The thirteen

| # | System | Category | Headline measurement | Frame |
|---|---|---|---|---|
| 01 | Deterministic LLM evaluation harness | AI engineering | 7,708 scored assertions, 4,432 passed, 65 models with a recorded result, 12 weighted categories | — |
| 02 | Local AI control plane and RAG dashboard | AI platform | 16 model servers under one VRAM budget on a 24 GB GPU, OpenAI-compatible gateway, 189 tests in 19 modules | [ai-1](frames/ai-1.webp), [ai-2](frames/ai-2.webp) |
| 03 | CUDA & GPU inference R&D on Blackwell | GPU / systems | 3 vLLM builds characterised against `sm_120`, 4 build flags to the container route that fixes it | — |
| 04 | Private Cloud & Kubernetes Lab | Cloud-native | Multi-node K3s, ArgoCD, Longhorn distributed storage | — |
| 05 | PROJECT NEXUS | Multi-agent platform | 834 backend tests pass / 9 skip (843 collected), 18 e2e specs; 163 agents registered in the running deck | [nexus-1](frames/nexus-1.webp) |
| 06 | Local Windows SecOps AI team | Local AI security | 798 offline Python tests + 73 JS tests, no network and no model server required | [secops-1](frames/secops-1.webp), [secops-2](frames/secops-2.webp) |
| 07 | AI System Enterprise Audit | Windows systems | 50 PowerShell modules on one output schema; 29 Vitest + 14 Rust tests, `svelte-check` 0 errors | — |
| 08 | Universal MCP Server | MCP / DevOps tooling | 500 tests; 55 tools by registration (50 read-only, a 5-tool write group off by default), 3 resources, 12 prompts | [mcp-1](frames/mcp-1.webp) |
| 09 | Hand-written Triton kernels | GPU / kernels | 195 pytest tests, 64 of them passing with no GPU present; 45 WITHIN NOISE / 10 faster / 13 slower recorded A/B outcomes | — |
| 10 | Superstep Agent | Autonomous pipeline | 5 LangGraph nodes over a SQLite checkpointer; 80 of 85 tests pass, 5 skip without containers | — |
| 11 | AOS-Architect (Nutanix L3 support agent) | Enterprise AI agent | 46 tests in 8 s; 8 Prism Central tools; pgvector hybrid search + cross-encoder re-rank | — |
| 12 | AI Infrastructure Doctor | AI infrastructure / diagnostics | 126 tests pass / 2 skip; 22 REST + WebSocket paths; 29 whitelisted commands that never reach a shell | — |
| 13 | Sports performance platform | Event-driven AI | 10 services, 9,358 lines of Python in 12 modules, 6 Kafka topics; 993 unit tests at 71 % statement coverage | [sports-1](frames/sports-1.webp) |

Eight of the thirteen have no frame here: they are CLI, infrastructure or library work, and I would
rather show a measured table than a staged screenshot.

---

## In frames

Each frame was captured from the running local system, not from a mockup. The interfaces are the
real ones, including the parts that are honest about being empty.

### Local Windows SecOps AI team

![SecOps dashboard](frames/secops-1.webp)
![SecOps report, scrolled](frames/secops-2.webp)

Deterministic PowerShell and bash collectors do the heavy lifting; local models through LM Studio
only ever see the anomalies that survive the rule engine, so nothing leaves the host and no finding
is unexplained. Remediation scripts come from templates rather than from a model, destructive lines
are emitted commented out, and a gated command runs only after the operator confirms the exact
command text. The knowledge base is offline over six sources — MITRE ATT&CK, CAPEC, D3FEND,
SigmaHQ, Atomic Red Team and NVD — backed by SQLite plus a numpy vector store instead of a vector
database. The UI is Bulgarian because the machine and the operator are.

### Local AI control plane and RAG dashboard

![Model catalog](frames/ai-2.webp)

One 24 GB GPU, sixteen model servers, one OpenAI-compatible surface (`/v1/chat/completions`,
`/v1/embeddings`, `/v1/models`) with per-project keys and a VRAM budget that decides what may be
loaded. Retrieval runs over a PDF corpus ingested page by page. The banner frame above is a live
reading: 18.7 / 23.9 GB VRAM, 78 °C, 105 W, 240 samples in the history window.

### PROJECT NEXUS

![NEXUS agent management](frames/nexus-1.webp)

A request is planned into a dependency DAG of subtasks and a LangGraph supervisor runs one graph
node per subtask against a team of dynamically spawned agents. A cyclic plan is rejected by Kahn's
algorithm; an unusable model answer falls back to a deterministic plan, so a task always has
something executable. Six contract-validated A2A message kinds, each traced per message. CI runs
against a real PostgreSQL 18 and a real Redis 7, because tests that skip when a service is missing
would otherwise report green. Under active construction — Phases 1–4 and P5-1…P5-3 closed and
verified.

### Universal MCP Server

![MCP dashboard](frames/mcp-1.webp)

One server that several clients and agents attach to over stdio, a stdio bridge or streamable HTTP,
with a multi-project hub so one running process switches repositories instead of starting one per
project. File tools honour each project's own `.gitignore` plus a fixed blocklist, so `.venv`,
`node_modules`, build caches and `.env` stay out of every read, search and edit. The HTTP transport
refuses to bind to a public address unless a shared token is set, and the token is compared without
leaking its timing.

### Sports performance platform

![Sports deck](frames/sports-1.webp)

Pose analysis, velocity-based training, biometrics, blood-test interpretation, nutrition and a voice
coach on an event spine over Kafka, with TimescaleDB continuous aggregates, MinIO and Redis behind
them under SASL-authenticated listeners, and a Next.js backend-for-frontend in front. The frame
above is authenticated and empty: the workstation was wiped in November and the seed volumes went
with it. The front-end maps upstream failures to 502/504 instead of rendering invented numbers,
which is the reason an empty deck is a truthful screenshot.

---

## The stack in 39 seconds

![Recording poster](media/v1-poster.webp)

[`media/v1.webm`](media/v1.webm) — 39 s, VP9, 1418×802, no audio. SecOps dashboard → AI control
plane overview → model catalog → NEXUS agents → MCP dashboard → sports deck. The motion is scrolling
and live numbers; nothing in the recording is a click that changes system state.

---

## How these frames were made safe to publish

Not a claim — a procedure, run on 2026-12-06 against the live dashboards.

1. A throwaway headless Chrome (its own `--user-data-dir`, no personal profile) drives each
   interface over CDP at 1440×900.
2. Before every capture, the host name and every Windows absolute path are replaced **in the DOM** —
   in text nodes and in attributes, because the host string also appeared in a `title` attribute.
   A `MutationObserver` re-applies it, since these dashboards poll and would otherwise re-render the
   value back. The replacement is rejected if it still matches the pattern it replaces, which is a
   loop I actually hit once.
3. The DOM is then scanned for the markers that matter on this machine, and only after that the
   screenshot is taken — so the number describes the pixels.

| Frame | host name | e-mail | WSL UNC | Unix home | token / tunnel | absolute paths |
|---|---|---|---|---|---|---|
| secops-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| secops-2 | 0 | 0 | 0 | 0 | 0 | 0 |
| ai-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| ai-2 | 0 | 0 | 0 | 0 | 0 | 0 |
| nexus-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| mcp-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| sports-1 | 0 | 0 | 0 | 0 | 0 | 0 |

Two frames were thrown away by this gate rather than published: an artifacts view where every row
carried a local test path, and an overview whose server list includes a trading system that is not
mine to exhibit.

## What this page does not claim

- No system here is open source, and none of them ran in production for an employer.
- The benchmark figures on the portfolio site come from recorded artifacts, not from an LLM judge.
- Test counts are as of the build the frame was taken from, and the frames and the numbers are from
  the same week on purpose.
