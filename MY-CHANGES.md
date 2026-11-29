# My changes to Matt Pocock's skills

This is a fork of [mattpocock/skills](https://github.com/mattpocock/skills). Every edit made on top of Matt's version is listed here, so a sync from upstream can be checked against them.

## `.claude-plugin/marketplace.json`

- Marketplace `name` changed from `mattpocock` to `enochjo`, so the installed plugin shows as `mattpocock-skills@enochjo` and is never confused with Matt's original.

## `skills/engineering/implement-spec/SKILL.md`

- Step 4: each implementer subagent also calls the Skill tool with `code-review` to review its work, right after building the ticket with `tdd`. This replaces the separate `implement-spec-code-review` skill.
