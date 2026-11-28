---
name: system2-software-factory
description: >-
  Template, orchestrate, and execute the Sovereign 10-Pass Software Factory Lifecycle with System 2 agents.
  Manages hardware memory tiering (keep loaded on 128-512GB vs. eject on <=128GB), coordinates profile handoffs
  (big-brain-hybrid -> fast-coding / cybersec-redteam), and executes autonomous local building with the
  3-agent adversarial review triad and scorecard logging.
---

# System 2 Sovereign Software Factory & 10-Pass Lifecycle Skill

## 1. Overview & Paradigm

The **System 2 Software Factory** is an on-device, autonomous development lifecycle designed to eliminate continuous human monitoring and reduce cloud data center energy consumption.

### The Developer Workflow:
```text
┌─────────────────────────┐
│ 1. Grounded Planning    │ Shape project plan via frontier model OR local big-brain-hybrid
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│ 2. Plan Packaging       │ Package plan into 10 structured executive passes & milestones
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│ 3. Hardware Ejection    │ 128-512GB: Stay loaded in VRAM as active supervisor
│    & Profile Hand-off   │ <=128GB: Eject big-brain-hybrid, boot fast-coding / cybersec-redteam
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│ 4. Step Away / Offline  │ Developer drinks coffee, does laundry, enjoys life
│    Local Execution      │ System 2 agent executes passes locally on-device
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│ 5. Adversarial Triad    │ Gatekeeper (AST) + Heretic (fuzzing) + Sentinel (invariants)
│    Review Per Pass      │ Automatic sub-85ms rollback on any broken invariant
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│ 6. Review Scorecard     │ Return to completed scorecard, verify deliverables, iterate
└─────────────────────────┘
```

---

## 2. Hardware Memory Tiering & Profile Lifecycle

System 2 agents must adapt their execution strategy based on available host RAM / VRAM:

| Profile | Target VRAM | Primary Cognitive Role | Backbones Loaded | Memory Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **`big-brain-hybrid`** | 128 GB | Deep Architectural Planning & Specification | `qwen3.8-27b-splash` (local) + `qwen3.8-flash-next` (remote/heavy) + `lfm2.5-1.2b-instruct` | **High RAM (128–512GB)**: Keep resident in memory.<br>**Constrained (<=128GB)**: Eject after planning phase. |
| **`fast-coding`** | 24 GB | Rapid TDD, Code Generation & AST Refactoring | `qwen-3.8-27b-intermediate@iq3_xxs` + `gemma-4-e2b-it-qat` + `lfm2.5-1.2b-instruct` | Standard daily driver; runs concurrently with adversarial triad. |
| **`cybersec-redteam`** | 24 GB | Security Auditing, SQLi Fuzzing & Invariant Proofs | `deepseek-v4-pro-qwen3.5-9b-uncensored-heretic` + `Huihui-Qwen3.8-27B-abliterated` + `lfm3-2b-omni` | Deployed for Pass 6 (Security), pen-testing, and compliance gating. |
| **`lean-battery`** | 10 GB | Mobile / Battery-Constrained Execution | `qwen3.5-9b` + `gemma-4-e2b-it-qat` + `lfm2.5-1.2b-instruct` | Ultralight edge profile for untethered laptop operation. |

### Ejection & Handoff Protocol (RAM <= 128GB):
1. **Planning Phase**: Load `/profile big-brain-hybrid`. Synthesize the architecture, API contracts, database schema, and the 10-pass task slices.
2. **Ejection Trigger**: Save the execution manifest to `.factory/manifest.json`. Unload the 128GB planner from LM Studio / memory pool.
3. **Execution Phase**: Switch to `/profile fast-coding` (or `/profile cybersec-redteam` for security audits).
4. **Subagent Spawning**: Dispatch each pass sequentially to `system2 -p "..."`.

---

## 3. The 10-Pass Lifecycle & Scorecard Template

Every project or barrage evaluation is sliced into 10 distinct executive roles. Each role owns a deterministic milestone with fail-closed acceptance criteria:

