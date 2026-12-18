# My changes to Matt Pocock's skills

This is a fork of [mattpocock/skills](https://github.com/mattpocock/skills). Every edit made on top of Matt's version is listed here, so a sync from upstream can be checked against them.

## `.claude-plugin/marketplace.json`

- Marketplace `name` changed from `mattpocock` to `enochjo`, so the installed plugin shows as `mattpocock-skills@enochjo` and is never confused with Matt's original.

## `skills/principles/` (new bucket)

- Principle skills copied from [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT, Lauren Tan) at cursor/plugins commit `aa9d1df`: `principle-laziness-protocol`, `principle-foundational-thinking`, `principle-redesign-from-first-principles`, `principle-attack-the-premise`, `principle-subtract-before-you-add`.
- Three more from the same commit: `principle-guard-the-context-window`, `principle-never-block-on-the-human`, `principle-encode-lessons-in-structure`.
- Each has its `disable-model-invocation: true` line removed, so agents can load it on their own. Nothing else in the files is changed.
- Registered in `.claude-plugin/plugin.json`'s `skills` array. They have no entry in the top-level `README.md`, no docs page and no mention in `ask-matt`, to keep Matt's files untouched.
- To refresh from pstack: re-copy each `SKILL.md` and remove that one line.

## Version

- `package.json`, `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` carry `1.3.3-enochjo.N` (currently `1.3.3-enochjo.2`) instead of Matt's version, so Claude Code sees a new version and downloads the added skills. On a sync from upstream, keep a version above Matt's and bump the `enochjo.N` suffix.
