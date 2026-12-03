# CLAUDE.md Best Practices

Anthropic's official best practices for writing, structuring, and maintaining the
loaded-every-session project-instructions file (`CLAUDE.md` / `AGENTS.md`). **This document
reproduces Anthropic's published Claude Code guidance** (verbatim quotes + links); per
[`doc-accuracy.md` §8](doc-accuracy.md), project-specific conventions belong in a separate
repository-local conventions doc.

Sources:
- [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices) — "Write an effective CLAUDE.md" section is the primary surface
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) — CLAUDE.md vs auto memory, locations, rules, imports

> *Verbatim quotes in §1 are checked against the live pages above; if Anthropic rewords them, refresh both the quote and any project guidance that depended on the old framing. The `www.anthropic.com/engineering/claude-code-best-practices` URL still works but 308-redirects to `code.claude.com/docs/en/best-practices`.*

---

## 1. Anthropic's Official Recommendations (Primary Source)

The following come directly from Anthropic's published guidance for `CLAUDE.md`.

### 1.1 What CLAUDE.md is for

> "CLAUDE.md is a special file that Claude reads at the start of every conversation. Include Bash commands, code style, and workflow rules. This gives Claude persistent context it can't infer from code alone."
> — Best Practices for Claude Code, "Write an effective CLAUDE.md"

The detailed include / exclude criteria are reproduced in §1.7 (Anthropic publishes them as a ✅/❌ table on the same page).

### 1.2 Keep it concise and human-readable

> "There's no required format for CLAUDE.md files, but keep it short and human-readable."
> — Best Practices for Claude Code

Anthropic also publishes a quantified size target:

> "Size: target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence."
> — How Claude remembers your project, "Write effective instructions"

The implication: **CLAUDE.md is loaded into every session for a repo, so every line costs context budget on every request.** Add deliberately; remove aggressively.

### 1.3 Don't add too much

> "Bloated CLAUDE.md files cause Claude to ignore your actual instructions!"
> — Best Practices for Claude Code

> "If your CLAUDE.md is too long, Claude ignores half of it because important rules get lost in the noise."
> — Best Practices for Claude Code, "Avoid common failure patterns" → "the over-specified CLAUDE.md"

When in doubt, leave it out. If a topic needs depth, link to a separate doc instead of inlining it.

### 1.4 Use emphasis sparingly

> "You can tune instructions by adding emphasis (e.g., 'IMPORTANT' or 'YOU MUST') to improve adherence."
> — Best Practices for Claude Code

Anthropic's current page presents this as a tuning tool, not a warning.

### 1.5 Treat CLAUDE.md like code

> "Treat CLAUDE.md like code: review it when things go wrong, prune it regularly, and test changes by observing whether Claude's behavior actually shifts."
> — Best Practices for Claude Code

CLAUDE.md is not write-once. Refine it whenever a session reveals a misunderstanding the file should have prevented.

### 1.6 Location options

Anthropic's [memory page](https://code.claude.com/docs/en/memory#choose-where-to-put-claude-md-files) lists four CLAUDE.md location tiers, in load order from broadest to most specific:

| Scope | Location | Shared with |
|---|---|---|
| **Managed policy** | `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS) / `/etc/claude-code/CLAUDE.md` (Linux) / `C:\Program Files\ClaudeCode\CLAUDE.md` (Windows) — or the `claudeMd` key in managed `settings.json` | Every user on the machine |
| **User instructions** | `~/.claude/CLAUDE.md` | You, all projects |
| **Project instructions** | `./CLAUDE.md` or `./.claude/CLAUDE.md` | Team via source control |
| **Local instructions** | `./CLAUDE.local.md` | You, gitignored |

CLAUDE.md files in directories **above** the working directory load in full at launch (parent → working dir order). Files in directories **below** load on demand when Claude reads a file in those subdirectories.

**Status in this repository (2026-05-28 onward):** shared rules live in the repo-root
`AGENTS.md` (Project instructions tier), and the repo-root `CLAUDE.md` is a thin pointer
that imports it via `@AGENTS.md` so Claude Code loads the same content at launch. No
`./.claude/CLAUDE.md`, no `CLAUDE.local.md`; per-user preferences still go to memory.
The user / managed-policy / local tiers remain available for contributors who need them
but are not configured at the project level. See §1.10 for the cross-tool compatibility
pattern that anchors this.

### 1.7 Include / Exclude criteria

Anthropic's published table of what belongs in `CLAUDE.md`:

| ✅ Include | ❌ Exclude |
|---|---|
| Bash commands Claude can't guess | Anything Claude can figure out by reading code |
| Code style rules that differ from defaults | Standard language conventions Claude already knows |
| Testing instructions and preferred test runners | Detailed API documentation (link to docs instead) |
| Repository etiquette (branch naming, PR conventions) | Information that changes frequently |
| Architectural decisions specific to your project | Long explanations or tutorials |
| Developer environment quirks (required env vars) | File-by-file descriptions of the codebase |
| Common gotchas or non-obvious behaviours | Self-evident practices like "write clean code" |

Apply both directions:
- **Include test:** "Would a new teammate need this same context to be productive?"
- **Exclude test:** "Would removing this cause Claude to make mistakes?"

If the answer to both is "no", the entry does not belong in `CLAUDE.md`.

### 1.8 Imports and utility commands

**`@path/to/import` syntax** — A CLAUDE.md file can pull in additional files using `@relative/or/absolute/path`. Imports are expanded and loaded into context at launch alongside the file that referenced them; max recursion depth is 5 hops. Relative paths resolve relative to the file containing the import, not the working directory.

```markdown
See @README.md for project overview and @package.json for available npm commands.

