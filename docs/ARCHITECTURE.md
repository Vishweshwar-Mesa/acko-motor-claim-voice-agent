# Components map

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

A person takes over for injury, dispute, two failed checks, or on request. The agent never decides money.
