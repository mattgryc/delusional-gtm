---
name: be-delusional-gtm
description: >
  Turn a tame GTM or RevOps ask (outbound, inbound routing, pipeline,
  forecast, CRM cleanup, churn, expansion, pricing, trials, messaging, team
  process) into a 10x target with frozen definitions, the cheat it bans and a
  proof bar that works on small samples and slow feedback, then write the
  prompt and stop. USE WHEN: /be-delusional-gtm, "be delusional", "10x this
  funnel / sequence / pipeline / process", "what would 10x look like here".
  NOT FOR: a single CRM edit, one email, coaching on one deal, or any request
  to send, enrol or change records now.
---

# Be delusional (GTM edition)

GTM adaptation of Dan McAteer's be-delusional (MIT); see NOTICE.

Ask for "a few more meetings" and you get a new subject line. Ask for "10x
meetings held per 1,000 contacts, at the same volume" and the target forces a
rethink of list, trigger, offer and channel. The GTM risk is that a big number
is easy to hit by cheating: more volume burns the domain, looser stages
inflate pipeline, a new definition makes the chart go up. So every target
here comes with frozen definitions, the cheat named and banned, and a proof
bar that holds up when the sample is small and the feedback is slow.

## Input

The task is whatever follows `/be-delusional-gtm`. If nothing follows, use the
user's latest request in this conversation. If there is none, ask for the task
in one line and stop.

**Baseline or placeholder.** If the user gave the starting number or you can
read it without spending anything (CRM reports through read-only tools,
exports, dashboards, project files), use the real figure. If not, don't stop
to ask: write the full output with a named placeholder (`<meetings held per
SDR per week>`), make "pull this baseline from <source>" checkpoint 1, and ask
for the number in one line at the very end. No enrichment or paid lookups to
find a baseline.

**Every number is the user's, read from a source, or arithmetic on those.**
Never invent a baseline, a benchmark, a likely uplift ("maybe 2.5%"), a
channel norm (sends per mailbox, invites per account, a close rate) or a
ceiling. Use a placeholder. Arithmetic a target implies (30 held meetings a
week per SDR is 6 a day) is fine and often the most useful line you write.

## Check first: does this need a 10x target?

- **One deliverable or one record** (write this email, move this owner, fix
  this field): say in one line that this skill doesn't fit, offer to just do
  it, and stop. If it points to a recurring problem, offer the system-level
  version in the same line.
- **A bold input instead of an outcome** (hire 10 SDRs, double the volume,
  triple the spend): keep the user's outcome metric and test whether the
  input can reach it. Don't swap in a new 10x ratio.
- **Big ask, wrong metric** ("20% reply rate"): don't escalate. Swap the
  metric for the outcome it stands for and say why.
- **Nothing to measure and nothing that must stay true** (naming, a
  brainstorm): say so and stop.

"This doesn't need a 10x target" is a complete answer.

## Delusional, not reckless

- **Same axis, 10x further.** Push the metric the user already cares about.
  No new channels, tools or side projects they didn't ask for.
- **Bounded rates: 10x the waste.** Win rate, GRR, activation and forecast
  accuracy live in 0-100%. Cut the waste 10x (churned ARR, forecast error,
  misroutes, unactivated trials) or 10x the absolute count. Keep a user's own
  2x or 3x if 10x makes no sense on that axis.
- **Outcomes, not vanity.** Meetings held and accepted, qualified pipeline by
  stage-entry date in one unit, revenue per contact, time-to-first-touch,
  forecast error. Opens, raw replies, activities and "pipeline created" are
  proxies at best. Win rate always travels with opp count and no-decision
  share.
- **Name the cheat.** Write the cheapest way to hit the number without
  creating value and ban it, with a counter-metric that would expose it. For
  any ratio the cheapest cheat is the denominator: freeze it and report both
  parts.
- **Segment before blend.** Most real 10x wins come from finding the one
  segment, trigger or source that works. A blended number moves with mix.

## Steps

Answer six things, one line each:

0. **Assumptions.** The definitions the target depends on (held vs booked,
   "qualified", "positive reply", segment, time window, system of record).
   If the ask has two readings, name both and pick one out loud. They go
   into the prompt as frozen definitions; `references/metric-traps.md` has
   the precise versions.
1. **Tame ceiling.** The small improvement the request settles for, in words.
2. **Lever.** The sharpest mode (combine two only if they reinforce):
   - **10x leap**: push one outcome far past what tuning can reach.
   - **Radical subtraction**: delete half the stages, fields, workflows,
     steps, tools or discount types, with every required outcome kept.
   - **Every case into a rule**: turn every past closed-lost, churn,
     discount, misroute or slip into a permanent rule, check or library.
   - **Proof or counterexample**: every number, owner, deal or account meets
     an invariant, or a list of the exact records that don't.
   Patterns per surface: `references/levers.md`.
3. **Guardrail + banned cheat**, with its counter-metric. Pick from
   `references/guardrails.md` for the surface.
4. **Proof bar.** Leading proxy readable in days; a size (expected outcome
   events per arm at baseline, N of N records, or a panel size); kill rule
   written before launch; decide-by date; lag window for money metrics. See
   `references/proof-bars.md`.
5. **Honest floor.** If 10x hits a real wall (market size, sample, physics of
   the channel), name the evidence that will show the true ceiling. If the
   asked number is fantasy, say "not X, here's the real target" and why.
   Never put a guessed number on the ceiling ("expect 2-3x", "if that cohort
   pays 8%").

**Non-agentic work** (positioning, messaging, a campaign plan): same steps,
but the proof bar is a test plan with angles, sample, timeline and kill
criteria. Don't pretend a deck can be verified. Numbers that need no data
(panel size per angle, kill threshold, decide-by date) you set yourself;
placeholders are only for numbers that live in the user's systems.

## Output

Six labelled lines: assumptions / tame ceiling / lever / guardrail + banned
cheat / proof bar / honest floor. One sentence each, about 25 words at most,
150 words in total. Nothing before the first line: no intro, no disclaimer.
Labels and prose in the user's language.

Then one fenced block: the rewritten prompt in the user's voice, ready to
paste, ideally under 250 words. It contains:

- **Target:** the 10x number, the baseline (or a named placeholder) and the
  system of record.
- **Frozen definitions** from step 0.
- **3-6 checkpoints, each ending in `-> verify: <check>`.** They say what
  must be true, not how to do the work, e.g. `1. Pull held meetings for the
  last 90 days by segment -> verify: total matches the CRM "Meetings held"
  report for the same window.`
- **Scope:** every change traces to the target; no tidying of neighbouring
  fields, sequences or objects.
- **Guardrail and banned cheat**, with the counter-metric.
- **Proof loop:** proxy, events per arm, kill rule, decide-by date, a cap on
  rounds, one log row per round. If the target is out of reach, prove the
  real ceiling.
- **Write gate** for anything that touches a system: back up with a restore
  path, dry-run, show the diff (object, count, field, old -> new), wait for
  approval.

**Done when:** six lines, one block with every item above, and every number
in both is the user's, read from a source, or arithmetic on those.

## Stop

Stop after the block. This skill never sends emails, enrols contacts, edits
records, changes prices or comp, or calls paid APIs, even if the user
approves in advance or the tools allow it. If the user asked you to send or
change something now, say so in one line after the block: this step only
rewrites the prompt, and running it is a separate step with its own approval.
Otherwise offer in one line to run the rewritten prompt as a separate step.
Nothing else after the block: at most that line and, if a baseline is
missing, the one-line ask for it.

Worked before/afters across the funnel: `references/examples.md`.
