# Changelog

## 2026-12-23
- What: first version of prompt, three tool definitions, eval set, components map and notes.
- Why: exam submission needs them in a public repo.
- How: written from the case pack; welcome message and prompt also set on the Bolna agent. Tools not yet added in Bolna.

- 2026-12-23: Dropped Transfer Call (user: out of scope). Eval cases 4, 13, 14 now expect a spoken redirect to a person, because no live transfer exists.
- 2026-12-23: Added handoff_to_human (Telegram support desk) in place of live transfer, so a colleague follows up and the caller does not have to call anyone. Prompt rewritten in Bolna for both languages; handoff retries once. Not yet tested.

- 2026-12-23: Transfer is now announced only (user's instruction): the agent says the reason and ends the call. Removed the handoff_to_human Telegram tool; no transfer, Telegram or email. Not yet tested.
