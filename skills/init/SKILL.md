---
name: init
description: Opt this repository into the Arcs workflow, switch its style, or opt it out
argument-hint: "[manual|auto|off]"
disable-model-invocation: true
allowed-tools: Bash(git config --show-origin --get arcs.style), Bash(git config arcs.style:*), Bash(git config --unset arcs.style)
---

`claude-arcs` attaches the Arcs plugin only where `git config arcs.style` names a style. This skill writes that key.

The styles:

- `manual`: the Compression Principle and working contract. Arcs run only when the user invokes them.
- `auto`: the same, plus the arc workflow with automatic checkpoint and negentropy triggers.

Report the current state first. No output means the repository has not opted in.

```
git config --show-origin --get arcs.style
```

Take the choice from `$1`. Without it, ask the user to pick `manual`, `auto`, or `off`.

- `manual` or `auto` → `git config arcs.style <choice>`
- `off` → `git config --unset arcs.style`

Both write this repository's own config. If git refuses, report its error and stop.

After `off`, run the state check again. A value that survives comes from a wider scope (the global config or an `includeIf`): report its origin and leave that file to the user.

Finish by telling the user to relaunch `claude-arcs` for the change to take effect. `claude-arcs --continue` resumes this conversation.
