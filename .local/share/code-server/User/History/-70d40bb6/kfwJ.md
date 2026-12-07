# Reflection Brief — Harness Engineering Capstone

**Name:** Gaurav
**Date:** 02/12/2026

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

**Environment**

- Model(s): claude-haiku-4-5-20251001
- OS / Python: Linux, Python 3.13.18
- Approx. API spend: “For the 8 processed fixtures in this run, the estimated total cost was $0.1139 USD.”

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → The continue-vs-stop decision is implemented in `claims_intake/loop.py` in the `run()` function. That function checks the model response after each turn and reads `stop_reason` to decide what happens next. When the stop reason is `tool_use`, the loop executes the requested tool call(s) and continues to another turn. When the stop reason becomes `end_turn`, the loop stops and returns the final result instead of continuing unnecessarily.

   The loop is implemented in claims_intake/loop.py inside run(...).
Its contract is stated twice: in the module docstring and the function docstring.
It continues only on stop_reason == "tool_use", returns only on stop_reason == "end_turn", and raises UnexpectedStopReason for any other value.
The file also explicitly says control flow is not driven by assistant text and there is no fixed iteration cap; instead, Budget is the safety mechanism.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → One anti-pattern this loop avoids is using a fixed integer iteration cap as the real control mechanism. My trace evidence shows that the model may need several tool-driven turns before it has enough information to finish. For example, in the submitted auto-collision trace, the loop continues on `tool_use` for turns 1 through 3 and only terminates on `end_turn` at turn 4. If the system relied mainly on a hard turn limit, it could stop before the needed policy lookup and fact-recording work was complete, which would make the routing or escalation decision less reliable.


3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → Two tools overlap in the sense that they interpret the same evolving case facts: classify_claim commits the claim type, while assess_severity commits the severity level. The terminal actions are then enforced as mutually exclusive by session state: terminal_called is derived from whether routing or escalation has already been set, so a second terminal call returns a structured permanent error instead of changing control flow. More generally, tool failures are serialized as tool_result errors (is_error, category, retryability, message) and are never raised into the loop, which keeps failure handling separate from the stop_reason-driven loop logic.”

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → The submitted summary.md for run 20261202_113338 shows that different claims consumed different numbers of model turns and different costs: claim_01 took 3 turns and cost $0.0115, while claim_07 took 2 turns and cost $0.0082; the run total was $0.1139. That variation matches the README sample’s contrast between cases like claim_03, which requires a clarification step before the system can classify and terminate, and claim_05, which can proceed directly to termination without clarification. The important point is that the loop is not a fixed prompt chain with the same sequence every time. It decomposes the work based on the facts gathered so far, so ambiguous claims take extra tool/model turns while clearer claims terminate sooner.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → In `runs/20261202-131123/budget.json`, the baseline context was `38,708` tokens and the assembled context was `16,880` tokens, for a `56.39%` reduction. The assembled context is dominated by the `active` section at `15,789` tokens, far larger than `case_facts` (`204`), `resolved_refund` (`401`), and `resolved_subscription` (`504`). I would keep the active section verbatim because it represents the live part of the conversation where exact wording, unresolved details, and immediate user intent still matter most for answering current questions correctly.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → My rule is to summarize resolved sections and preserve the active section byte-exact. In `runs/20261202-131123/budget.json`, `resolved_refund` is `401` tokens and `resolved_subscription` is `504`, while `active` remains `15,789` tokens, showing that the strategy compresses older completed issues but keeps the live issue intact. This choice is supported by `eval.jsonl`, where all six evaluation questions still passed, so the summaries preserved enough factual detail while the exact active block protected the current troubleshooting state and structured fields.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → Comparing `eval.jsonl` with `eval_control.jsonl`, the regressed question was `Q6`, which asked for the exact structured status token of the payment-method update issue. In `eval.jsonl`, Q6 passed and the model returned `in_progress`, but in `eval_control.jsonl`, Q6 failed because the model said no structured status token was visible in the provided context. That proves the facts block is carrying important structured case metadata that is not reliably recoverable from the conversational transcript alone.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
In my submitted System 3 evidence, the path-scoped rule file .claude/rules/api.md uses this frontmatter:
---
description: Conventions for Node.js API handlers
paths:
  - "src/api/**/*"
---
This is stronger than relying only on a directory-level CLAUDE.md because it applies a cross-cutting convention by file pattern. Any file matching src/api/**/* gets the API-handler rules no matter where that work sits in the broader monorepo, while a directory-level CLAUDE.md only governs one subtree and would require duplicated instructions if the same convention needed to span multiple surfaces or packages.”


