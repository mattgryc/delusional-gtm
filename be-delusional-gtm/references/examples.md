# Worked examples

Baselines are placeholders where a real number would come from the user's
systems. The shape is what matters: six short lines, then one prompt block
with frozen definitions, checkpoints that verify, the banned cheat, the proof
loop and the write gate.

---

## 1. Outbound: "improve our cold email"

**Assumptions:** meeting = held and accepted by an AE; last 90 days; CRM is the source; all segments.
**Tame ceiling:** a new subject line and more opens, which measure nothing.
**Lever:** 10x leap on qualified meetings per 1,000 contacts, at the same volume.
**Guardrail + banned cheat:** domain reputation intact; banned: more volume, more domains, made-up personalisation. Counter-metric: complaint and bounce rate per domain.
**Proof bar:** positive replies per 1,000 as the 7-day proxy; arms sized to expect enough baseline events; decide in 3 weeks; meetings read at week 5.
**Honest floor:** if the list is wrong-fit, copy can't get 10x; the reply split by segment will show it.

```
We book <B> qualified meetings per 1,000 cold contacts (held and accepted by
an AE, last 90 days, CRM). Get that to 10x at the same monthly volume or lower.
Definitions are frozen: positive reply = interest or a referral to the right
person; OOO, bounces, unsubscribes and "not interested" don't count.
1. Split the last 90 days by segment, trigger and persona -> verify: totals
   match the CRM meetings report for the same window.
2. Name where meetings actually come from and rebuild list, trigger and offer
   around that -> verify: every claim in the copy traces to a source field.
3. Test 2 arms against the current sequence -> verify: before launch, state
   the positive replies each arm should produce at baseline.
4. Decide -> verify: the kill rule below was applied as written.
Scope: no new channels, domains or tools.
Banned: more volume or domains, invented personalisation. Complaint rate
stays under 0.1% on every domain; report bounces and placement weekly.
Kill an arm still below baseline once it has had the chance to produce <K>
baseline-expected positive replies. Max 3 rounds, one change per round, one
log row each. Decide 3 weeks after launch; read held meetings at week 5.
If 10x is out of reach, show the segment data that sets the real ceiling. Don't enrol or send anything: show the plan and wait.
```

---

## 2. Downgrade: "get us to a 20% reply rate"

**Assumptions:** "reply" here means any reply, which is the problem.
**Tame ceiling:** none, the ask is already big. The metric is wrong.
**Lever:** swap the metric: positive replies per 1,000 contacts.
**Guardrail + banned cheat:** banned: bait subjects, fake urgency, shrinking the list to lift the rate. Counter-metric: negative-reply share, contacts per month.
**Proof bar:** positive replies per 1,000 with the classifier rules published first.
**Honest floor:** not 20% raw replies. Set the real target once the classifier shows today's positive rate.

```
Don't chase raw reply rate. Our baseline is <B> positive replies per 1,000
contacts (positive = interest or a referral; exclude OOO, unsubscribes, wrong
person, "not interested").
1. Write the classifier rules and re-score the last 90 days -> verify: I
   approve the rules before any number is reported.
2. Propose the target from that baseline -> verify: it is a multiple of the
   positive rate, at the same contact volume.
3. Test copy and list changes -> verify: contacts per month are not lower.
Banned: bait subjects, fake urgency, claims we can't back, smaller lists.
Negative-reply share and complaint rate must not rise. Decide by <date>.
Send nothing.
```

---

## 3. Speed-to-lead: "respond to inbound faster"

**Assumptions:** clock = form submit to first human two-way attempt; working hours as defined today per region; last 60 days.
**Tame ceiling:** a Slack alert and a faster median, while the slow tail stays slow.
**Lever:** 10x leap: median and p90 from <B> hours to under 5 minutes in working hours, every form.
**Guardrail + banned cheat:** one owner per lead, qualification unchanged; banned: auto-replies counted as touches, routing to a catch-all queue. Counter-metric: misroutes, lead-to-qualified-opportunity rate.
**Proof bar:** before/after of median and p90 over 2 weeks, spot-check of logged touches.
**Honest floor:** after-hours leads may set the real limit; the after-hours share will show it.

