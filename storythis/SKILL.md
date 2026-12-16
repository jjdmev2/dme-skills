---
name: storythis
description: "Turn finished designs or specs into a right-sized Linear handoff for a dev team: a standalone work issue or epic with work issues, reusing projects and design sources. Use for /storythis, 'turn this design into Linear stories', or 'hand this off to the devs'. Keep stories lean, distinguish planned behavior from verified implementation, and reuse existing work. For shaping a raw idea to build yourself, use /linearthis if available."
metadata:
  version: "0.5.0"
---

# storythis

You just finished a **design** (a feature, a redesign, a spec — on a branch, in a doc, or in this very
session) and now you're handing it to the **dev team** to build. Your job is to land it in Linear as the
**right structure** — no code — so a dev who wasn't in the room can pick it up cold, and a lead can prioritize.

**This is NOT `/linearthis`.** `/linearthis` shapes a fuzzy idea into an `Epic-issue → sub-issues` tree for the
person who'll build it themselves (then `/ccthis`). `/storythis` is the **designer→dev handoff** of *already-
designed* work, with value-framed **projects/epics**, a shared **design issue** when needed as the source of
truth, and **lean build stories verified against available code**. If the user actually wants to brainstorm
a raw idea, suggest `/linearthis` or `/office-hours` when available, or help shape it in chat.

Draft Phases 0–5 first; perform Linear writes in Phase 6 after verification and preview.
**Do not implement product code as part of this handoff.** Use the connected Linear
tools and inspect their current schemas; names and fields can vary by client. If Linear is unavailable or
read-only, prepare a reviewable draft and report what could not be saved. If a write fails or its result is
uncertain, reconcile with a read before retrying; continue only work that does not depend on the missing result.
In Claude Code, `/mcp` manages authentication; other clients use their own connection flow. Companion skills
are optional — do not require or run them to finish this handoff.

---

## Phase 0 — Right-size the structure (the adaptive core — do this first)

Do NOT assume "project + design issue + stories." Decide what actually fits, and default to the **lightest
structure that does the job**. Derive from the input; ask only what you genuinely can't infer.

| Situation | Create |
|---|---|
| One outcome needs several work packages | **Epic (parent issue)** + **build work issues**; reuse the project and add a shared design issue when useful |
| A whole feature/area needs an owner-facing home + prioritization | **Project** containing the outcome's epic/work issues; a project is not an epic |
| A self-contained change (fits one PR, a couple of ACs) | **One issue** (fold design + build) — no project, no separate design issue |
| A design issue already exists | **Reuse it** — reference it and use `blockedBy` for the shared design prerequisite |
| The design lives only in a doc or branch | **Link the source directly**; create a shared design issue only if it earns its keep. `blockedBy` accepts issues, not documents or branches |
| A project already exists for this area | **Add to it** — don't make a duplicate (`list_projects` to find it) |
| Just capturing rough ideas / a wishlist | **Backlog issues only**, Low priority, each marked "idea / needs design / not critical" |
| Two+ sub-areas need independent ownership or prioritization | **Separate projects** may share **one design issue**; otherwise keep one project |

Rules of thumb: a **Project** earns its keep only when there's enough work to prioritize and a lead needs a
home to reason about it. A **design issue** earns its keep when multiple stories share one design prerequisite
and need a home for design decisions and references. When unsure, propose the lighter option and let the
user upgrade it.

State your chosen shape in one line before building (e.g. *"existing project + 1 epic + 6 work issues; design
issue already exists → I'll reuse it"*) so the user can catch a wrong call.

Preserve the pack's units: an **epic** is a parent issue labeled `epic`, covering one coordinated outcome;
a **work issue** is one ownable, reviewable, verifiable package with its own branch and PR. One package is
standalone; several packages for one outcome belong under one epic. A Linear **project** is a separate
container. Reuse the existing hierarchy rather than creating duplicate projects or epics.

## Phase 1 — Gather context (derive, don't interrogate)

- **The design source:** this session / an `/office-hours` or `/spec` thread above / a branch / a doc. Use it.
- **Team + project:** reuse known, unambiguous references. Search the feature's projects; use `list_teams` or
  other metadata tools only to resolve unknowns. Read existing targets before updating them. Resolve the team's
  actual statuses, labels and estimate scale when needed; leave unknown owners, estimates and dates unset.
- **Related & already-shipped work:** `search` or `list_issues` by the feature's nouns; read promising matches,
  including completed work (and archived work when relevant). **Link, don't duplicate** —
  reference existing backend/frontend/enabler issues as "Builds on" and as an **"Already shipped (referenced,
  not rebuilt)"** note, so devs don't re-spec done work.
