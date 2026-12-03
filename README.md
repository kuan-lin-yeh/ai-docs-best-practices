# AI Docs Best Practices

Cross-project objective best practices for authoring AI-facing project instructions (`AGENTS.md` / `CLAUDE.md` / `GEMINI.md`) and enforcing documentation verification discipline.

## Contents

- [`agents-md-best-practices.md`](agents-md-best-practices.md) — External vendor guidance from Anthropic, OpenAI, and Google for project-instructions files.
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
