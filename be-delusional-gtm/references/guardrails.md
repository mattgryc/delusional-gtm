# Guardrails and banned cheats, by surface

Pick the rows that match the surface the task touches. Every rewritten prompt
names at least one guardrail and one banned cheat with its counter-metric.
Thresholds are either public rules (named) or placeholders for your own.

## Outbound (email, LinkedIn, calls)

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Domain and inbox reputation intact: spam complaint rate under 0.1%, never reaching 0.3% (Gmail and Yahoo sender requirements); hard bounces under your own threshold | More volume, more domains, secondary-domain fleets to absorb burn, bought lists | Complaint rate, bounce rate, inbox placement per domain |
| SPF, DKIM and DMARC aligned before any volume test; one-click unsubscribe where bulk-sender rules apply | Testing copy on a domain that fails auth, then blaming copy | Auth pass rate per sending domain |
| Provider complaint dashboards show nothing at low volume: "no data" is not "no complaints" | Reporting "0% spam" from an empty postmaster tool | Seed or placement tests, negative-reply share, block and bounce codes |
| No fabricated personalisation, claims, case studies or customer names, from humans or agents | "Saw your post about…" lines the model made up | Spot-check N messages against the source data |
| Opt-out honoured; legal basis per region (GDPR legitimate interest, CAN-SPAM, CASL); platform terms | Scraping beyond terms, ignoring unsubscribes | Opt-out processing time, account restrictions |
| Brand voice and offer unchanged unless the task is the offer | Clickbait subjects, fake urgency, "quick question" bait | Negative-reply share, held / booked |
| Outcome = meetings held and accepted as qualified, not raw replies | Counting OOO, "unsubscribe" and "wrong person" as replies; booking junk meetings | Positive replies and qualified meetings per 1,000 contacts, no-show rate |

## Inbound and routing

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Every lead gets exactly one owner; known accounts go to their owner | Fast routing to a catch-all queue; round-robin that hands a customer's lead to a stranger | Misroute rate, unowned leads, leads routed to non-owners on owned accounts |
| Clock runs from form submit to first human two-way attempt; business hours frozen per region | Counting the auto-reply, sequence enrol or routing timestamp as the touch; redefining working hours | Submit-to-human median **and** p90; spot-check of logged touches |
| Qualification bar unchanged | Faster speed-to-lead by dropping qualification | Lead-to-qualified-opportunity rate |
| Form friction changes judged on lead quality, not only volume | Cutting fields to lift form conversion while quality drops | Form conversion **and** lead-to-qualified-opportunity |

## CRM and data

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Zero data loss: backup with a restore-by-ID path before writes, read records back after | Deleting a field that a report, workflow, integration, API mapping or BI model still reads | Dependency scan before and after |
| Write-once fields kept (integration IDs, original source, first touch, consent) | Treating "unchanged for 12 months" as unused | Write-once field list excluded from candidates |
| History is immutable: no backdating, no rewriting closed records | Editing old close dates or amounts to clean a chart | Audit log diff |
| Owners, deals and teams only move with explicit approval | Bulk reassign as a side effect | Owner/deal change count = approved count |
| One record identity rule; no guess-matching | Fuzzy name matching that merges different companies | Merge sample review, unmerge requests |
| Filled is not correct: accuracy by sample audit; enrichment never overwrites verified values; provenance per field | "Coverage 95%" from a provider that guesses; waterfalls that overwrite good data | Sampled accuracy per field and provider, overwrite count |
| Paid lookups budgeted; dedupe before paying | Re-enriching the same records or junk | Cost per usable enriched record |

## Metrics, pipeline and forecast

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Metric and stage definitions frozen (spec in `metric-traps.md`) | Redefining "pipeline", "qualified" or "active" | Definition diff = empty |
| Stage entry criteria unchanged; one unit in Amount | Pushing deals forward; TCV in an ARR field; duplicate or split opps; reopened closed-lost as new | Stage conversion by cohort, qualified pipeline by stage-entry date |
| Forecast compared against actuals at a fixed snapshot | Sandbagging; sliding misses to next quarter | Signed bias and absolute error per rep; slip count; closed revenue never in commit |
| Every number reconciles to its source (billing, CRM) | Hand-adjusted spreadsheet totals | Reconciliation diff per line |
| Same definitions as last period, or restated history with a note | Quietly changing ARR, NRR or churn definitions between board decks | Restatement log; segment table beside every headline |

