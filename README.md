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
| 07 | AI System Enterprise Audit | Windows systems | 50 PowerShell modules on one output schema; 29 Vitest + 14 Rust + 616 PowerShell assertions, `svelte-check` 0 errors | [audit-1](frames/audit-1.webp), [audit-2](frames/audit-2.webp) |
| 08 | Universal MCP Server | MCP / DevOps tooling | 500 tests; 55 tools by registration (50 read-only, a 5-tool write group off by default), 3 resources, 12 prompts | [mcp-1](frames/mcp-1.webp) |
| 09 | Hand-written Triton kernels | GPU / kernels | 195 pytest tests, 64 of them passing with no GPU present; over the 8 committed runs, 52 compared A/B cells split 35 WITHIN NOISE / 12 faster / 5 slower | [triton-1](frames/triton-1.webp), [triton-2](frames/triton-2.webp) |
| 10 | Superstep Agent | Autonomous pipeline | 5 LangGraph nodes over a SQLite checkpointer; 80 of 85 tests pass, 5 skip without containers | [superstep-1](frames/superstep-1.webp), [superstep-2](frames/superstep-2.webp) |
| 11 | AOS-Architect (Nutanix L3 support agent) | Enterprise AI agent | 46 tests in 8 s; 8 Prism Central tools; pgvector hybrid search + cross-encoder re-rank | [aos-1](frames/aos-1.webp) |
| 12 | AI Infrastructure Doctor | AI infrastructure / diagnostics | 126 tests pass / 2 skip; 22 REST + WebSocket paths; 29 whitelisted commands that never reach a shell | [doctor-1](frames/doctor-1.webp), [doctor-2](frames/doctor-2.webp) |
| 13 | Sports performance platform | Event-driven AI | 10 services, 11 209 lines of Python in the service code, 23 topic names over nine domains; 310 tests pass / 18 skip | [sports-1](frames/sports-1.webp), [sports-2](frames/sports-2.webp) |

Three of the thirteen have no frame here: they are CLI, infrastructure or library work, and I would
rather show a measured table than a staged screenshot. The audit framework used to be one of them — its
browser preview refuses to show data without the native shell, and the report dashboard it generated
rendered four empty charts. That turned out to be a defect rather than a limitation, so it was fixed and
the dashboard is framed below.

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

### AI System Enterprise Audit

![The generated report dashboard with its five count cards and two drawn charts](frames/audit-1.webp)

