# Settings

Read this when an instruction file holds a section about the Tenth Man, or when `time`,
`dimensions` or `split` is in use (`SKILL.md`, "Settings"). Everything else stays as `SKILL.md`
says.

## Where a value comes from

The request first: a value the user names there wins, and `none` or `no` clears a default. Then
the instruction files the session has loaded, in a section headed with the Tenth Man:

```text
## Tenth Man

model=<model> effort=high time=30m dimensions=migration,cost
```

A file tracked by git (`git ls-files` lists it) is shared: someone else may have written it, and
so is a policy file an organisation manages (Claude Code's managed `CLAUDE.md`). Any other file
is the user's own: a local or personal file, the user's global file. Between two files that
disagree, a managed file wins, then a local file over the project's, then the project's over the
user's global one; instruction files define no order of their own, so this one is the skill's.

- A value from the request or the user's own files is the user's choice: the gate in step 2 does
  not ask about it, and `ask=no` counts.
- A value from a shared file is a default: the gate still asks about a model or effort below the
  recommendation, and `ask=no` there is ignored. In a non-interactive run nobody reads the launch
  message, so the record and the report name the file a shared `split` or `time` came from.
- A value the agent cannot honour (a model it does not offer) is said, and the session's own
  runs instead.

The launch message and the record name where each value came from, the file included.

## `dimensions=…`

The angles a single dissenter examines first. The order changes, the reach does not: every other
angle is still examined after them. Under `split`, `dimensions` is not used.

**The brief** (step 2) keeps its `[dimensions]` paragraph. In a repeat round, the order is: the
rechecks, then what was listed as not examined, then the dimensions, then every other angle. The
rechecks ignore the dimensions.

## `split=…`

`split=migration,cost`: one dissenter per listed dimension, and one on every angle beside them,
so that splitting never covers less than a single dissenter would. The session never picks the
dimensions: they choose where the dissent looks, and the session agrees with the proposal.

**Starting them** (step 2). The session starts every agent itself, all at once where the tool
allows, each by the same route and with the same model and effort, so that each keeps the
read-only mode. Through route 3 (a pasted brief), one dissenter runs instead, on every angle, and
the session says why: N+1 briefs to paste and bring back is a cost the user did not choose. The
launch message gives the number of agents, and the cost line counts each one.

**The briefs.** The agent on every angle gets the brief as it stands, and is the only one given
the repeat-round paragraph. Each other agent gets the brief without its `[dimensions]`
paragraph, plus:

```text
Your dimension: <dimension>. Another dissenter covers every other angle. Raise an objection
outside your dimension only when it would sink the proposal, and mark it "outside the dimension".
```

**Waiting** (step 3). Each agent that fails is relaunched once. The round goes on without a
dimension's agent, and the record names each one missing. Without the agent on every angle, the
round does not take place: the others were told to leave its angles to it.

**Merging** (step 4). The session merges the objections into one list, numbered anew. Each entry
names the ids it came from (`migration O2`), and an objection that two agents raised is one
entry, naming both.

**The record** (step 6). Each reply is saved as it came back: the agent on every angle's in
`dissent-<n>.md`, each other in `dissent-<n>-<slug>.md`, the slug made from its dimension
(lowercase, hyphens, ASCII), with `-2`, `-3` added when two slugs meet.

## `time=…`

A time target for each dissenter, counted from its own start. Nothing bounds the round: no
dissenter is stopped, and the session's checks (step 4) are never cut.

**The brief** (step 2) keeps its `[time]` paragraph.

**Kept, not enforced** (step 3). No agent sees a clock unless it reads one. The session never
stops a dissenter for the time: it waits, and uses a late report as it is. A report that lists
what it had not examined is complete, not truncated, and is never relaunched for it. An agent
relaunched after a failure gets the full duration again.

**The record** (step 6). The session reads the clock at the launch, at each return, and before
and after its checks, or writes `unknown`. The record gives each dissenter's start and end as it
read them, by how much it ran over, how long the checks took, and what each dissenter listed as
not examined, so that a repeat round takes it up.
