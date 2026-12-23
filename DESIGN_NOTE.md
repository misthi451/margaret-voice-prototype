# Margaret voice prototype — one-page design note

**By:** Misthi Jain · **Live file:** `index.html` (open in Chrome/Edge, allow microphone, or type)

## What it does
Student speaks; browser speech recognition transcribes; Margaret replies by speech synthesis and on screen. She stays in character as an 82-year-old with mild memory loss who is reluctant to shower, remembers the student's name and topics mentioned earlier in the session (tea, cold, privacy, choices), resists rushed/forceful language, softens with patient, consent-seeking, dignity-aware language, steps out of character and directs the student to a trainer on distress cues, and ends with feedback on communication, consent and dignity (End button).

## Design choices
- **No backend, no API key, no data storage:** single static HTML file using the Web Speech API. Nothing is saved; memory is in-page only. No real student/resident data.
- **Rule-based persona instead of an LLM** for this prototype: predictable, safe, auditable responses for a vulnerable-person scenario; tone scoring (patient vs rushed, consent, dignity cues) drives both replies and feedback.
- **Safety first:** distress phrases pause the role-play, break character, and signpost a trainer. Consent is modelled as ongoing, with 'stop any time' and alternatives (later, after tea).
- **Accessibility:** typed input fallback, visible transcript, large buttons.

## Limitations
Keyword tone detection misses sarcasm, accent and prosody; speech recognition is Chrome/Edge-only and can mishear; replies are scripted branches, not open conversation; feedback is heuristic, not a clinical assessment; safeguarding escalation is a signpost, not a real alert.

## Cost per session
Approximately **£0 / $0** marginal cost: static hosting (e.g. GitHub Pages) + on-device/browser speech services. If replaced with a cloud LLM + neural TTS/STT, a 5-minute session would typically cost a few US cents to ~$0.20 depending on provider — to be validated before deployment.

## Next steps
Trainer dashboard and scenario variants; LLM persona behind guardrails with transcript review; better distress detection (prosody + keywords) with human escalation; evaluation with care educators; accessibility testing (hearing, accents, languages).

## 3-minute demo script (record screen + voice)
0:00 Open page, Margaret greets. 0:20 Rushed line: 'Come on, you must shower now, hurry' → she resists. 0:50 Patient line: 'Hello Margaret, my name is Misthi. Would you like a shower when you're ready? No rush.' → she softens. 1:30 Mention tea, privacy, warm towel, closed door → she recalls tea and agrees conditionally. 2:10 Ask 'Do you remember what we talked about?' → memory recall. 2:30 Click End → feedback on communication, consent, dignity. 2:50 Note distress break: saying 'I can't cope' pauses and directs to trainer (show last if time).

*Note on submission: code + this note are in this repository. A recorded demo video was not attached in this submission; the script above is the exact 3-minute recording plan and the prototype itself is runnable from index.html.*
