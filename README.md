<p align="center">
  <a href="docs/assets/cover.png"><img src="docs/assets/cover.webp" alt="Guided Decisions. Evidence before the call. A skill by Eng. Ahmed Samir." width="100%"></a>
</p>

<h1 align="center">Guided Decisions</h1>

<p align="center"><strong>Make a decision you can explain and act on.</strong></p>

<p align="center">
  <a href="#install">Install</a> · <a href="#quick-start">Quick start</a> · <a href="examples/README.md">Examples</a>
</p>

---

Guided Decisions helps you evaluate a claim or compare options when budget, timing, evidence, or approval could change the answer. Give your agent the choice you’re facing, the constraints, and the evidence you already have.

## When to use it

- **Choose between options.** Compare vendor quotes, rollout sizes, or delivery plans against the same budget, deadline, and requirements.
- **Check a claim.** Ask whether two measurements cover the same users and conditions before using them to justify a change.
- **Revisit a decision.** Bring back an approved plan when a fee, deadline, or requirement changes. The skill identifies what the earlier approval covered and what needs a fresh decision.

## What you get

- Compare options against the same requirements and show the evidence that decides between them.
- Get a recommendation with its next step, including any approval or fact needed before acting.
- Revisit the same decision when a price, deadline, or assumption changes. Keep a project record when you choose to save one.

Routine questions get a short answer. Consequential choices can get a closer comparison with the trade-off and the condition that would change the recommendation.

## Example decision

You approved a 100-seat pilot with a $500 cap. The vendor later adds a mandatory $120 fee and offers 80 seats for $500, including fees. If 80 is your minimum, the recommendation is to choose the 80-seat plan, pending fresh approval. The recommendation explains why the old approval no longer covers the changed terms and makes the new approval step explicit.

Give the agent the decision, your hard requirements, and any quotes, records, or measurements it can check. You can ask for a one-line answer, a comparison, or a decision brief. If you want to resume the decision later, you can opt into project notes.

## Install

Copy the whole [guided-decisions folder](skills/guided-decisions) into your agent’s skill directory. Keep `SKILL.md`, its supporting files, the license, and the notice together. Follow the [installation guide](docs/INSTALLATION.md) for setup and updates.

## Quick start

```text
Use Guided Decisions to choose a vendor for Thursday.
Our cap is $500 including fees. Compare both quotes against the deadline
and budget, explain your recommendation, and say what needs approval.
Keep the answer in this chat.
```

Invoke the skill explicitly by name. In Codex, use `$guided-decisions`. [More example prompts](examples/README.md) cover changed terms and evidence that cannot yet support a claim.

## Guided family

[Guided Build](https://github.com/ahmed-samir-alayan/Guided-Build) · [Guided UI](https://github.com/ahmed-samir-alayan/Guided-UI)

## Author and license

Made by **Eng. Ahmed Samir** · [@ahmed-samir-alayan](https://github.com/ahmed-samir-alayan).

Distributed under the [Reason Call Attribution License 1.0](LICENSE). Guided Decisions was formerly Reason Call. See [NOTICE](NOTICE) for the credit to retain with copies and product integrations.

If it improves your workflow, a GitHub star helps others discover it.
