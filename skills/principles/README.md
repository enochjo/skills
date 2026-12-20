# Principles

The 24 engineering principles from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (poteto), MIT license (see [LICENSE](./LICENSE)), copied verbatim at cursor/plugins commit `aa9d1df`. They are wired in the way `poteto-mode` wires them.

- **[principles](./principles/SKILL.md)**: poteto's Principles index. One line per principle saying when it applies, plus the rule to cite only principles whose leaf was read.
- **`principle-*`**: the leaves. Each is model-invoked: unlike pstack, `disable-model-invocation: true` is removed, so agents can invoke a leaf directly as well as read it by path from the index.
- **[poteto-agent](../../agents/poteto-agent.md)**: the subagent type that reads the index in full before any work.

`/implement-spec` starts every subagent it spawns as a `poteto-agent` with the index's absolute path in the brief. `/implement` reads the index itself before starting. You can also open any leaf with `/principle-<name>`.
