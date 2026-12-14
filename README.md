# delusional-gtm

**Skills that make Claude think like a delusional GTM engineer, with guardrails so it doesn't torch your domain or your CRM.**

First skill: **`/be-delusional-gtm`**. Give it a tame GTM ask. You get back a 10x target, the cheat it bans, and a proof bar that holds up on small samples.

```
You:    /be-delusional-gtm improve our cold email

Claude: Tame ceiling: a new subject line, +10% opens (vanity metric).
        Lever: 10x meetings held per 1,000 contacts, same volume.
        Guardrail: complaints < 0.1%, bounces < 2%. Banned cheat: more volume,
        made-up personalisation.
        Proof bar: positive replies / 1,000 as 7-day proxy, 2 arms x ~300,
        decide in 3 weeks.

        Our cold outbound books <B> meetings held per 1,000 contacts...
        [a rewritten prompt, ready to paste]
```

## Install

**Claude Code**

```
/plugin marketplace add grycmateusz/delusional-gtm
/plugin install be-delusional-gtm@delusional-gtm
```

**Claude.ai / Claude desktop:** zip the `be-delusional-gtm` folder and upload it in *Settings → Capabilities → Skills*.

**Codex, Cursor and other agents:** copy `be-delusional-gtm/` into your agent's skills folder (e.g. `~/.agents/skills/`), or paste `SKILL.md` into your rules / `AGENTS.md`.

## Why not just "10x it"?

In code, a 10x target with a test suite is a forcing function. In GTM, a 10x target with no rules is how you burn a domain, inflate pipeline or redefine a metric until the chart goes up.

So the skill does three things a generic "push harder" prompt doesn't:

1. **Names the cheat and bans it.** Every target comes with the cheapest way to fake it (volume, stage inflation, sandbagging, new definitions) and a counter-metric that would expose it.
2. **Picks guardrails by surface.** Outbound, inbound routing, CRM data, metrics and forecast, reps, pricing and CS. See [`guardrails.md`](be-delusional-gtm/references/guardrails.md).
3. **Respects slow feedback.** A leading proxy you can read in days, a minimum sample, a decide-by date, and a lag window for revenue metrics. If 10x is fantasy it says so, and gives the real ceiling. See [`proof-bars.md`](be-delusional-gtm/references/proof-bars.md).

It rewrites the prompt and **stops**. It never sends emails, enrols contacts, edits CRM records or calls paid APIs.

## Four ways it escalates

| Mode | Tame ask | Delusional version |
|---|---|---|
| **10x leap** | "respond to inbound faster" | median time-to-first-touch under 5 min, every form, zero misroutes |
| **Radical subtraction** | "tidy up our CRM" | delete half the custom properties, zero broken reports or workflows |
| **Total systematization** | "why are customers leaving?" | every churned account in 24 months coded into backtested health rules |
| **Proof or counterexample** | "check the board numbers" | every MRR line ties to invoices, or a list of the exact records that don't |

Eight worked before/afters, including one where it **downgrades** a fantasy target ("20% reply rate"): [`examples.md`](be-delusional-gtm/references/examples.md).

## Credits

Adapted for GTM from Dan McAteer's [be-delusional](https://github.com/DannyMac180/skills/tree/main/be-delusional) (MIT), which was inspired by Lauren Tan ([@poteto](https://x.com/poteto/status/2126754224843473374)): *"your prompts should feel a little delusional"*. See [NOTICE](NOTICE).

MIT © Mateusz Gryc
