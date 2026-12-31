# waystation

A bare, hackable Python library for orchestrating sandboxed AI coding agents — a re-imagining of [sandcastle](https://github.com/mattpocock/sandcastle) in Python. Bareness is the prime directive: flows are plain Python scripts the user owns and edits, not config fed into a framework.

## Read before you change anything

- **`CONTEXT.md`** is the glossary, and it binds. Name things the way it names them; avoid the words it says to avoid.
- **`docs/adr/README.md`** indexes every decision with a *read it when* line. Scan it, open the two or three that touch what you're changing — not all of them. What to do when your change contradicts one, and how to write a new one, is `docs/adr/CLAUDE.md`.
- **`docs/agents/architecture.md`** is the design lens: deep modules, the patterns this codebase already runs on, and when *not* to reach for one.
- **The ticket is the spec, and claiming it is your first write.** `gh issue edit <n> --add-assignee jeffrichley`, before the branch and before the first edit: an assignee is how the next agent reading the frontier knows this one is taken, so an unclaimed ticket is two agents' work. Issues live in GitHub (`jeffrichley/waystation`); see `docs/agents/issue-tracker.md`. Its acceptance criteria define the work, and #18 is the parent spec — including the **public import surface**, which is a contract.
- **`tests/CLAUDE.md`** before you write a test. It lists the shared fixtures and helpers, so you reach for `host_repo` rather than writing a fourteenth copy of it.

## Done means CI is green

This is a public repo, so the gate is **CI green on the PR** — not a passing run on your machine. `just check` (`ruff check` · `ruff format --check` · `mypy` strict · `pytest`, 90% branch-coverage floor) is the fast local signal, and CI runs exactly that on Linux **and** Windows, so a local pass is evidence, not the verdict. Push the branch, watch the run, and fix what the matrix finds. Never lower the floor to pass; never add an ignore you can't justify in the same breath.

**Green means land it.** Both legs pass and the merge is yours to make, without waiting to be told: a green PR left sitting is the ticket unfinished. Then delete the branch on both sides — its commits are on `main`, so the delete costs nothing, while the branch left behind makes the next reader work out which of a dozen are still live. `gh pr merge <n> --merge --delete-branch` does all three, and `git fetch --prune` clears the tracking refs someone else's merge left you holding.

Renovate merges its own grouped non-major pull request once CI is green.

## Rules that live nowhere else

- **The public surface is a contract.** Every module curates `__all__`, and everything else is underscore-private. Adding a name to top-level `waystation.__all__` is an API commitment — if #18's import-surface list doesn't name it, say why you're adding it.
- **Nothing is bounded or trapped by default** (ADR-0017). A timeout, retry count or buffer size that no ticket asked for doesn't get a number: it defaults to unbounded, or it gets a knob. Any constant that must exist earns a comment saying why.
- **A failure is a value; only primitives raise** (ADR-0016). An awaited run returns `RunFailed`; a primitive raises `StageError` carrying the same `Failure`. `BaseException` never becomes a result: it is caught only to clean up or to hold a cancellation (ADR-0017), and always re-raised.
- **When the library does what a user could do, it uses the user's protocol.** Built-in observers are hook bundles (ADR-0001); sandbox backends, agent providers and integration strategies are the same protocols a user implements. There is no privileged internal path — if you're writing one, that's the signal to stop.
- **Cite the decision in the code.** A bare `(ADR-0017)` in a comment is how the next reader finds the argument. Keep doing it.
- **Prefer a test to a paragraph.** A rule a test enforces survives refactors; a rule in prose erodes. When you settle something structural, leave a test holding it.
- **Write the ADR when the decision would otherwise be re-litigated.** How is `docs/adr/CLAUDE.md`.

## Windows is a first-class host

Development happens on Windows, and CI runs there. It is not the exotic case:

- **Never use text-mode pipes for git** — they rewrite every newline, which changes every line of a patch. `_git.decode` / `encode` exist for this.
- **Git writes objects read-only and Windows refuses to unlink those.** `remove_workspace` handles it; don't reach for a bare `shutil.rmtree`.
- **Kill a process tree, never a process** (ADR-0023). The OS-specific half is injected as a `ProcessStrategy`, not branched on inline.

## Commits

**Secrets never reach a commit.** Credentials live in a gitignored `.env` (template: `.env.example`), loaded with `uv run --env-file .env`. Run `just hooks` once per clone: gitleaks then scans every commit and every push (`.pre-commit-config.yaml`, rules in `.gitleaks.toml`), CI scans again, and GitHub's push protection is the last line. Never `--no-verify` past a finding — rotate the secret instead.

Conventional commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`), one concern each — split unrelated work rather than bundling it. This repo's history carries **no** `Co-Authored-By` trailer; match it. Work on a branch; `main` lands through PRs.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (`jeffrichley/waystation`), via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: `CONTEXT.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

### Architecture

The standing design lens, separate from any one decision: `docs/agents/architecture.md`.

### Docs

`docs/` is an OKF bundle managed by vaultwright. Read `docs/CLAUDE.md` before creating or changing anything under `docs/`.

### The documentation site

`site/` is the published site (MkDocs Material, deployed to GitHub Pages by `.github/workflows/site.yml`), not part of the vault. Its API reference is generated from each public module's `__all__`, and its tutorial pages include the rungs by snippet, never by copy: `tests/test_site.py` holds both. `just site` serves it; `just check` builds it strictly.
