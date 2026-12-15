# Launcher

The default package (`claude-arcs`) is a `writeShellApplication` that picks one of two launches from `git config arcs.style`:

```
exec claude --plugin-dir <seed> "$@"                                 # unset
exec claude --plugin-dir <plugin> --settings <settings + style> "$@"  # manual | auto
```

`<plugin>` and `<seed>` are built derivations (`packages.plugin`, `packages.seed`), immutable Nix store paths. The launcher writes nothing to `~/.claude/` and tears nothing down on exit; concurrent sessions on one host share the store paths safely. Its `runtimeInputs` pin the `claude` binary and supply the model's shell toolset (git, gh, jq, rg, coreutils, grep, the Rust toolchain).

## Opting In

`/arcs:init [manual|auto|off]` writes `arcs.style` to the repository's own git config, read at the next launch. Set the key globally, or for a directory tree with `includeIf`, to opt in more widely.

Unset, the session carries the seed alone: the manifest and `/arcs:init`, which sets `disable-model-invocation` so not even its description reaches the model. A leftover `outputStyle: arcs:*` in a project's settings names a style the seed does not ship and is ignored.

A value that names no file in `<plugin>/output-styles/` aborts the launch.

## Plugin Loading

Claude Code discovers plugin components from `<plugin>`:

- `.claude-plugin/plugin.json` — manifest (name, version, author).
- `skills/<name>/SKILL.md` — auto-discovered slash commands. Skill bodies reference plugin files via `${CLAUDE_PLUGIN_ROOT}`, which Claude Code substitutes anywhere in skill content.
- `hooks/hooks.json` — `PreToolUse`/`PostToolUse` registrations referencing `${CLAUDE_PLUGIN_ROOT}/hooks/*.sh`.
- `.mcp.json` — `rust-analyzer` stdio server, generated at build from `flake.nix` with an absolute store path as `command`.
- `output-styles/{manual,auto}.md` — generated at build from `prompts/`, keyed `arcs:manual` and `arcs:auto`.

`settings.json` sits at the plugin root but is outside plugin discovery, so it reaches Claude Code via the `--settings` flag. The launcher merges `outputStyle` into it there. Its `statusLine.command` is an absolute store path substituted at build (`@out@` in source).

## Build-time Path Pinning

The plugin needs no environment from its launcher:

- `hooks/*.sh` and `tools/*.sh` are built with `writeShellApplication` (shellcheck at build, PATH pinned to declared inputs) and installed under their source names. `nix` is deliberately not pinned so the client matches the host daemon.
- `statusline.py` has its shebang patched to the store `python3`; it still expects `git` and `bash` on PATH.
- The MCP `command` is a wrapper that puts the pinned `rust-analyzer` on PATH before exec'ing `rust-analyzer-mcp`.

## Identity

The containment prose takes the user's first name from `git config user.name`. `/shipit` prefixes its PR branches with `git config arcs.identity` in kebab-case, falling back to `user.name`.

## Leftovers From Earlier Bootstraps

Earlier versions staged files into `~/.claude/` and cleaned them up on each launch. That cleanup no longer runs. If a session shows doubled hooks, duplicate skills, or a broken `~/CLAUDE.md` symlink, remove the stale artifacts once:

```
rm -f ~/.claude/statusline.py ~/.claude/identity ~/.claude/hooks/*.sh ~/.claude/tools/*.sh ~/.claude/cargo-workspace-root
find ~/.claude/skills -maxdepth 1 -type l -lname '/nix/store/*' -delete
[ -L ~/CLAUDE.md ] && rm ~/CLAUDE.md
claude mcp remove rust-analyzer -s user
```

If `~/.claude/settings.json` is a symlink into `/nix/store/` or references `$HOME/.claude/statusline.py`, delete it (restoring `~/.claude/settings.backup-pre-claude-arcs.json` if present).

## Unmanaged State

Everything in `~/.claude/` (projects, history, sessions, cache, MCP auth, `statusline.log`) is mutable runtime state owned by Claude Code. `statusline.log` accumulates tracebacks when the status-line script catches an exception — checking it diagnoses a disappearing status bar.
