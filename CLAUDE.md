# Notes for Claude sessions on Github-mcp

A Python MCP server that connects Claude to GitHub (120+ REST operations as
tools). Published to PyPI as `github-mcp-connector`. It's the source of JD's
own GitHub connector, so a broken release breaks his Claude sessions.

## Build and test (mirrors `ci.yml`)
- `pip install -e ".[dev]"`, then `ruff check .` and `pytest -q`.
- CI runs Python 3.10 to 3.13 plus a wheel-install stdio smoke test on Linux
  and Windows. Keep code compatible with Python 3.10.

## Working in this codebase
- Tools live in small domain modules under `src/github_mcp/` (`repos.py`,
  `pulls.py`, `issues.py`, `actions.py`, `releases.py`, ...). Add a new tool
  to the module for its domain, with tests in `tests/test_<module>.py`.
- `mcp` is pinned to `>=2,<3` on purpose: the code imports
  `mcp.server.mcpserver`, which exists only in mcp 2.x. Keep `pyproject.toml`
  and `requirements.txt` in step (`tests/test_requirements_sync.py` checks it).
  Leave a Dependabot PR that widens the bound open, with a comment explaining
  the pin: it's the repo's only notice that a new major has shipped
  (`.github/dependabot.yml`). Closing it is JD's call.
- Every write tool must respect the read-only switch.

## Releases
Bumping the version is JD's call: don't change `version` in `pyproject.toml`,
or edit `CHANGELOG.md` release headings, unless JD asks. When he does, bump the
version and add its `## [x.y.z]` CHANGELOG section in the same PR. Once that PR
merges, `release.yml` tags `vx.y.z`, publishes the GitHub release, and starts
`publish.yml`; the PyPI upload still waits for approval on the `pypi`
environment. Don't create tags or releases by hand.

## How PRs land

Claude Ship runs on this repo. Code Review reviews every push, PR Steward fixes
review findings and failing checks, and Claude Approvals (`.claude/approvals.yml`)
holds the merge until Code Review passes.

A PR is ready to merge only when all of these hold on its head commit:
- CI is green.
- The **Claude Approvals** check is green. It turns green once Code Review has
  no open Important finding, and Claude then approves the PR.
- PR Steward isn't mid-fix (no `claude-pr-steward-is-working` label).
- No Important (🔴) finding from `claude[bot]` is still open. Optional nits
  get a reply but don't hold the merge.

Once all of that holds, `.github/workflows/automerge.yml` squash-merges the PR
and deletes its branch, then runs CI and Release on main. It only merges JD's
own PRs (Claude sessions push as JD), never Dependabot or forks. Add the `hold`
label to keep a PR open.

Open PRs ready for review, not as drafts. Code Review, PR Steward and the
auto-merge all skip drafts, so a draft just sits.
`main` takes changes only through PRs that pass this gate.