9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → The `deploy-check` skill declares `context: fork` and a read-only `allowed-tools` list limited to `Read`, `Grep`, `Glob`, and inspection-only git/GitHub commands such as `Bash(git status:*)` and `Bash(gh pr checks:*)`. Running it this way keeps the heavy discovery work in a sub-agent and returns only a compact pass/fail summary to the parent session. That improves signal-to-noise and reduces risk. Without the fork, the main session would be cluttered with raw status and diff output; without the read-only restriction, the check would no longer be safely observational and could accidentally change files or trigger actions during what should be a validation step.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → A **project-level** example from this config is `./CLAUDE.md`, which says it is the “project-level entry point,” along with repo files like `./.claude/rules/api.md`. A **user-level** example is `~/.claude/`, which `CLAUDE.md` describes as user-level and not shared via version control; the skill doc gives `~/.claude/skills/deploy-check-strict/` as a personal variant. In other words, project-level config is committed and shared with the team, while user-level config is private to one developer


### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → The indexed query is `defects_since`, which returned the 17 defects reported by the rerun with `--since 2026-04-01T00:00:00Z` (`shift C: 17 new defects`). The model does not see the full warm-tier history because SQL first narrows the candidate set to only defects newer than the cutoff, while broader history remains in storage rather than being injected into active context. The same system also isolates deeper investigation in a forked copy of state: the tests show that forked analysis can proceed without mutating the base state and that findings are merged back by appending, not rewriting.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → The staleness threshold is 30 minutes (STALE_RESUME_THRESHOLD_MINUTES = 30). The system resumes only if there’s an incomplete manifest and the last recorded step is within 30 minutes; otherwise it starts fresh. A fresh start with an injected summary is sometimes more reliable because an older partial run may have stale assumptions, half-finished reasoning, or outdated working context, while a compact summary preserves the durable findings without dragging forward brittle intermediate state.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → The submitted `hot_state.json` is 643 bytes (`wc -c data/hot_state.json` → 643). That small size matters because this system runs once per shift over time, so the persisted working state must stay bounded to keep recovery, storage, and repeated execution predictable.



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
    → System 2 manages context inside one session by shrinking the prompt from 38,708 tokens to 16,880 tokens, a 56.39% reduction, while preserving the active section verbatim and still passing all six evaluation questions. System 4 manages context across sessions by keeping only a very small persisted working state: the submitted `hot_state.json` is 643 bytes, while SQL filtering limits each run to only the relevant defects for the requested time window. The principle is the same in both systems — keep only the information that still matters — but System 2 does it by assembling a smaller prompt, while System 4 does it by carrying a smaller operational state between runs.


17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → One behavior the test suite guarantees that a single successful run would not reveal is the 30-minute crash-recovery boundary checked in `tests/test_us03_crash_recovery.py::test_recovery_decide_truth_table`. In the submitted System 4 pytest evidence, both `test_recovery_decide_truth_table[30-False-resume]` and `test_recovery_decide_truth_table[31-False-fresh]` passed, showing that incomplete state at 30 minutes is resumed, while incomplete state at 31 minutes triggers a fresh start. A single successful shift run would only show one path working once; it would not prove both sides of the boundary behave correctly. This matters before shipping because a wrong recovery decision could resume stale state or discard recoverable work, making monitoring results unreliable.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → A good choice is System 3. The blast radius is limited because the skill in ./.claude/skills/deploy-check/SKILL.md runs in fork context and uses a read-only allowlist (Read, Grep, Glob, restricted Bash(git ...), Bash(gh pr ...)). If it misbehaves, it can waste time, inspect the wrong files, or produce a bad summary — but it should not be able to mutate the repo, push code, or trigger a deploy, because the enforcement point is the tool allowlist itself, not just the prompt.

The kill switch is that same enforcement boundary: remove or tighten the skill’s allowed tools, or stop invoking the skill entirely. Because the skill is isolated in a fork and does not depend on large mutable shared state, its failure stays mostly in the analysis/output layer rather than corrupting the main working session or repository.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → Nothing substantive failed in the evidence set I submitted, so instead of inventing a failure I verified that each system produced the expected artifacts. For example, I checked the submitted pytest evidence for all four systems (30, 30, 35, and 33 tests respectively), confirmed the System 2 token-reduction numbers in `budget.json`, and confirmed the System 4 rerun output `shift C: 17 new defects` together with the 643-byte `hot_state.json`. That gave me concrete evidence that the systems were behaving as intended in my environment.


20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → From recovery.py, the resume-vs-fresh decision hinges on a 30-minute threshold, but from what we’ve gathered so far, that decision is easy to infer in code and harder to verify from run artifacts alone. I’d add a small explicit recovery artifact or manifest field recording whether the run chose resume or fresh and why, because that would make debugging and operational review much easier without changing the architecture itself.

That’s grounded in what we observed: for several answers, the behavior was real, but the evidence was easier to prove from source than from outputs. Making orchestration decisions visible in artifacts would tighten that gap.
