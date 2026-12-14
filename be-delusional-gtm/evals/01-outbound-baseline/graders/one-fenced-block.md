---
type: regex
pattern: '^[ \t]*```'
flags: m
match: count:2
target: last_message
---
Exactly one fenced code block (two fence lines) holding the rewritten prompt.
