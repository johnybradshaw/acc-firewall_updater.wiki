# Agent Access Matrix

Lists which access each operation outside the repo needs, so an agent session can tell before starting whether it can finish the work. `needs:` tags match the issue plan format.

| Operation | `needs:` | Command / entry point | Cloud session | Workstation | Verified |
|---|---|---|---|---|---|
| Run tests, lint, build | `none` | `pytest`, `flake8`, `python -m build` | yes | yes | — |
| Open and merge PRs, edit issues | `none` | `gh` | yes | yes | 2026-11-09, workstation (#100, #101) |
| Write the wiki | `wiki-git` | `git clone https://github.com/johnybradshaw/acc-firewall_updater.wiki.git` then push | usually no | yes | 2026-11-09, workstation |
| Publish to PyPI | `none` (repo write) | Create a GitHub Release from a `vX.Y.Z` tag; trusted publishing runs in CI | yes | yes | not re-verified |
| Pair Trail on a machine | `gui` | `trail init --pair <code>`; needs the Trail web page open for the pairing code | no | yes | 2026-11-09, workstation (#100) |

Never put credentials or private-vault item IDs here.
