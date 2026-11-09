# Trail agent learnings

[Trail](https://team.trailhq.com) gives coding agents working in this repo the decisions and traps found in past PRs and agent sessions. Set up in #100 / PR #101 (2026-11-09).

## Architecture

Learnings are plain markdown committed to the repo, so any agent that reads the repo gets them. No teammate needs to install Trail just to read them.

| Path | Purpose |
|---|---|
| `.trail/learnings/*.md` | One learning per file: front matter plus `## Decided`, `## Tried and ruled out`, `## Watch out` sections |
| `.trail/workspace.json` | Trail server URL and workspace name; no credentials |
| `.trail/hook.cjs` | Session-start script that loads learnings into an agent session |
| `.trail/.gitignore` | Keeps the local `cache/` and `statusline.cjs` out of git |
| `.claude/settings.json` | Claude Code `SessionStart` hook running `.trail/hook.cjs`; ends in `\|\| exit 0` so a failure never blocks a session |
| `.cursor/`, `.gemini/`, `opencode.json`, `AGENTS.md`, `GEMINI.md` | The same wiring for Cursor, Gemini CLI, OpenCode and Codex |

The initial 11 learnings came from PRs #53, #54, #60, #76, #79, #85 and #86, plus past agent sessions covering release order, the changelog, and Dependabot merges.

## Operations

### Set up Trail on a new machine

Only needed to *write* learnings or use the Trail MCP tools. Reading them needs nothing.

```sh
npm install -g @trailhq/trail-code@latest
cd acc-firewall_updater
trail init --agents auto --pair <pairing code from the Trail page> --server https://team.trailhq.com
```

The pairing code is single-use and comes from the Trail web page that is following the setup. Never commit it or paste it into an issue. Restart your agents afterwards so a new session picks up the hooks.

If npm fails with `EACCES`, set npm's prefix to `~/.npm-global`. Do not use `sudo`.

### Add a learning

Save a learning when a session finds something the diff won't show: a cause, a dropped approach, or how something is done here. Commit it in the same change.

```sh
trail note --title "<the decision in plain words>"
```

Put files, commands and values in the body under "In the code:". Never put secrets in a learning: this repo is public.

### Watch out

- **The repo is public, and so are its learnings.** Read each new learning for secret values, internal hostnames and IPs before pushing.
- **Trail's agent hook can block unrelated commands.** It pattern-matches command text. Any shell command whose inline text mentions Trail subcommands or `hook.cjs` can be rejected, including a heredoc commit message or issue body. Write the text to a file and pass it with `-F` / `--body-file`.
- **Trail's stop hook asks for a learning after every commit or PR.** For pure tooling or config changes, saying there is nothing worth keeping is the right answer.
