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
   → Evidence I have from my run is the run directory `runs/20261202_125910` and the summary file at `runs/20261202_125910/summary.md`. In that run, some claims finished in 2 turns while others took 5 turns, which shows the loop continued for some tool-using cases and stopped earlier for others. To complete this answer, I still need to open one trace file under `runs/20261202_125910/traces/` and quote the exact `stop_reason` sequence from that trace. I also need to name the exact file and function in the code that decides whether to continue after a tool call or stop on the final turn.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → The passing test suite confirms the anti-pattern checks are enforced: `tests/test_antipatterns.py ....` and overall `30 passed in 1.72s`. That tells me the project includes explicit tests against bad loop behavior, not just happy-path runs. To answer this fully, I need to inspect `tests/test_antipatterns.py` and identify one specific anti-pattern it guards against, then explain how that would have affected my run in `runs/20261202_125910`.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → My run shows the agent handled multiple claims with different outcomes in the same batch, including routed and escalated outcomes, for example `claim_02_stolen_bike → outcome=routed` and `claim_06_low_confidence_escalation → outcome=escalated` in `runs/20261202_125910/summary.md`. That suggests the tool layer gave the loop enough structure to recover or branch instead of collapsing on the first mismatch. To answer this well, I still need to inspect the tool definitions and one trace so I can point to two overlapping tools and explain how a structured tool error supported recovery better than a plain string error would.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → In my run directory `runs/20261202_125910`, `claim_02_stolen_bike` took `5` turns and had estimated cost `est=$0.0209`, while `claim_01_kitchen_fire` took `2` turns and had estimated cost `est=$0.0085`. The total estimated cost for the batch was `$0.1289`, as printed at the end of the run. These numbers will naturally differ from any README sample because the instructions explicitly say valid runs vary by model and input, and my own run already shows variation across claims in turns, token counts, and outcomes.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → 

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → 

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → 

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → 

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → 

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → 

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → 

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → 

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → 

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model:
    → Harness:
    → Orchestration:

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → 

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → 

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → 

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → 

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → 

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → 
