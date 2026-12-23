# Acko motor claim voice agent

Inbound voice agent built on Bolna for a Mesa School case study. Mock API and mock data. Not affiliated with or endorsed by Acko.

**Status:** built in Bolna. 11 complete web calls on 23 Dec (4 clean pass, 6 partial, 1 fail), plus 3 dropped on Hindi before a transcriber change. See the test log.

## Contents
- [Prompt and welcome message](prompts/agent_prompt.md)
- [Tool JSON](tools/)
- [Components map](docs/ARCHITECTURE.md)
- [Pre-build decisions, 9 checks and limits](docs/PRE_BUILD.md)
- [Eval set](evals/eval_set.md) and [test log](evals/test_log.md)
- [One pager](docs/ONE_PAGER.md)
- [Test call script](docs/TEST_SCRIPT.md) and [feedback loop](docs/FEEDBACK_LOOP.md)

## Architecture
![Components map](docs/components_map.png)

```mermaid
flowchart LR
  C[Caller: English or Hindi] --> B[Bolna: speech to text, turn taking]
  B --> L[Language model: prompt and tool choice]
  L --> V[verify_policy]
  L --> S[get_claim_status]
  L --> F[file_claim, after a clear yes]
  V --> A[(Mock claim API)]
  S --> A
  F --> A
  L --> H[Announced transfer: reason spoken, call ends]
  L --> T[Bolna: text to speech] --> C
  B --> M[Call History and test log]
```

## Tools
| Tool | Method and path | When | Type |
|---|---|---|---|
| verify_policy | GET /v1/insurance/policies | First | Read |
| get_claim_status | GET /v1/insurance/claims | Status question, after verifying | Read |
| file_claim | POST /v1/insurance/claims | After read-back and a clear yes | Write |
| Announced transfer (no tool) | Agent says the reason, then ends the call | Injury, dispute, two failed checks, system failure, lapsed policy, caller asks | Handoff, simulated |

**Transfer:** the updated exam instruction is that the agent only says the call is being transferred, gives the reason and ends the call. No live transfer is made.

## Setup
1. Create a Bolna agent and add English and Hindi.
2. Paste the welcome message and prompt.
3. Add each tool JSON, replacing `<SANDBOX_KEY>` inside Bolna only.
4. Turn on hang up using a prompt, so the call ends after the transfer line.
5. Save, then run the eval set.

No keys are stored in this repo.

## Demo recording
[Full demo call, 1 min 40 s](docs/demo_call.mp4)