```
Median and p90 time from inbound form submit to first human two-way attempt
are <B50> and <B90> hours (last 60 days). Get median and p90 under 5 minutes in working hours,
every form and region. Working hours stay as defined today; auto-replies,
sequence enrolments and routing timestamps don't count as touches.
1. Map every inbound path -> verify: lead counts per path sum to the total.
2. Show where time is lost, per path -> verify: p90 reported, not only median.
3. Propose routing changes and dry-run them on last month's leads -> verify:
   every lead gets exactly one owner; known accounts go to their owner.
4. Run 2 weeks -> verify: a sample of logged touches checks out.
Banned: catch-all queues, dropping qualification, new form fields.
Counter-metrics: misroutes, lead-to-qualified-opportunity rate.
If 5 minutes can't hold, show the after-hours share that sets the floor.
Switch nothing on until I've seen the dry-run assignments.
```

---

## 4. CRM cleanup: "tidy up our CRM properties"

**Assumptions:** custom properties on companies, contacts and deals; "unused" = nothing reads it, not "nobody edits it".
**Tame ceiling:** delete a few obviously empty fields.
**Lever:** radical subtraction: delete half the custom properties.
**Guardrail + banned cheat:** zero broken reports, workflows, integrations or BI models; banned: deleting something still read, or write-once fields. Counter-metric: dependency scan before and after.
**Proof bar:** clean scan, restore path, zero broken reports a week later.
**Honest floor:** if dependencies block 50%, the blocking list is the result.

```
We have <N> custom properties on companies, contacts and deals. Find the half
we can delete without breaking anything.
1. For every property list fill rate, last updated, and everything that reads
   or writes it: reports, workflows, forms, lists, sequences, integrations,
   API mappings, warehouse/BI models, formulas -> verify: scan covers all N.
2. Exclude write-once fields (integration IDs, original source, first touch,
   consent) -> verify: they appear in a separate keep list.
3. Candidates = zero dependencies -> verify: each has its scan result.
4. Plan: announce -> hide -> archive -> delete, with a restore-by-ID path
   -> verify: one property restored from backup in a dry run.
Scope: properties only; no changes to records, pipelines or workflows.
Change nothing until I approve the table. Decide by <date>. If we can't
reach 50%, show which dependencies block it.
```

---

## 5. Churn: "why are customers leaving?"

**Assumptions:** churn = logo loss, voluntary only (failed payments handled separately); signals dated before notice date; last 24 months.
**Tame ceiling:** a survey and a list of reasons from the cancellation form.
**Lever:** every case into a rule: every churned account coded into leading signals, each turned into a health rule.
**Guardrail + banned cheat:** rules cite the accounts behind them; banned: signals taken from after notice (look-ahead). Counter-metric: false alarms on retained accounts.
**Proof bar:** N of N churned accounts coded; backtest on the last 12 months.
**Honest floor:** accounts with no usage data can't be coded; their count limits what any rule can catch.

```
Take every account that voluntarily churned in the last 24 months (<N>
accounts; failed payments are a separate list).
1. For each, code signals visible 30-90 days before the notice date: usage
   drop, champion left, tickets, missing onboarding steps -> verify: no
   signal is dated after notice.
2. Keep signals far more common in churned than retained accounts -> verify:
   report counts, not only percentages.
3. Turn them into health rules -> verify: each rule cites its accounts.
4. Backtest on the last 12 months -> verify: lead time and false alarms on
   retained accounts reported per rule.
Coverage: N of N coded, or a list of accounts with no data. Customer data
stays within its consent. Decide by <date>. Don't create CRM fields or
alerts: propose them.
```

---

## 6. Forecast: "make the forecast more accurate"

**Assumptions:** error = absolute % error vs actual closed, call at week 3; signed bias reported too; last 4 quarters.
**Tame ceiling:** a weekly forecast call and a new spreadsheet.
**Lever:** 10x leap on error: from <B>% to <B/10>% at week 3.
**Guardrail + banned cheat:** stage definitions frozen; banned: sandbagging, sliding misses to next quarter. Counter-metric: signed bias per rep, slip count.
**Proof bar:** backtest on 4 past quarters before proposing anything.
**Honest floor:** if a few deals make up most of the quarter, the band is a bet on those deals; their share will show the floor.

```
Our week-3 forecast misses actual closed revenue by <B>% (absolute % error,
last 4 quarters). Get that to <B/10>%.
1. Rebuild the last 4 quarters from history snapshots -> verify: week-3
   totals match what was called at the time.
2. Code every miss: slip, loss, size change, new -> verify: misses sum to
   the error.
3. Compute the share of each quarter in the top <N> deals -> verify: shown
   before any target band is set.
4. Backtest any new method on the 4 quarters -> verify: signed bias and
   absolute error per rep, not only the total.
Stage definitions and entry criteria don't change. Accuracy is measured
against actual closed, never against the previous forecast or target.
Banned: sandbagging, sliding misses to next quarter. Decide by <date>.
```

