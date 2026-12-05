This evidence shows that control flow is driven by the model’s stop reason rather than a fixed linear script: `tool_use` continues the loop when external actions are needed, and `end_turn` stops the loop when the system has enough information to conclude safely. That design avoids the anti-pattern of either stopping too early before required tool work is done or continuing to loop after the task is already complete.
The run summary also shows that the system can escalate ambiguous or higher-risk cases instead of overconfidently routing them, which is an important safety property for an intake workflow.


# Run summary — 20261202_113338

- Model: `claude-haiku-4-5-20251001`
- Fixtures processed: 8
- Estimated total cost: **$0.1139** USD

| claim_id | outcome | claim_type | severity | turns | clarifications_asked | input_tokens | output_tokens | est_cost_usd | elapsed_s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| claim_01_kitchen_fire | escalated |  | - | 3 | 0 | 9275 | 441 | 0.0115 | 5.9 |
| claim_02_stolen_bike | escalated |  | - | 3 | 0 | 9240 | 471 | 0.0116 | 5.8 |
| claim_03_water_damage | escalated |  | - | 2 | 0 | 5729 | 200 | 0.0067 | 3.4 |
| claim_04_neighbor_injury | routed | liability | high | 5 | 0 | 17915 | 1039 | 0.0231 | 12.7 |
| claim_05_auto_collision | routed | auto | high | 4 | 0 | 14843 | 902 | 0.0194 | 10.4 |
| claim_06_low_confidence_escalation | escalated |  | - | 3 | 0 | 9428 | 522 | 0.012 | 6.4 |
| claim_07_tree_falls_on_car | escalated |  | - | 2 | 0 | 6188 | 410 | 0.0082 | 4.8 |
| claim_08_minor_porch_damage | routed | property_damage | low | 5 | 0 | 17274 | 810 | 0.0213 | 8.9 |
