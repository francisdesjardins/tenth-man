# tenth-man

An agent skill that puts a plan, a decision or a change everyone agrees on through the Tenth Man
before it is settled. One fresh agent is bound to argue that the consensus is wrong. Each of its
objections is checked where it can be, and answered: accepted, accepted in part, or refused with
its reason. Then you decide.

It is a process, not a tool: it fits any project and any language. It needs an agent that reads
`SKILL.md` skills and can start a fresh agent: a subagent tool, or a shell that runs the agent's
CLI. Without either, the skill hands you the brief to paste into a new session.

## Why

A design agreed on in one conversation shares that conversation's blind spots: the same reading
of the code, the same assumptions, the same alternatives never considered. Asking the same agent
"are you sure?" gets the same answer, and a reviewer handed the conclusion tends to confirm it.

The Tenth Man starts fresh, from the proposal and the code alone, and its only job is to prove the
proposal wrong. What it raises is answered in writing, so the decision keeps its reasons.

## Example

**The proposal:** wrap every outgoing API call in a `retry` helper: 10 attempts, exponential
backoff from 200 ms.

**The Tenth Man raises four objections:**

| Id | Objection | Answer |
| -- | --------- | ------ |
| O1 | `createOrder` is a POST with no idempotency key: a retry after a lost response creates a second order. | Accepted: only idempotent calls, or calls carrying an `Idempotency-Key`, are retried. |
| O2 | `fetch` does not fail on a 5xx or a 429, so most server errors are never retried. | Accepted: retry is decided by status (408, 429, 502, 503, 504). |
| O3 | Ten attempts block a failing call for about 205 seconds, 102 of them asleep after the last attempt. | Accepted in part: 3 attempts, a cap on each delay, no sleep after the last; the exponential backoff stays. |
| O4 | `attempts` is a misleading name. | Refused: it counts attempts, exactly what the plan says (`src/retry.ts:1`, `attempts = 10`). |

A plan everyone agreed on would have created duplicate orders; the round turned it into a retry
policy per call.

## How a round goes

1. **The proposal**: the files that carry it, or a file written for it: the change, what holds
   today by file and line, the standards and decisions in play, the alternatives already weighed.
2. **The dissent**: a fresh agent (or several, under `split`), given the proposal and the
   paths but never the conversation, returns its objections strongest first, each with its proof
   and what it would change. Where it runs in the background, leave the proposal's files alone
   until it reports.
3. **The answers**: each claim checked, then accepted, accepted in part, or refused with the
   passage it rests on; one that cannot be checked here says `Not checked`, and why.
4. **The record**: the table written down before you see it, so a later round rechecks every
   refusal against the passage it cites.
5. **The decision**: yours. The answers are recommendations, and the real dilemmas are pointed
   out, each with a recommendation. On your yes, the accepted objections are folded into the
   proposal, never into the code.

[`SKILL.md`](./skills/tenth-man/SKILL.md) holds the whole process and the dissenter's brief.

## Where the name comes from

The rule comes from *World War Z*, Max Brooks's 2006 novel and above all its 2013 film, a zombie
movie. A Mossad official explains it: when nine people look at the same information and reach the
same conclusion, the tenth is obliged to disagree, and to assume the other nine are wrong. That is
how, in the story, one state takes seriously a threat everyone else calls impossible.

Behind the fiction is a real practice: the devil's-advocate unit Israeli military intelligence set
up after the 1973 war, when a consensus had missed the coming attack. A noble rule, made famous by
a horror film.

## Installation

**With the skills CLI**, for Claude Code, Codex, OpenCode, Cursor and other agents:

```text
npx skills add francisdesjardins/tenth-man
```

**As a Claude Code plugin:**

```text
/plugin marketplace add francisdesjardins/tenth-man
/plugin install tenth-man@tenth-man
```

**As a pi package:**

```text
pi install git:github.com/francisdesjardins/tenth-man
```

**By hand:** copy the folder `skills/tenth-man/` into your agent's skills folder:
`.agents/skills/` in a project or `~/.agents/skills/` for every project (Codex, pi), or
`.claude/skills/` and `~/.claude/skills/` (Claude Code). The folder holds the skill, its
settings reference and its licence.

## Usage

Ask for it in your own words:

```text
Run a tenth man on the migration plan in docs/plans/split-orders-table.md.

Before we rename this endpoint, put it through the tenth man.

We all agree on moving sessions to JWTs. Find the tenth man.
```