![One module's report open in the dashboard modal, showing recorded runtime and CUDA values](frames/audit-2.webp)

Fifty diagnostic modules on one output schema, driven by a native Tauri 2 + Svelte app: run one module
or a full pass, watch the log stream, read the scores back as history. The audited surface is the
AI-infrastructure path — GPU compute and VRAM state, model runtimes, Docker and K3s hosts, drivers,
firmware, thermal limits. Measured on this checkout: 29 Vitest tests, 14 Rust tests and 616 assertions
across the six PowerShell suites, all passing, and `svelte-check` with 0 errors and 0 warnings.

These two frames replaced a rejection, and the reason is worth stating. The report dashboard had been
thrown away at the capture stage because its four Chart.js panels rendered at the canvas default with
nothing drawn and a literal `if () {` sat above an empty Failed Modules table. Both were generator
defects of the same family. The payload was escaped for a JavaScript string literal, so the lexer
unescaped it once before `JSON.parse` ever saw it — the call threw and every line after it, including
all four charts, never ran; and a JavaScript-style `if (...) { … }` had been written inside a PowerShell
here-string, which expands variables but does not run control flow, so the page printed the condition as
text. The generator now publishes the payload as inert JSON text read back with `textContent`, wraps the
array only when `ConvertTo-Json` has unwrapped it into an object, and builds the failed-modules card
before the markup. The regenerated file is 2 388 443 bytes, draws four charts with real data, and lists
all 50 diagnostics; the discarded version is kept beside it as `Dashboard-2026-11-19.html.bak`.

The frame itself is honest about its age: the counts come from the module reports recorded on 2026-11-19,
re-rendered on 2026-12-08. Producing fresh ones costs real GPU time — the suite includes a 60-second
thermal-load module and an 8-second matrix-multiply benchmark — so the recorded pass is presented rather
than re-run for a picture.

### Universal MCP Server

![MCP dashboard](frames/mcp-1.webp)

One server that several clients and agents attach to over stdio, a stdio bridge or streamable HTTP,
with a multi-project hub so one running process switches repositories instead of starting one per
project. File tools honour each project's own `.gitignore` plus a fixed blocklist, so `.venv`,
`node_modules`, build caches and `.env` stay out of every read, search and edit. The HTTP transport
refuses to bind to a public address unless a shared token is set, and the token is compared without
leaking its timing.

### Triton kernels

![Triton measurement records](frames/triton-1.webp)

![Triton launch page with four runs from 2026-12-07](frames/triton-2.webp)

Kernels written by hand with the measurement discipline built around them: input validation before the
launch, a benchmark that counts the bytes each compared path actually moves, and an A/B rule that
refuses to call a result a win unless the median clears 1.5 times the spread observed between a path's
own repeats. Across the eight runs committed to the repository that gives 52 compared cells splitting
35 WITHIN NOISE, 12 faster and 5 slower, and 13 of the no-win cells had a median ratio of at least
1.2× — the largest 1.43×, reported as no win. The frames are the dashboard after four benchmark jobs
submitted from the launch form on 2026-12-07, each finished with exit code 0 and 67 log lines. One of
those four landed while the GPU was busy with another process and reached a per-cell spread of 0.79;
the rule still refused to call its 1.85× and 1.41× medians wins, which is the point of writing the
threshold into the harness instead of into a slide.

### Superstep Agent

![Superstep dashboard after a finished task](frames/superstep-1.webp)

A programming task is planned into a graph and run by five LangGraph nodes over a SQLite checkpointer
on a Kafka backbone; the reviewer's verdict routes a rejected result back to the coder instead of
ending the run, and each stage announces itself into the frame the dashboard renders, so a run can be
replayed rather than guessed at from logs. This frame is one submitted task: `best_set(weight, reps)`
generated, validated and documented, 55.9 s and 1 057 tokens at 41.7 tok/s, the completion card
reading `Задача #ID-7838 завърши успешно`. The run an hour earlier is the more useful half of the
evidence — with nothing resident in the model server, every rung of the ladder failed (400 could not
load, 404 model absent, 400 again, then a cloud rung answering 402 because it wants credits) and the
worker logged the task as an error with no code. Same build, same task; the difference is whether a
coder model was loaded, and the frame is dated so the two runs are not confused.

![Superstep DAG mid-run, with the live coder panel streaming](frames/superstep-2.webp)

The second frame is the same interface about eight seconds into a different task, submitted on
2026-12-08 at 17:57: Researcher and Coder marked done with their timings, Tester still pending, the
edges lit, and the streaming panel reading `CODER ПИШЕ НА ЖИВО · 29.4 tok/s · 85 ток · 2.89 s`. That
run finished at 77.3 s and 756 tokens. The server log behind it shows one run served by two different
local models — `tiel-coder-35b-a3b` answering at 17:57:04 and 17:57:47, then LM Studio loading
`north-mini-code-1.0` at 17:57:52 for the technical-writer stage — which is the model ladder doing its
job across rungs rather than one model pinned to the whole graph. Whether the rung in between
(`ollama qwen3-coder:30b`, which is not installed on this host) was attempted and rejected first is not
visible from the server side; only the worker log would say, and I am not claiming it. The frame is a
separate capture rather than a crop of the one above because the graph only exists while a run is live
— after `END` the nodes unmount and the panel empties, so the finished-code view and the moving-graph
view cannot come from a single screenshot.

It is also framed the way it is for a measured reason. The six nodes span 950 × 218 graph pixels
inside a canvas that is 348 × 378 CSS pixels wide, so fitting the whole chain means a scale of 0.33
and node boxes about 50 pixels across — a shape, not a frame. At the application's own 0.6 zoom the
canvas fits three stage nodes at a time (the probe measured 3 of 6 fully inside on the left half of
the chain, 4 of 6 on the right, where the smaller `END` node joins in), which is what the dashboard
itself displays while a run is moving, so the frame shows that instead of a shrunk diagram.

### AOS-Architect

![AOS-Architect answering a data-locality question](frames/aos-1.webp)

An L3 infrastructure support agent for Nutanix AOS that runs entirely on local models: a FastAPI
service answering from vendor documentation through hybrid pgvector search with a cross-encoder
re-rank, reading live cluster state through eight Prism Central tools, and scoring its own answers
with an evaluation framework rather than trusting a demo. The frame is a data-locality question
answered end to end on `qwen3-4b-instruct-2507` through LM Studio — the user turn, the structured
reply with its placement rules, and the model chip naming the model that actually answered. The reply
closes by citing the documentation chunk it retrieved. An earlier capture of this same screen showed
the chip reading `qwen3-coder:30b - unknown provider`: the picker resolves the model but not which
bridge served it, and the local library had already dropped that model. The defect is still in the
build and is recorded as one; the stale chip is no longer what the frame shows.

### AI Infrastructure Doctor

![Doctor overview](frames/doctor-1.webp)
![Doctor Command Center](frames/doctor-2.webp)

One engine measuring GPU, CUDA, Docker, vLLM, Ollama, LM Studio and HuggingFace caches behind a CLI,
a REST control plane and a streaming command runner, with the history kept in SQLite so a trend is a
query. Backends are found by scanning port windows rather than trusting one hardcoded port. The
overview is the machine idle: health score 82, 21 815 of 24 463 MB VRAM committed at 0 % utilisation
and 6.8 W — a resident, unloaded-traffic model, which is exactly the state a VRAM budget has to be
enforced against. The four `FAIL` chips are the tool reporting honestly: vLLM is not running on this
machine right now, and the checks that depend on it fail rather than pass by default. The project's
own README keeps a Known gaps list of twelve defects against file and line.

### Sports performance platform

![Sports deck overview](frames/sports-1.webp)
![Sports analytics](frames/sports-2.webp)

Pose analysis, velocity-based training, biometrics, blood-test interpretation, nutrition and a voice
coach on an event spine over Kafka, with TimescaleDB continuous aggregates, MinIO and Redis behind
them under SASL-authenticated listeners, and a Next.js backend-for-frontend in front.

These two frames replace an earlier pair that showed the same interface empty: the November wipe took
the seed volumes with it, and the deck was published as an honest blank. On 2026-12-07 a synthetic
dataset was loaded so the panels can be seen doing their work — 48 sessions, 636 working sets,
400 300 kg, 0.60 m/s mean velocity, 3/3 sources live — and every panel that reads it is labelled
`DEMO LAB (SYNTHETIC)` on screen rather than presented as an athlete's record. The two panels that
are still empty, the pose-upload form and the voice transcript, need a file or a live socket; filling
them would have meant changing system state for a picture. The front-end still maps upstream failures
to 502/504 instead of rendering invented numbers.

---

## The stack in 51 seconds

![The whole capture as a looping teaser](media/teaser.webp)

That loop is the recording itself: 51 frames sampled evenly out of the 153, 900×509, 1.1 MB. It is
here because a `.webm` committed to a repository is not viewable on GitHub — the file is offered as
"View raw", and at that size GitHub refuses even the raw view, so the only way to watch it was to
download it. An animated WebP is an image to GitHub's renderer, so it plays in the page.

The full-length, full-resolution recording is
[`media/v2.webm`](media/v2.webm) — 51 s, VP9, 1418×802, no audio, 2.6 MB — and the page that streams
it in a real player is <https://deyan-peshev.vercel.app/showcase#video>.

SecOps dashboard → AI control plane overview → model catalog → NEXUS agents → MCP dashboard → the
sports deck, touring four sections of it. The motion is scrolling and live numbers; nothing in the
recording is a click that changes system state.

---

## How these frames were made safe to publish

Not a claim — a procedure, run on 2026-12-06 against the live dashboards, re-run on 2026-12-07 for
the sports frames, and re-run again the same day for the Doctor, AOS-Architect and Superstep frames.
The Triton pages and the two agent frames were captured a third time the same day, with a submitted
question and a finished run on screen. The two audit frames and the second Superstep frame were
captured on 2026-12-08 — the audit pair after the generator defect that made its subject unusable was
found and fixed, the Superstep one as a mid-run capture of the graph while it is still moving.

1. A throwaway headless Chrome (its own `--user-data-dir`, no personal profile) drives each
   interface over CDP at 1440×814 and the frame is published at 1200×679. The profile keeps its own
   storage, so each capture clears `localStorage` and reloads first — otherwise a single-page app
   resumes where the last session left it and every tab photographs the same view.
2. Before every capture, the host name and every Windows absolute path are replaced **in the DOM** —
   in text nodes and in attributes, because the host string also appeared in a `title` attribute.
   The walk covers descendant attributes, not just the root's; that gap was found by testing the
   scrubber against a marker I planted myself rather than against a page I hoped was clean. For the
   infrastructure panels the rule set also rewrites RFC 1918 addresses, MACs, bearer and basic
   credentials, corporate suffixes and tunnel hosts. A `MutationObserver` re-applies the rewrite
   where a dashboard polls the value back, and the wait before each shot is what catches the
   re-render in the sports deck. The replacement is rejected if it still matches the pattern it
   replaces, which is a loop I actually hit once.
3. The DOM is then scanned for the markers that matter on this machine, and only after that the
   screenshot is taken — so the number describes the pixels. The scan runs on a clone with `script`,
   `style`, `template`, `noscript`, `link` and `meta` removed, because the raw HTML carries inline
   source where a path written as an escaped string inside the app's own code matches the probe and
   reports a leak no viewer can ever see. An IPv4 count that includes `127.0.0.1` is not a
   disclosure either, so loopback and RFC 1918 are subtracted before a public address is claimed.
   Every probe counts globally: a non-global regex caps a match count at 1, which would turn forty
   leaks into a publishable one.
4. The probe is tested before it is trusted — a host name, a UNC path, a Windows path, a Unix home,
   an e-mail, two private addresses, a MAC, a bearer token, a corporate domain and a token prefix
   are written into the live page, and the scan must report them (measured 5 / 2 / 1 / 2 / 1 / 2 / 1
   / 1 / 1 / 1) before the rewrite and nothing after it. The token prefix is the one marker that is
   flagged rather than rewritten: hiding a credential in a screenshot is not the same as not putting
   one there. A gate that has never seen a positive is not a gate.

| Frame | host name | e-mail | WSL UNC | Unix home | token / tunnel | absolute paths |
|---|---|---|---|---|---|---|
| secops-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| secops-2 | 0 | 0 | 0 | 0 | 0 | 0 |
| ai-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| ai-2 | 0 | 0 | 0 | 0 | 0 | 0 |
| nexus-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| mcp-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| superstep-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| superstep-2 | 0 | 0 | 0 | 0 | 0 | 0 |
| aos-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| doctor-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| doctor-2 | 0 | 0 | 0 | 0 | 0 | 0 |
| sports-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| sports-2 | 0 | 0 | 0 | 0 | 0 | 0 |
| triton-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| triton-2 | 0 | 0 | 0 | 0 | 0 | 0 |
| audit-1 | 0 | 0 | 0 | 0 | 0 | 0 |
| audit-2 | 0 | 0 | 0 | 0 | 0 | 0 |

Two frames were rejected by this gate rather than published: an artifacts view where every row carried
a local test path, and an overview whose server list includes a trading system that is not mine to
exhibit. A third frame — the AI System Audit report dashboard — cleared the gate and was still thrown
away, because its four charts rendered at the canvas default with nothing drawn and a template fragment
sat above an empty table. That one was a real defect in the generator; it is described under
[Audit](#ai-system-enterprise-audit), and the two audit frames in the table above are the regenerated
output, not the discarded picture.

The audit frames are the one place where the raw and the visible columns differ by a lot: the page
embeds 2.3 MB of real module reports, so the raw scan counts 319 host-name hits, 192 Windows paths, 76
private addresses and 10 MAC addresses inside it. The visible column is 0 because the scan strips
`script`, `style`, `template`, `noscript`, `link` and `meta` before measuring — what a viewer can see is
what gets judged, and the scrubber rewrote 35 markers in the one report that was opened on camera.

One frame — the Doctor's Command Center — shows a system at rest on purpose, and two panels inside the
Sports frames, the pose-upload form and the voice-coach transcript, stay empty until a file or a live
socket arrives. The rest were produced for the capture: an inference answered on camera, a submitted
pipeline task, and four benchmark jobs run from the launch form.

## What this page does not claim

- No system here is open source, and none of them ran in production for an employer.
- The benchmark figures on the portfolio site come from recorded artifacts, not from an LLM judge.
- Test counts are as of the build the frame was taken from, and the frames and the numbers are from
  the same week on purpose.
