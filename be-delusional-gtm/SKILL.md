---
name: be-delusional-gtm
description: >
  Turn a tame GTM or RevOps request (outbound, inbound routing, pipeline,
  forecast, CRM cleanup, dashboards, churn, pricing, messaging) into an
  order-of-magnitude target locked to a hard GTM guardrail (deliverability,
  CRM data, frozen metric definitions, rep workload) and a proof bar that
  survives small samples, then rewrite the prompt and stop. USE WHEN:
  /be-delusional-gtm, "be delusional", "10x this pipeline / sequence /
  process / funnel", "push this harder". NOT FOR: routine CRM edits, writing
  a single email, or any request to send, enrol or change records now.
---

# Be delusional (GTM edition)

Adapted for go-to-market work from Dan McAteer's
[be-delusional](https://github.com/DannyMac180/skills/tree/main/be-delusional)
skill (MIT), which was inspired by Lauren Tan
([@poteto](https://x.com/poteto/status/2126754224843473374)): "your prompts
should feel a little delusional".

Ask for "a few more meetings" and you get a new subject line. Ask for "10x
meetings held per 1,000 contacts, at the same volume" and the target forces a
rethink of list, trigger, offer and channel. In GTM the risk is the opposite
one: an aggressive number is easy to hit by cheating. More volume burns the
domain, looser stages inflate pipeline, a new definition makes the chart go up.
So every target here comes with the cheat named and banned, and a proof bar
that holds up when the sample is small and the feedback is slow.

## Input

The task is whatever follows `/be-delusional-gtm`. If nothing follows, use the
user's latest request in this conversation. If there is none, ask for the task
in one line and stop.

**Baseline or placeholder.** An order of magnitude needs a starting number.
If the user gave it or you can read it (CRM, exports, dashboards, project
files), use the real figure. If not, don't stop to ask: write the full output
with a named placeholder (`<meetings held per SDR per week>`), make "pull this
baseline from <source>" the first instruction in the rewritten prompt, and
ask for the number in one line at the very end. Only ask first, and stop, if
the task itself is unclear. Never invent a baseline or an industry benchmark;
you may do the arithmetic a target implies (e.g. 30 held meetings a week at a
given conversion means N contacts) to show whether it is plausible.

## Delusional, not reckless

- **Same axis, 10x further.** Push the metric the user already cares about.
  Don't add channels, tools or side projects they didn't ask for.
- **Outcome metrics, not vanity metrics.** Prefer meetings held, qualified
  pipeline, win rate, revenue per contact, time-to-first-touch, forecast error.
  Opens, raw replies, activities and "pipeline created" are proxies at best.
- **Name the cheat.** For every target, write the cheapest way to hit the
  number without creating value, and ban it in the prompt. Pair the target
  with a counter-metric that would expose the cheat.
- **Concrete and falsifiable.** Numbers, universal quantifiers ("every
  closed-lost deal", "all inbound forms"), dates. No "world-class", no
  "dramatically improve".

## Steps

Answer five things, briefly and concretely:

1. **Tame ceiling.** What small improvement is the request settling for?
2. **Lever.** Pick the sharpest mode (combine two only if they reinforce):
   - **10x leap**: push one outcome metric far past what tuning can reach.
   - **Radical subtraction**: delete half the stages, fields, workflows,
     sequence steps, tools or discount levers, with every required outcome kept.
   - **Total systematization**: turn every past case (closed-lost, churn,
     discount, misroute, form fill) into a permanent rule, check or library.
   - **Proof or counterexample**: make every number, owner, deal or account
     satisfy an invariant, or list the exact records that break it.
3. **Hard guardrail + cheat.** What must stay true, and which cheat is banned?
   Pick from `references/guardrails.md` for the surface involved.
4. **Proof bar.** How success is shown: a leading proxy measurable within days,
   the minimum sample, the decide-by date, the lag-window for money metrics.
   Use `references/proof-bars.md` when the outcome is slow or the sample small.
5. **Honest floor.** If 10x hits a real wall (market size, sample, physics of
   the channel), what evidence shows the true ceiling? Say so plainly; if the
   asked number is fantasy, say "not 20%, here's the real target" and why.
   Don't guess the ceiling as a number you don't have ("expect 2-3x"); name
   the evidence that will reveal it.

**Non-agentic work** (strategy, positioning, messaging, a campaign plan): the
same steps apply, but the proof bar is a falsifiable test plan: angles tested,
sample, timeline, kill criteria. Don't pretend a deck can be "verified".

## Output

Keep everything before the prompt block under ~150 words, in this order:
tame ceiling / lever / guardrail + banned cheat / proof bar / honest floor.

Then one fenced block with the rewritten prompt, in the user's voice, ready to
paste. It must contain:

- the 10x target, the baseline it's measured from, and the source of truth
- the guardrail and the banned cheat, with its counter-metric
- the proof bar (proxy, sample, decide-by date) and the instruction to prove
  the real ceiling if the full target is out of reach
- for anything that writes to a system: back up first, dry-run, show the diff,
  wait for approval

## Stop

Stop after the block. This skill never sends emails, enrols contacts, edits CRM
records or calls paid APIs, even if the user's tools allow it. Offer in one
line to run the rewritten prompt as a separate step.

See `references/examples.md` for worked before/afters across the funnel.