Or call it by name: `/tenth-man:tenth-man` as a Claude Code plugin, `/tenth-man` when copied by
hand, `/skill:tenth-man` in pi, `$tenth-man` in Codex.

Before a change that is costly to undo, the agent may offer a round; it runs only on your yes.

A round takes a few settings, in these words or your own:

| Setting | What it sets | Default |
| ------- | ------------ | ------- |
| `model=…`, `effort=…` | the dissenter's model and effort (`model=opus effort=xhigh` in Claude Code) | the session's |
| `time=…` | a time target for each dissenter (`time=20m`) | `none` |
| `dimensions=…` | the angles a single dissenter examines first, before every other (`dimensions=migration,cost`) | `none` |
| `split=…` | one dissenter per listed dimension, beside one on every angle (`split=migration,cost`) | `no` |
| `ask=…` | `ask=no` skips every question the round would ask; the skill says which default it took | `yes` |

Below the recommendation, a strong model (not the lightest) at a high effort or above, the skill
asks first, unless you set the model and effort yourself.

The time is a target, not a limit: each dissenter reads the clock and returns what it has, with
what it had not examined. Nothing bounds the round: a dissenter that runs over is waited for,
never stopped, and the session's checks are never cut. The record gives the times.

Defaults can sit in your agent's instruction files, in a section headed with the Tenth Man; the
request still wins, and `none` or `no` there clears a default. For Claude Code, in `CLAUDE.md`:

```text
## Tenth Man

model=opus effort=xhigh time=30m dimensions=migration,cost
```

A file tracked by git, or one your organisation manages, counts as shared: a model or effort
there below the recommendation still gets the question, and an `ask=no` there is ignored. Your
own files (local, personal, global) count as your choice. By default, Claude Code reads
`AGENTS.md` only when there is no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md`; other
agents read their own file (`AGENTS.md`, `GEMINI.md`). A model an agent does not offer is said
and replaced by the session's own.
[`references/settings.md`](./skills/tenth-man/references/settings.md) holds the details.

In an interactive Claude Code session, the dissenter runs in the background by default: leave the
proposal's files alone until it reports. Claude Code's documentation names the switch that lets
the session wait (`CLAUDE_CODE_FORK_SUBAGENT=0`).

The settings reference sits in the skill's folder. Where the skill is installed outside your
project (a plugin, `~/.claude/skills/`), a non-interactive run may refuse to read it; the round
then runs on the request's values alone, with one dissenter, and says so. To let the read
through, add the skill's folder to the agent's readable directories (`--add-dir`, or
`additionalDirectories` in Claude Code's settings).

## What it touches

- **The round's folder** holds the record of every round on a proposal, the dissenter's replies,
  the proposal itself when it exists only in the conversation, and, while a dissenter runs in the
  background, a copy of the proposal's files (`before-<n>/`) to spot a change. It goes where your
  agent's instructions say (a git-ignored folder for notes or agent output, named in `AGENTS.md`,
  `CLAUDE.md` or the like), else under `.tenth-man/<slug>/` at the project's root. A new
  `.tenth-man/` gets its own `.gitignore` holding `*`, so the folder ignores itself. To commit
  your records, delete that file: the skill never writes it again. Being ignored, the records are
  also deleted by `git clean -X` or `-x`.
- **The dissenter** is told to read only, and is started in a read-only mode where your agent
  offers one; it still runs under your agent's permissions. A probe that would build or test, it
  describes; the session reads it, then runs it in your project and says so. Builds and tests may
  leave their usual output there, and a probe that would touch tracked files, the index, the
  stash or a remote runs only on your yes.
- **The accepted objections** are folded into the proposal's files only on your yes. The skill
  changes no code.
- **The answered table** is copied to the proposal's file, a pull request or an issue only on your
  yes.
- **Never changed**: an existing ignore file, anything under `.git/` (including
  `.git/info/exclude`), git configuration, and the skill's own folder. No folder is created
  outside the project.

Earlier drafts of the skill were run end to end on Claude Code, through a subagent, in
non-interactive runs. On other agents, and through an agent's CLI or a pasted brief, it relies on
what their documentation says. In a non-interactive run, the session can run only the commands
your agent already allows: to have it run your tests, allow your test command there.

## License

Copyright 2026 Francis Desjardins. Released under the MIT License: see [`LICENSE`](./LICENSE).
