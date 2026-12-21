# My changes to Matt Pocock's skills

This is a fork of [mattpocock/skills](https://github.com/mattpocock/skills). Every edit made on top of Matt's version is listed here, so a sync from upstream can be checked against them.

## `.claude-plugin/marketplace.json`

- Marketplace `name` changed from `mattpocock` to `enochjo`, so the installed plugin is never confused with Matt's original.
- Plugin entry `name` changed from `mattpocock-skills` to `myskills`, matching `plugin.json`.

## `.claude-plugin/plugin.json`

- Plugin `name` changed from `mattpocock-skills` to `myskills`, so skills are called as `myskills:<skill>` and the plugin installs as `myskills@enochjo`. `package.json`'s `name` stays `mattpocock-skills`, so changesets are untouched.

## `skills/principles/` (new bucket)

- Two `principle-*` skills copied verbatim from [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT, Lauren Tan) at cursor/plugins commit `aa9d1df`: `principle-redesign-from-first-principles` and `principle-subtract-before-you-add`. The only change is that the `disable-model-invocation: true` line is removed from each, so the model can invoke them.
- Registered in `.claude-plugin/plugin.json`'s `skills` array. No entry in the top-level `README.md`, no docs page and no mention in `ask-matt` or any other skill of Matt's.
- The rest of pstack isn't vendored. Install it on its own as `pstack@cursor-plugins` and run it with `/pstack:poteto-mode`.
- To refresh from pstack: re-copy each `SKILL.md`, then delete its `disable-model-invocation: true` line.

## Version

- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` carry no `version` field. Claude Code then uses the git commit SHA as the version, so every merge to `main` is an update and no version bump is needed. On a sync from upstream, delete any `version` field Matt's manifests bring back, or installs pin to it and stop updating.
- `package.json` still carries `1.3.3-enochjo.4`; Claude Code doesn't read it.

## `skills/engineering/design-review/` (new)

- New skill, modelled on `code-review`: one **Design** axis run in a fresh sub-agent, judged against the repo's `DESIGN_STANDARDS.md` plus eight of Nielsen's ten usability heuristics as a baseline. Step 1 is `code-review`'s, verbatim.
- Registered in `.claude-plugin/plugin.json`'s `skills` array and listed in `skills/engineering/README.md`. No entry in the top-level `README.md`, no docs page and no mention in `ask-matt`, to keep Matt's files untouched.