---

## 7. Messaging (non-agentic): "rewrite our positioning"

**Assumptions:** ICP as defined today; buyer words from call transcripts and email threads, not rep notes.
**Tame ceiling:** a new tagline and a refreshed homepage.
**Lever:** 10x cut in first calls that end with no next step, by angle, with recall as an early check.
**Guardrail + banned cheat:** no claim without a proof point; banned: invented customer claims. Counter-metric: claims with no source.
**Proof bar:** test plan: 3 angles, sample per angle, kill rule, date.
**Honest floor:** if no angle moves the next-step rate, the problem is fit or offer, not words.

```
Rewrite our positioning and prove it on behaviour, not vibes.
1. Pull the words buyers used for the problem in the last 20 won and 20 lost
   deals, from transcripts and threads -> verify: each quote has a source.
2. Write 3 distinct angles, one sentence plus 3 proof points each -> verify:
   every proof point is something we can back.
3. Recall check: 10 ICP buyers per angle explain it back after one read
   -> verify: kill any angle under 5 of 10.
4. Run surviving angles in first calls -> verify: next-step rate per angle
   with the number of calls behind it.
Banned: invented claims or customer names. Decide by <date>.
```

---

## 8. Team process (no data needed): "our pipeline review takes 90 minutes"

**Assumptions:** the CRM is the source of truth for deal status; "team minutes" includes prep.
**Tame ceiling:** 60 minutes and an agenda. Same meeting, still disliked.
**Lever:** radical subtraction: 90 to 9 minutes, by exception only.
**Guardrail + banned cheat:** forecast quality holds; banned: moving the work into pre-reads or side syncs, tuning exceptions until nothing qualifies. Counter-metrics: total team minutes, slipped deals nobody flagged, forecast error.
**Proof bar:** 4 Mondays against the 4 before.
**Honest floor:** if 9 minutes can't hold the counter-metrics, the log shows the real floor.

```
Our Monday pipeline review takes 90 minutes and nobody gets value from it.
Redesign it to run in 9 minutes or less, by exception. Nobody reads status
aloud; the CRM is the source of truth.
1. Propose exception rules (close date pushed, stage stuck past our norm,
   next step missing or overdue, large commit with no recent activity)
   -> verify: thresholds come from our own data.
2. Replay the last 4 weeks of deals through the rules -> verify: list which
   deals would have been discussed and which slipped unflagged.
3. Every deal discussed leaves with one decision, one owner, one date
   -> verify: logged per meeting.
4. Run 4 Mondays -> verify: total team minutes (prep + meeting), unflagged
   slips and forecast error vs the 4 weeks before.
Banned: moving the work elsewhere, tuning exceptions until nothing qualifies.
If any counter-metric gets worse, the redesign failed. Don't change CRM
fields, views or automations: show the exact changes and wait for approval.
```

---

## 9. Expansion: "grow upsell from existing customers"

**Assumptions:** expansion = recurring increase from customers live at window start; price uplifts, prepay and services excluded; billing is the source.
**Tame ceiling:** an upsell email to every customer.
**Lever:** 10x leap on expansion ARR from accounts that hit a usage, seat or entity trigger.
**Guardrail + banned cheat:** GRR held; banned: reclassified revenue as expansion, pitching at-risk accounts. Counter-metric: GRR, churn of expanded accounts at next renewal.
**Proof bar:** trigger-fired accounts with an expansion conversation within 14 days as the proxy; ARR per cohort after a renewal cycle.
**Honest floor:** unbought whitespace caps expansion; if it is under 10x the baseline, that is the ceiling.

```
Expansion ARR from existing customers is <B> per quarter (last 4 quarters,
billing, recurring only). Get expansion from trigger-fired accounts to 10x.
1. Estimate whitespace per account (seats, modules, entities) -> verify:
   whitespace total shown before any target is set.
2. Find the usage, seat or entity events that preceded past expansions
   -> verify: each trigger cites the expansions behind it.
3. Propose triggers with a named owner and a 14-day response rule
   -> verify: every trigger has an owner and a response deadline.
Banned: counting price uplifts, prepay, services or reactivations as
expansion; pitching accounts with an open risk flag; discounting the base
contract to win an upsell. GRR must not fall. Decide by <date>.
Don't create deals, tasks or workflows: show the trigger list and wait.
```