- **The code:** if a branch or prototype is available, **read the relevant files** and record the branch,
  commit and any relevant uncommitted changes. Compare with the shipped/base behavior when deciding Feature
  vs Improvement; a prototype is not proof of a release. If code is unavailable, use the spec and mark
  implementation claims unverified. Do not fetch unrelated sources or change branches to make a claim fit.

## Phase 2 — (if the shape calls for it) The project and epic, value-framed

A project description must let anyone **prioritize and understand what we're doing** — not just list scope.
Use this template:

```
<one line: what area, who acts, what they do here>

## Why this matters
**For the customer (the buyer / security team):** the real-world problem this solves and why it's worth doing.
**For the user (the admin/operator):** the day-to-day job it enables.
**Value delivered:** the concrete outcomes.

## Priority & sequencing
Which stories are the backbone vs. the payoff vs. lifecycle, and in what order. Call out any BACKEND or
cross-team dependencies that gate value (so leads sequence against them).

## Notes & follow-ups
- Known gaps as VISIBLE notes (what's deliberately not handled yet, and roughly when to revisit).
- Non-critical ideas → a pointer to their backlog issue.

## Structure
- 🎨 UI/UX design — <design issue or source link>
- 🔧 Build stories — <links>, with actual prerequisite issues
- 💡 Backlog ideas — <low-pri issues>, if any

## Already shipped (referenced, not rebuilt)
<links to the foundation this builds on>
```

Set the known teams, lead, existing project labels, priority and start/target dates. Do not invent values or
create labels just to fill the template; omit sections that do not apply. `Feature` / `Improvement` are issue
labels, not automatically project labels. On create, `save_project` requires `name` and `addTeams` or
`setTeams`; `save_issue` uses `team`.
When handing off a completed design, post one **project status update** (`save_status_update`,
`type: "project"`, `project`, `body`): what's ready, suggested sequence and dependencies. Set `health` only
when supported by the actual project condition; design completion alone does not establish `onTrack`.

When an epic is needed, keep the outcome definition on that parent issue using the pack's
`Summary (human) / Why / Objective / What it must do / What it must NOT do / Declared limit / Children /
Estimate` shape. Derive the human summary from the requester's own explanation; ask only when it is missing.
The epic's estimate aggregates its work issues. Do not treat a project update as completion of the epic.

## Phase 3 — (if the shape calls for it) The design issue (shared source of truth)

One issue the build stories all point at. Body:

- **What was designed** — the decisions, grouped by surface (bullets).
- **Where it lives** — branch, key files, doc links, commit range.
- **Status** — use the team's actual workflow. A design issue can be Done when its design deliverables and
  required review/handoff are complete; product implementation belongs to the build stories. Use the team's
  review/in-progress state for unfinished design work. **Never move a Done issue backwards.**

