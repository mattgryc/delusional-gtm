# Proof bars for slow, noisy GTM outcomes

Code has a test suite. GTM has small samples, weeks of lag, seasonality and
messy attribution. A 10x target is only useful if the prompt says, before
anything runs, how it will be judged.

## Three layers

1. **Leading proxy, readable in days.** Time-to-first-touch, positive replies,
   meetings booked, day-3 activation, data checks passed.
2. **Outcome, readable in weeks.** Meetings held and accepted, qualified
   opportunities, win rate on a created cohort, forecast error at week N.
3. **Money, reported but not optimised directly.** ARR, NRR and GRR,
   payback. Read it per entry cohort at the p75-p90 of your historical cycle
   length for that segment; younger cohorts are not yet decided, not failed.

## State these before launch

- **Baseline** and its source (report, query, export, date range).
- **Expected events per arm.** Count outcomes, not contacts: at baseline
  rate r, N contacts give about N × r events per arm. If that is a handful,
  only a several-times effect can show; run bigger arms or claim big effects
  only.
- **Control.** A/B split or holdout. Switchback (alternating weeks) suits fast
  feedback like routing and SLAs, not cycle-length outcomes: reps learn and
  deals span weeks.
- **Kill rule**, event-based: "stop an arm once it has had the chance to
  produce K baseline-expected events and is still below baseline". A kill
  rule on raw sends kills winners by noise.
- **Decide-by date, seasonality and lag window.** Holidays, quarter-end,
  budget cycles.

## Run it as a loop

Each round: one change → measure on the proxy → keep or kill by the rule
written before launch → one row in the log. One change per arm per round:
change list, copy and cadence together and you can't tell what worked. Cap
the rounds (e.g. three 2-week rounds before the decide-by date).

| Round | Dates | Hypothesis | The one change | Arm / events expected | Proxy vs baseline | Counter-metric | Keep / kill |
|---|---|---|---|---|---|---|---|

Killed rows stay in the log. They are the evidence for the honest floor.

## Biases to name

- **Regression to the mean:** pick the worst rep or segment and it improves
  on its own.
- **Novelty:** a new sequence or flow does well at first.
- **Selection:** "deals with a mutual action plan win more" because healthy
  deals get the plan.
- **Survivorship:** churn studies built only on accounts that left data.
- **Look-ahead leakage:** backtests that use data from after the event.
- **Mix shift:** a blended rate moves because the segment mix moved.

## When significance is out of reach

Say so, and pick one:

- **Big effects only.** Claim the result only if it is several times the
  baseline; treat anything smaller as noise.
- **Pre-registered leading indicator** with a threshold written down first.
- **Low-downside call:** "probably better, cheap to reverse, revisit on
  <date>", with the downside named.
- **Honest floor:** "the most we can prove with N contacts in T weeks is a
  change of X".

## Proof bars for non-metric work

| Work | Proof bar |
|---|---|
| CRM cleanup / subtraction | Dependency scan clean (reports, workflows, forms, integrations, API mappings, BI models, formulas); write-once fields excluded; restore path; read-back by ID; zero broken reports a week later |
| Every case into a rule | Coverage: N of N cases coded, with counts not only percentages; each rule cites its records; spot-check by a human |
| Proof / reconciliation | Every line ties to source, or a list of the exact records that don't, with reasons |
| Positioning / messaging | Test plan: angles, audience, sample, timeline, kill criteria; a behavioural proxy (first call → next step, reply → meeting by variant), not only recall |
| Campaign plan | Angles tested in parallel, one survivor by a date, the metric that picks it |
