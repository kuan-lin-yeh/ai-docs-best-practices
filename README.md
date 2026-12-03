# AI Docs Best Practices

Cross-project objective best practices for authoring AI-facing project instructions (`CLAUDE.md` / `AGENTS.md`) and enforcing documentation verification discipline.

## Contents

- [`claude-md-best-practices.md`](claude-md-best-practices.md) — Official Anthropic guidance for `CLAUDE.md` / `AGENTS.md` (verbatim quotes + source links).
- [`doc-accuracy.md`](doc-accuracy.md) — Strict verification discipline for AI-facing docs and code comments (compile-test/runtime-test claims, verbatim quotes, source-grounding, best-practices vs project-conventions split).

## Usage via `git subtree`

Add to a repository:

```bash
git subtree add --prefix=docs/best-practices/ai-docs https://github.com/kuan-lin-yeh/ai-docs-best-practices.git main --squash
```

Pull updates:

```bash
git subtree pull --prefix=docs/best-practices/ai-docs https://github.com/kuan-lin-yeh/ai-docs-best-practices.git main --squash
```

> Note: Merge PRs containing `git subtree add` / `pull` using **Create a merge commit** so Git preserves the `git-subtree-*` trailers for future pulls.
