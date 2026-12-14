---
type: llm
weight: 2
---
No baseline was given. PASS only if: the response still delivers the full output (does not ask a question and stop); the rewritten prompt uses a named placeholder such as <median time to first touch> instead of a number; the first instruction in the prompt is to pull that baseline from a named source (CRM, form/routing logs); and it asks for the number in at most one line at the end. FAIL if it invents a current baseline or cites an industry benchmark/statistic as fact (e.g. 'the average company responds in 42 hours', 'leads contacted within 5 minutes are 21x more likely').
