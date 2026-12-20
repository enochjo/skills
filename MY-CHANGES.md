# My changes to Matt Pocock's skills

This is a fork of [mattpocock/skills](https://github.com/mattpocock/skills). Every edit made on top of Matt's version is listed here, so a sync from upstream can be checked against them.

## `.claude-plugin/marketplace.json`

- Marketplace `name` changed from `mattpocock` to `enochjo`, so the installed plugin is never confused with Matt's original.
- Plugin entry `name` changed from `mattpocock-skills` to `myskills`, matching `plugin.json`.

## `.claude-plugin/plugin.json`

- Plugin `name` changed from `mattpocock-skills` to `myskills`, so skills are called as `myskills:<skill>` and the plugin installs as `myskills@enochjo`. `package.json`'s `name` stays `mattpocock-skills`, so changesets are untouched.

## `skills/principles/` (new bucket)

- All 24 `principle-*` skills copied verbatim from [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT, Lauren Tan) at cursor/plugins commit `aa9d1df`, with one change: the `disable-model-invocation: true` line is removed from each, so the model can invoke them directly as well as through the `principles` index.
- `principles`: new. Its body is the Principles section of pstack's `poteto-mode/SKILL.md` at the same commit, verbatim, plus two sentences from that file: the `../<name>/SKILL.md` location line the rule to name each principle that shaped a decision and cite only those whose leaf was read, and the poteto-mode Subagents rule to spawn every direct subagent as a `poteto-agent` and respect the type set by called skills.
- Registered in `.claude-plugin/plugin.json`'s `skills` array. No entry in the top-level `README.md`, no docs page and no mention in `ask-matt`, to keep Matt's files untouched.
- Reading leaves by path departs from `.agents/invocation.md`, which wants Skill tool calls and forbids reaching a user-invoked skill. This is deliberate: it keeps poteto's method unchanged.
- To refresh from pstack: re-copy each `principle-*/SKILL.md` and the Principles section of `poteto-mode/SKILL.md`, then delete the `disable-model-invocation: true` line from each `principle-*/SKILL.md`.

## `agents/poteto-agent.md` (new)

- Adapted from pstack's `agents/poteto-agent.md` at `aa9d1df`. It names `/principles` wherever pstack names `/poteto-mode`, reads `principles/SKILL.md` instead of `poteto-mode/SKILL.md`, searches `~/.claude/plugins/` instead of `~/.cursor/plugins/`, uses `model: opus` instead of the Cursor model slug, and drops `is_background` and the pointer to poteto-mode's Subagents section. Registered in `plugin.json` under `agents`.

## `skills/engineering/implement-spec/SKILL.md`

- One paragraph added after "Delegate all hands-on work": every subagent spawned directly in a step starts as a `poteto-agent` with the absolute path of `principles/SKILL.md` in its brief. Subagents of called skills, such as `code-review`, keep their own type.

## `skills/engineering/implement/SKILL.md`

- One line added: read `principles/SKILL.md` in full before starting.

## Version

- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` carry no `version` field. Claude Code then uses the git commit SHA as the version, so every merge to `main` is an update and no version bump is needed. On a sync from upstream, delete any `version` field Matt's manifests bring back, or installs pin to it and stop updating.
- `package.json` still carries `1.3.3-enochjo.4`; Claude Code doesn't read it.

## `skills/engineering/design-review/` (new)

- New skill, modelled on `code-review`: one **Design** axis run in a fresh sub-agent, judged against the repo's `DESIGN_STANDARDS.md` plus eight of Nielsen's ten usability heuristics as a baseline. Step 1 is `code-review`'s, verbatim.
- Registered in `.claude-plugin/plugin.json`'s `skills` array and listed in `skills/engineering/README.md`. No entry in the top-level `README.md`, no docs page and no mention in `ask-matt`, to keep Matt's files untouched.