## Marketing ops, ABM, attribution

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| MQL/SQL definitions and scoring version frozen | Lowering the threshold to hit the MQL number | MQL → SQO rate, scoring-version diff |
| Sourced and influenced reported separately | Every team claiming the same deal | Sum of claimed pipeline ÷ actual pipeline |
| Target account list frozen for the test window | Swapping in accounts already engaging | List diff; opps from the original list only |
| ABM outcome = qualified opps from target accounts | Reporting reach, impressions or "influenced" accounts | Opps, win rate and cycle, target vs non-target |

## PLG, trials, onboarding

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Conversion denominator fixed as baselined | Requiring a card or gating signup so fewer, hotter trials convert | Paid accounts per 1,000 signups |
| Activation event frozen, measured on the customer's own data | Redefining activation as an easier event; counting go-live or training | Definition diff; accounts live but idle after N weeks |
| No dark patterns: easy cancel, clear auto-renew and price | Auto-converting silent trials, hard-to-cancel flows | Refunds, early churn, chargebacks |
| POCs have written success criteria, owners and an end date | Open-ended pilots to inflate "active evaluations" | Evaluations past their end date with no decision |
| Time-to-value reported as a distribution | Excluding hard implementations from the median | p90 TTFV, excluded-account list |

## Retention, expansion, renewals

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| GRR held; no expansion pitch to at-risk accounts | Masking churn with expansion from survivors | GRR and logo churn beside NRR |
| Expansion = recurring increase from the starting cohort | Counting price uplifts, prepay, services or reactivations as expansion | Expansion split: volume vs price vs reclassified |
| Contract and notice terms honoured; regional cancellation law respected | Retention "up" by blocking or slow-walking cancellations | Cancellation handling time, complaints |
| Churn classified honestly; involuntary churn split out | Recoding churn as pause, free tier or downgrade | Paused/free accounts that never come back |
| Discount is the last save lever and buys something back | Saving every account with a discount | Concession cost per saved dollar; next-renewal outcome |
| Customer data used only within its consent | Mining support tickets for outbound | Data-use review |

## Pricing and deal desk

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| New business: ACV and effective discount held. Base: GRR held | Win rate up by discounting more | Effective discount, ACV, GRR |
| Effective price includes every concession | Moving discount into free months, extra seats, services, payment terms or ramped year-1 pricing | Effective discount over the full term |
| Win rate and cycle held while discount falls | Letting price-sensitive deals stall out of the quarter | Win rate, cycle, no-decision share on comparable deals |
| Every discount has reason, approver and expiry; approval stays fast | Orphan discounts that roll over; discipline by slowness | Renewal price on discounted deals; quote-approval time |
| Existing contracts honoured; price changes with notice | Retroactive repricing | Price-increase churn by cohort |

## Reps, comp, hiring

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| No added clicks or required fields for reps | Shifting data entry onto reps to make a dashboard work | Fields required per stage, time per update |
| Comp neutral unless comp is the task; then modelled at several attainment levels before rollout | Targets that change who gets paid without a decision; a plan nobody simulated | Payout simulation vs budget per scenario |
| No retroactive change to closed periods; paid on net value | Changing crediting after the fact; double-crediting splits | Sum of credited ÷ actual bookings; disputes per period |
| Ramp judged on evidence gates; cohorts compared on the same lead sources | Declaring reps ramped on a date; feeding new reps inbound or house accounts | Gate pass record; lead-source mix per cohort |
| Capacity planned in ramped-equivalent reps; hiring bar fixed | Counting heads as capacity; skipping hiring steps for speed | Plan vs ramped capacity; retention of the hiring cohort |
| Team signs off before rollout | Silent workflow changes | Adoption after 2 weeks |

## Win-loss and closed-lost revival

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Loss reasons from buyer evidence (transcripts, threads, interviews by someone other than the rep), several drivers per deal | Coding from the CRM dropdown; the rep interviewing their own loss | CRM reason vs interview finding for the same deals |
| Revival only for engaged-then-quiet contacts; opt-outs honoured | Re-mailing cold lists and calling it revival | Share of sends with a dated prior engagement |
| Revived pipeline tagged | Reopening closed-lost as "new pipeline" | Revived vs net-new split |