---

## 10. Discounting: "reps are discounting too much"

**Assumptions:** effective discount = 1 − net contract value ÷ list value of delivered scope over the term, incl. free months, seats, services, payment terms; signed quotes, last 2 quarters.
**Tame ceiling:** manager approval above <X>%, which reps route around with free months.
**Lever:** radical subtraction: from ad-hoc concessions to 3 bands with expiry; effective discount halved.
**Guardrail + banned cheat:** win rate and cycle held on comparable deals; banned: hiding discount in other concessions, letting price-sensitive deals stall. Counter-metric: effective discount, win rate, no-decision share.
**Proof bar:** deals created after the change, read at the p75 cycle length.
**Honest floor:** if buyer interviews show price-to-value losses, it's price or packaging, not discipline.

```
Our effective discount on new deals is <B>% (definition above, last 2
quarters, signed quotes). Cut it in half without lowering win rate.
1. Code every discounted deal: concession type, reason, approver, expiry,
   renewal behaviour -> verify: concessions outside the discount field are
   counted in full.
2. Propose at most 3 bands, each with approver, expiry and what we get back
   -> verify: every past deal maps to a band or is listed.
3. Test on deals created after <date> -> verify: read at our p75 cycle.
Win rate, cycle length and no-decision share must not worsen. If losses are
price-to-value (from buyer interviews, not the loss dropdown), say so and
stop. Don't change CPQ, approval rules or fields: propose and wait.
```

---

## 11. PLG trial: "improve our free trial conversion"

**Assumptions:** denominator = all signups, as today; activation event to be proven, then frozen; cohorts by signup week.
**Tame ceiling:** new onboarding emails and a couple of points of trial-to-paid.
**Lever:** 10x cut in signups that never reach activation within 3 days, by shrinking the trial to the workflow that predicts paid.
**Guardrail + banned cheat:** no card-gating, no dark patterns, activation not redefined. Counter-metric: paid accounts per 1,000 signups, refunds, 60-day churn of converters.
**Proof bar:** day-3 activation per cohort; holdout on the current flow; events per arm stated before launch.
**Honest floor:** wrong-fit signups can't activate; activation split by fit shows the reachable ceiling.

```
<U> of every 1,000 signups never reach our activation event within 3 days
(last 90 days, product analytics, cohort by signup week). Cut that 10x.
1. Prove which single early event best separates trials that paid -> verify:
   its definition is written down and doesn't change after this step.
2. Cut every step between signup and that event -> verify: flow diff shown.
3. Test against a holdout on the current flow -> verify: expected activation
   events per arm stated before launch.
Denominator stays all signups. Banned: card requirement, signup gating,
auto-conversion, hard-to-cancel flows. Report paid per 1,000 signups,
refunds and 60-day churn next to activation. Decide after <N> weeks.
Don't ship product or billing changes: show the flow diff and wait.
```

---

## 12. Ramp: "get new reps productive faster"

**Assumptions:** qualified = passes our stage-1 gate; cold start, same lead sources as tenured reps; last <N> hires.
**Tame ceiling:** another week of onboarding sessions.
**Lever:** 10x leap on time to first qualified opportunity, by gating ramp on evidence instead of the calendar.
**Guardrail + banned cheat:** banned: feeding new reps inbound or house accounts, lowering the gate for them. Counter-metric: lead-source mix per cohort, gate pass rate.
**Proof bar:** weekly gate status; hires are few, so big effects only, with n stated.
**Honest floor:** the fastest tenured rep's cold-start time is the real limit.

```
New AEs take <B> weeks from start date to their first qualified opportunity
(last <N> hires, CRM; qualified = passes our stage-1 gate). Cut that 10x.
1. Reconstruct each past hire's first 90 days -> verify: certification dates,
   first calls and first opp per hire, from records.
2. Design an evidence-gated 30-60-90 (scored pitch, scored discovery, first
   gate-passing opp) -> verify: each gate has pass, remediate and stop.
3. Compare cohorts within lead source -> verify: same source mix as tenured.
Nobody is "ramped" by date; the gate is identical for everyone. We hire few
people: claim only big effects, state n. If 10x is out of reach, show the
fastest cold-start time of our best tenured rep as the floor. Decide by
<date>. Don't change
quotas, territories or comp: propose and wait.
```
