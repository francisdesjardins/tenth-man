# Changelog

All notable changes to this skill are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the skill follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). The skill is prose, so any change to
its text that changes what an agent does is a change of behaviour: it changes the version in
`plugin.json` and in the skill's `metadata.version` in the same push, since a Claude Code user
keeps the cached copy until that string changes. Until the first release, tagged `v0.1.0`,
changes go under Unreleased and the version stays 0.1.0.

## [Unreleased]

### Added

- The `tenth-man` skill: the proposal, one fresh dissenter bound to disagree, each objection
  checked where it can be and answered (Accepted, Accepted in part, Refused; Not checked, with
  the reason, when it cannot be checked), the decision left to the user, and the table kept so a
  later round starts from it.
- The dissenter started as a subagent, through the agent's CLI with the brief in a file, or by a
  brief the user pastes into a new session; never written by the session itself. It is told to
  read only: a probe that would build or test is described, read by the session, then run.
- The dissenter's model and effort: named in the request, else in the agent's instruction files,
  else the session's, with a question when the run falls below the recommendation (a strong
  model, effort high) and the user did not set it.
- An `argument-hint` for Claude Code's autocomplete: `model=` and `effort=`, each with its
  default, the session's.
- A short, fixed list of questions, each with a default; `ask=no` skips them all.
- Optional settings, all off by default and described in `references/settings.md`: `time=…`, a
  time target for each dissenter, kept by reading the clock; `dimensions=…`, the angles a single
  dissenter examines first; `split=…`, one dissenter per listed dimension beside one on every
  angle; a single dissenter and the request's values when the reference cannot be read. Defaults
  can sit in the agent's instruction files; the request overrides or clears them.
- The round recorded before it is presented, with the dissenter's reply kept beside it; the
  accepted objections folded into the proposal only on the user's yes.
- Repeat rounds: every refused, partly accepted, unfolded or unapplied answer rechecked against
  the passage it cites, every unchecked one checked, then the dissenter's own objections.
- The round's folder: a place the agent's instructions name, else a `.tenth-man/` folder that
  ignores itself. No folder outside the project, and no existing ignore file or git
  configuration changed.
- Installation with the skills CLI, as a Claude Code plugin, as a pi package, or by copying
  `skills/tenth-man/`, which carries its settings reference and licence.

[Unreleased]: https://github.com/francisdesjardins/tenth-man/commits/main
