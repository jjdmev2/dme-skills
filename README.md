# dme-skills

Plan work in Linear. Build one work issue. Hand it off with proof.

`dme-skills` is a public [Agent Skills](https://agentskills.io) pack for a consistent **plan → build →
review** workflow with **any agent harness or coding assistant + Linear**. It keeps Linear, branches,
PRs, estimates, code links, and full session transcripts in sync. `/acceptance-criteria` works without
Linear at all.

| Command | Result |
|---|---|
| **`/linearthis <idea>`** | Shapes an idea into one standalone work issue, or an epic with work issues. |
| **`/storythis`** | Turns finished designs/specs into right-sized Linear work, separating planned behavior from verified implementation. |
| **`/ccthis <issue-or-epic>`** | Builds **one work issue** on **one branch + one PR**. Given an epic, it picks one child and tells you which. |
| **`/chonchi`** | Hands the current work issue to review with its summary, actuals, code link, and full transcript. |
| **`/acceptance-criteria`** | Defines done in the house standard, anywhere: sales call → Demo & Solution Brief → build stories, or write / tighten / check any story's criteria. Linear not required. |

Commands are bare: use `/ccthis`, not `/dme:ccthis`.

## Install

```bash
git clone https://github.com/jjdmev2/dme-skills ~/.claude/skills/dme-skills
~/.claude/skills/dme-skills/setup
```

The paths above are Claude Code's skills directory. For another harness, clone into its skills directory
instead (for example `~/.agents/skills/`, `~/.codex/skills/` or `~/.hermes/skills/`).
The bundled `setup` configures Claude Code's transcript hook and Linear registration; other harnesses
load the skills and configure their own Linear connection. Setup preserves an existing `linear`
registration and reports registration errors. Registration still requires authentication.

Then:

1. Connect your harness to the Linear MCP (`https://mcp.linear.app/mcp`) and authenticate. In Claude
   Code: `/mcp`.
2. Make sure `node` is installed; it powers transcript export.
3. Install **gstack** for the full workflow. Missing gstack skills fall back to native `git`/`gh` where possible.

The repo is public, so cloning needs no GitHub authentication. The skills are plain Agent Skills: they work
in any harness or coding assistant that loads them (Claude Code CLI and VS Code extension, Conductor,
Codex, Hermes, and others). One part is harness-specific today: `/chonchi`'s **automatic** transcript
attachment uses a Claude Code session hook. In other harnesses, export the session yourself and attach it.

## Run the workflow

### 1. Plan

```text
/linearthis add branded share links
```

`/linearthis` checks existing Linear work, reads the relevant code, and asks only the decisions that
change scope. It creates either:

- one **standalone work issue** when the outcome is one package; or
- one **epic** with multiple work issues when the outcome needs several packages.

Finished a design first? Run `/storythis` to create the design-to-development handoff instead.
It reuses existing projects, epics and design sources, checks user value and testable acceptance criteria,
and keeps each code work issue in one repository. Prototype gaps stay explicit as work to build; a
spec-only handoff marks implementation claims unverified. Drafts are checked before Linear writes.

### 2. Build one work issue

```text
/ccthis KIS-160
```

`/ccthis` builds one work issue per run, keeps Linear updated, and ships one branch + one PR. It never
completes untouched siblings or the parent epic.

Building is a conversation: review the work, test it, and iterate before handoff.

### 3. Hand it off

```text
/chonchi
```

When the current work issue is finished and tested, `/chonchi`:

1. Moves the work issue to **In Review**.
2. Attaches the full session transcript and a direct PR, branch, or commit link.
3. Creates or updates one session summary with estimate, session actual, and cumulative actual.
4. Applies `chonchi` only after the transcript and code link succeed.
5. Refreshes one roll-up comment on the parent epic, if any.

This split is deliberate: exporting during `/ccthis` would miss later feedback and revisions.

### Outside Linear: define done anywhere

```text
/acceptance-criteria add branded share links
```

`/acceptance-criteria` uses the same story shape as `/linearthis` and `/storythis` (Summary (human),
Why, Spec, In scope, Acceptance criteria, Edge cases, Out of scope, Testing steps, Estimate) for work
that does not live in Linear: GitHub Issues, Jira, Notion, a doc, a PR description, or a plain `.md` file.
Modes:

- **Discovery:** a sales call transcript + context → back-and-forth with the **sales rep** (never the
  client) → a **Demo & Solution Brief** technical sales can build a demo from. Every claim is tagged
  `[client]` (quoted), `[rep]`, `[proposal]` or `[assumption]`; no price, timeline or guarantees.
- **Handoff:** once the client commits → per-repo build stories for the dev team.
- **Write:** idea → a story with falsifiable criteria and at least one regression guard.
- **Tighten:** a vague ticket → the same story rewritten to the standard, with before → after → why.
- **Check:** a demo or finished work → each criterion marked pass / fail / unverified, with evidence.

It writes to a tracker only after you approve; by default it returns Markdown.

### Retry and reopen safely

- **Same-session retry:** reuses the marked comment, deterministic transcript attachment, and identical
  code link. The session's hours count once.
- **Later session:** adds one new session record and adds that session's actual once to the cumulative total.
- **Reopened work:** `/ccthis` removes only the stale `chonchi` label, preserves other labels, and returns
  an unstarted or review-stage parent epic to **In Progress**.

## Rules that keep Linear correct

- An **epic** is one coordinated product outcome. A **work issue** is one ownable, reviewable, verifiable
  package.
- A code work issue never spans repositories. One repository may contain several work issues.
- The work issue owns its branch, PR, estimate, actuals, state, and handoff. The epic only aggregates its
  children; one child's data never overwrites the epic.
- A `chonchi` label means the transcript and code link both landed. A child counts as handed off only when
  it also has a review/completed state.
- The epic moves to **In Review** only when every child is handed off. A partial handoff never promotes
  the epic to In Review and never changes untouched siblings.

## Reference

### Update

```text
/dme-upgrade
```

This pulls the latest version and re-runs setup. Manual update:

```bash
cd ~/.claude/skills/dme-skills && git pull && ./setup
```

This repository previously lived at `dmenetwork/dme-cc`. Existing clones keep working through GitHub's
redirect and the skills' legacy-path fallback. New installs should use `jjdmev2/dme-skills`.

### Transcript export and security

This part is Claude Code specific today. Claude Code stores each session as JSONL. The installed session hook records the active transcript path;
`/chonchi` converts it to Markdown, uploads it to Linear, and attaches the current GitHub link. You do not
need to run `/export` manually.

Transcripts can contain secrets printed in the terminal, including tokens, `.env` values, keys, and signed
URLs. Review and redact the transcript before upload unless the Linear workspace and issue are private.

### Layout

```text
linearthis/SKILL.md      # plan: idea → standalone work issue or epic + work issues
storythis/SKILL.md       # design handoff → standalone work issue or epic + work issues; project/design issue as needed
ccthis/SKILL.md          # build: one work issue → one branch + one PR
chonchi/SKILL.md         # review: transcript + code link + actuals + epic roll-up
acceptance-criteria/SKILL.md  # define done anywhere: write, tighten, or check a story's AC
dme-upgrade/SKILL.md     # update the pack and re-run setup
scripts/
  session-hook.sh        # records the active transcript path
  transcript-to-md.mjs   # converts Claude JSONL to Markdown
  gh-links.sh            # finds the current repo, branch, commit, and PR
setup                    # installs the hook and configures the Linear MCP
```

### License

MIT — see [LICENSE](LICENSE).
