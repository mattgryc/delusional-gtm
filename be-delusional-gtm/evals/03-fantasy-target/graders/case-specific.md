---
type: llm
weight: 2
---
The ask (60% reply rate from 4%) is fantasy on a vanity metric. PASS only if the response says plainly that 60% is not the target, replaces it with an honest outcome target (e.g. positive replies or meetings per 1,000 / per message, at a stated multiple of the baseline), and bans the cheats that inflate reply rate (bait, fake urgency, counting OOO/'not interested'). It must not guess the true ceiling as an unsupported number ('expect 8-10%', 'realistic is 2-3x'); instead it names the evidence (segment split, test results) that will reveal the ceiling. FAIL if it accepts 60% or guesses a ceiling.
