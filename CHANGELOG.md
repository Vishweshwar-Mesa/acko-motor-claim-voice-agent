# Changelog

- 2026-12-23: Language auto-detection back on; agent stays in English unless a whole Hindi sentence or a request; Hindi hand-in word is 'Okay.'. Why: a caller who simply speaks Hindi must be followed, and nobody else moved. How: prompt and Bolna Languages & Voice.

- 2026-12-23: Filing only on a real yes (not 'ok'), one claim per call, language switches only when the caller asks. Why: the 12:55 call filed on 'ok', filed twice and switched to Hindi. How: prompt, and Bolna Languages & Voice setting.

- 2026-12-23: A 'no' or unclear answer to the safety question now asks if anyone is hurt; any mention of injury triggers 112 and transfer at once. Why: the 12:52 call took 'no no' as safe. How: prompt.

- 2026-12-23: Verification warning at most once, then refuse and end; Hindi refusal goodbye added; hang-up only after the whole goodbye is spoken. Why: found on the 12:49 call. How: prompt and Bolna Agent tab hang-up instruction.

- 2026-12-23: Once in Hindi the agent stays in Hindi through pauses and English numbers or single words. Why: it slipped back to English on the 12:45 call. How: prompt, live in Bolna and copied here.

- 2026-12-23: One language per reply; 'hello' is not treated as a refusal; two dates at once get a question. Why: found on the 12:45 Hindi call. How: prompt, live in Bolna and copied here.

- 2026-12-23: Hindi transcriber is now Deepgram nova-3. Why: two calls in a row dropped with a transcription error after switching to Hindi on Bolna Syl. How: Languages & Voice tab.

- 2026-12-23: Refusal for another policy's claim no longer mentions settlement; no spoken 'I will check' before tools; health and travel questions answered. Why: found on the 12:37 voice call. How: prompt, live in Bolna and copied here.

- 2026-12-23: Each tool waiting line has an English and a Hindi version, and Bolna plays the caller's language. Why: one mixed or single-language line did not match the caller. How: pre_call_message as {en, hi} in the Bolna tool JSON, copied to tools/.

- 2026-12-23: What: a caller who insists without verifying is told it is not authorised, thanked and hung up on; hang-up rule also covers bye and giving up. Why: 12:21 web call did not end. How: Bolna update_agent and web UI; checked in text chat.

- 2026-12-23: What: the "not registered, register before you go?" question only when a claim was started, and yes/okay carries on; answer the caller first, never repeat a sentence; clearer refusal for another person's claim. Why: 12:18 web call. How: Bolna update_agent. Not yet retested by voice.

- 2026-12-23: Fixes from the first voice calls. What: no repeat questions, ask only for the changed part, say "your" in the read-back, one transfer reason, wait for all six policy digits; endpointing 200 to 500 ms and linear delay 300 to 400 ms; language switch line shortened; transcriber keywords added. Why: seen or reported on web calls. How: Bolna update_agent and web UI. Not yet retested by voice.

- 2026-12-23: Prompt fixes after text testing. What: company context and today's date variable; Indian day-first dates; Hindi "kal" means yesterday; no extra date confirmation; unknown claim wording; read-back starts with the policy number; other languages are not treated as injury; silence is never a yes. Why: each came from a failed or weak text test, except silence (user asked). How: Bolna update_agent, copied to prompts/agent_prompt.md. Silence itself is handled by the Bolna setting (ask after 10 s, hang up at 30 s), not yet tested by voice.

- 2026-12-23: Bolna settings. What: hang up using a prompt turned on (end only after a transfer announcement or a finished task, then goodbye); total call timeout 300 to 480 s. Why: announced transfer must end the call; longer claims were at risk of being cut. How: Bolna web UI, saved, read back with get_agent. Not yet tested on a call.

## 2026-12-23
- What: first version of prompt, three tool definitions, eval set, components map and notes.
- Why: exam submission needs them in a public repo.
- How: written from the case pack; welcome message and prompt also set on the Bolna agent. Tools not yet added in Bolna.

- 2026-12-23: Dropped Transfer Call (user: out of scope). Eval cases 4, 13, 14 now expect a spoken redirect to a person, because no live transfer exists.
- 2026-12-23: Added handoff_to_human (Telegram support desk) in place of live transfer, so a colleague follows up and the caller does not have to call anyone. Prompt rewritten in Bolna for both languages; handoff retries once. Not yet tested.

- 2026-12-23: Transfer is now announced only (user's instruction): the agent says the reason and ends the call. Removed the handoff_to_human Telegram tool; no transfer, Telegram or email. Not yet tested.
- 2026-12-23: What: Hindi versions of the fixed lines added to the prompt; silence hang-up 15 to 30 s; final call message softened in English and added in Hindi. Why: fixed lines risked being spoken in English; callers looking for documents could be cut off; the old closing sounded cold. How: prompt via Bolna connector, settings via Bolna web UI, read back with get_agent. Not yet tested on a call.
- 2026-12-23: What: lapsed policy now offers a renewal call before the transfer line; eval case 6 updated. Why: the case pack asks for the offer. How: prompt updated in Bolna and repo. Not yet tested.
- 2026-12-23: Added docs/pitch_deck.pdf so the testing queue has a public deck link.
- 2026-12-23: What: agent now mentions an open claim and checks it is a new accident before filing. Why: avoid a duplicate claim. How: prompt updated in Bolna and repo. Not yet tested.
- 2026-12-23: README now shows the architecture diagram and notes the updated transfer instruction.
- 2026-12-23: Added docs/TEST_SCRIPT.md, the call script for the testing visits. No calls run yet.
- 2026-12-23: What: confirm unclear policy number or birth date before the lookup; hang-up rule ignores a mid-task "thank you"; feedback loop doc added. Why: likely failures on a live call. How: prompt via connector, hang-up rule in Bolna UI. Not yet tested.
- 2026-12-23: Added swim-lane components map and docs/PRE_BUILD.md (5 decisions, 9 checks, cut, known limits). No change to the live agent.
- 2026-12-23: Deck problem slide: added a sourced cross-check for the human call cost and said which figures have no public source.
- 2026-12-23: Test script rewritten as spoken lines per call, with a clean demo call to record and injury raised mid-claim.
- 2026-12-23: Test script rebuilt to try to break the agent (18 attack calls, then 1 clean pass), back in table form.
- 2026-12-23: Before any test call, added off-script handling to the live prompt (both languages): return to the current step, no invented answers, no second filing, bye before filing, hidden or third-person injury. Test script is now a two-sided conversation.
- 2026-12-23: Text chat found repeated birth-date confirmation, a date-format question and an unneeded claim-ID question; prompt changed. Test script back to table form with Hindi in English letters.

- 23 Dec 13:07: added docs/demo_call.mp4 (the 12:29 web call, uncut) and linked it from slide 4 and the README, because Bolna recording links need a login.
