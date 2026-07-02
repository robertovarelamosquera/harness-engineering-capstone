# Harness Engineering Capstone — Evidence & Reflection Brief

Capstone submission for **Claude AI Engineer: Harness Engineering** (Udacity, `cd15315`). This repo contains the evidence artifacts and completed reflection brief for the four reference systems studied in the course. Per the assignment, the reference implementations themselves are not reproduced here — only the run output, test logs, and analysis produced by standing each system up and running it.

## What's here

| Folder | System | Tests | Key artifact |
|---|---|---|---|
| [`system-1-claims-intake/`](system-1-claims-intake/) | Insurance Claims Intake Agent — `stop_reason`-driven agentic loop | 29/29 | `summary.md`, per-claim traces |
| [`system-2-retail-context/`](system-2-retail-context/) | Retail Support Context Strategy — long-conversation compression | 30/30 | `budget.json` (56.51% reduction), `eval.jsonl` / `eval_control.jsonl` |
| [`system-3-claude-code-config/`](system-3-claude-code-config/) | E-Commerce Team Claude Code Config — `CLAUDE.md` hierarchy, rules, command, forked skill | 35/35 | validator `OK`, `.claude/` structure |
| [`system-4-shift-monitor/`](system-4-shift-monitor/) | Multi-Shift Quality Monitoring — Layer 3 orchestration, tiered state | 33/33 | `hot_state.json` (714 bytes), fork demo |

[`reflection-brief.md`](reflection-brief.md) is the completed brief, every answer citing a specific artifact from the runs in this repo.

## Environment

- Windows 11, Python 3.14.6, one virtual environment per system (each system pins its own `anthropic` SDK version).
- Live API calls went through the Vocareum proxy (`ANTHROPIC_BASE_URL=https://claude.vocareum.com`) on `claude-haiku-4-5-20251001`, with one comparison run on `claude-sonnet-4-5-20250929` for System 1.
- Total API spend: ≈ $1.06 across Systems 1 and 2. System 3 needs no API key; System 4 ran fully offline via `--recorded-response`.

See the reflection brief's **Environment** section and **Part 3 — Honest assessment** for the two real issues hit along the way (an `httpx`/`anthropic` version incompatibility, and a model-behavior gap where Haiku asked a clarifying question as plain text instead of calling the designated tool).

## Attribution

The four systems evidenced here are reference implementations from the Udacity course **Claude AI Engineer: Harness Engineering** (`cd15315`), © Udacity, Inc., licensed CC BY-NC-ND 4.0. This repository contains only my own run output, test logs, and written analysis — not the course's reference source code.
