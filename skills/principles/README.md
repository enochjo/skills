# Principles

Eight engineering principles copied from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (poteto), MIT license (see [LICENSE](./LICENSE)). Copied at cursor/plugins commit `aa9d1df`.

Each is model-invoked: an agent loads it when its description matches the work, and you can also invoke it with `/principle-<name>`. The only change from pstack is that the `disable-model-invocation: true` line is removed.

- **[principle-laziness-protocol](./principle-laziness-protocol/SKILL.md)**: Bias to deletion and the smallest change that solves the problem.
- **[principle-foundational-thinking](./principle-foundational-thinking/SKILL.md)**: Get core types, data structures and sequencing right before writing logic.
- **[principle-redesign-from-first-principles](./principle-redesign-from-first-principles/SKILL.md)**: Integrate a new requirement as if it had been foundational from day one.
- **[principle-attack-the-premise](./principle-attack-the-premise/SKILL.md)**: When fixes sharing one premise keep failing, test the premise directly.
- **[principle-subtract-before-you-add](./principle-subtract-before-you-add/SKILL.md)**: Remove dead weight first, then build on the simpler base.
- **[principle-guard-the-context-window](./principle-guard-the-context-window/SKILL.md)**: Route bulk output to subagents and keep summaries in the main thread.
- **[principle-never-block-on-the-human](./principle-never-block-on-the-human/SKILL.md)**: On reversible work, proceed and let the human course-correct instead of asking first.
- **[principle-encode-lessons-in-structure](./principle-encode-lessons-in-structure/SKILL.md)**: Turn a repeated instruction into a lint, check or script instead of more text.
