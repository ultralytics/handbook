# AGENTS.md

Markdown source of the Ultralytics Handbook (https://handbook.ultralytics.com); documentation only, no application code.

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
uv pip install -r requirements.txt # Zensical, as CI installs it
zensical serve                     # live preview at http://127.0.0.1:8000
zensical build --strict            # the only CI gate (ci.yml); there are no tests
```

## Where to look

- Page content → `docs/en/` (the only source language); nav, Markdown extensions and validation → `mkdocs.yml`.
- Page authors (email → GitHub username/avatar) → `docs/mkdocs_github_authors.yaml`.
- Build, author update and deploy hook → `.github/workflows/ci.yml`; link check → `links.yml`; formatting, labels and PR summaries → `format.yml`.

## Conventions

- Every page starts with YAML frontmatter holding `description:` and `keywords:`; match neighboring pages' tone, emoji, admonitions and tables.
- Ultralytics Actions (`format.yml`) auto-commits Prettier (`--tab-width 4` under `docs/`) and codespell fixes to PRs; Markdown prose is not hard-wrapped.
- Add every new page to `nav` in `mkdocs.yml`: `zensical build --strict` fails on broken internal links and anchors, but not on pages missing from `nav`.

## Pitfalls

- Production rendering does not run here: a centralized publisher builds `mkdocs.yml` + `docs/en/` from `main` when `ci.yml` POSTs its deploy hook (pushes and manual runs on `main` only). The local Zensical preview omits production banners, analytics and site chrome by design.
- The publisher generates the translations (`/zh/`, `/es/`) from `docs/en/`; never add translated source directories.
- On same-repo PRs `ci.yml` commits newly found page authors to `docs/mkdocs_github_authors.yaml`; pull before pushing. Hand-edit it only to fix a renamed or wrong account.
- `links.yml` runs lychee against live sites on every push, PR and daily, so external outages can fail it spuriously.
