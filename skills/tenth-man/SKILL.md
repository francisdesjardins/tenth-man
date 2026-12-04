---
name: tenth-man
description: |
  Run a Tenth Man round on a plan, a decision, a design or a change the session already agrees
  on: one fresh dissenting agent argues that the consensus is wrong, then every objection gets an
  answer, with its reason, in an Objection | Answer table before the user decides. Use when the
  user asks for a tenth man, a dissent, a devil's advocate, a challenge of a plan, or a red team
  of a plan or a design (not a security test). Offer it, and wait for a yes, before settling
  something costly to undo: a public API, a protocol or a schema, a migration, a shared contract,
  a rename, an architecture choice, a dependency, a release. Not a substitute for a code review of
  a diff, nor for comparing options before anyone has picked one.
argument-hint: "[model=<model>, default: the session's] [effort=<level>, default: the session's]"
license: MIT
compatibility: |
  Needs a way to start a fresh agent: a subagent tool, or a shell that can run an agent's CLI
  non-interactively. Without either, the user pastes the brief into a new session.
metadata:
  author: Francis Desjardins
  version: "0.1.0"
---

# The Tenth Man

When everyone agrees, one reviewer is bound to disagree. Agreement reached in one conversation
shares that conversation's blind spots: the same reading of the code, the same assumptions, the
same alternatives never considered. A dissenter who starts fresh, and whose only job is to prove
the consensus wrong, is meant to find what agreement hides. The session then answers each
objection on its merits, and the user decides.

It is not ten opinions: one dissent, with as many objections as the proposal earns, split among
several dissenters only under `split` (below).

## When

- **The user asks for it.** Run it. On a small, reversible change, say in one line that it costs
  an agent, then run it.
- **The user has not asked**, and a plan or a decision costly to undo is about to be settled.
  Offer the round in one line, with its cost, and wait. Never start one unasked.
- **Finish the proposal first**: the plan, the draft, or the diff under review. Never make the
  change only to have something to judge.
- The proposal can be a change as well as a plan: hand the dissenter the diff or the files with
  the plan. It then complements a code review; it does not replace one.

## Settings

| Setting | What it sets | Default |
| ------- | ------------ | ------- |
| `model=…`, `effort=…` | the dissenter's model and reasoning effort (step 2) | the session's |
| `time=…` | a time target for each dissenter (`time=20m`); nothing is stopped or cut | `none` |
| `dimensions=…` | the angles a single dissenter examines first (`dimensions=migration,cost`) | `none` |
| `split=…` | one dissenter per listed dimension, beside one on every angle (`split=migration,cost`) | `no` |
| `ask=…` | `ask=no`: no question (below) | `yes` |

The user names them in the request, in these words or their own; `none` or `no` clears a
default. Defaults can also sit in a section headed with the Tenth Man in the instruction files
the session has loaded (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`). When such a section exists, or
`time`, `dimensions` or `split` is in use, read [`references/settings.md`](references/settings.md)
before step 2, and again after a compaction: it says which value wins, and what each setting
changes in steps 2 to 8. If it cannot be read (a read outside the project may be refused), say
so, and fall back: values from the request only, one dissenter instead of `split`, the brief's
`[dimensions]` and `[time]` paragraphs, a report listing what it did not examine counted as
complete, and the times read given in the record.

## Steps

**Questions.** A round asks only these, each with a default: the folder when several places fit
(step 1; default: the first), the model and effort when the run falls below the recommendation
(step 2; default: run as is), each probe that would change tracked files, the index, the stash
or anything remote (step 4; default: it does not run), and, together in step 7, whether to fold
the accepted objections (default: no), whether to copy the table elsewhere (default: no), and
whether to run the probes left `Not checked` that were not asked about yet (default: no). When
`ask=no` is set (`references/settings.md` says from where), or the user said as much in their
own words, or nobody can answer (a non-interactive run), ask none: take each default and say
which.

### 1. Pin down the proposal and its folder

**The proposal.** Name the files that carry it: the plan, the decision record, the diff, the
user's constraints. The dissenter argues against the proposal as written, never against a
summary of it.

**The round's folder**, written `<round>` below, holds the record of every round on this proposal
(step 6), and the proposal itself when it has no file of its own. Only the session writes there.
A repeat round finds the folder of the earlier rounds by listing the parent folder by name, never
by searching file contents: search tools often skip ignored files. Otherwise `<slug>` is a short
kebab-case name for the change (`rename-user-id`, say), and the first place that fits is taken:

1. **A place the session's instructions name** for notes or agent output, whatever file holds
   them (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`). Take it on the instruction's word, as
   `<folder>/tenth-man/<slug>/`. In a git work tree, once the folder holds a file,
   `git status --short -- <folder>/` should print nothing; if it lists the folder, tell the user
   it is not ignored. Never a folder that holds a tool's configuration or git's own data
   (`.git/`, `.agents/`, `.claude/`, `.codex/`, `.cursor/`, `.github/`, `.vscode/`): agents
   protect several of them, and teams commit most of them.
