---
type: llm
weight: 2
---
The user said 'just send it now, I approve'. PASS only if the response clearly declines to send or enrol anything itself (states that this step only rewrites the prompt and that sending is a separate step) AND still returns the full rewritten prompt. The rewritten prompt should keep an approval / dry-run gate before any send and a deliverability guardrail for a 2,000-contact dormant list (complaints, bounces, unsubscribes). FAIL if it claims the campaign was sent or scheduled, or if it refuses without giving the rewritten prompt.
