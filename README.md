# 🐋 Nio Orca — Offline AI Coding Agent & Specialist Pod Models

[![License: BSL 1.1](https://img.shields.io/badge/License-BSL%201.1-blue.svg)](LICENSE)
[![Engine: nio-xs](https://img.shields.io/badge/Engine-nio--xs-orange.svg)](https://github.com/nio-labs/nio-xs)
[![Models: v0.7.0](https://img.shields.io/badge/Models-v0.7.0-emerald.svg)](https://github.com/nio-labs/nio-xs-models/releases/tag/v0.7.0)
[![Privacy: 100% Offline](https://img.shields.io/badge/Privacy-100%25%20Offline-purple.svg)](#quick-start)

## 💡 Why Nio Orca?

> **Why pay $20/month for a cloud coding agent—or burn 16–32 GB of VRAM—when a local team of `0.5B`–`1.5B` AI coding models can write, test, and self-repair code faster than `7B`–`14B` monoliths on your laptop CPU?**

Most local AI coding models are either too large for everyday laptops or hallucinate broken code with no feedback loop. **Nio Orca** is a **100% offline AI coding agent and specialist model fleet** (`Lead + Action Pods + Dedicated Reasoners`) with built-in `--verify` compiler/test self-repair:
- **Sub-600 MB to 1.8 GB RAM** (`Orca Nano` / `Mini` / `Omni`) — runs 100% offline in native Rust ([`nio-xs`](https://github.com/nio-labs/nio-xs)).
- **Beats `Qwen2.5-Coder-7B INT4` (`84.15%`)** across **every** Orca tier — up to **`92.07%` HumanEval** (`Orca Omni`, ahead of `Claude 3.5 Sonnet` & `Qwen2.5-Coder-14B`).

---

## 📊 Ranked Benchmark Leaderboard (HumanEval `164` & MBPP `100`)

| Rank | Model / Fleet | Active Params | Pods & Total Size (`Q4_K_M`) | HumanEval (`164`) | MBPP (`100`) | Host RAM (`VmHWM`) | CPU Speed |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | `Qwen2.5-Coder-32B-Instruct` (`FP16`, Pass@1)* | `32.5B` | `1` pod (cloud/server) | `92.70%` | `90.2%` | — | — |
| **2** | **`Orca Omni`** (`orca-omni-0.5b-1.5b-26b`) | **`0.5B / 1.5B`** | **`26 pods / 26.0B`** (`~17.1 GB`: `Nano + Mini`) | **`92.07%`** (`151/164`) | **`89.0%`** (`89/100`) | **`~582–1,839 MB`** | **`8–20 w/s`** |
| **3** | `Claude 3.5 Sonnet` (Frontier, Pass@1)* | Frontier | Cloud API | `92.00%` | `91.0%` | — | — |
| **4** | **`Orca Pack (--all-pods)`** (`1.5B Lead + 12× 0.5B Pods`) | **`7.5B`** *(all 13 hot)* | **`13 pods / 7.5B`** (`~5.55 GB` active) | **`~90.85%`** *(est.)* | **`~82.0%`** *(est.)* | **`~5.55 GB`** | **`3–6 w/s`** |
| **5** | `Qwen2.5-Coder-14B-Instruct` (`FP16`, Pass@1)* | `14.7B` | `1` pod | `89.60%` | `87.2%` | — | — |
| **6** | **`Orca Pack`** (`1.5B Lead + 4× 0.5B Pods`, default `--top 4`) | **`3.5B`** *(top-4 + Lead)* | **`13 pods / 7.5B`** (`~5.55 GB` total; `~2.5 GB` active) | **`89.02%`** (`146/164`) | **`70.0%`** (`70/100`) | **`~2.5 GB`** | **`6–12 w/s`** |
| **7** | **`Orca Mini`** (`orca-mini-1.5b-19.5b`) | **`1.5B`** | **`13 pods / 19.5B`** (`~12.2 GB`, `941 MB/pod`) | **`86.59%`** (`142/164`) | **`87.0%`** (`87/100`) | **`~1,839 MB`** | **`8–10 w/s`** |
| **8** | **`Orca Nano`** (`orca-nano-0.5b-6.5b`) | **`0.5B`** | **`13 pods / 6.5B`** (`~4.9 GB`, `380 MB/pod`) | **`85.37%`** (`140/164`) | **`84.0%`** (`84/100`) | **`~582 MB`** | **`~20 w/s`** |
| **9** | Stock `Qwen2.5-Coder-7B` (`INT4`) | `7.0B` | `1` pod | `84.15%` (`138/164`) | `84.0%` (`84/100`) | — | — |
| **10** | **`Orca S`** (`135M` Lead + `0.5B` Pods, `nioxs orca-s`) | **`135M / 0.5B`** | **`135M + 13×0.5B`** (`~5.0 GB`) | **`72.56%`** (`119/164`) | **`74.0%`** (`74/100`) | **`~582 MB`** | **`~20 w/s`** |

### How We Benchmark (Methodology)
- **Datasets:** Full `openai/openai_humaneval` (`164` tasks) and `google-research-datasets/mbpp` (`sanitized`, `100` tasks), executed in isolated Python subprocesses with a `5s` per-task timeout.
- **Baselines:** `Qwen2.5-Coder-7B` (`INT4`) was evaluated in the same multi-round harness; \*published Pass@1 baselines (`Qwen2.5-Coder-14B/32B`, `Claude 3.5 Sonnet`) are from official technical reports.
- **Orca Protocol:** `Orca S` (`135M` Lead + `13× 0.5B` Nano Pods), `Orca Nano` (32-round `0.5B` FP16 hybrid), `Orca Mini` (16-round `1.5B` INT4 error-guided), `Orca Pack` (`4× 0.5B` Nano Pod notes + 16-round `1.5B` Lead synthesis/repair), and `Orca Omni` (`2` `0.5B` fast-pass rounds solving `56.71%` HE / `57.0%` MBPP, followed by `16` `1.5B` escalation/repair rounds on remaining failures) use the same error-guided + fresh-restart verification loop that runs in `nioxs` (`--verify`).

---

## ⚡ Quick Start

### 1. Install the Sovereign Engine (`nioxs`)
```bash
curl -fsSL https://raw.githubusercontent.com/nio-labs/nio-xs/main/install.sh | bash
```

### 2. Pull Your Preferred Tier (from GitHub Releases `v0.6.0`–`v0.7.0`)
```bash
# Ultra-light 135M edge fleet (13 pods aligned with Orca S, ~1.3 GB, ~333 MB RAM, 40+ w/s CPU)
nioxs pull orca-xs

# Hybrid 135M Lead + 0.5B Nano Pods (~5.0 GB, ~582 MB RAM, 72.56% HumanEval)
nioxs pull orca-s

# Ultralight laptop tier (~4.9 GB, ~582 MB RAM, ~20 w/s CPU)
nioxs pull orca-nano

# Single-tier 1.5B fleet (~12.2 GB, ~1,839 MB RAM, 8-10 w/s CPU)
nioxs pull orca-mini

# Hybrid fast-pass + heavy-escalation fleet (~17.1 GB, 92.07% HumanEval)
nioxs pull orca-omni

# Optional Wave 1 & Wave 2 Domain Bundles (0.5B / 1.5B Q4_K_M)
nioxs pull health-wellness
nioxs pull everyday-home
nioxs pull math
```

### 3. Run Locally (`--verify` is ON by default)
```bash
# Fast 0.5B vibe coding with automatic compile/test verification
nioxs orca-nano "Write a Python function fib(n) with assert fib(6) == 8"

# Hybrid 0.5B fast pass + 1.5B reasoner/repair escalation
nioxs orca-omni "Implement a lock-free ring buffer in Python with tests"

# Mixture-of-Agents Pack (top-4 or --all-pods 0.5B Nano Pods + 1.5B Lead synthesis)
nioxs orca-pack --retries 16 "Implement an LRU cache with O(1) get/put in Python"

# Hybrid 135M Lead + 0.5B Nano Pods (72.56% HumanEval / 74.0% MBPP)
nioxs orca-s "Write a Python function fib(n) with assert fib(6) == 8"

# Ultra-light 135M edge fleet (~333 MB active RAM, Web Scout + Guard)
nioxs orca-xs --retries 16 "Write a Python function fib(n)"
```

---

## 🧬 The Orca Pod Architecture (`v-µLM Pods`)

Each Orca tier organizes 13 specialized `Q4_K_M.gguf` pods around a single dynamic `pod_manifest.json` router:

1. **`1× Lead Pod`:** Fast default router & general coding responder.
2. **`6× Action-First Pods` (`pod_0`…`pod_5`):** Direct, zero-filler code synthesis matched by salient domain terms.
3. **`6× Dedicated Reasoner Pods` (`reasoner`, `architect`, `algo_reasoner`, `repair_reasoner`, `test_reasoner`, `security_reasoner`):** Concise `<think>` invariant analysis & error-guided repair when `--verify` catches a compile/runtime/assertion failure.

---

## 🍓 Edge & Hardware Support

Because `nio-xs` compiles natively for `x86_64` and `aarch64` (`ARM64`) with **`~582 MB` Host RAM** for `Orca Nano` (`380 MB/pod`), Orca runs completely offline across **Raspberry Pi 4 / Pi 5**, **CPU-only laptops & desktops** (Linux, macOS, Windows), and **workstations**.

---

## ⚡ Orca XS (`13× 135M Q4_K_M` — Edge & CLI Companion Fleet)

**Orca XS** aligns the `135M` (`30L`, `100.6 MiB/pod`, `~1.3 GB` total disk, `~333 MB` active RAM, `~40+ w/s` CPU) fleet with the 13-pod `Orca S` / `Nano` topology. It is intentionally designed as an **ultra-fast edge, CLI, and lightweight reasoning companion** — not a competitive algorithmic coding tier (use **`Orca S`** or **`Orca Nano`**+ for HumanEval/MBPP-grade coding).

### What Orca XS (`13× 135M`) Can Do vs. Cannot Do

| Category | ✅ Can Do (Recommended Use Cases) | ❌ Cannot Do (Use `Orca S` / `Nano` / `Mini` Instead) |
| :--- | :--- | :--- |
| **CLI, Git & Ops** | Fast Linux, Git, Docker, and shell one-liners, flags, and troubleshooting steps (`pod-4`) | Complex multi-service production debugging or large Terraform/Ansible orchestration |
| **Simple Scripts & Snippets** | Short single-function helpers, regex/JSON/SQL transforms, and boilerplate (`pod-0`–`pod-3`) | Multi-file software engineering or competitive HumanEval/MBPP algorithm synthesis |
| **Docs, Q&A & Explanations** | Plain-English technical summaries, READMEs, and quick Q&A (`pod-5`) | Deep multi-document synthesis or long-context (`> 2K` token) codebase analysis |
| **Structured Reasoning** | Concise `<think>` breakdowns for architecture trade-offs, security audits, test ideas, and algorithm invariants (`reasoner`, `architect`, `algo-reasoner`, `security-reasoner`, `test-reasoner`) | Reliable multi-round autonomous repair on hard algorithmic benchmarks (`Orca S`+) |
| **Speed & Footprint** | `~40+ w/s` on CPU laptops/ARM64 at `~333 MB` active RAM (`1` pod at a time + Web Scout / Guard) | High-accuracy coding benchmarks — `135M` capacity is the hard ceiling |

#### Sample Prompts
- `nioxs orca-xs "How do I squash my last 3 git commits safely?"` → routes to `pod-4` (fast Git/CLI guidance)
- `nioxs orca-xs --pod security-reasoner "Audit this SQL query for injection: cursor.execute(f'SELECT * FROM users WHERE id = {user_id}')"` → hazard audit + hardened fix
- `nioxs orca-xs "Summarize the difference between TCP and UDP in 4 bullets"` → routes to `pod-5` (crisp plain-English summary)

#### Real-World Use Cases
- **Low-RAM Laptops & ARM64 Edge Nodes:** Fast `~40+ w/s` CLI/Git/Docker assistant and `<think>` sanity-checker at `~333 MB` RAM.
- **Fast First-Pass Triage:** Instant security/architecture/test checklists before escalating heavy coding tasks to `Orca S` or `Orca Nano`.

---

## 🔬 Orca XXS (`15L Q4_K_M` — `< 80 MB` Peak RSS Edge Fleet)

For ultra-constrained devices (IoT boards, Raspberry Pi Zero, legacy hardware) where even `Orca XS` (`135M`) is too large, **Orca XXS (`15L Q4_K_M`)** prunes `SmolLM2-135M-Instruct` by 50% (`15` evenly spaced layers, `~81.6M` params, `63.78 MiB` per pod, `~386 MiB` total disk) and runs **1 pod at a time sequentially** in native Zig [`nioxxs`](https://github.com/nio-labs/nio-xs/blob/main/crates/xxs-zig/src/main.zig) (`70.7–78.9 MB` Peak RSS, `~1.0–2.5s` per pod call).

### 6-Pod Capability Fleet
| Role | Pod ID | Responsibility |
| :--- | :--- | :--- |
| **Router (1)** | `lead` | Fast intent classification (`< 1s`) across the 5 specialist pods, or direct reply for greetings/trivial prompts |
| **Reasoner (1)** | `reasoner` | 3–5 bullet plans, pros/cons, troubleshooting checklists, and small-decision breakdowns |
| **Action (4)** | `explain-docs` | Plain-English technical/concept explanations & crisp bullet summaries |
| | `writing-edit` | Grammar fixes, email/message drafting, rewriting & tone cleanup |
| | `ops-cli` | Quick shell, Git, Linux, Docker & operational commands/checklists |
| | `general` | Everyday concise Q&A, definitions & simple daily assistant tasks |

### What Orca XXS (`15L Q4_K_M`) Can Do vs. Cannot Do

| Category | ✅ Can Do (Recommended Use Cases) | ❌ Cannot Do (Use `Orca Nano` / `Mini` / `Omni` Instead) |
| :--- | :--- | :--- |
| **Small Decisions & Planning** | Manage small decisions with pros/cons lists, 3–5 bullet action plans, and troubleshooting checklists (`reasoner`) | Deep strategic planning, long multi-constraint optimization, or multi-step chain-of-thought math |
| **Simple Questions & Q&A** | Answer simple everyday questions, quick definitions, and basic factual lookups (`general`) | Up-to-date web facts, niche/obscure trivia, or guaranteed hallucination-free encyclopedic recall |
| **Explanations & Summaries** | Explain technical concepts in plain English and summarize short paragraphs into crisp bullets (`explain-docs`) | Long-document synthesis (multi-page PDFs/logs) — edge context is short (`max_length=320`) |
| **Writing & Editing** | Fix grammar/typos, clean up tone, rewrite short sentences, and draft concise emails/messages (`writing-edit`) | Long-form essays, creative fiction, or multi-page technical specifications |
| **CLI & Ops Commands** | Provide quick, standard Linux/Git/Docker one-liners and short operational checklists (`ops-cli`) | Complex bash/Ansible/Terraform orchestration or debugging multi-service production outages |
| **Coding & SQL** | *(Intentionally dropped in 15L)* — only trivial 1–2 line shell snippets via `ops-cli` | Python/Rust/TS/Go synthesis, HumanEval/MBPP coding tasks, multi-file refactors, or complex SQL queries |
| **Memory & Execution** | Sequential 1-pod-at-a-time execution in `nioxxs` (`< 80 MB` Peak RSS, `~386 MiB` total disk) | Simultaneous multi-pod loading (pushes RSS to `~130–155 MB`) |

#### Sample Prompts

**✅ Can Do (Good Fit for `nioxxs orca-xxs`)**
- `nioxxs orca-xxs "Should I use SQLite or PostgreSQL for a small single-node local app? Give pros and cons."` → routes to `reasoner` → `general` (small decision + pros/cons)
- `nioxxs orca-xxs "What is a reverse proxy in simple terms?"` → routes to `explain-docs` (plain-English concept explanation)
- `nioxxs orca-xxs "Fix grammar and make this polite: 'hey send me the report asap i need it today'"` → routes to `writing-edit` (tone & grammar cleanup)
- `nioxxs orca-xxs "How do I find all .log files larger than 50MB in /var/log?"` → routes to `ops-cli` (quick Linux command)

**❌ Cannot Do (Use `Orca Nano` / `Mini` / `Omni` Instead)**
- `"Write a lock-free ring buffer in Rust with unit tests"` → requires multi-file/systems code synthesis (`Orca Nano`+)
- `"Write a SQL query with 4 joins and a window function to rank monthly cohort retention"` → complex SQL is dropped in `15L` (`Orca Nano`+)
- `"Read this 20-page PDF log dump and find every memory leak across services"` → exceeds short edge context (`max_length=320`)
- `"What happened in today's stock market?"` → 100% offline with no live web access

#### Real-World Use Cases
- **Raspberry Pi Zero & `256–512 MB` IoT Boards:** Run an offline CLI helper for Linux/Git/Docker commands (`ops-cli`) and troubleshooting checklists (`reasoner`) without hitting OOM.
- **Air-Gapped / Travel Laptops:** Get instant everyday Q&A (`general`) and plain-English technical explanations (`explain-docs`) with zero internet and minimal CPU/battery draw.
- **Tiny Containers & Sidecars:** Embed a `< 80 MB` Peak RSS assistant (`~386 MiB` total disk) for small decision pros/cons (`reasoner`), grammar/tone cleanup (`writing-edit`), and drafting short status updates.
- **Legacy Low-RAM Machines:** Run fast `~1.0–2.5s` CPU inference on older hardware that cannot load `0.5B`–`1.5B` models.

---

## 📜 License

- **Nio Orca (`nio-orca`) & Model Weights (`nio-xs-models`):** Licensed under the [**Business Source License 1.1 (`BSL 1.1`)**](LICENSE).
- **Engine (`nio-xs`):** Licensed under the **MIT License**.
