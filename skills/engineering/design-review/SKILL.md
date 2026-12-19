---
name: design-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) against this repo's design standards: does the UI's look and behaviour follow `DESIGN_STANDARDS.md`, plus a Nielsen usability baseline? Runs the review in a fresh sub-agent and reports its findings. Use when the user wants a design review, a UI review, or asks whether a branch, a PR, or work-in-progress changes follow the design standards."
---

One-axis review of the changes since a fixed point the user supplies:

- **Design**: does the UI in the diff conform to this repo's documented design standards?

The axis runs as a **sub-agent** so the reviewer never sees the reasoning that wrote the code, then this skill reports its findings. Start the sub-agent with a fresh context window.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside the sub-agent.

### 2. Identify the design standards

Find `DESIGN_STANDARDS.md` in the repo. It's the yardstick: every rule it states, every rule it marks as one a reviewer never accepts a breach of, every file it points to.

If there is no `DESIGN_STANDARDS.md`, stop and tell the user. Don't review against standards nobody wrote down.

On top of whatever the repo documents, the Design axis always carries the **usability baseline** below: Nielsen's ten usability heuristics, a fixed set that applies even when a repo documents little. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the heuristic.
- **Always a judgement call.** Each heuristic is a labelled heuristic ("possible Recognition rather than recall"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each heuristic reads *what it is* → *how to fix*; match it against the diff:

- **Visibility of system status**: the UI goes quiet while something is happening, so the user can't tell if it worked. → show what's happening, promptly, where they're looking.
- **Match between system and the real world**: the screen speaks the system's words (codes, internal names, jargon) instead of the user's. → use the user's words, in the order they'd expect.
- **User control and freedom**: an action with no way back: no cancel, no undo, no obvious exit. → give every step a clearly marked way out.
- **Consistency and standards**: the same thing looks or behaves differently in two places, or breaks the platform's convention. → make it match the existing pattern, or the platform's.
- **Error prevention**: the UI lets the user walk into a mistake it could have stopped. → remove the error-prone path, or confirm before it.
- **Recognition rather than recall**: the user has to remember something from another screen to act on this one. → put the option or the information in view.
- **Flexibility and efficiency of use**: a frequent action costs the same steps every time, with no faster path. → add the shortcut, without putting it in a novice's way.
- **Aesthetic and minimalist design**: an element on screen the user doesn't need, competing with the one they do. → cut it; if it must stay, quiet it.
- **Help users recognize, diagnose, and recover from errors**: an error that's vague, technical, or a dead end. → say what went wrong in plain words and what to do next.
- **Help and documentation**: the user needs help to finish the task and there's none in reach. → make the UI need less help, then put what's left where they'll need it.

### 3. Spawn the sub-agent

Issue the sub-agent call in the foreground and report what it returns.

**Design sub-agent prompt** should include:

- Both diff commands and the commit list.
- The path of `DESIGN_STANDARDS.md` from step 2, **plus the usability baseline from step 2** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented design standard: cite the standard (file + the rule); and (b) any baseline heuristic you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline heuristics are always judgement calls, and a documented repo standard overrides the baseline. Review the diff only; don't render pages. Skip anything tooling enforces."

### 4. Report

Present the report under a `## Design` heading, verbatim or lightly cleaned.

End with a one-line summary: total findings, and the worst issue (if any).

## Why a sub-agent

The agent that wrote the code is the worst one to judge it:

- It knows what the UI was _meant_ to look like, so it reads the diff as the design it intended, not the design it shipped.
- It made every call in the diff, so every call already looks right to it.

A fresh context window sees only the diff and the standards, the way the next reader will.
