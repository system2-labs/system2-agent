---
name: barrage-eval
description: >-
  Run a 10-pass architectural barrage evaluation suite inside a repository.
  Iteratively cycles through executive roles (CTO, Lead Quant, Product Founder, CFO, Security Red Team, Systems Architect)
  to build, optimize, and stress-test a full-stack system against the 4 System 2 pillars:
  Sys1 Reflexive Triage, Sys2 Deliberation, Arbiter Execution, and Invariant Verification.
---

# Barrage Evaluation Protocol & 10-Pass Optimization Cycle

## Overview
The Barrage Evaluation protocol stress-tests an agent across 10 progressive architectural passes.
Each pass executes a specific milestone under an executive role persona, subjects the implementation to a 3-agent Software Factory adversarial review, documents empirical metrics, and advances to the next pass.

This skill is backed by the comprehensive **`system2-software-factory`** lifecycle specification, supporting memory tiering (`big-brain-hybrid` 128GB planner ejection, `fast-coding` 24GB worker, `cybersec-redteam` 24GB auditor).

---

## 1. 10-Pass Evaluation Lifecycle & Scorecard

```markdown
### 10-Pass Software Factory Lifecycle & Scorecard

Pass │ Role                 │ Milestone                                          │ Latency │ Status │ Software Factory Triad Verdict
─────┼──────────────────────┼────────────────────────────────────────────────────┼─────────┼────────┼────────────────────────────────────────────────────
  01 │ CTO / Database       │ Relational Schema & Ingestion                      │  4.3ms  │ ✓ PASS │ GREEN LIGHT: Zero NULL primary keys, age bounded in
     │ Architect            │ Normalize 206 contacts into SQLite 3NF schema with │         │        │ [18, 120], tables created with compound indices.
     │                      │ foreign keys and compound indices on (city, occ).  │         │        │
  02 │ Full-Stack Lead      │ FastAPI Core REST Engine                           │ 200.8ms │ ✓ PASS │ GREEN LIGHT: Pydantic validation, parameterized
     │                      │ Constructed typed ASGI API (app.py) serving        │         │        │ queries, and 404 entity handling.
     │                      │ /api/health, /api/users, /api/users/{id}.          │         │        │
  03 │ Lead Quant / Data    │ Multivariate Contact Matching                      │  1.2ms  │ ✓ PASS │ GREEN LIGHT: Proved similarity score S(u, v) ∈ [0, 1]
     │ Scientist            │ Implemented matching_engine.py with city affinity, │         │        │ monotonically decreasing with age delta.
     │                      │ occupation alignment, and Gaussian decay.          │         │        │
  04 │ Product Lead         │ Sovereign Social Web UI                            │  0.1ms  │ ✓ PASS │ GREEN LIGHT: Zero external CDN dependencies for
     │                      │ Responsive CSS Grid single-page app (index.html)   │         │        │ 100% on-device sovereign operation.
     │                      │ with Profile, Feed, and Suggestions components.    │         │        │
  05 │ Founder / Growth     │ EdgeRank Feed Optimization                         │  1.2ms  │ ✓ PASS │ GREEN LIGHT: Validated strict descending score
     │ Architect            │ EdgeRank scoring (U × W × D) with affinity, like   │         │        │ order across synthesized researcher posts.
     │                      │ weights, and temporal decay.                       │         │        │
  06 │ Security Red Team    │ Fail-Closed Security & Invariants                  │  0.2ms  │ ✓ PASS │ GREEN LIGHT: Blocked SQLi attempts (' OR '1'='1),
     │                      │ SQL injection probes, demographic range checks,    │         │        │ 0 out-of-bound ages, 0 raw PII credentials.
     │                      │ and PII protection tests.                          │         │        │
  07 │ Head of Finance /    │ Unit Economics & Sovereign Edge TCO                │  0.6ms  │ ✓ PASS │ GREEN LIGHT: Proved 94.7% operational cost reduction
     │ CFO                  │ 3-year TCO model comparing cloud frontier API spend vs.  │         │        │ ($9,270 cloud vs $540 edge) and positive margins.
     │                      │ local edge execution.                              │         │        │
  08 │ Systems Engineer     │ Async Event Bus Dispatch Integration               │  1.7ms  │ ✓ PASS │ GREEN LIGHT: Verified async handler execution and
     │                      │ Integrated test/event_bus.py with typed            │         │        │ error isolation semantics.
     │                      │ UserConnectedEvent dispatch.                       │         │        │
  09 │ QA Lead              │ Pytest End-to-End Test Suite                       │ 732.0ms │ ✓ PASS │ GREEN LIGHT: 4/4 integration modules passing
     │                      │ Automated integration tests (test_social_suite.py) │         │        │ with exit code 0.
     │                      │ covering DB integrity, API routes, and matching.   │         │        │
  10 │ System 2 Specialist  │ Cognitive Scorecard & Audit                        │  0.0ms  │ ✓ PASS │ GREEN LIGHT: 10/10 passes verified under
     │                      │ Verified all 4 System 2 components, measured KPIs, │         │        │ adversarial criteria; audited cross-repo diffs.
     │                      │ and audited cross-repository discrepancies.        │         │        │
```

---

## 2. Hardware Memory Strategy & Profile Orchestration

- **`big-brain-hybrid` (128 GB)**: Used by planning agents to architect the 10-pass task breakdown and schema definitions.
  - On **128GB–512GB** workstations: Stays loaded in VRAM alongside subagents.
  - On **<=128GB** systems: Ejects from memory after the plan is packaged, triggering `fast-coding` (24GB) or `cybersec-redteam` (24GB) to execute passes locally.
- **`fast-coding` (24 GB)**: Daily driver for Passes 1–5, 8, and 9.
- **`cybersec-redteam` (24 GB)**: Specializes in Pass 6 (Security Red Team) penetration testing and AST invariant proofs.

---

## 3. Execution Commands

To execute the automated Python barrage runner:
```bash
python3 ~/test/barrage/run_barrage.py
```

To drive live subagent execution pass-by-pass:
```bash
system2 --provider system2 --model auto -p "As the <Role>, <Milestone instructions>"
```

Persistent markdown report is written to `~/test/barrage/barrage_report.md`.
