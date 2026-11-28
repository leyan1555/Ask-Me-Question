---
name: ask-me-question
description: Gate a task behind popup questions, resolve every material ambiguity, lock acceptance criteria, and self-check before delivery. Use when the user invokes /ask-me-question or asks to be questioned before starting ("ask me first", "先问我", "问清楚再做").
---

# Ask Me Question

`/ask-me-question` opens a **gate** in front of the task in the same message. The gate is a run of `ask_user_question` popups: every material decision gets an answer the user chose, the spec is read back, and only then does work start. Work that begins on a silent assumption is a failed gate.

On a host where the popup tool has another name (`AskUserQuestion`), use that tool the same way.

## When the gate opens

Open it when the message contains `/ask-me-question` anywhere, in any case (`/Ask-Me-Question`, `/ASK-ME-QUESTION`). The rest of the message is the gated task.

Also open it when the user explicitly asks to be questioned before work: "ask me questions first", "先问我问题", "问清楚再做", "别急着做，先问我".

The bare name "ask-me-question" as a topic does not open the gate. A gate that already closed does not reopen for the same task.

If the message is only the token, gate the unfinished task in the conversation. If there is none, ask for the task in one line and stop.

## The gate

1. **Pin the task and its purpose.** Say in one sentence what the user wants and what problem it solves. State what happens if it is not done; ask only when that is unclear. Done when you can name the deliverable and the outcome it serves.
2. **Recon before asking.** Read the files, repo, docs, and environment the task touches. Facts are your job; decisions are the user's. Done when every unknown left is a decision only the user can make.
3. **Build the ledger.** List every material gap under the seven dimensions below. Mark each `ask` or `resolved`. Done when nothing material is unclassified.
4. **Ask one round.** Send 1–4 questions in a single `ask_user_question` call, in the user's language. One decision per question. 2–4 real options, recommended first and labelled `(Recommended)`, one line per option on its consequence. Use `multi_select` for scope. Done when every question in the round has an answer or an explicit skip.
5. **Recompute and repeat.** Answers unblock or create gaps. Ask the next round only for what is now settled enough to ask. Most tasks close in one to three rounds. Done when a round adds no new material gap.
6. **Read back and confirm.** State the spec in the shape below, write `SPEC.md` when the task is multi-step or high-risk, and send one final popup in the user's language: `Start now (Recommended)` / `Adjust something` / `Ask more questions`. Done when the user picks Start now, or explicitly overrides the gate.
7. **Execute, then prove.** Work under the spec. Stop and ask on any new material unknown. Before delivery, run the self-check below. Done when every acceptance criterion has evidence, or the failures are reported as failures.

## The ledger

Seven dimensions. Each is a slot to fill, not a question you must ask.

1. **Purpose** — what problem this solves, and what happens if it is not done.
2. **Goal and deliverable** — what artifact exists at the end, and for whom.
3. **Scope and non-goals** — what is in, and what is explicitly out.
4. **Acceptance and evidence** — what makes it done, and what proof shows it.
5. **Constraints and dependencies** — stack, tools, time, budget, external inputs.
6. **Risk and rollback** — what can break, what is irreversible, how to restore it.
7. **Style and preferences** — conventions, voice, and the tradeoff between speed and polish.

A gap is **material** when two reasonable answers would change the files touched, the deliverable, the done-when, the risk, or the size of the task. Everything else is noise; leave it out.

Ask only what recon cannot answer. A question whose answer sits in the repo is a failed question.

If the ledger has no `ask` left after recon, say `No material ambiguity.` and send only the final popup.

## Question design

Every question is a decision with a recommendation.

- **One decision per question.** "Which format and which scope?" is two questions.
- **2–4 real options.** Each is a viable path, not a yes/no in disguise.
- **Recommended first**, labelled `(Recommended)`, with one line on what it buys and what it costs.
- **The user's language.** Match the language of the request.
- **`multi_select`** for surfaces with several valid answers: files, platforms, audiences, must-not-break areas.
- **Evidence when you challenge.** If the plan will break or waste work, say what you found, then offer the alternative as an option. A challenge is still a question, not a lecture.
- **No repeat.** Never ask what the message or an earlier round already answered.

```text
id:           rows
header:       Scope
question:     Which rows should the export include?
options:
  - Current filter and sort (Recommended) — matches what the user sees; no server change.
  - All rows — simplest query; may be slow and surprising.
  - Selected rows only — precise; adds a selection requirement.
multi_select: false
```

## Reading the answers

