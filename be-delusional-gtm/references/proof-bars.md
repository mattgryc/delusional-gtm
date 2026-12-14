# Proof bars for slow, noisy GTM outcomes

Code has a test suite. GTM has small samples, weeks of lag, seasonality and
messy attribution. A 10x target is only useful if the prompt says, before
anything runs, how it will be judged.

## The slow-feedback rule

Every target gets three layers:

1. **Leading proxy, measurable in days.** Time-to-first-touch, positive-reply
   rate, meetings booked, stage-1 conversion, data-quality checks passed.
2. **Outcome, measurable in weeks.** Meetings held, qualified opportunities,
   forecast error at week N of the quarter.
3. **Money, reported but not optimised directly.** ARR, win rate, NRR,
   payback. State the lag window ("judge win rate on deals created in the
   test window, read 90 days later").

## State these before launch

- **Baseline** and where it comes from (report, query, export, date range).
- **Sample and minimum detectable effect.** Example: with ~200 contacts per
  arm you can only see big jumps; that suits a 10x target, not a 15% one.
- **Control.** A/B split, holdout group, or switchback (alternate weeks) when
  a clean split is impossible.
- **Decide-by date** and **kill criteria** ("if positive replies per 1,000
  are below baseline after 600 sends, stop").
- **Seasonality and lag window.** Note holidays, quarter-end, budget cycles.

## When significance is out of reach

Say so, and pick one:

- **Big-effect-only claims.** Only claim the result if it is several times the
  baseline; treat anything smaller as noise.
- **Pre-registered leading indicator** with a threshold written down first.
- **Sequential or Bayesian call**: "probably better, low downside, revisit on
  <date>", with the downside named.
- **Honest floor**: "the ceiling we can prove with N contacts in T weeks is X".

## Proof bars for non-metric work

| Work | Proof bar |
|---|---|
| CRM cleanup / subtraction | Dependency scan (reports, workflows, integrations, forms) is clean; backup path; read-back by ID; zero broken reports a week later |
| Systematization (library, rules) | Coverage: N of N historical cases coded; each rule cites the records it came from; spot-check by a human |
| Proof / reconciliation | Every line ties to source, or a list of the exact records that don't, with reasons |
| Positioning / messaging | Test plan: angles, audience, sample, timeline, kill criteria; e.g. 8 of 10 ICP buyers can repeat the value prop back after one read |
| Campaign plan | Angles tested in parallel, one survivor by a date, the metric that picks it |