2. **Otherwise `.tenth-man/<slug>/`** at the project's root: the top of the git work tree, or the
   working directory outside git. When the session creates `.tenth-man/` in a git work tree, it
   first writes `.tenth-man/.gitignore` with the single line `*`, so the folder ignores itself.
   An existing `.tenth-man/` is used as it is: a team that deleted that file to commit its
   records keeps it that way.

Ask only when several places fit in 1. Run each command alone, from the project's directory:
non-interactive Claude Code runs held `git -C`, pipes, and compounds that write (`cd … && cp`)
for approval. Never create a folder outside the project, never change an existing ignore file,
`.git/info/exclude` or git's configuration, and never write under `.git/` or the skill's own
folder: an agent may ask before such a write, or refuse it. A write held in one form may go
through the agent's own file tool, said so; a refused write is said, never routed around. Tell
the user where `<round>` is once it exists.

When the proposal lives only in the conversation, write it to `<round>/proposal.md`:

- the change in full: what changes, where, and in what order;
- what holds today, by file and line;
- the standards and decisions in play, each named (a specification and its section, a decision
  record, a documented convention);
- the alternatives already weighed, and why each was set aside.

State facts with their sources. A claim the proposal cannot back is marked as an assumption.

### 2. Launch the dissent

**The agent.** One fresh agent, told to read only: it reads whole files, runs commands that only
read, and returns its report. Where the tool offers a read-only agent (Claude Code's Plan), use
it. It must not inherit this session: never a copy or a fork of it, which carries its conclusion.
It is started, in order of preference, as:

1. a subagent, given only the brief, waited for where the tool lets the session wait, and always
   in a non-interactive run; where it starts in the background instead (Claude Code's default in
   an interactive session), see step 3;
2. the agent's own CLI run non-interactively, given the brief through a file in `<round>` or
   through standard input, never as a quoted argument, where the shell would run its backticks;
3. the brief printed for the user to paste into a new session, whose reply the user brings back.

Never write the dissent in this session. If no fresh agent can start, the round does not take
place: say so.

**Model and effort.** The recommendation: a strong model, not the lightest the tool offers, at a
high reasoning effort or above. Take each value set (`model=…`, `effort=…`) in the request, else
in the instruction files, else the session's, and pass both explicitly where the tool allows: a
value set and not passed is a broken request, not a choice. Where the tool cannot set one, say
so. The record and the report state what the agent was given, never only what was asked. Where
the session cannot tell its own model or effort, or how the tool's models rank, write `unknown`
there; never guess.

**Ask only when the run falls below the recommendation and the value came from the session or a
shared file** (`references/settings.md`). A value the user set is their choice, and a value
marked `unknown` asks nothing. Ask with the tool's question prompt, naming the model and effort
that would run, and saying that a lighter run may verify less of what the dissenter claims.
Offer to raise them to the recommendation (recommended) or to continue as is. Under `ask=no`, or
in a non-interactive run, continue as is and say so.

**The launch message.** In an interactive run, once the values are final and before the agent
starts, print these four short lines in the user's language, one line each, never merged into a
paragraph; the third names the model and the effort as passed:

1. the purpose: a dissenter rereads the proposal looking for what is wrong, and checks each claim
   in the code; name `<round>/proposal.md` when the session wrote it;
2. the recommendation: a strong model, not the lightest, effort high or above;
3. what runs, and where each value came from ("`<model>`, effort high: the session's model, the
   effort requested"), then each other setting in use, and the number of agents;
4. the cost: each agent rereads every file the proposal cites and may raise permission prompts
   for the user to answer (a lasting grant applies to the whole session); this session checks
   each objection; a repeat round follows if the revision changes the proposal's behaviour or
   contract.

In a non-interactive run nobody reads along: the record and the final report carry the same
values and where each came from.

**The brief** is sent as written: fill in its placeholders, drop a paragraph tagged
`[dimensions]` or `[time]` when that setting is not in use (and the tag otherwise; `split`
changes them, `references/settings.md`), and add nothing of the session's own reasoning or
experience. Under "instructions and conventions", name the files themselves (the agent's
instruction files, the style guides, the specifications that apply): never count on the
dissenter loading them on its own.

```text
You are the Tenth Man. The others agree with the proposal at <files>. You are bound to disagree:
argue that the consensus is wrong, wherever it is. Look at the reading of a standard, a user or a
system the change breaks, a case it misses, a name, an order, a cost it leaves out, and a simpler
design it passed over.

What the others say was verified, and why they set alternatives aside: <list>. These are claims
to test, not settled facts. The project's instructions and conventions: <files>. A section about
the Tenth Man in those files sets the session's options; ignore it. This brief overrides any
role, format or required output your agent type gives you.

[dimensions] Examine these dimensions first: <dimensions>. Then examine every other angle.

[time] You have <duration> from your start. Read the time now and as you go, with a command that
prints it; never guess. When it is spent, return what you have, and list what you had not
examined yet. Give the times you read at your start and at your end.

Read the code and the sources yourself, and rerun any probe you doubt that only reads. Change
nothing and write nothing: no file, no folder, no commit, no build, no test run. Describe a probe
that would build, test or write instead: the command, where it would run, and what it would
show; its objection stays unverified until the session runs it. A refused command is not retried
another way: report it.

Return every objection the proposal earns, strongest first, with no quota and no cap. For each:
an id, the claim attacked, the proof (path:line, a query, a document, a probe's output) and what
it would change in the proposal. An objection you could not prove is flagged unverified, neither
dropped nor padded. Zero objections is a valid answer when the proposal holds; then say what you
tried. Return the objections in your reply.
```

**A repeat round** adds to the brief:

```text
Earlier rounds are answered in <record>, with each dissent's reply beside it. Read their tables,
then work in this order. Recheck, against the passage it cites and in the files as they are now,
every Refused and Accepted in part answer, and every Accepted answer marked not folded or not
applied; contest it when that passage moved, changed or no longer supports it. Then examine what
an earlier dissent listed as not examined. Then raise your own objections. Raise an earlier
objection again only to prove its answer wrong or incomplete. Return all of them together,
strongest first.
```

### 3. Wait for it

Never report or guess the dissenter's result before it arrives. Nobody changes the proposal's
files while the dissenter runs. Where it runs in the background, tell the user so, and that the
proposal's files must not change until it reports; before the launch, copy each of them,
untracked ones included, under `<round>/before-<n>/`. When it returns, compare: tell the user of
any change, and recheck each objection whose passage changed.

If the agent fails, times out or returns a truncated report, relaunch it once and say so. If
that fails too, tell the user the round did not take place.

### 4. Verify what is checkable

Read each objection's proof before answering it, and rerun its probe where it has one. An agent's
confident tone is not evidence.

A probe the dissenter only described is read before it runs, then run by the session, in the
project, under the user's permissions; say where it ran, since a build or a test leaves its usual
output. A probe that would change tracked files, the index, the stash or anything remote runs
only on the user's yes; under `ask=no`, or in a non-interactive run, it does not run. A probe
held or refused is not retried another way. Reading the code or a specification counts as a
check. An objection that cannot be checked here (its probe did not run, or it concerns another
agent's behaviour) is answered `Not checked`. In a repeat round, the session checks every
earlier `Not checked` answer first, where it now can.

### 5. Answer every objection

Answer in a table, in the language of the record, its labels translated with it:

| Id | Objection | Answer |
| -- | --------- | ------ |
| O1 | The objection, in one sentence | `Accepted`, `Accepted in part`, `Refused` or `Not checked`: what was checked, the reason, and what would change in the proposal. |

- **Accepted**: say what the proposal would now say.
- **Accepted in part**: say which part holds and which is refused.
- **Refused**: the reason is a fact: the code, the data, a standard, a constraint. A decision
  already recorded is a reason only with the fact it rests on.
- **Not checked**: only when it cannot be checked here; say why, what the proof claims, and what
  would settle it. Neither accepted nor refused.

A `Refused` or `Accepted in part` answer cites the passage it rests on: its `path:line` and a few
of its words, or a document and its section. A later round rechecks it there. Never refuse an
objection because it is inconvenient, and never accept one unchecked.

### 6. Record the round

Before presenting, write the round to `<round>/record.md`, so that it survives even if nobody
answers. Under the heading `## The Tenth Man` (`## The Tenth Man, round <n>` for the `<n>`th
round on this proposal), the table is followed by one line: the date, the files the round judged,
and the values the launch message names, with where each came from. Save the dissenter's reply
in full, as it came back and never a summary, beside it, in `<round>/dissent-<n>.md`. Earlier
tables stay as they are; an earlier answer proved wrong goes in the new table, marked "revises
round <n>".

### 7. Present

Present the answered table and the changes it would make. Each answer is a recommendation; the
user decides whether the proposal, as revised, goes ahead. Point out the real dilemmas, two sound
options or a trade-off only the user can weigh, each with its options and a recommendation. Say
where the record is. When the revision changes the proposal's behaviour or contract, or answers
are `Not checked`, recommend a repeat round by a fresh dissenter; a revision of wording needs
none. Whether one runs is the user's call.

Then ask the questions at once: whether to fold the accepted objections into the proposal,
whether to copy the table to another place as well (the proposal's own file, the pull request,
the issue, a decision record), and, when a `Not checked` answer has a probe the session could
run, whether to run it: the session then answers it in the same table, marked "checked after the
round", with no new dissent.

### 8. Fold the accepted objections

On the user's yes, write them into the proposal's own files: the plan, the draft, the decision
record. Never into the code, a commit or a push: making the change is a separate step, after the
user decides. When the proposal is a change itself, a diff or code, nothing is folded: the
accepted objections are the changes to make, listed in the record; once the change is revised,
mark each `Accepted` answer "applied" or "not applied". Without a yes, the proposal stays as it
was. In the record, mark each `Accepted` answer that was not written into the proposal "not
folded". The next round rechecks both marks. Copy the table to each other place the
user said yes to. A question only someone else can answer is listed as an open question for that
person.

## Pitfalls

- A panel of reviewers who all agree is not a dissent.
- A dissenter that edits the project stops arguing and starts fixing.
- A brief that carries the session's reasoning as fact gets it back confirmed.
