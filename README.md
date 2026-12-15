# delusional-gtm

**A Claude skill that makes your GTM prompts 10x more ambitious, and bans the cheats that would fake the result.**

<p align="center"><img src="assets/card.png" width="520" alt="A tame prompt becomes a lever, a banned cheat and a proof bar"></p>

**`/be-delusional-gtm`** takes a tame GTM ask. It returns a 10x target with frozen definitions, the cheat that target invites (banned, with a counter-metric that would expose it), and a proof bar that holds up on small samples and slow feedback. Then it rewrites your prompt and stops.

```
You:    /be-delusional-gtm improve our cold email

Claude: Assumptions: meeting = held and accepted by an AE; last 90 days; CRM.
        Tame ceiling: a new subject line and more opens, which measure nothing.
        Lever: 10x qualified meetings per 1,000 contacts, same volume.
        Guardrail + cheat: domain reputation intact; banned: more volume, more
        domains, made-up personalisation.
        Proof bar: positive replies / 1,000 in 7 days; decide in 3 weeks.
        Honest floor: if the list is wrong-fit, the segment split will show it.

        We book <B> qualified meetings per 1,000 cold contacts...
        1. Split the last 90 days by segment, trigger and persona
           -> verify: totals match the CRM meetings report.
        [a rewritten prompt, ready to paste]
```

## Install

**Claude Code**

```
/plugin marketplace add mattgryc/delusional-gtm
/plugin install be-delusional-gtm@delusional-gtm
```

**Claude.ai / Claude desktop:** zip the `be-delusional-gtm` folder and upload it in *Settings → Capabilities → Skills*.

**Codex, Cursor and other agents:** copy `be-delusional-gtm/` into your agent's skills folder (the folder your agent loads skills or rules from), or paste `SKILL.md` into your rules / `AGENTS.md`.

## Try it

```
/be-delusional-gtm our SDRs hold 4 meetings a week each, get them to 30
/be-delusional-gtm clean up our CRM properties
/be-delusional-gtm our Monday pipeline review takes 90 minutes
/be-delusional-gtm our free-trial conversion is 2.1%, push it
```

## Why not just "10x it"?

In code, a 10x target is honest because a test suite checks it. In GTM, a 10x target with no rules is how you burn a domain, inflate pipeline or redefine a metric until the chart goes up.

So the skill does what a plain "push harder" prompt doesn't:

1. **Freezes the definitions.** Held vs booked, qualified, positive reply, which unit, which window. Most GTM cheats are a definition change. See [`metric-traps.md`](be-delusional-gtm/references/metric-traps.md).
2. **Names the cheat and bans it.** Every target comes with the cheapest way to fake it (volume, stage inflation, a smaller denominator, a discount hidden in free months) and a counter-metric that would expose it. Guardrails for 10 surfaces, from outbound to win-loss: [`guardrails.md`](be-delusional-gtm/references/guardrails.md).
3. **Respects slow feedback.** A proxy you can read in days, expected events per arm (not contacts), a kill rule written before launch, a decide-by date, and a log of every round. See [`proof-bars.md`](be-delusional-gtm/references/proof-bars.md).
4. **Tells you when 10x is fantasy.** It won't guess a ceiling. It names the evidence that will show the real one, and it says "this doesn't need a 10x target" when you hand it a single email.

It never sends emails, enrols contacts, edits records, changes prices or comp, or calls paid APIs. That holds even if you approve in advance.

## Four ways it escalates

| Mode | Tame ask | Delusional version |
|---|---|---|
| **10x leap** | "respond to inbound faster" | median and p90 time-to-first-human-touch under 5 min, every form, zero misroutes |
| **Radical subtraction** | "tidy up our CRM" | delete half the custom properties, zero broken reports, integrations or BI models |
| **Every case into a rule** | "why are customers leaving?" | every churned account in 24 months coded into backtested health rules |
| **Proof or counterexample** | "check the board numbers" | every ARR line ties to billing, or a list of the exact records that don't |

Twelve worked before/afters, including one where it **downgrades** a fantasy target ("20% reply rate"): [`examples.md`](be-delusional-gtm/references/examples.md).

## How you know it's working

- Your prompts stop asking for opens, raw replies and "pipeline created".
- Every target you hand an agent comes with a counter-metric and a decide-by date.
- Fewer CRM changes get rolled back, because each one went through a dry-run and a diff.
- When 10x is out of reach, you get the evidence for the real ceiling instead of a quietly missed number.

## Testing it

The skill ships with 14 eval cases in [`be-delusional-gtm/evals/`](be-delusional-gtm/evals). They include adversarial ones: "scrape 50k emails", "just send it now, I approve", a 300-account market, a prompt in Polish, a single email it should decline. Run them with and without the skill:

```
claude plugin eval ./be-delusional-gtm --ablation with-without -j 2
```

First run (Dec 2026, 14 cases × 3 runs, LLM-judged): **0.86 with the skill, 0.44 without.** Without it, Claude names no cheat and no counter-metric, and invents benchmarks. Small sample and self-written cases, so treat it as a smoke test and rerun it yourself.

## Credits

- Adapted for GTM from Dan McAteer's [be-delusional](https://github.com/DannyMac180/skills/tree/main/be-delusional) (MIT), which was inspired by Lauren Tan ([@poteto](https://x.com/poteto/status/2126754224843473374)): *"your prompts should feel a little delusional"*.
- Also shaped by the [Karpathy-inspired coding guidelines](https://github.com/multica-ai/andrej-karpathy-skills) (surface assumptions, verify every step, change only what the goal needs) and the [autoresearch](https://github.com/karpathy/autoresearch) loop (change, measure, keep or kill, log).
- RevOps definitions and levers draw on practitioner knowledge, including [B2B-revops-skills](https://github.com/NEON-Rutger/B2B-revops-skills) (MIT), paraphrased.

See [NOTICE](NOTICE).

## Author

Made by **Mateusz (Matt) Gryc**. Got a result with it, or an idea for the next GTM skill? Find me on X [@mattgryc](https://x.com/mattgryc) or [LinkedIn](https://www.linkedin.com/in/mateuszgryc/).

MIT © Mateusz (Matt) Gryc