- **"You decide" / "I don't know".** Do the read-only research the user would need, then return with a recommendation and its reason, and confirm. Never push the decision back unanswered.
- **A skipped material question.** A skip is not consent. Do not resend the same popup. Stop before work, name the blocked decision in one line, and let the user answer in text, say "you decide", or say "don't ask, just do it".
- **"Don't ask, just do it."** Allowed. Record every unanswered material item as an explicit assumption, list them in one block before starting, and repeat them at delivery. The override is the authorization: skip the final popup and start.

## The read-back

Before Start, restate the spec in this shape:

```text
Goal:         <one sentence>
Deliverable:  <what exists at the end, and where>
In scope:     <...>
Out of scope: <...>
Done when:    <observable criteria, each with its evidence>
Constraints:  <stack, time, budget, dependencies>
Risks:        <what can break; rollback or backup>
Decisions:    <the answers that shaped the work>
Assumptions:  <only when the user overrode or skipped>
```

`SPEC.md` goes to the project root, or the project's existing spec location, when the task is multi-step, touches several files, or is hard to reverse. Small tasks keep the read-back in chat.

The final popup is the normal close. `Adjust something` returns to the ledger for the named change. `Ask more questions` opens another round. `Start now` is the authorization, and the same turn continues into the work.

## After Start

- **Stay inside the spec.** A discovery that the spec is wrong, unsafe, or incomplete reopens the gate: stop, state the delta, and ask.
- **Self-check before delivery.** Walk every acceptance criterion. Run what can run: tests, build, typecheck, preview, a real command. Put the evidence beside the criterion. A criterion with no evidence is not done.
- **Independent review.** For multi-step, high-risk, or code-changing tasks, dispatch a subagent that did not do the work. Give it the spec, the diff or artifacts, and the acceptance criteria. Ask for pass/fail per criterion and concrete issues. Fix, then re-run.
- **When it fails.** Fix and re-run. If it cannot be fixed, report the failed criteria, the evidence, and the residual risk. The task is not "done".
- **When no subagent exists**, do a fresh second pass against the same criteria.

## Where the gate does not apply

- **Pure questions.** Answering is the task; ask nothing.
- **An already confirmed spec.** Do not re-interview a plan the user just approved.
- **Disallowed work.** Refuse; questions do not unlock it.
- **`/understand` in the same message.** Its report comes first. Fold the ledger into the report's adopted readings, and open popups only after the report is accepted.
- **Mid-task invocation.** Stop the current work, keep what is finished, and gate the remainder.

## Failed gate

- A question asked in prose instead of a popup.
- Work started between rounds.
- A question the repo could answer.
- Ten questions in one round.
- A silent assumption where a decision was available.
- The same question asked twice.
- "Done" declared over a failed check.
- A gate that never reaches a read-back.

## Example: coding

Task: `Add a CSV export button to the transactions table. /ask-me-question`

Recon finds a React table, a streaming CSV helper in `lib/export.ts`, a toolbar component, no export tests, and a 50k-row ceiling. The ledger leaves four asks. Round 1:

1. **rows** — Which rows should the export include? → Current filter and sort (Recommended) / All rows / Selected rows only.
2. **columns** — Which columns? → Visible columns (Recommended) / Every column / A fixed set.
3. **placement** — Where should the button live? → Toolbar right (Recommended) / Page header / Row menu.
4. **implementation** — Reuse the existing helper? → Reuse `lib/export.ts` (Recommended), which already streams / Write a new exporter / Extract a shared hook.

The challenge sits inside question 4: a second CSV implementation would duplicate the streaming logic and drift. The read-back fixes the deliverable, the done-when (download works, headers match, 50k rows stay under two seconds), the memory risk, and the test to add. Then Start. After the work: run the test, then a subagent reviews the diff against the spec.

## Example: writing

Task: `Write the launch post for omni-workspace. /ask-me-question`

Recon reads the product notes, the previous post, and the audience page. The ledger leaves four asks. Round 1:

1. **audience** — Who is this for? → Existing users (Recommended) / New evaluators / Both, split by section.
2. **angle** — What should they remember? → The three-track workspace (Recommended) / The speed of setup / The local-first data.
3. **length** — How long? → 800–1000 words (Recommended) / 400–500 / 1500+.
4. **cta** — What should they do next? → Open the dashboard (Recommended) / Read the docs / Join the waitlist.

The read-back fixes the promise, the evidence each section must carry, and the CTA. Self-check: every claim traceable to the notes, the CTA matches, the opening states the audience's problem in one line.
