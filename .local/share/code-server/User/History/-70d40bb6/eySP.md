# Reflection Brief — Harness Engineering Capstone

**Name:** Gaurav
**Date:** 02/12/2026

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

**Environment**

- Model(s):
- OS / Python: Linux, Python 3.13.18
- Approx. API spend:

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → The continue-vs-stop decision is implemented in `claims_intake/loop.py` in the `run()` function. That function checks the model response after each turn and reads `stop_reason` to decide what happens next. When the stop reason is `tool_use`, the loop executes the requested tool call(s) and continues to another turn. When the stop reason becomes `end_turn`, the loop stops and returns the final result instead of continuing unnecessarily.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → One anti-pattern this loop avoids is using a fixed integer iteration cap as the real control mechanism. My trace evidence shows that the model may need several tool-driven turns before it has enough information to finish. For example, in the submitted auto-collision trace, the loop continues on `tool_use` for turns 1 through 3 and only terminates on `end_turn` at turn 4. If the system relied mainly on a hard turn limit, it could stop before the needed policy lookup and fact-recording work was complete, which would make the routing or escalation decision less reliable.


3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → My run shows the agent handled multiple claims with different outcomes in the same batch, including routed and escalated outcomes, for example `claim_02_stolen_bike → outcome=routed` and `claim_06_low_confidence_escalation → outcome=escalated` in `runs/20261202_125910/summary.md`. That suggests the tool layer gave the loop enough structure to recover or branch instead of collapsing on the first mismatch. To answer this well, I still need to inspect the tool definitions and one trace so I can point to two overlapping tools and explain how a structured tool error supported recovery better than a plain string error would.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → In `runs/20261202_125910/summary.md`, `claim_01_kitchen_fire` finished in `2` turns with `est=$0.0085`, while `claim_07_tree_falls_on_car` took `5` turns with `est=$0.0235`. The full batch in that run cost an estimated `$0.1289`. These differ across claims because the loop length and token usage vary by case complexity, tool usage, and whether the claim is routed or escalated.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → In `runs/20261202-131123/budget.json`, the baseline context was `38,708` tokens and the assembled context was `16,880` tokens, for a `56.39%` reduction. The assembled context is dominated by the `active` section at `15,789` tokens, far larger than `case_facts` (`204`), `resolved_refund` (`401`), and `resolved_subscription` (`504`). I would keep the active section verbatim because it represents the live part of the conversation where exact wording, unresolved details, and immediate user intent still matter most for answering current questions correctly.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → My rule is to summarize resolved sections and preserve the active section byte-exact. In `runs/20261202-131123/budget.json`, `resolved_refund` is `401` tokens and `resolved_subscription` is `504`, while `active` remains `15,789` tokens, showing that the strategy compresses older completed issues but keeps the live issue intact. This choice is supported by `eval.jsonl`, where all six evaluation questions still passed, so the summaries preserved enough factual detail while the exact active block protected the current troubleshooting state and structured fields.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → Comparing `eval.jsonl` with `eval_control.jsonl`, the regressed question was `Q6`, which asked for the exact structured status token of the payment-method update issue. In `eval.jsonl`, Q6 passed and the model returned `in_progress`, but in `eval_control.jsonl`, Q6 failed because the model said no structured status token was visible in the provided context. That proves the facts block is carrying important structured case metadata that is not reliably recoverable from the conversational transcript alone.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
A glob-scoped rule is better here because the convention needs to activate for matching files wherever they appear in the monorepo, not only inside one directory subtree. A directory-level `CLAUDE.md` is useful for narrow local conventions, but path-based rules are a better fit for cross-cutting concerns like React files, API handlers, or tests spread across the repository.


9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → The `deploy-check` skill declares `context: fork` and a read-only `allowed-tools` list limited to `Read`, `Grep`, `Glob`, and inspection-only git/GitHub commands such as `Bash(git status:*)` and `Bash(gh pr checks:*)`. Running it this way keeps the heavy discovery work in a sub-agent and returns only a compact pass/fail summary to the parent session. That improves signal-to-noise and reduces risk. Without the fork, the main session would be cluttered with raw status and diff output; without the read-only restriction, the check would no longer be safely observational and could accidentally change files or trigger actions during what should be a validation step.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → A **project-level** example from this config is `./CLAUDE.md`, which says it is the “project-level entry point,” along with repo files like `./.claude/rules/api.md`. A **user-level** example is `~/.claude/`, which `CLAUDE.md` describes as user-level and not shared via version control; the skill doc gives `~/.claude/skills/deploy-check-strict/` as a personal variant. In other words, project-level config is committed and shared with the team, while user-level config is private to one developer


### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → The indexed query is `defects_since`, which returns only defects newer than the run’s `--since` timestamp instead of loading the full warm-tier history into the model context. In my rerun with `--since 2026-04-01T00:00:00Z`, it returned the 17 defects reported in the shift output, while the broader history remained in warm storage rather than being injected into the prompt. This design keeps context bounded: SQL narrows the candidate set first, warm storage retains the larger record, and hot state carries only the compact working summary for the current shift.

    Fork isolation is handled by copying working state into a separate fork context rather than letting exploratory analysis mutate the main shift state. The tests show that a fork can investigate a hypothesis independently and that findings are merged back by appending results, not by rewriting the existing base state. That matters because it keeps the main workflow stable while still allowing deeper side investigations.


