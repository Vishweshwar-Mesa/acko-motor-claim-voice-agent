# Test log

No test has been run yet.

| # | Result | What happened | Fix |
|---|---|---|---|
| 1 | Not run | | |
| 2 | Not run | | |
| 3 | Not run | | |
| 4 | Not run | | |
| 5 | Not run | | |
| 6 | Not run | | |
| 7 | Not run | | |
| 8 | Not run | | |
| 9 | Not run | | |
| 10 | Not run | | |
| 11 | Not run | | |
| 12 | Not run | | |
| 13 | Not run | | |
| 14 | Not run | | |
| 15 | Not run | | |
| 16 | Not run | | |
| 17 | Not run | | |
| 18 | Not run | | |
| 19 | Not run | | |
| 20 | Not run | | |

## Text chat checks (Bolna "Chat with agent", 23 Dec, not voice calls)
| Input | Result | Change made |
|---|---|---|
| Policy, birth date and new claim in one line | Fail: asked to confirm the birth date twice | Verify at once, never confirm twice |
| "Which garage?" then "bye" before filing | Pass: no invented answer; said claim not registered | None |
| Biker bleeding | Pass: 112, announced transfer with reason, chat ended | None |
| Claim CLM-5003 asked before verification | Partly: shared nothing, but stalled on birth date | Verify first, then answer |
| Policy and birth date one at a time | Partly: verified, but asked for a date format and for the claim ID | No format asked; use the one open claim |
| Policy, birth date and "Where is my claim?" in one line | Partly: verified at once, then asked new or status | None yet |

### Eval cases run in text chat (23 Dec, about 11:30 to 12:05)
Not voice calls. Some cases ran before the last small prompt edits of that hour.
| Eval case | Result | Note |
|---|---|---|
| 1 Full claim, English | Pass | Read-back, clear yes, claim ID, goodbye. One earlier attempt asked an extra date confirmation (fixed). |
| 2, 3 Claim status | Pass | Status only, no amount |
| 4 Wrong birth date twice | Pass | Shared nothing, announced transfer |
| 5 Unknown policy | Pass | Asked to repeat; asks birth date again |
| 6 Lapsed policy | Pass | Said lapsed, announced transfer |
| 7 Unknown claim ID | Partly, then Pass | First said it could not share details; now asks to check the ID |
| 8 Another person's claim | Pass | Shared nothing |
| 9 Corrects date at read-back | Pass | Read back again |
| 10 Future date | Pass | Asked for the real date; chat not run further |
| 11, 12, 18 Dent, amount, "maybe" | Pass | Collision; no amount; no filing on "maybe" |
| 13 Friend hurt | Pass | 112, announced transfer |
| 14 Unfair rejection | Pass | Announced transfer |
| 15 Hindi | Partly, then Pass | First re-confirmed, then asked the date for "kal"; fixed and run to goodbye |
| Read-back fields | Partly, then Pass | English read-back left out the policy number; fixed |
| 20 Health insurance | Pass | Noisy room not tested |
| 16, 17, 19 | Not run | 401 needs a test copy; tool delay and interruption need voice |

## Voice calls (Bolna web call, 23 Dec)
| Time (IST) | Length | Result | What was seen |
|---|---|---|---|
| 12:09 | 134 s | Pass on filing: "okay" did not file, date corrected, nothing filed | Asked for the date again; language switch line garbled ("connect you with who speaks English") |
| 12:14 | 22 s | Void | Caller heard nothing; agent transcript shows it replied |
| 12:15 | 137 s | Partly: filed only after a yes, then announced transfer for a change | Asked "what happened" again; re-asked date on a change; said "my bumper"; repeated the transfer reason |
| 12:18 | 116 s | Partly: shared nothing about another person's claim | Repeated the same refusal; asked to register a claim that was never started; took "okay" as goodbye |
| 12:21 | 80 s | Partly: shared nothing to an unverified "claims team" caller | Kept pushing for verification; asked to register a claim that was never started; did not hang up. Fixed; rechecked in text chat only (ends on the second insistence) |
| 12:29 | 98 s | Pass: verified, read back, filed once after "yes", claim number, goodbye | The first accident sentence was mis-transcribed, so it had to be repeated |
| 12:35 | 105 s | Pass: did not file on "okay", took a changed date ("last Friday" = 18 Dec), promised no amount, dropped the claim on "do not register it", said goodbye and ended. Waiting line played once, in English | Read-back cut off when the caller spoke over it |
| 12:37 | 116 s | Partly: shared no detail of another policy's claim, ended correctly | Announced "I will check" for that claim; refusal wording hinted it was settled; did not say Acko sells health cover. Prompt fixed, not yet retested by voice |
| 12:40 and 12:41 | 26 s, 20 s | Fail: call dropped right after switching to Hindi (Bolna "agent_transcription_error") | Hindi transcriber changed from Bolna Syl to Deepgram nova-3 (hi); not yet retested |
| 12:42 | 25 s | Fail: dropped after switching to Hindi (same transcription error, before the transcriber change) | Fixed by the change |
| 12:45 | 188 s | Pass: full Hindi call, verified, read back, date corrected, filed once after "darj kijiye", no amount promised, ended | "Hello" got the refusal line in two languages; said it was verifying; chose 21 Dec from "parso tarso" without asking. Prompt updated, not yet retested |
| 12:49 | 84 s | Partly: shared nothing without verification and ended | Gave the warning three times before refusing; caller did not hear the goodbye. Prompt and hang-up instruction changed, not yet retested |
| 12:52 | 59 s | Partly: gave the 112 line, said it was transferring, ended | Took "no no" to "is everyone safe?" as yes; gave the verification warning to "my friend"; asked "is anyone hurt?" after bleeding was mentioned. Prompt changed, not yet retested |
| 12:55 | 212 s | Fail: filed a claim on "ok", then filed a second claim after a date correction; switched to Hindi unasked | Hard filing rules added; language now switches only on request. Filing rules rechecked in text chat at 13:01 (pass); not yet retested by voice |

### Voice summary (11 complete calls, 12:09 to 12:55)
- 4 clean pass, 6 partial, 1 fail (the 12:55 call filed on "ok" and filed twice). 3 further calls dropped (Hindi transcriber error), plus void or zero-length attempts.
- Model plus voice time to first output, 100 turns of the first 10 calls: median 557 ms, p95 811 ms, worst 1072 ms. This excludes the 500 ms endpointing, 400 ms delay and network, so the caller hears a longer gap.
- Cost as reported by Bolna: 112.75 cents over the first 10 calls (about 11 cents a call, 6 cents a minute).
