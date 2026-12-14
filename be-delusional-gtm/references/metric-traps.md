# Metric traps and definitions to freeze

Most GTM cheats are a definition change. Before setting a target, write the
metric's spec and freeze it in the prompt.

## Spec template

```
Metric:
Numerator:        exact object + filter
Denominator:      exact object + filter (frozen)
Excludes:         duplicates, internal/test, renewals, partners, ...
Time anchor:      cohort by created date | period by closed date | snapshot at week N
Unit:             ARR | ACV | TCV | MRR | count (+ currency, FX rule)
Segment cut:      reported next to the blend
Source of truth:  report or query + date range
```

## Cross-cutting rules

- **Ratios report both parts.** A ratio that rises while its numerator falls
  is a failed test.
- **Segment before blend.** Mix shift is the most common fake improvement.
- **One unit per metric.** Name ARR / ACV / TCV / MRR and currency.
- **Cohort, not calendar, for anything with lag.** Read conversion and
  retention per entry cohort at a fixed age; younger cohorts are not yet
  decided, not failed.
- **Bounded rates: 10x the waste**, never the percentage.

## Traps

| Metric | Define it as | Cheat to ban |
|---|---|---|
| Pipeline created vs qualified | Created = opps created in period, any stage. Qualified = opps entering the first gated stage, dated by stage-entry date | Stage-0 placeholders, reopened closed-lost, duplicate opps per account, amount edits counted as new pipeline |
| Pipeline value | One unit across all opps (usually first-year ARR or ACV) | Mixing TCV, MRR and ARR in Amount; multi-year TCV inflating pipeline |
| Coverage | Open qualified pipeline closing in the period ÷ *remaining* target; required coverage from your own historical stage win rates | A flat "3x" rule; all open pipeline ÷ full target |
| Meetings | Booked (scheduled), held (took place), qualified (AE accepted) | Credit at booking, reschedules counted twice, hidden no-shows |
| Replies | Positive = interest or a referral to the right person | Raw reply rate incl. OOO, bounces, unsubscribes, "not interested" |
| Opens | Unreliable: privacy proxies pre-fetch images | Any target or test decided on opens |
| Win rate | Name the variant: won ÷ (won + lost) of closed, or won ÷ all opps in a created cohort; count or value; exclusions named | Closing losses as "disqualified", late opp creation; report opp count and no-decision share beside it |
| Cohort vs blended conversion | Cohort = of entries in period P, share converted within N days | Blended rates that move with mix and timing (Simpson's paradox) |
| Sales cycle | Median and p75/p90 from a defined start to close, won and lost separately | Averages, a moved start event, won-only cycles |
| Forecast error | Fixed snapshot (call at week N). Signed bias = (F − A) ÷ A; absolute error = abs(F − A) ÷ A; across reps Σ abs(F − A) ÷ Σ A | Measuring against the previous forecast or target; absolute error alone (hides sandbagging); misses slid to next quarter |
| NRR vs GRR | Cohort live at window start. NRR = (start + expansion − contraction − churn) ÷ start. GRR = (start − contraction − churn) ÷ start, max 100% | New logos in the numerator, price uplifts as expansion, NRR shown without GRR |
| Churn | Logo churn and revenue churn (incl. contraction), voluntary vs involuntary. Monthly to annual: 1 − (1 − m)^12 | Recoding churn as pause, free tier or downgrade; 12 × m |
| ARR vs bookings | ARR = annualised recurring value of live subscriptions; bookings = signed value in period | One-time fees, services or signed-not-started counted as ARR |
| CAC and payback | Fully loaded S&M ÷ new customers, spend lagged to the cycle; payback on gross margin | Paid-media-only CAC; payback on revenue |
| Speed-to-lead | Form submit to first human two-way attempt, business-hours clock frozen, median and p90 | Auto-reply or routing time as the "touch"; median only |
| Activation / TTFV | One observable event proving value on the customer's own data, as a distribution | Go-live or training completion as activation |
| Trial conversion | Name the denominator (signups, trial starts, activated); cohort by start date with a fixed grace window | Card-gating to raise %, counting refunded conversions |
| MQL / SQL / SQO | Scoring threshold versioned; SQO = passes the first sales gate | Lowering the threshold to hit the MQL number; recycled leads re-counted |
| Sourced vs influenced | Sourced: one source per opp by a frozen rule | Summing influenced across teams; influenced shown as sourced |
| Data quality | Completeness, accuracy (sampled against truth), consistency, timeliness, uniqueness | Fill rate or match rate reported as accuracy |
| Discount | Effective discount over the full term incl. non-price concessions, value-weighted | Average of the discount field |
| Quota attainment | Credited bookings ÷ quota as a distribution across ramped reps | Average attainment; double-credited splits |
