# Reflection Brief — Harness Engineering Capstone

**Name:** Roberto Mosquera
**Date:** 2026-07-02

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

**Environment**

- Model(s): `claude-haiku-4-5-20251001` (System 1 and System 2 default, via Vocareum proxy `ANTHROPIC_BASE_URL=https://claude.vocareum.com`); `claude-sonnet-4-5-20250929` used for a comparison run on System 1; System 3 needs no API; System 4 run fully offline via `--recorded-response`.
- OS / Python: Windows 11, Python 3.14.6 (course requires 3.11+; separate `.venv` per system per the pinned-dependency guidance).
- Approx. API spend: ≈ $1.06 total — System 1: primary evidence run `runs/20260702_210048` cost $0.1376 (`system-1-claims-intake/summary.md`), plus three earlier/later `--all` retries and one `--model claude-sonnet-4-5-20250929` comparison run while diagnosing the "incomplete" outcomes, ≈ $0.85 combined; System 2 run `runs/20260702-211449` ≈ $0.21 (39,209 case-facts input tokens + 23,829 compression input tokens + 134,890 eval input tokens, at Haiku's $1/$5 per MTok, per `system-2-retail-context/budget.json` and `eval.jsonl`); System 4 $0 (offline via `--recorded-response`); System 3 $0 (no API).

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → `system-1-claims-intake/trace_claim_04_neighbor_injury_routed.jsonl` (run `20260702_210048`) shows `"turn": 1, "stop_reason": "tool_use"` → `"turn": 2, "stop_reason": "tool_use"` → `"turn": 3, "stop_reason": "tool_use"` → `"turn": 4, "stop_reason": "end_turn"`. The decision lives in `claims_intake/loop.py`, function `run()` (lines ~68-129): the `while True:` loop calls `client.messages.create(...)`, and the only branch that matters is `if response.stop_reason == "end_turn": ... return FinalState(...)` vs `if response.stop_reason == "tool_use": ... continue`. Any other `stop_reason` raises `UnexpectedStopReason` — there is no turn-count cap and no text inspection, just the API's own `stop_reason` field.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → `test_no_string_membership_against_text_in_loop` (in `tests/test_antipatterns.py`) checks that control flow never does string matching against the assistant's text content. My own run shows exactly why: in `system-1-claims-intake/trace_claim_01_incomplete_anti_pattern.jsonl`, claim `claim_01_kitchen_fire` ends at turn 2 with `stop_reason: "end_turn"` after the model asked a clarifying question ("could you give me a rough estimate of the damage?") as **plain text** instead of calling `request_clarification`. If the loop used string-membership (e.g. `if "?" in text: keep_going()`) to paper over this, it would have silently masked a real defect — the model skipping the designated tool — behind text-sniffing heuristics that break on the next phrasing variation. Because the loop only obeys `stop_reason`, the harness correctly reports `outcome=incomplete` (`system-1-claims-intake/summary.md`) instead of pretending the claim resolved.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → `route_to_adjuster` and `escalate_to_human` (`claims_intake/tools.py`) both take a claim that's already been classified and decide its final disposition, so a weak schema could let the model conflate them. Their descriptions instead encode a hard threshold: `route_to_adjuster` — "Call this exactly once when classification confidence is at least 0.6 and severity has been assessed"; `escalate_to_human` — "Call this ... when classification confidence is below 0.6 even after clarification, or when the claim cannot be routed safely." Confidence 0.6 is the disambiguating line, not vibes. My own run exercised both paths correctly: `system-1-claims-intake/summary.md` shows `claim_04_neighbor_injury` and `claim_05_auto_collision` as `routed`, and `claim_06_low_confidence_escalation` as `escalated` — the model picked the branch the description's threshold specified. On the structured-error side, `claims_intake/tools.py`'s `_err()` helper returns `{"is_error": true, "error_category": ..., "is_retryable": ..., "message": ...}` instead of a bare string; a generic error string only tells the model *that* something failed, but the `is_retryable` flag lets it decide programmatically whether to retry the same tool call or change strategy (e.g. escalate instead) — exactly the "do not retry blindly" instruction in `SYSTEM_PROMPT`.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → `claim_07_tree_falls_on_car` in `system-1-claims-intake/summary.md` took 6 turns, 1 clarification, and cost **$0.0271** (22,026 input / 1,016 output tokens). The README's sample run doesn't publish a per-claim number this granular, but it does document 8 claims completing cleanly for ~$0.12 total; my run of the same 8 fixtures cost $0.1376 total and only 5 of 8 claims reached a terminal outcome (`system-1-claims-intake/summary.md`: `claim_01`, `claim_02`, `claim_03` are `incomplete`). The difference is model behavior, not harness behavior: on `claude-haiku-4-5-20251001`, roughly half the fixtures had the model ask a clarifying question in plain text (see Q2) instead of calling `request_clarification`, so those claims never called a terminal tool and cost less (no turns 3+) while silently failing to resolve — a smaller, weaker model spending less doesn't mean it did the job.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → `system-2-retail-context/budget.json`: baseline **38,708** tokens → assembled **16,835** tokens, a **56.51%** reduction (comfortably past the ≥50% bar). The `active` section dominates at 15,789 of 16,835 tokens (~93.8%) — `case_facts` is 204, `resolved_refund` is 414, `resolved_subscription` is 446. The active segment is the still-open payment-method issue the customer is mid-conversation about; `test_active_segment_byte_exact` in the test suite enforces that it's kept byte-exact rather than summarized, because the model may need to quote or act on details (the exact AVS_MISMATCH failure code, the exact last-4 of the new card) that a lossy summary could corrupt or drop.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → The rule is *resolved issues get compressed, the active issue does not*. `system-2-retail-context/budget.json`'s `compression_api` shows the two resolved segments went from 12,344→414 tokens (refund, ~30x) and 11,485→446 tokens (subscription, ~26x) via an LLM summarization call each — a lossy, one-way transform acceptable because those issues are closed and won't be quoted verbatim again. The `active` segment stays at its full 15,789 tokens, untouched, because it's the live thread the conversation is still operating on. `case_facts` (204 tokens) is a third category: not a compression of turns at all, but a durable, structured extraction (order IDs, refund amounts, status tokens) maintained across the whole conversation.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → In `system-2-retail-context/eval.jsonl`, all 6 questions pass, including **Q6** ("What is the structured status of the payment-method update issue... use the exact status token"), answered `"in_progress"`. In `system-2-retail-context/eval_control.jsonl` — the same context with the `case_facts` block stripped — **Q6 fails** (`"passed": false`), with the model answering `"# Unknown ... does not include a structured case record with an explicit status token"`. Q1 happened to still pass in the control because the refund amount also appears in the `resolved_refund` prose. Q6 regressing proves the `case_facts` block is load-bearing for exactly the kind of fact prose narrative doesn't reliably carry: precise, structured tokens rather than free text — the entire reason to maintain a separate facts block instead of relying on the transcript alone.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → `.claude/rules/tests.md` (`system-3-claude-code-config/key_config_snippets.txt`) has:
   ```
   ---
   description: Conventions for test files (co-located *.test.ts and *.test.tsx)
   paths:
     - "**/*.test.tsx"
     - "**/*.test.ts"
   ---
   ```
   Test files are co-located next to the components/pages/API handlers they test (`Foo.tsx` next to `Foo.test.tsx`, per `CLAUDE.md`'s "Repository layout"), so they're scattered across `src/components/`, `src/pages/`, and `src/api/` — there is no single directory a directory-scoped `CLAUDE.md` could sit in that would cover all of them. A glob-matched rule activates wherever a matching file is being edited, regardless of directory, and per `system-3-claude-code-config/key_config_snippets.txt`'s `tests.md` frontmatter it explicitly layers on top of the React or API rule rather than replacing it — a directory-level file can't express "apply this in addition to whatever else matches."

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → From `.claude/skills/deploy-check/SKILL.md` (`system-3-claude-code-config/key_config_snippets.txt`):
   ```
   context: fork
   allowed-tools:
     - Read
     - Grep
     - Glob
     - Bash(git status:*)
     - Bash(git diff:*)
     - Bash(git log:*)
     - Bash(git rev-parse:*)
     - Bash(git ls-files:*)
     - Bash(gh pr view:*)
     - Bash(gh pr checks:*)
   ```
   `context: fork` runs `/deploy-check` in an isolated sub-agent context and reports one pass/fail summary back — per `CLAUDE.md`'s "Team workflows" section, this is explicitly "to keep its output out of your main session." The `allowed-tools` list is read-only: no `Write`, `Edit`, or unscoped `Bash` — every `Bash(...)` entry is a specific, non-mutating git/gh subcommand. Running forked buys isolation (a noisy, multi-file pre-deployment scan doesn't pollute the main session's context or consume its token budget) plus a hard safety boundary (the read-only allowlist means the check literally cannot mutate the repo it's validating). Without forking, a verbose scan bloats the main conversation; without the read-only allowlist, a "check" skill could accidentally (or be prompt-injected into) making a destructive change while "just checking."

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → `python -m ecommerce_team_config .` printed `OK` with exit 0 (`system-3-claude-code-config/validator_output.txt`), confirming the config hierarchy conforms to spec. The hierarchy itself is documented in `CLAUDE.md`'s "Scope: what belongs here vs. elsewhere" table: **project-level** is `./CLAUDE.md`, `.claude/standards/`, `.claude/rules/` — "lives in git, shared with the whole team" — e.g. `.claude/rules/tests.md`, versioned in this repo and loaded for every teammate. **User-level** is `~/.claude/CLAUDE.md`, `~/.claude/commands/`, `~/.claude/skills/` — "not shared via version control... stay on your laptop" — e.g. a personal `/morning` summary command the `CLAUDE.md` text uses as its example of something that belongs at user scope, not project scope.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → `system-4-shift-monitor/shift_run_notes.txt`: the warm tier holds **40** total defects (seeded from `fixtures/defects.json`), and the shift run (`--since 2026-04-25T00:00:00Z --shift C`) returned only **3** new defects. The query is `WarmStore.defects_since()` in `shift_monitor/warm.py`, backed by `CREATE INDEX IF NOT EXISTS idx_defects_shift_ts ON defects(shift, ts)` (and a plain `idx_defects_ts`). Per `tests/test_us02_invocation_pipeline.py::test_gather_new_defects_is_pure_passthrough_to_sql` and `::test_gather_new_defects_has_no_python_side_filtering`, the filtering happens entirely in SQL via the index, not in a Python loop over all 40 rows. The model never sees the full history because the prompt is built from the 3-row SQL result — pushing the O(n) scan into an indexed database query keeps both the token cost and the state the model reasons over small and bounded, regardless of how large the warm tier grows over months of shifts.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → `shift_monitor/recovery.py` defines `STALE_RESUME_THRESHOLD_MINUTES = 30`; `decide()` resumes iff `now - last_step.ts <= timedelta(minutes=30)`, otherwise it starts fresh. The test suite pins this exactly: `tests/test_us03_crash_recovery.py::test_recovery_decide_truth_table` parametrizes 30 minutes as `resume` and 31 minutes as `fresh`. A fresh start with an injected summary is more reliable past that window because the world has likely moved on — new defects may have landed in the warm tier, the crashed process's half-finished reasoning may reference stale state, and blindly resuming a manifest that's over half an hour old risks the model continuing from an outdated premise rather than re-grounding itself in current data. A short-staleness resume (under 30 minutes) is cheap and safe to continue; a long gap is cheaper and safer to just restart with a summary of what's known so far.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → `system-4-shift-monitor/hot_state.json` is **714 bytes** (`shift_run_notes.txt`), well under the ~5 KB budget, and `tests/test_us01_tiered_state.py::test_hotstate_roundtrip_and_size_budget` / `::test_hotstate_rejects_more_than_20_hashes` enforce that bound in code, not just convention. This matters because the system is designed to run once per 8-hour shift *indefinitely* — every shift's invocation re-reads and re-sends `hot_state.json` as part of the prompt. If hot state were allowed to grow unbounded (e.g. accumulating every defect hash ever seen instead of capping at 20 recent ones), token cost and latency would creep upward shift after shift with no natural ceiling; a hard byte/count budget keeps the system's per-invocation cost flat regardless of how many months or years it's been running.

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: `system-1-claims-intake/trace_claim_06_escalated.jsonl` — every `tool_calls` entry and every `stop_reason` in that file is the model's own decision (which tool to call, what arguments, when to stop); the harness never chooses on the model's behalf.
    → Harness: `claims_intake/loop.py` — the `while True:` / `stop_reason` dispatch, the `Budget` safety net, and the `Tracer` are all deterministic code that runs the same way regardless of what the model says; it's the harness that decided `claim_01` was `incomplete` because `session.terminal_called` was `False`, not the model.
    → Orchestration: `system-4-shift-monitor/shift_run_notes.txt` plus `data/warm.sqlite` — the shift-by-shift invocation pipeline, the `defects_since()` SQL pre-filter, and `data/hot_state.json`'s 714-byte tiered state are Layer 3: coordinating *when* and *with what state* a session runs, above the single-conversation harness in System 1.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → Code-guaranteed: `system-4-shift-monitor/hot_state.json` staying at 714 bytes is enforced by `HotState`'s size check in `shift_monitor/state.py` (verified by `test_hotstate_roundtrip_and_size_budget`), not by asking the model nicely to keep state small. Prompt-guided: `claims_intake/system_prompt.py`'s severity buckets ("low — under $2,000 AND no injuries... high — above $25,000, OR a totaled vehicle...") are guidance the model applies via judgment, not a code-level validator — and my own run shows this is genuinely soft: `system-1-claims-intake/summary.md` has claims resolving to `low`, `medium`, and `high` severities that the harness never independently checks. Code guarantees are right when a violation is unacceptable regardless of model behavior (state bloat, unauthorized writes, skipping a terminal step) — put a test or a schema on it. Prompt guidance is right when the judgment genuinely requires the model's reasoning over ambiguous, natural-language input (is this injury "minor" or "serious"?) that no fixed rule can fully specify.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → Both systems refuse to hand the model everything they know, but on different axes. System 2 manages context **within one long conversation**: `system-2-retail-context/budget.json` shows a 38,708-token transcript compressed to 16,835 tokens (56.51% reduction) by summarizing resolved issues while keeping the active one byte-exact — the mechanism is LLM-driven compression of conversation history. System 4 manages context **across sessions that never share a conversation at all** — each shift is a fresh invocation (`shift_monitor` pipeline) — so there's no transcript to compress; instead `system-4-shift-monitor/shift_run_notes.txt` shows the mechanism is a SQL pre-filter (3 of 40 warm-tier defects) plus a 714-byte `hot_state.json` carried forward as durable state. Same principle — never let the model's input scale with total history — different mechanism: summarize-and-trim inside a session vs. query-and-carry-small-state across independent sessions.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → `system-4-shift-monitor/pytest_output.txt` includes `test_recovery_decide_truth_table[31-False-fresh]` and `[1-True-fresh]` — parametrized cases that exercise crash-mid-write and just-past-the-30-minute-threshold scenarios. A single successful shift run (mine included, per `shift_run_notes.txt`) never crashes mid-write and never sits idle for 31+ minutes, so it can't demonstrate that recovery correctly chooses `fresh` over `resume` in those cases. This matters before shipping because crash recovery is precisely the code path that only executes during an incident — if it's wrong, you find out at the worst possible time, with no earlier "run" to have caught it. The truth-table test is the only thing standing between "the resume logic looks right" and "the resume logic is right."

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → System 1 (Claims Intake). Its blast radius is bounded by its own tool surface: `claims_intake/tools.py` has no tool that sends an email, charges money, or contacts a customer — the worst a misbehaving run can do is write a claim to the wrong queue file (`system-1-claims-intake/queues/*.jsonl`) or produce a bad `escalations.jsonl` entry, both inert JSONL files a human adjuster reviews before acting. The two enforcement points are the terminal-tool contract (`session.terminal_called`, `claims_intake/session.py`) — a claim that never reaches a terminal tool is reported `incomplete`, never silently miscategorized, exactly what I observed with `claim_01`/`claim_02`/`claim_03` in `system-1-claims-intake/summary.md` — and the `Budget` object (`claims_intake/budget.py`), which raises `BudgetExceeded` on runaway token/wall-clock spend rather than looping forever. The kill switch is simply not calling `python -m claims_intake.run` again; there's no persistent process, no state that outlives one fixture's run, and the queue files are advisory output, not an executed action.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → Two things, at different layers. Environment: System 1's first live run failed immediately with `TypeError: Client.__init__() got an unexpected keyword argument 'proxies'` — `anthropic==0.39.0` (pinned in `pyproject.toml`) doesn't pin its `httpx` dependency tightly enough, so `pip` resolved `httpx==0.28.1`, which removed the `proxies` kwarg the old SDK's `SyncHttpxClientWrapper` still passes. Fix: `pip install "httpx<0.28"` inside that system's venv (I used 0.27.2) without touching the reference solution code, then the run succeeded. Application-level: as documented in Q2/Q4, roughly half of System 1's fixtures came back `incomplete` on `claude-haiku-4-5-20251001` because the model asked a clarifying question as plain text instead of calling `request_clarification` — verified by inspecting the raw turn-2 response directly (not just the trace, which only logs `tool_calls`) and confirming the same fixtures failed identically across 4 separate runs, and again on `claude-sonnet-4-5-20250929`, ruling out one-off sampling noise.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → I'd add a third `outcome` bucket — something like `blocked_awaiting_clarification` distinct from both `routed`/`escalated` and the current catch-all `incomplete` — that fires specifically when the loop ends on `end_turn` with zero tool calls in the final turn and no terminal tool was ever called. Right now `system-1-claims-intake/summary.md` reports `claim_01`, `claim_02`, and `claim_03` all as flat `incomplete`, which is true but conflates two very different failures: "the model tried to ask a real question but used the wrong channel" (my `claim_01` finding, Q2) versus a genuine crash or budget exhaustion. `session.py`'s `terminal_called` already has the information needed to distinguish "ended via `end_turn` with no tool calls at all" from other incomplete paths — surfacing that distinction in the outcome column would let an operator immediately see, without reading every trace, that the fix needed is prompt/tool-design (nudge the model to always use `request_clarification`) rather than an infra problem.