# Additional Instructions
- Git workflow: @docs/git-instructions.md
```

Imports do **not** reduce token cost — imported files load fully at launch. Use them for organisation, not for lazy loading. For lazy loading, use `.claude/rules/` (path-scoped) or a `.claude/skills/<name>/` (invocation-scoped) instead.

**`/init` command** — Generates a starter `CLAUDE.md` by analysing the codebase (build systems, test frameworks, code patterns). If a `CLAUDE.md` already exists, `/init` suggests improvements rather than overwriting it. Setting `CLAUDE_CODE_NEW_INIT=1` enables an interactive multi-phase flow that also proposes skills and hooks.

**`/memory` command** — Lists every CLAUDE.md / CLAUDE.local.md / `.claude/rules/*.md` file currently loaded in the session, lets you toggle auto memory, and opens any of them in the editor. Use it to debug "is my CLAUDE.md actually loaded?" questions.

### 1.9 Auto memory — complementary, not a replacement

Anthropic ships a second persistent-context mechanism alongside CLAUDE.md: **auto memory**. The key distinction (from the [memory page](https://code.claude.com/docs/en/memory#claude-md-vs-auto-memory)):

|  | CLAUDE.md | Auto memory |
|---|---|---|
| Who writes it | You | Claude |
| What it contains | Instructions and rules | Learnings and patterns discovered during sessions |
| Loaded into context | Every session, in full | Every session — but only the first 200 lines / 25 KB of `MEMORY.md` |
| Storage | In the repository (committed) | `~/.claude/projects/<project>/memory/` (uncommitted, machine-local) |

**Be deliberate about which one new knowledge goes into.** The `memory/` directory contains `MEMORY.md` as a load-bearing index plus topic files (`feedback-*.md`, `project-*.md`, etc.) that Claude reads on demand.

### 1.10 Monorepo / multi-tool helpers

- **`claudeMdExcludes` setting** (in `.claude/settings.json` or `.claude/settings.local.json`): glob patterns of ancestor `CLAUDE.md` files to skip. Useful when working inside a large monorepo with unrelated teams' CLAUDE.md higher up the tree. Patterns match against absolute file paths. Managed policy CLAUDE.md cannot be excluded.

- **`AGENTS.md` cross-tool compatibility**: Claude Code reads `CLAUDE.md`, not `AGENTS.md`. If a repository already uses `AGENTS.md` for other agentic tools, the recommended pattern is a `CLAUDE.md` that imports it via `@AGENTS.md`, followed by any Claude-specific additions. A symlink also works on Unix; on Windows, prefer the `@AGENTS.md` import form because symlinks require Administrator/Developer-Mode privileges.

- **`InstructionsLoaded` hook**: For debugging "which instruction files actually loaded?" beyond what `/memory` shows, configure this hook in `.claude/settings.json` to log every CLAUDE.md / rule file Claude pulls in at session start.

---

## Reference Links

- [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices) — primary source for §1.1–1.5 and §1.7. (The older `www.anthropic.com/engineering/claude-code-best-practices` URL 308-redirects here.)
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) — primary source for §1.6 location tiers, §1.8 imports + commands, §1.9 auto memory, §1.10 monorepo helpers. (The older `docs.anthropic.com/en/docs/claude-code/memory` URL 301-redirects here.)