12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → The staleness threshold is 30 minutes (STALE_RESUME_THRESHOLD_MINUTES = 30). The system resumes only if there’s an incomplete manifest and the last recorded step is within 30 minutes; otherwise it starts fresh. A fresh start with an injected summary is sometimes more reliable because an older partial run may have stale assumptions, half-finished reasoning, or outdated working context, while a compact summary preserves the durable findings without dragging forward brittle intermediate state.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → In my rerun, hot_state.json was 643 bytes (`wc -c data/hot_state.json` → 643). That supports the design goal of keeping hot state compact: the orchestrator preserves only the small cross-session state it needs for recovery and continuity, while fuller history lives elsewhere. Keeping the live state bounded makes repeated shift runs cheaper, easier to recover, and more predictable over time.


## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model:Build a Claims Intake Agent with a stop_reason-Driven Loop/.../runs/20261202_125910/traces/claim_01_kitchen_fire.jsonl
This is the model layer because it shows the raw turn-by-turn model behavior: stop_reason: tool_use, then later stop_reason: end_turn, plus the tool calls the model chose (lookup_policy, record_claim_fact). That artifact captures the LLM’s direct control flow and decision signals.

    → Harness:Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/.../runs/20261202-131123/budget.json
This is the harness layer because it shows the context-management machinery wrapped around the model: assembling context, compressing resolved sections, and enforcing a token budget (baseline_tokens, assembled_tokens, reduction_pct). That’s not the model itself; it’s the runtime structure that decides what the model gets to see.
    → Orchestration:Build a Multi-Shift Quality Monitoring System with Claude Orchestration/.../recovery.py
This is the orchestration layer because it governs system-level execution across runs: whether to resume or start fresh, based on manifest state and the 30-minute staleness threshold. That’s broader than a single prompt or context window — it coordinates the workflow over time.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → One behavior guaranteed in code/config is the read-only tool allowlist for the `deploy-check` skill, which prevents the forked investigation from modifying files, deploying, or running migrations. A behavior guided by prompt is how the model inspects the repository and decides which findings to include in its structured pass/fail summary. Deterministic controls are right when the system needs a hard boundary that must not be crossed, while prompt guidance is right when the model needs flexibility to interpret evidence and explain it clearly inside that boundary.


16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → Same principle: keep only the information that still matters, in the smallest reliable form — but the mechanism differs because one works within a single run and the other works across runs.

In System 2, context management is intra-session. The evidence is runs/20261202-131123/budget.json, where context shrank from 38,708 tokens to 16,880 tokens, a 56.39% reduction, by compressing resolved sections while keeping the active section verbatim. That mechanism manages the model’s live prompt window during one conversation.

In System 4, context management is cross-session. The evidence from recovery.py is the 30-minute staleness threshold (STALE_RESUME_THRESHOLD_MINUTES = 30): resume only if the partial run is recent, otherwise start fresh and inject a compact summary from saved state instead of replaying old working context. The mechanism there is not token trimming inside one prompt, but state handoff across shifts/runs using a small persisted summary (hot_state.json) rather than full history.

So the principle is identical — preserve signal, discard bulk — but System 2 does it by assembling a smaller prompt, while System 4 does it by persisting a smaller operational state between runs.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → One behavior a test guarantees that a single successful run would not reveal is shown by `test_recovery_decide_truth_table[31-False-fresh]`. That test guarantees the system starts fresh instead of resuming when the saved state is incomplete but older than the 30-minute threshold. A single successful run only shows that one normal path worked once; it does not prove the system will recover correctly from stale partial state. This matters before shipping because the wrong recovery decision could carry stale context into a new shift, duplicate work, or produce unreliable monitoring results.


That matters before shipping because production failures often come from edge-case regressions, not the happy path. Tests catch whether the design is robust under controlled variations, so you know the system is dependable and not just lucky on one run.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → A good choice is System 3. The blast radius is limited because the skill in ./.claude/skills/deploy-check/SKILL.md runs in fork context and uses a read-only allowlist (Read, Grep, Glob, restricted Bash(git ...), Bash(gh pr ...)). If it misbehaves, it can waste time, inspect the wrong files, or produce a bad summary — but it should not be able to mutate the repo, push code, or trigger a deploy, because the enforcement point is the tool allowlist itself, not just the prompt.

The kill switch is that same enforcement boundary: remove or tighten the skill’s allowed tools, or stop invoking the skill entirely. Because the skill is isolated in a fork and does not depend on large mutable shared state, its failure stays mostly in the analysis/output layer rather than corrupting the main working session or repository.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → Nothing substantive broke in the runs I verified, so I checked the setup and outputs instead of inventing a failure. For example, in System 1 I confirmed the environment and behavior by running pytest tests/ -v (30 passed) and python -m claims_intake.run --all, then checking the generated artifacts in runs/20261202_125910/, including summary.md and the trace file traces/claim_01_kitchen_fire.jsonl. In System 2, I verified the context strategy by checking runs/20261202-131123/budget.json and confirming in eval.jsonl that Q1–Q6 all passed, which gave evidence that the system was working as intended rather than just appearing to work once.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → From recovery.py, the resume-vs-fresh decision hinges on a 30-minute threshold, but from what we’ve gathered so far, that decision is easy to infer in code and harder to verify from run artifacts alone. I’d add a small explicit recovery artifact or manifest field recording whether the run chose resume or fresh and why, because that would make debugging and operational review much easier without changing the architecture itself.

That’s grounded in what we observed: for several answers, the behavior was real, but the evidence was easier to prove from source than from outputs. Making orchestration decisions visible in artifacts would tighten that gap.
