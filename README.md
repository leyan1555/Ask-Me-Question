# ask-me-question

**Make the agent ask before it builds.**

A gate skill for coding agents: it turns a request into confirmed decisions, a locked definition of done, and a delivery that proves itself. No more confident work on the wrong problem.

Most agent failures are not coding failures. They are requirement failures: the agent guesses a scope, skips a constraint, or calls something done without evidence. `ask-me-question` blocks the start until those decisions are made by you, in popup questions, and checks the result against the criteria you confirmed.

## What it does

- Opens a gate on `/ask-me-question`, or on an explicit "ask me first".
- Reads the repo, docs, and environment before asking, so it never asks what it could look up.
- Asks 1–4 questions per round. Each is one real decision, with a recommendation and its tradeoff.
- Reads back a spec: goal, deliverable, scope, done-when, constraints, risks, decisions.
- Challenges a plan that will break or waste work, with evidence and an alternative, not a lecture.
- Self-checks every acceptance criterion, runs the verification, and uses an independent subagent review for multi-step or high-risk work.
- Reports failed criteria honestly instead of calling them done.

## Install

```bash
npx skills add leyan1555/Ask-Me-Question
```

Manual install: copy `SKILL.md` to `~/.agents/skills/ask-me-question/SKILL.md`.

## Usage

```text
Add a CSV export button to the transactions table. /ask-me-question
```

Or, in words:

```text
先问我问题，再写这篇 launch post。
```

The agent asks its first round in the question popup. You answer; it asks only what your answers unlocked; then it reads the spec back and waits for Start.

## How it works

1. **Recon.** Read the files, repo, docs, and environment. Facts are the agent's job; decisions are yours.
2. **Ledger.** Seven dimensions: purpose, deliverable, scope, acceptance and evidence, constraints, risk and rollback, style.
3. **Rounds.** 1–4 questions at a time; one decision each; every option carries its consequence. Most tasks close in one to three rounds.
4. **Read-back.** A short spec, plus `SPEC.md` for multi-step or high-risk work. The final popup is Start / Adjust / Ask more.
5. **Prove.** Run the acceptance checks, then an independent review where it matters. Done means evidence, not a feeling.

## What a round looks like

```text
Scope — Which rows should the export include?
  • Current filter and sort (Recommended) — matches what the user sees; no server change.
  • All rows — simplest query; may be slow and surprising.
  • Selected rows only — precise; adds a selection requirement.
```

## When not to use it

- A pure question. The answer is the task; a gate would be noise.
- A one-line change with no material ambiguity. The skill says so and asks only for Start.
- When you want the agent to move now and accept the assumptions. It will list them, before and after.

## Relationship to `/understand`

`/understand` produces a plan report and waits for acceptance. `ask-me-question` extracts the decisions that plan needs, through popups, and then drives delivery. Use `/understand` to see the plan; use `/ask-me-question` to nail the requirements first. Both can run together: the report comes first, and the questions follow.

## Files

- `SKILL.md` — the skill.
- `README.md` — this page.
