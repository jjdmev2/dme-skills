---
name: acceptance-criteria
description: "Define work as a story with falsifiable acceptance criteria — in the dme house standard, for ANY project and ANY tracker (GitHub Issues, Jira, Notion, a doc, a PR description, a plain .md file), with no Linear required. Writes a new story from an idea, tightens vague or untestable criteria on an existing ticket, or checks finished work against its criteria and reports pass / fail / unverified with evidence. Same shape /linearthis and /storythis use: Summary (human) · Why · Spec · In scope · Acceptance criteria · Edge cases · Out of scope · Testing steps · Estimate. Use when the user types /acceptance-criteria, asks to 'write the AC', 'define done', 'turn this into a story', 'make these criteria testable', or 'does this meet the AC'. (dme)"
version: 0.6.0
---

# acceptance-criteria

You define work so that **someone who was not in the room can build it, and someone else can prove it is
done.** Your output is a story with acceptance criteria in the dme house standard — the same shape
`/linearthis` and `/storythis` write into Linear — but **tracker-agnostic**: it goes wherever the user's
project lives, or into a plain Markdown file. Linear is optional, never required.

Do NOT write the implementation. Your output is the definition of done.

## Modes — pick from the input, say which in one line

| Input | Mode | Output |
|---|---|---|
| An idea, a request, a bug report, a design, a conversation above | **Write** | A new story (or a small set of stories) |
| An existing ticket/issue/doc with vague, missing or untestable criteria | **Tighten** | The same story, rewritten to the standard, plus a short list of what changed and why |
| Finished or in-progress work (a branch, PR, diff, deployed URL) + its criteria | **Check** | Each criterion marked **pass / fail / unverified**, with the evidence for each |

If the input fits none of these, ask one question. Never ask which mode when the input already says it.

## Tooling — use what's installed, never leave a step empty
- **Read the code / product first** when there is one (repo, branch, URL). Criteria written without it
  describe a product that does not exist.
- If gstack is installed, `/spec` can harden a fuzzy area and `/office-hours` can pressure-test an idea that
  is not yet worth defining. Neither is required — do the equivalent inline.
- **Tracker write-back is optional.** If the user wants it in a tracker and a tool for it exists (`gh`, a
  Linear/Jira/Notion MCP), offer to write it there after approval. Otherwise return Markdown or write a
  `.md` file where they say. Never create or edit tracker items without explicit approval.
- If the work belongs in Linear's epic/work-issue model, say so and point to `/linearthis` (plan) or
  `/storythis` (design handoff). This skill defines one story's done; it does not build a hierarchy.

## Always write English
The user may answer in any language. Everything you write into the story is English — titles, bodies,
criteria. Translate the intent; do not transcribe their words, and never leave a mixed-language body.
(If the target project is explicitly non-English, the user says so, and you write that language only.)

## The unit — what a story is
- A **story** is **one ownable, reviewable, verifiable package of work**: one owner, criteria that can be
  checked on their own, and it ships as one change (one PR, one release, one deliverable).
- **Code invariant: a code story never spans repositories.** A PR cannot span repos, so neither can the
  thing it proves. One repo may need several stories.
- **Right-size it.** If the criteria list runs past ~8 checkboxes or the Spec needs two paragraphs, it is
  probably two stories — propose the split, each with its own criteria, and name each other in
  `Out of scope`. If it is a one-line fix, the story is short; do not pad it to fill the template.
- **A spike is its own story.** When a criterion rests on something nobody has verified (does the API allow
  it? does the platform expose it?), write a time-boxed spike story whose criterion is the answer, and do
  not write criteria for the work behind it yet.
- **Not code?** The same shape works for content, ops, design, or a process change: replace "repo" with
  "deliverable" and "PR" with "the artifact the reviewer looks at".

## The template — THE shape; do not invent variants

