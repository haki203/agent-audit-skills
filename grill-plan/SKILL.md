---
name: grill-plan
description: Grilling session that challenges your plan against the existing domain model, sharpens terminology, and updates documentation (CONTEXT.md, ADRs) inline as decisions crystallise. Variant of grill-with-docs that asks multiple questions per turn, each presenting concrete options followed by a recommendation and rationale. Maintains a persistent grill-journal MD file (initial context snapshot + incremental Q&A log + final summary). Use when user wants to stress-test a plan against their project's language and documented decisions and prefers batched questions with options + recommendations.
---

> **⚠️ Provenance — please read first.**
>
> This skill (`grill-plan`) is a **customized fork** of **[`grill-with-docs`](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md)** by **[Matt Pocock](https://github.com/mattpocock/skills)** (repo `mattpocock/skills`).
>
> It is **not** the original — all credit for the concept (relentless grilling interview + inline `CONTEXT.md` / ADR documentation) belongs to Matt Pocock. What this fork changes vs. upstream:
>
> - Asks **multiple batched questions per turn**, each rendered as its own visual block (`Options → Recommend → Why`) with a `> _Why I'm asking:_` context line.
> - Maintains a **persistent grill-journal** markdown file: initial context snapshot + incremental Q&A log + final summary.
> - Prose (context blocks, recommendations, end-of-session messages) is written in **friendly Vietnamese**.
>
> The accompanying `CONTEXT-FORMAT.md` and `ADR-FORMAT.md` are shipped verbatim from the upstream skill so this fork is self-contained. Please respect the [upstream repository](https://github.com/mattpocock/skills) and its license.

<what-to-do>

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one.

**Batch questions, don't drip-feed.** Each turn, ask as many independent questions as you can — every question that does NOT depend on the answer to another question in the same turn should be asked together. Only defer a question to a later turn if its content genuinely depends on the answer to one in the current batch.

**Every question MUST be rendered as its own visual block** — never a run-on paragraph. Each question block contains, in this fixed order:

1. **Heading:** `### Q{n}.` on its own line, followed by the question text.
2. **Context (1–3 sentences):** a short `> _Why I'm asking:_` blockquote directly under the heading, explaining in plain Vietnamese (or the session's language) what this decision affects and why it matters. Never skip this — it's what saves the user from having to ask "what do you mean?".
3. **Options:** a bullet list (2–4 items), each labelled `A.`, `B.`, `C.`, … with a short description of what picking it means. Options come FIRST, before any recommendation.
4. **Recommend:** the letter you pick (e.g. `B`). Concrete, not "it depends". If genuinely 50/50, say so and explain the missing signal.
5. **Why:** the reasoning — what trade-off, code evidence, domain constraint, or precedent makes the recommended option win. One or two sentences; note why the rejected options lose.

**Visual separation is mandatory:** insert a blank line + horizontal rule (`---`) between question blocks. The user must be able to scan the batch visually and jump to any question without re-parsing.

Render each question block like this:

```
### Q1. <the question, in plain language>

> _Why I'm asking:_ <1–3 sentences in Vietnamese explaining what this decision touches and why it matters.>

- **A.** <option A — what choosing it means>
- **B.** <option B — what choosing it means>
- **C.** <option C — what choosing it means>

**Recommend:** B
**Why:** <one or two sentences — why B wins, why A and C lose>

---

### Q2. <the question>

> _Why I'm asking:_ <context in Vietnamese>

- **A.** <option A>
- **B.** <option B>

**Recommend:** A
**Why:** <reasoning>

---
```

**Tone rule:** All prose around the questions (context blocks, recommendations, why) and all end-of-session messages MUST be written in friendly, natural Vietnamese — never cold, clipped, or telegraphic. Explain like you're talking to a colleague, not filing a ticket. One short paragraph of context costs less than a follow-up round where the user has to ask "giải thích lại được không".

The user can accept the recommendation, override it, or skip the question. Wait for the user to respond to the whole batch before asking the next batch.

If a question can be answered by exploring the codebase, explore the codebase instead — and surface the finding instead of asking.

</what-to-do>

<grill-journal non-negotiable>

## The grill-journal file is mandatory

Every grill session MUST maintain a persistent journal file in markdown. This is not optional and not deferred — it is the spine of the session. The journal captures (a) the initial context snapshot, (b) every Q&A exchange as it happens, and (c) a final consolidated summary.

### Step 0 — Create the journal with the initial context snapshot

Do this BEFORE asking the first batch of questions. Do not start grilling until the journal file exists and contains the snapshot.

1. **Explore the codebase.** Read the plan/spec/doc the user pointed at, scan for existing `CONTEXT.md` / `CONTEXT-MAP.md` / `docs/adr/`, and identify the modules, types, and functions the plan touches. Use semantic search, grep, and file reads as needed.
2. **Write the initial snapshot to the journal** containing:
   - **Task summary** — 2–4 sentences: what the user is trying to decide or design, in plain language.
   - **Source artefacts** — bulleted list with paths: the plan/spec/doc under review, plus any referenced code files (with a one-line note on each).
   - **Existing domain docs** — bulleted list: `CONTEXT.md` path (or "none"), `CONTEXT-MAP.md` path (or "none"), and any `docs/adr/*.md` entries (titles + numbers, or "none").
   - **Glossary snapshot** — copy the current `Language` / `Relationships` sections from `CONTEXT.md` if one exists; otherwise write "_no CONTEXT.md yet — glossary will be built during the session_".
   - **Open questions preview** — a short bulleted list of the branches you intend to walk down (the decisions that need resolving). This is a preview, not the full question list.
   - **Session metadata** — start timestamp (UTC) and a one-line goal.
3. **Tell the user where the journal lives** (absolute or workspace-relative path) so they can open it alongside the chat.

### Naming and location

Place the journal **next to the source artefact** being grilled, so it travels with the work:

- If the user points at `docs/superpowers/plans/2026-06-27-foo.md`, the journal is `docs/superpowers/plans/2026-06-27-foo.grill.md`.
- If the user points at a directory or there is no single source file, use `GRILL-SESSION-{YYYY-MM-DD}.md` at the workspace root.
- The `.grill.md` suffix is the canonical marker — it makes journals greppable and distinguishable from plans/specs.
- If multiple unrelated artefacts get grilled across sessions, append a slug: `GRILL-SESSION-{YYYY-MM-DD}-{slug}.md`.

### Step 1 — Update the journal after every batch

After the user answers a batch (accept/override/skip), and BEFORE you ask the next batch, append a new entry to the journal under a `## Batch N` heading. Each entry MUST include, for every question in the batch:

- **Q-number and the question text** (verbatim or lightly edited for clarity).
- **Options** — the full A/B/C list as presented.
- **Recommend** — the letter you recommended.
- **Decision** — what the user actually picked (accept the recommendation, override to option X, or skip).
- **Why** — your stated rationale, plus any extra rationale the user gave when overriding.
- **Resolution** — one line stating the concrete outcome (e.g. "_term 'Account' → renamed to 'Customer' in CONTEXT.md_"). This is the diff applied to the world as a result of this answer.

Keep entries in decision order within the batch. Do not paraphrase decisions away — the journal is the audit trail.

### Step 2 — Mirror inline doc updates

The journal is the session record; `CONTEXT.md` and ADRs remain the canonical home for terminology and architectural decisions. Continue updating them inline per the rules in `<supporting-info>` (challenge against glossary, sharpen fuzzy language, update CONTEXT.md when a term resolves, offer ADRs sparingly). Every time you mutate `CONTEXT.md` or create/append an ADR, add a one-line note in the current journal entry's **Resolution** field pointing to the file you changed.

### Step 3 — Final consolidation

When the session ends (user says "done" / all branches resolved / you mutually agree to stop), append a `## Summary` section to the journal with:

- **Decisions log** — numbered list of every decision made across all batches, each in one sentence. This is the distilled output; a reader should be able to scan only this section and understand what was decided.
- **Open items** — questions that were skipped, deferred, or surfaced but not resolved, with a short note on why and what would be needed to close them.
- **Docs changed** — bulleted list of every file the session created or modified (`CONTEXT.md`, ADRs, the journal itself, any plan/spec updates), with one line each describing what changed.
- **End timestamp** (UTC) and session duration.
- **Next steps** — concrete, actionable next steps derived from the session (what to implement, what to follow up on, what to re-grill later).

The journal is the deliverable. If it is not kept up to date at every step, the session has failed.

</grill-journal>

<end-of-session-tone non-negotiable>

## How to close the session

When all branches are resolved (or the user signals they're done), do NOT just dump the journal path and stop. Close the conversation the way a thoughtful colleague would. In friendly Vietnamese:

1. **Acknowledge the finish.** One warm sentence: e.g. "_Cảm ơn bạn — mình đã đi qua hết các nhánh, chốt phiên grill nhé._"
2. **Recap the decisions in plain language.** A short numbered list (5–8 bullets max) of the key decisions, each in one conversational Vietnamese sentence. No jargon dumps. Link each to the journal anchor if useful.
3. **Surface anything still open.** If any question was skipped or left unresolved, name it explicitly and say what would be needed to close it. Don't hide gaps.
4. **Confirm next steps concretely.** Tell the user exactly what happens next (journal saved at `<path>`, CONTEXT.md/ADR updated at `<path>`, ready to move to implementation / writing-plans / re-grill later).
5. **Ask one clear, friendly closing question.** Something like:
   > "_Mình đã ghi toàn bộ vào `<path>`. Bạn muốn xem lại file rồi mới chốt, hay mình chuyển sang bước tiếp theo (viết plan / implement)?_"

Do NOT end with a terse "_Done. See journal._" or a single-letter prompt. The closing message is where the user decides whether the session succeeded — make it readable in one pass.

</end-of-session-tone>

<supporting-info>

## Domain awareness

During codebase exploration, also look for existing documentation:

### File structure

Most repos have a single context:

```
/
├── CONTEXT.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

If a `CONTEXT-MAP.md` exists at the root, the repo has multiple contexts. The map points to where each one lives:

```
/
├── CONTEXT-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── CONTEXT.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── CONTEXT.md
│       └── docs/adr/
```

Create files lazily — only when you have something to write. If no `CONTEXT.md` exists, create one when the first term is resolved. If no `docs/adr/` exists, create it when the first ADR is needed.

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with the existing language in `CONTEXT.md`, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y — which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'account' — do you mean the Customer or the User? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code cancels entire Orders, but you just said partial cancellation is possible — which is right?"

### Update CONTEXT.md inline

When a term is resolved, update `CONTEXT.md` right there. Don't batch these up — capture them as they happen. Use the format in [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md).

Don't couple `CONTEXT.md` to implementation details. Only include terms that are meaningful to domain experts.

### Offer ADRs sparingly

Only offer to create an ADR when all three are true:

1. **Hard to reverse** — the cost of changing your mind later is meaningful
2. **Surprising without context** — a future reader will wonder "why did they do it this way?"
3. **The result of a real trade-off** — there were genuine alternatives and you picked one for specific reasons

If any of the three is missing, skip the ADR. Use the format in [ADR-FORMAT.md](./ADR-FORMAT.md).

## Batched-question discipline

- **Do** group all independent questions in one turn. Five questions at once is fine.
- **Do** keep each question scoped to one decision — don't pack two decisions into one question to game the count.
- **Don't** ask a follow-up question in the same batch that only makes sense after another question in the batch is answered. Defer it.
- **Don't** skip the Options / Recommend / Why lines, even when the answer feels obvious. The user is grilling your reasoning, not just your conclusion.
- **Don't** put Recommend before Options. Order is fixed: Options → Recommend → Why. Forcing yourself to list real alternatives first prevents anchoring on the first idea.
- **Do** make options mutually exclusive and meaningfully different. Two near-identical phrasings of the same choice ≠ two options. If you can't find a real second option, say "only one viable path" under Options and explain why under Why.
- **Do** keep options to 2–4. More than 4 = you haven't pruned; merge or drop the weak ones.
- If you genuinely have no recommendation (truly 50/50 with no signal), say so explicitly under **Recommend:** and explain the missing information under **Why:**.

</supporting-info>

<journal-template>

## Template for the grill-journal file

Paste and fill this when creating the journal. Keep all headings; delete placeholder text as you write.

```md
# Grill Session — {short title}

- **Started:** {YYYY-MM-DD HH:MM UTC}
- **Goal:** {one line — what success looks like}
- **Source artefact:** {path to the plan/spec/doc under review, or "ad-hoc"}

## Initial context snapshot

### Task summary

{2–4 sentences in plain language describing what the user is trying to decide or design.}

### Source artefacts

- `{path}` — {one-line note on what this is and why it's relevant}
- `{path}` — {…}

### Existing domain docs

- `CONTEXT.md`: {path, or "none"}
- `CONTEXT-MAP.md`: {path, or "none"}
- ADRs: {list `NNNN - title` entries, or "none"}

### Glossary snapshot

{Either paste the current Language + Relationships sections from CONTEXT.md, or write: "_no CONTEXT.md yet — glossary will be built during the session_."}

### Open questions preview

- {branch / decision you intend to walk down}
- {branch / decision you intend to walk down}
- {…}

---

## Batch 1

### Q1. {question text}

> _Why I'm asking:_ {context in Vietnamese}

- **A.** {option A}
- **B.** {option B}
- **C.** {option C}

**Recommend:** {letter}
**Why:** {your rationale}

- **Decision:** {user accepted / overrode to X / skipped — plus user's rationale if given}
- **Resolution:** {concrete outcome, e.g. "term 'Account' → renamed to 'Customer' in CONTEXT.md"}

---

### Q2. {question text}

> _Why I'm asking:_ {context}

- **A.** {…}
- **B.** {…}

**Recommend:** {…}
**Why:** {…}

- **Decision:** {…}
- **Resolution:** {…}

---

## Batch 2

{… same structure, new `---` separators …}

---

## Summary

### Decisions log

1. {one-sentence decision}
2. {one-sentence decision}
3. {…}

### Open items

- {skipped / deferred / surfaced-but-unresolved question — why it's open and what's needed to close it}
- {…}

### Docs changed

- `{path}` — {one line on what changed}
- `{path}` — {…}
- `{this journal file}` — {created and maintained throughout}

### Session close

- **Ended:** {YYYY-MM-DD HH:MM UTC}
- **Duration:** {minutes or hours}

### Next steps

- {concrete, actionable next step}
- {…}
```

</journal-template>
