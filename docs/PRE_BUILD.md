# Pre-build decisions and checks

## The 5 decisions
1. **Outcome:** claims registered with all fields after a clear yes, and status calls finished without a person.
2. **Baseline:** human cost per call is not in the case; Rs 45 is a course example. Handle time and call volume are not in the case.
3. **Workflow:** the agent verifies, reads status and registers claims. A person owns injury, dispute, failed checks, lapsed policy and any money decision. How many transfers the team can take is not in the case.
4. **Measurement:** share of calls finished without a person, transfer rate, latency median and worst, cost per finished call, invented facts. Early warning: repeated "say that again", rising transfers.
5. **Kill rule (proposed):** no pilot if any fact is invented, any claim is filed without a clear yes, or another caller's claim is shared.

## The 9 checks
| # | Check | Evidence | Answer |
|---|---|---|---|
| 1 | Problem real | Case says claim calls are long and mistakes cost trust; no volume or cost data | Uncertain |
| 2 | Workflow repeated | Every claim or status call follows the same steps | Yes |
| 3 | Input available | Three API tools and seed records | Yes |
| 4 | Output valuable | Caller leaves with a claim number or status | Yes |
| 5 | Impact measurable | Test log and call logs; baseline still an example | Yes |
| 6 | Failure risk acceptable | A wrong filing or leaked claim is serious; read-back and ownership check reduce it | Uncertain |
| 7 | Judgment protected | Agent never promises an amount or approval | Yes |
| 8 | ROI worth it | Saving rests on assumed volume and prices | Uncertain |
| 9 | Owner clear | Acko head of customer support | Yes |

**The cut:** the case asks for a renewal call offer on a lapsed policy; the agent only says a colleague can call, and books nothing. It never states a claim amount.

## Known limits
- Transfer is announced only. Nobody is alerted and no summary is passed on.
- The privacy and two-try rules are enforced by the prompt, not by the API.
- The date is fixed in the prompt to 23 December 2026.
- Seed data only. No test calls run yet.

![Components map](components_map.png)
