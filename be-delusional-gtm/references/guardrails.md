# Guardrails and banned cheats, by surface

Pick the rows that match the surface the task touches. Every rewritten prompt
names at least one guardrail and one banned cheat with its counter-metric.

## Outbound (email, LinkedIn, calls)

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Domain and inbox reputation intact: spam complaints under 0.1% (Gmail/Yahoo bulk-sender guidance), hard bounces under ~2% | More volume, more domains, bought lists | Complaint rate, bounce rate, inbox placement per domain |
| No fabricated personalisation, claims, case studies or customer names | "Saw your post about…" lines the model made up | Spot-check N messages against the source data |
| Opt-out honoured; legal basis per region (GDPR legitimate interest, CAN-SPAM, CASL); platform terms (e.g. LinkedIn limits) | Scraping beyond terms, ignoring unsubscribes | Opt-out processing time, account restrictions |
| Brand voice and offer unchanged unless the task is the offer | Clickbait subjects, fake urgency, "quick question" bait | Negative-reply share, meetings held / booked |
| Outcome = meetings held or qualified opportunities, not raw replies | Counting OOO, "unsubscribe" and "wrong person" as replies | Positive replies and meetings held per 1,000 contacts |

## Inbound and routing

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Every lead gets exactly one owner; zero misroutes | Fast routing to a catch-all queue | Misroute rate, unowned leads |
| Qualification bar unchanged | Faster speed-to-lead by dropping qualification | Lead-to-meeting and meeting-to-opportunity rates |
| No extra form fields or friction for the buyer | Longer forms to "enrich" | Form conversion rate |

## CRM and data

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Zero data loss: backup before writes, read records back by ID after | Deleting fields that a report, workflow or integration still reads | Report/workflow dependency check before and after |
| History is immutable: no backdating, no rewriting closed records | Editing old close dates or amounts to clean a chart | Audit log diff |
| Owners, deals and teams only move with explicit approval | Bulk reassign as a side effect | Owner/deal change count = approved count |
| One record identity rule (e.g. one company ID); no guess-matching | Fuzzy name matching that merges different companies | Merge/duplicate review sample |

## Metrics, pipeline and forecast

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| Metric and stage definitions frozen during the push | Redefining "pipeline", "qualified" or "active" | Definition doc diff = empty |
| Stage entry criteria unchanged | Pushing deals forward to inflate pipeline | Stage conversion and win rate by stage |
| Forecast compared against actuals, not against last forecast | Sandbagging to "improve accuracy" | Forecast vs. closed, per rep, per week of quarter |
| Every number reconciles to its source (invoices, billing, CRM) | Hand-adjusted spreadsheet totals | Reconciliation diff per line |

## Reps and team

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| No added clicks or required fields for reps | Shifting data entry onto reps to make a dashboard work | Fields required per stage, time per update |
| Comp plan neutral | Targets that change who gets paid without a decision | Payout simulation before/after |
| Team signs off before rollout | Silent workflow changes | Adoption rate after 2 weeks |

## Pricing, discounting, CS

| Guardrail | Banned cheat | Counter-metric |
|---|---|---|
| ACV / net revenue retention held | Win rate up by discounting more | Average discount, ACV, payback |
| Contract terms honoured | Retention "up" by blocking cancellations | Complaint/escalation count |
| Customer data used only within its consent | Mining support tickets for outbound | Data-use review |