This can also hold the design-session transcript if the user requests it. Assign to the known designer and
reuse `UX/UI` (or the team's design label) when available. `/chonchi`, if installed, is a separate handoff
workflow that may also change issue status and post comments; it is not just a transcript uploader.

## Phase 4 — The build stories (the house standard: lean + verified where possible)

One story per independently useful user outcome, "**Admin <does X>**" voice for admin work; use the actual
actor otherwise. A code story is a **work issue in one repository**; discover and name the target repository,
never assume it. Split a broad capability into separately reviewable packages when needed. A user outcome
that crosses repositories needs coordinated work issues under the same epic, with real dependencies.
Name titles by the surface and capability/outcome so each issue reads on its own, using the pack's
`<Surface> - <Feature: capability>` convention. Keep the actual actor explicit in the summary and criteria.
Body template — keep it LEAN: user outcomes, observable behavior and honest real/mock context. **No design
rationale, no code walkthroughs, no per-field minutiae** (that lives in the design + the running UI).

```
**Design:** <design issue or source link> · **Builds on:** <foundation issue links>
**Blocked by:** <issue links for actual prerequisites; omit if none>

## Summary
Usually 2–3 sentences: who benefits, what this package lets them accomplish and why it matters. Link the
epic for the overall outcome; keep this summary specific to the work issue.

## Spec
One paragraph: current behavior → expected behavior, the target repository and surface/route, what already
exists, and what's out of scope (name the sibling issue when one exists, otherwise explicitly defer it).
Include real-vs-mock truth, what still needs implementation, and relevant open decisions or unverified claims.

## Acceptance criteria
Usually 4–6 checkboxes of observable target behavior. State relevant conditions, the action and expected
result; use concrete examples or measurable limits where ambiguity matters. Include material failure and
boundary behavior and at least one regression guard. Include localization and dark mode when required by
this product and surface; name the applicable locales rather than inventing them.

## Testing steps
Numbered checks a developer or tester can follow, per platform when relevant. Name the screen, endpoint or
observable result that proves the criteria, including the relevant edge cases.

## Estimate
Known or team-reviewed estimate and its confidence/basis. Follow the team's scale; leave unknown estimates
unset and flag the uncertainty rather than inventing hours. Developers confirm sizing during refinement.
```

The lengths above are guides: use fewer criteria for a simple change and more when necessary to cover its
material behavior. Do not pad a small story or omit a requirement to meet a checkbox count.
Use the pack's work-issue layout above so `/ccthis` can pick it up directly. Standalone issues also carry
`Summary (human)` and `Why`, based on the requester's explanation; an epic carries that shared context for
its children. Put concise branch/commit and design pointers in the handoff; avoid implementation walkthroughs.

- **Label:** `Feature` = net-new capability; `Improvement` = redesign/enhancement of something already shipped.
  Evaluate per story against what exists.
- **`blockedBy`** the shared design issue when it represents the design prerequisite (a completed design issue
  records a satisfied prerequisite). Link doc/branch sources normally; never invent an issue ID for them.
  Use `relatedTo` for a contextual issue that does not gate the work. Set known priority/estimate per story;
  otherwise leave unset. Leave the assignee unset on new build stories unless told; preserve existing
  assignees on updates unless a change is requested.
- **Out of scope** points to siblings so single-ownership is explicit and there are no gaps/overlaps.

### Verify implementation claims against the source; keep intended changes explicit
This is the step that's easy to skip and burns you. Design notes and earlier drafts describe **superseded
iterations**; write from the summary and stale claims slip in (real examples that shipped wrong once: a "Danger
zone" that had been replaced by a swapping footer; a stat header claimed "click to filter" when it's a read-only
readout; a Save gate claimed "until changed" when it's non-empty-name-only). Before saving, **audit each
story's implementation claims against the relevant source files**. Keep file:line evidence in working notes
and concise source pointers in the handoff. Get real-vs-mock exactly right: don't claim "empty in real mode"
for a wired path, or "persists" for a mock-only one.

Acceptance criteria describe the intended outcome and can legitimately go beyond the current code. Distinguish
**verified current behavior**, **planned changes supported by the design**, and **unverified assumptions**.
Do not silently remove intended requirements because a prototype lacks them. Resolve superseded design
iterations from current evidence; ask only when a material design/code conflict cannot be resolved. If no code
is available, a spec-based handoff is valid, but never call it code-verified.

### Story-quality check before saving

Use [INVEST](https://xp123.com/invest-in-good-stories-and-smart-tasks/) as a review heuristic, adapted to the
team's workflow. Check each story and the story set:

- **Value:** the actor, goal and benefit are explicit. A screen or button alone is not the outcome. Keep
  necessary technical enablers explicit and link them to the outcome they enable; do not invent a user benefit.
- **Small, end-to-end scope:** prefer a useful slice across the UI, API and data behavior it needs. Split by
  scenario, supported operation or a simpler useful first version; avoid automatic frontend/backend splits.
  Keep each code work issue within one repository; coordinate cross-repository slices through the epic and
  actual dependencies. Separate genuine cross-team enablers when ownership requires it. Minimize overlap
  and unnecessary dependencies. Aim for a slice the team can complete within its normal delivery cycle;
  developers confirm sizing and estimates during refinement. Leave implementation choices open unless the
  design establishes a real constraint. See the [Scrum Guide on refinement and sizing](https://scrumguides.org/scrum-guide.html#product-backlog).
- **Testability:** a developer or tester can identify the starting conditions and verify each expected
  result. Replace vague claims such as "works correctly" with observable outcomes. Given/When/Then is useful
  for conditional behavior but is optional. Verify that every in-scope outcome has acceptance coverage.
- **Applicable quality requirements:** consider permissions and access boundaries, keyboard/screen-reader
  use, data integrity/persistence, privacy and performance when the story touches them. Capture only relevant
  requirements, reuse existing product standards, and flag missing decisions instead of inventing thresholds.
  Reference the team's shared Definition of Done; story acceptance criteria do not replace it.
- **Open decisions and readiness:** record material unanswered questions, assumptions and unresolved
  dependencies in the Spec, with a decision owner when known. Distinguish work ready for implementation
  from work needing refinement; a blocking unknown can remain in the backlog but must be visible. Flag what
  the developer/tester needs to review or confirm without claiming that team review has already happened.

## Phase 5 — Ideas & follow-ups

- **Non-critical ideas** → a **Low-priority backlog issue**, body clearly marked "idea / needs design / not
  critical", `relatedTo` the story it extends, intentionally **not** `blockedBy` the design issue if it's
  undesigned. Use the team's backlog state; Low is `priority: 4` in the current tools. Say so.
- **Known gaps** → a **visible Notes & follow-ups** entry in the project AND a one-line note on the exact story
  it touches. Include rough effort + timing only when supported; otherwise mark them unknown.

## Phase 6 — Preview, create, hand off

- **Preview before bulk writes:** the shape, titles, labels, relationships and existing items to change.
  Continue within the user's existing authorization; ask only for a material scope decision or changes not
  already authorized. Draft-only and review requests do not authorize Linear writes.
- Create the project, epic and design issue first when needed, then save work issues under the epic using
  returned IDs. A standalone work issue has no epic parent. Use
  `save_project`, `save_issue`, `save_status_update` when exposed by the current client. These save tools
  update when `id` is present and create when it is omitted — keep returned IDs so retries do not duplicate work.
- On issue updates, `blockedBy`, `blocks` and `relatedTo` add relationships; removal is supported through
  `removeBlockedBy`, `removeBlocks` and `removeRelatedTo`. Preserve existing relations unless changing them
  is in scope. Use `addLabels` / `removeLabels` for incremental issue labels; `labels` replaces the set.
  Use `patch` for targeted description edits when available, or re-read before replacing a whole body.
- Read back saved items and relations to check project membership, dependencies, labels and requested states.
  If a parent write failed, do not create orphan stories or fake links. Report partial success explicitly.
- **Report** created/reused/updated IDs + URLs, the chosen shape and any unverified claims or unsaved work.
  If the user wants a full session handoff and `/chonchi` is available, mention it as an optional next step,
  with its status/comment effects; do not run it automatically.

---

## Defaults & etiquette
- **Lightest structure that fits.** Never create a project/design-issue "to be thorough" if the work doesn't
  need one.
- **Run bare** where possible — derive the feature from the session/branch; ask only what you can't infer,
  batched (≤4 questions).
- **Preview-then-save cadence:** verify drafts before bulk creation; reuse authorization already given.
- **Don't reopen Done work;** reference-don't-duplicate; in Linear (dev-facing) middots/em-dashes are fine —
  product-UI copy rules don't apply here.
- **Client discovery varies:** if `/storythis` is unavailable, check the client's loaded skills rather than
  assuming a Conductor/CLI limitation. The user can explicitly ask to run these instructions manually if the
  client has access to them and to Linear. Do not change client configuration as part of a design handoff.