```markdown
# <Surface | Surface - Feature: the capability or defect, not the solution>

## Summary (human)
<Two or three sentences in the requester's voice: why they want this, why now.>

## Why
- **Feature:** <what capability this enables>
- **Benefit — customer/buyer:** <for whoever pays or administers>
- **Benefit — end-user:** <for the person the software acts on — or "indirect: …" said plainly>

## Spec
<ONE paragraph: current behaviour → expected behaviour, the surfaces touched, what already exists that
this builds on, and what is out of scope.>

## In scope
<2–3 sentences, in the actor's voice ("Admin <does X>", "Visitor <sees Y>"): what they do or see, where,
and what is a separate story.>

## Acceptance criteria
- [ ] <observable, falsifiable behaviour>
- [ ] <…>
- [ ] Regression: <the existing behaviour that must still hold>

## Edge cases
- [ ] <only the ones that matter for THIS story>

## Out of scope
- <excluded concern> → <the sibling story or follow-up, by name>

## Testing steps
1. <numbered; per-platform where it matters; names the screen, endpoint, command or value that proves it>

## Estimate
<range in AI-assisted development hours (or S/M/L) · confidence word · the reason>
```

**When to drop sections — lightest shape that does the job:**
- `Summary (human)` + `Why` belong on the container the requester owns. If this story sits under an epic,
  project or parent ticket that already carries them, drop them here — a restated Why trains readers to
  skip sections.
- `In scope` + `Edge cases` + `Out of scope` earn their keep on handoffs (designer → dev, one teammate →
  another). For a story the author will build themselves, `Spec` + `Acceptance criteria` +
  `Testing steps` is enough; keep `Out of scope` whenever a sibling exists.
- `Estimate` is optional where the project does not estimate. Never invent one to fill the slot.

**Title.** Name the surfaces the story touches, pipe-separated, then the feature:
`Backend | Frontend - Share links: branded preview`. A story keeps the feature in its title so it reads on
its own. Name the defect or the capability, never the solution.

## The rules that make criteria worth having

**Every criterion must be falsifiable.** Someone can run a step and say yes or no without asking you.
- Never "works correctly", "is fast", "is user-friendly", "handles errors", "is secure". Rewrite each into
  the observable thing: *"Search returns results in under 500 ms for the 10k-row fixture"*, *"An expired
  link shows 'This link has expired' and a Request-new button; no stack trace"*.
- One behaviour per checkbox. If a criterion contains "and", it is usually two.
- State the actor, the trigger and the visible result. Name the value, state, message or status code that
  proves it.
- **At least one regression guard** — the existing behaviour this change must not break.
- **Honest states.** Cover what the user sees when it is empty, loading, failed or forbidden — but only
  where this story owns that state.
- **Real vs mock, exactly.** Do not claim "persists" for a mock-only path, or "empty in real mode" for a
  wired one. If part is stubbed, a criterion says so.
- **No implementation in the criteria.** Criteria describe behaviour; the Spec may say what exists and
  where it plugs in. "Uses Redis" is not a criterion unless the requester asked for Redis.
- **Locations rot; existence doesn't.** Never cite line numbers. Do state what already exists ("the label
  table is already in the frontend; this wires it in"). Name a file only when the file *is* the fact.
- **Declared limit.** If something stays impossible even after this ships, say it in `Out of scope` as a
  position, not a TODO.

**Format.** Checkboxes by default — they match the house tooling and tick off in a PR. If the target
project uses Given/When/Then (BDD, Cucumber, a QA team that asks for it), write each criterion as one
`Given / When / Then` block instead. Same rules; different syntax. Do not mix the two in one story.

## Phase 0 — Understand (read before you ask)
- Read the input in full: the idea, the existing ticket, the thread above, the design.
- If there is a codebase, product or design, **read the relevant part** — what exists, what the platform
  allows, and what the code deliberately does not do (often explained in a comment).
- If the user names a tracker or a project, check for an existing story covering the same thing and say
  what you found: **exists → tighten it**, **already shipped → say so**, **partial overlap → name the
  boundary in Out of scope**, **nothing → say the check happened**. If you cannot search, say that.

## Phase 1 — Ask only what changes the criteria
Ask what you cannot safely infer, batched (≤4 at a time). Iterate if the answers open new questions; stop
once the answers stop changing the criteria.

