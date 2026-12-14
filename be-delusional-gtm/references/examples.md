# Worked examples

Illustrative baselines, shown as placeholders where a real number would come
from the user's CRM. The shape is what matters: tame ask, lever, guardrail with
the banned cheat, proof bar, honest floor, rewritten prompt.

---

## 1. Outbound: "improve our cold email"

**Tame ceiling:** a new subject line and +10% opens. Opens are a vanity metric.
**Lever:** 10x leap on meetings held per 1,000 contacts, at the same volume.
**Guardrail + cheat:** domain reputation intact; banned: more volume, made-up
personalisation. Counter-metric: complaint and bounce rate per domain.
**Proof bar:** positive replies per 1,000 as the 7-day proxy; 2 arms of ~300;
decide-by in 3 weeks; meetings held read at week 5.
**Honest floor:** if the list itself is wrong-fit, copy won't get 10x; prove it
by showing the reply split by segment.

```
Our cold outbound books <B> meetings held per 1,000 contacts (last 90 days,
from the CRM). Get that to 10x at the same monthly volume or lower.
Start by splitting the last 90 days by segment, trigger and persona to find
where the meetings actually come from, then rebuild list, trigger and offer
around that, not the subject line.
Hard rules: spam complaints stay under 0.1% and hard bounces under 2% on every
domain; no personalisation or claim that isn't in our source data; no new
domains or added volume. Report positive replies per 1,000 as the proxy.
Test: 2 arms of ~300 contacts, decide in 3 weeks, kill an arm that is below
baseline after 600 sends. If 10x is out of reach, show the segment data that
proves the real ceiling.
```

---

## 2. Downgrade case: "get us to a 20% reply rate"

**Tame ceiling:** none, the ask is already big. The problem is the metric.
**Honest floor:** raw reply rate counts out-of-office, "unsubscribe" and "wrong
person". A 20% target invites clickbait and list shrinking. Not 20% replies:
**3x positive replies per 1,000 contacts**, with negative-reply share flat.

```
Don't chase raw reply rate. Our baseline is <B> positive replies per 1,000
contacts (exclude OOO, unsubscribes, wrong person, "not interested").
Triple it at the same volume. Negative-reply share and complaint rate must not
rise. No bait subject lines, no fake urgency, no claims we can't back.
Show the classification rules you used for "positive" before reporting a number.
```

---

## 3. Speed-to-lead: "respond to inbound faster"

**Lever:** 10x leap: median time-to-first-touch from <B> hours to under 5
minutes in working hours, every form, every region.
**Guardrail + cheat:** every lead has exactly one owner, qualification unchanged;
banned: auto-routing to a catch-all queue. Counter-metric: misroutes,
lead-to-meeting rate.

```
Median time from inbound form to first human touch is <B> hours (last 60 days).
Get it under 5 minutes in working hours for every form and region.
Map every inbound path first (forms, chat, demo requests, partner referrals)
and show where time is lost. Hard rules: every lead gets exactly one owner,
zero misroutes, qualification criteria unchanged, no new form fields.
Prove it with a before/after of median and p90 time-to-first-touch and
lead-to-meeting rate over 2 weeks. Any routing change: dry-run on last month's
leads first and show me the assignments before switching anything on.
```

---

## 4. CRM cleanup: "tidy up our CRM properties"

**Lever:** radical subtraction: delete 50% of custom properties.
**Guardrail + cheat:** zero broken reports, workflows, forms or integrations;
history immutable; banned: deleting something still read somewhere.

```
We have <N> custom properties on companies, contacts and deals. Find the half
we can delete without breaking anything.
For every property list: fill rate, last updated, and every report, workflow,
form, list, sequence and integration that reads or writes it. Delete
candidates = zero dependencies and either empty or unchanged for 12 months.
Output a table and a backup plan. Change nothing until I approve; after
approval, export values first, archive, then read back and re-run the
dependency scan. If we can't reach 50%, show which dependencies block it.
```

---

## 5. Churn: "why are customers leaving?"

**Lever:** total systematization: every churned account in 24 months coded
into leading signals, each signal turned into a health rule.
**Guardrail:** customer data used only within its consent; rules cite the
accounts they came from.

```
Take every account that churned in the last 24 months (<N> accounts).
For each, code the signals visible 30-90 days before notice: usage drop,
champion leaving, support tickets, payment issues, missing onboarding steps.
Turn signals that appear in at least 30% of churned and under 10% of retained
accounts into health rules. Every rule cites the accounts behind it.
Coverage bar: N of N churned accounts coded, or a list of the ones with no data.
Backtest each rule on the last 12 months: how early would it have fired, and
how many false alarms on retained accounts?
```

---

## 6. Forecast: "make the forecast more accurate"

**Lever:** 10x leap on forecast error: from ±<B>% to ±5% at week 3 of the quarter.
**Guardrail + cheat:** stage definitions frozen; compare with actual closed;
banned: sandbagging to "improve accuracy".

```
Our week-3 forecast misses actual closed revenue by ±<B>% (last 4 quarters).
Get that to ±5%. Start by rebuilding the last 4 quarters from history: which
deals were in the forecast at week 3, which closed, and why the rest slipped.
Hard rules: stage definitions and entry criteria don't change; accuracy is
measured against actual closed, never against the previous forecast; no
rep-level sandbagging (track forecast vs. closed per rep). Backtest any new
method on the 4 past quarters before proposing it.
```

---

## 7. Messaging (non-agentic): "rewrite our positioning"

**Lever:** proof or counterexample: positioning that 8 of 10 ICP buyers can
repeat back after one read.
**Proof bar:** test plan, not a vibe check.

```
Rewrite our positioning so that 8 of 10 buyers in our ICP can repeat the core
value back in their own words after reading it once.
Start from the last 20 won and 20 lost deals: the words buyers used for the
problem. Write 3 distinct angles, each one sentence plus 3 proof points we can
actually back. Test plan: 10 ICP buyers per angle, one read, ask them to
explain it back; kill any angle under 5 of 10. No invented customer claims.
```

---

## 8. Team process (no data needed): "our pipeline review takes 90 minutes"

**Tame ceiling:** 60 minutes and an agenda. Same meeting, still disliked.
**Lever:** radical subtraction: 90 to 9 minutes, by exception only.
**Guardrail + cheat:** forecast quality holds; banned: moving the work into
pre-reads, side syncs or late-night CRM updates, or tuning exceptions until
nothing qualifies. Counter-metrics: total team minutes (prep + meeting), deals
that slipped without being flagged, forecast error.

```
Our Monday pipeline review takes 90 minutes and nobody gets value from it.
Redesign it to run in 9 minutes or less, by exception, measured against the
90-minute baseline. The CRM is the source of truth for deal status.
Nobody reads status aloud. A deal gets airtime only if it trips an exception
rule (close date pushed, stage stuck past our norm, next step missing or
overdue, large commit deal with no recent activity); propose thresholds from
our data. Every deal discussed leaves with one decision, one owner, one date.
Banned: shrinking the meeting by moving the work elsewhere, or tuning the
exceptions until nothing qualifies. Track weekly: total team minutes on
pipeline review, slipped deals no exception flagged, forecast error vs the 4
weeks before. If any gets worse, the redesign failed. Run 4 Mondays, then
decide. If 9 minutes can't hold the counter-metrics, show the real floor.
Don't change CRM fields, views or automations: show the exact changes and wait
for approval.
```
