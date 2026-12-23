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