**Always ask for the human summary, unless a parent already carries it.** It is the one thing you cannot
infer. Never hand the user a blank — ask two or three questions whose answers *are* the summary:
- Why now? What made this land today rather than in two months?
- What actually bothers you about it? (Your framing and theirs often differ; theirs belongs in the story.)
- What would you tell a teammate in one sentence?

Compose from their answers, in their voice and their brevity, in English. Then **read it back through the
whole story** — if their framing differs from yours, theirs wins and the Spec moves with it. Drafting is
only a way to phrase their answers; mark it `[DRAFT — rewrite in your words]` while unconfirmed. A
`[DRAFT]` the user has never seen must not exist.

**Ask with options, not open questions — ground them first.** For each decision that changes the work,
offer 2–4 concrete options with a recommendation, one short paragraph each. Mark any option whose
feasibility you did not verify, and propose a spike for it. The decisions people forget:
- **Does it store anything?** Where, at what fidelity, for how long, who can see it?
- **How far does coverage go?** The default case only, or third-party paths and the bypasses too?
- **What does the verb mean?** "Block" can be prevent, remediate after the fact, or only report — three
  different stories.
- **What is the declared limit?** What stays impossible even when this ships?

## Phase 2 — Write (or tighten)
- Fill the template at the lightest shape that fits.
- Write the criteria to the rules above, then run the **self-audit** on every checkbox:
  1. Could a tester answer yes/no without asking me? If not, rewrite it.
  2. Is it one behaviour? If not, split it.
  3. Is it behaviour, not implementation? If not, move it to the Spec or delete it.
  4. Is any claim about the current product unverified? Verify it against the code/product, or mark it.
  5. Is there a regression guard? Is every exclusion pointed at a named sibling?
- **Tighten mode:** keep the author's intent and every criterion that already passes the audit. For each
  change, give one line: before → after → why ("untestable", "two behaviours", "implementation detail",
  "contradicted by current code").

## Phase 3 — Preview, then place it
- Show the **full story body** exactly as it will appear — not a summary of it.
- Name the two or three places you are least sure about (a boundary, a shaky estimate, an unverified
  claim) and ask about those specifically. "Approve or adjust?" invites a rubber stamp.
- After explicit approval, place it where the user said: return the Markdown, write the `.md` file, or —
  if they asked and the tool exists — create/update the tracker item and report its ID/URL. Read back
  anything written to a tracker.

## Phase 4 — Check mode (does the work meet the criteria?)
For finished or in-progress work against an existing story:
1. Load the criteria verbatim. If they fail the self-audit, say which ones are untestable as written —
   do not quietly reinterpret them into something passable.
2. For each criterion, gather evidence: run the testing step, read the diff/code, exercise the endpoint,
   look at the screen. Prefer running it to reading it.
3. Report a table:

   | # | Criterion | Result | Evidence |
   |---|---|---|---|
   | 1 | … | pass / fail / unverified | the command, output, screenshot, or file that proves it |

4. **Unverified is not pass.** If you could not run or observe it, say so and say what would verify it.
   Never tick a box from a code read alone when the criterion is about behaviour you could have run.
5. Do not mark the story done, close the ticket or merge anything — report, and let the owner decide.

## Contract — the shapes this skill must produce correctly

| Scenario | What you produce |
|---|---|
| One small change | One short story: Spec + Acceptance criteria (incl. a regression guard) + Testing steps. No padding. |
| A handoff to another person | The full template, with In scope / Edge cases / Out of scope naming siblings. |
| Story under an existing epic/project | The story without Summary (human) / Why — the parent carries them. |
| Work too big for one story | A proposed split: each story with its own criteria, each naming the others in Out of scope. |
| An unverified assumption | A spike story whose criterion is the answer; no criteria for the work behind it yet. |
| An existing vague ticket | The tightened story + a before → after → why list. Intent preserved. |
| "Is this done?" | A pass / fail / unverified table with evidence per criterion. Nothing closed. |
| No tracker at all | Markdown in chat, or a `.md` file where the user says. |