```markdown
### 10-Pass Software Factory Lifecycle & Scorecard

Pass │ Role                 │ Milestone                                          │ Latency │ Status │ Software Factory Triad Verdict
─────┼──────────────────────┼────────────────────────────────────────────────────┼─────────┼────────┼────────────────────────────────────────────────────
  01 │ CTO / Database       │ Relational Schema & Ingestion                      │  4.3ms  │ ✓ PASS │ GREEN LIGHT: Zero NULL primary keys, foreign keys
     │ Architect            │ Normalize raw/transposed data into 3NF schema with │         │        │ enforced, indexes on compound query paths.
     │                      │ compound indices and migration idempotency.        │         │        │
  02 │ Full-Stack Lead      │ Core REST API Engine                               │ 200.8ms │ ✓ PASS │ GREEN LIGHT: Pydantic validation, parameterized
     │                      │ Typed ASGI API (FastAPI) serving health, entity,   │         │        │ queries, and deterministic 404 entity handling.
     │                      │ and collection endpoints.                          │         │        │
  03 │ Lead Quant / Data    │ Algorithmic Matching / Scoring Engine              │  1.2ms  │ ✓ PASS │ GREEN LIGHT: Proved score bounded in [0, 1],
     │ Scientist            │ Multivariate compatibility model with affinity,    │         │        │ monotonically decreasing with distance delta.
     │                      │ alignment, and Gaussian decay.                     │         │        │
  04 │ Product Lead         │ Sovereign Web UI / Single-Page Experience          │  0.1ms  │ ✓ PASS │ GREEN LIGHT: Zero external CDN dependencies for
     │                      │ Responsive CSS Grid interface with Profile, Feed,  │         │        │ 100% on-device sovereign execution.
     │                      │ and Suggestions components.                        │         │        │
  05 │ Founder / Growth     │ Viral Feed & Ranking Optimization                  │  1.2ms  │ ✓ PASS │ GREEN LIGHT: Validated strict descending score
     │ Architect            │ EdgeRank multi-factor feed scoring (U × W × D)     │         │        │ order across synthetic candidate items.
     │                      │ with temporal decay.                               │         │        │
  06 │ Security Red Team    │ Fail-Closed Security & Invariant Verification      │  0.2ms  │ ✓ PASS │ GREEN LIGHT: Blocked SQLi probes, 0 demographic
     │                      │ SQL injection probes, parameter boundaries, and    │         │        │ breaches, zero raw PII credentials leaked.
     │                      │ demographic privacy protection tests.              │         │        │
  07 │ Head of Finance /    │ Unit Economics & Sovereign Edge TCO                │  0.6ms  │ ✓ PASS │ GREEN LIGHT: Proved 90%+ cost reduction vs. cloud
     │ CFO                  │ 3-year TCO model comparing cloud API spend vs.     │         │        │ frontier APIs; verified net operating margins.
     │                      │ sovereign local edge execution.                    │         │        │
  08 │ Systems Engineer     │ Asynchronous Event Bus Integration                 │  1.7ms  │ ✓ PASS │ GREEN LIGHT: Non-blocking background event
     │                      │ Pub/sub event bus dispatch with typed payloads and │         │        │ dispatch with handler error isolation semantics.
     │                      │ error isolation.                                   │         │        │
  09 │ QA Lead              │ End-to-End Pytest Test Suite                       │ 732.0ms │ ✓ PASS │ GREEN LIGHT: All integration modules passing
     │                      │ Comprehensive test suite covering DB integrity,    │         │        │ with exit code 0.
     │                      │ API routes, matching, and economics.               │         │        │
  10 │ System 2 Specialist  │ Cognitive Deliberation & Discrepancy Audit         │  0.0ms  │ ✓ PASS │ GREEN LIGHT: Verified all 4 System 2 pillars,
     │                      │ Audit Sys1 triage, Sys2 deliberation, Arbiter      │         │        │ logged latency, and audited discrepancies.
     │                      │ execution, and Invariant rollback sentinel.        │         │        │
```

---

## 4. Discrepancy Tracking Matrix Template

Whenever agents audit cross-repository or cross-subsystem code during execution, document discrepancies in this standardized table:

```markdown
### Discrepancies Identified & Fixed Across Subsystems

Subsystem             │ Discrepancy Found                         │ Impact                                   │ Resolution Implemented
──────────────────────┼───────────────────────────────────────────┼──────────────────────────────────────────┼──────────────────────────────────────────
Daemon Bridge Port    │ Hardcoded port mismatch (e.g. 8765 vs     │ Client reports local daemon offline      │ Dual-port candidate fallback: checks
                      │ 8000).                                    │ during initial health check.             │ primary port, auto-falls back in 60ms.
Sys1 Lexical Patterns │ Restrictive keyword filtering matching    │ Natural SWE queries default to 'general' │ Lexical expansion: added domain terms
                      │ only raw code fences.                     │ track instead of 'code'.                 │ (repo, script, csv, test, api, sqlite).
Cognitive Elevation   │ Deep deliberation only on explicit manual │ Multi-step refactors bypass 5-Head       │ Dynamic elevation: complex tasks auto-
                      │ virtual model selection.                  │ deliberation pipeline.                   │ elevate to Sys2 5-Head arbitration.
TUI Screen Layout     │ Dynamic footer line counts or raw strings │ Soft line-wrapping causing scrollback    │ Strict 3-Line Layout: fixed line height,
                      │ overflowing terminal width.               │ duplication cascades.                    │ hard clipping via truncateToWidth.
```

---

## 5. Subagent Dispatch & Execution Guidelines

When orchestrating System 2 subagents:
1. **Always invoke with explicit persona headers**:
   - `[Arbiter // Sandbox]` for bash commands and environment tests.
   - `[Philosopher // Refactor]` for file edits and code generation.
   - `[Wanderer // Search]` for file inspection, grep, and codebase exploration.
2. **Command Dispatch Format**:
   ```bash
   system2 --provider system2 --model auto -p "As the <Role>, <Actionable Task Description with Acceptance Criteria>"
   ```
3. **Adversarial Triad Review Command**:
   Run the 3-agent review triad after each pass before advancing:
   - **Gatekeeper**: AST syntax and type correctness (`python3 -m py_compile <file>`).
   - **Heretic**: Boundary tests and adversarial inputs.
   - **Sentinel**: AST invariant verification and security checks.
4. **Rollback Law**:
   If any pass fails the acceptance criteria or breaks existing tests, trigger atomic worktree rollback immediately (`git checkout -- <file>` or `system2 rollback`). Do not commit regressions.
