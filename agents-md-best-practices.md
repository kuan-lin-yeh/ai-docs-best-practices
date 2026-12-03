# Project-Instructions Best Practices (AGENTS.md / CLAUDE.md / GEMINI.md)

External, vendor-published guidance from **Anthropic**, **OpenAI**, and **Google** for writing
the loaded-every-session project-instructions file, plus model-generation prompting changes. **This
document reproduces external guidance only** (quotes + links); per [`doc-accuracy.md` §8](doc-accuracy.md),
project-specific conventions belong in a separate repository-local conventions doc.

Sources (all checked 2026-12-01; fetched text normalises typography, so quotes are substantially
verbatim, not byte-exact):

- **Anthropic:** [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices) — "Keep CLAUDE.md short", "What you can stop doing"
- **Anthropic:** [How Claude remembers your project](https://code.claude.com/docs/en/memory) — writing instructions, imports, rules, AGENTS.md, auditing
- **Anthropic:** [Skills](https://code.claude.com/docs/en/skills) — `/doctor prompt-audit`
- **Anthropic:** [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) and [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) — model-generation changes
- **OpenAI:** [AGENTS.md open format](https://agents.md/), [Codex Best practices](https://learn.chatgpt.com/guides/best-practices), and [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- **Google:** [Provide context with GEMINI.md files](https://geminicli.com/docs/cli/gemini-md/), [Manage context and memory](https://geminicli.com/docs/cli/tutorials/memory-management/), and [Customize the agent using AGENTS.md files (Android Studio)](https://developer.android.com/studio/gemini/agent-files)

If a vendor rewords a page, refresh the quote and any project guidance that depended on it.

---

## 1. Claude Code guidance for the instructions file

### 1.1 What belongs in it

> "Keep it to facts Claude should hold in every session."
> — How Claude remembers your project

> "Only write down what Claude can't find by reading the repo, or what it would otherwise spend time rediscovering every session."
> — Best Practices for Claude Code, "Keep CLAUDE.md short"

The same section lists four kinds of content worth keeping:

> - "How to confirm work in this repo: the exact test, typecheck, and lint commands, and how to run a single test file"
> - "Places where the code is misleading: an old pattern that's everywhere but that new code must not copy, or a directory that looks unused but isn't"
> - "Decisions that aren't in the repo: which error helper the team settled on, how deploys work, what needs a migration review"
> - "Anything you've had to correct twice already"

And on maintenance: "`/init` generates a starting version from your codebase. From there the work is
mostly removing lines."

### 1.2 Size

> "Size: target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence."
> — How Claude remembers your project, "Write effective instructions"

Imports organise a long file but do not reduce its cost: imported files load at launch with the file
that imports them (§1.7).

### 1.3 Concrete, consistent instructions

> "Write instructions that are concrete enough to verify: 'Use 2-space indentation' instead of 'Format code properly'"
> — How Claude remembers your project

> "Consistency: if two instructions contradict each other, Claude may pick one arbitrarily. Review your CLAUDE.md files, nested CLAUDE.md files in subdirectories, and `.claude/rules/` periodically to remove outdated or conflicting instructions."
> — How Claude remembers your project

### 1.4 What you can stop doing (habits written for older models)

The best-practices page has a "What you can stop doing" table. Rows relevant to an instructions file:

| Old habit | Anthropic's current note |
|---|---|
| "Add IMPORTANT or ALL CAPS to instructions Claude keeps missing" | "Older models sometimes needed the emphasis. Current ones follow a plainly worded line, and piling on emphasis mostly makes Claude over-apply the rule." |
| "Describe your architecture and file layout in `CLAUDE.md`" | "Claude reads the repo itself. Only write down what isn't in there." |
| "Tell Claude to keep going, loop until done, don't be lazy" | "Current models usually carry on through an agreed task without being told, and lines like that are more likely to cause over-work than fix a stall." |

**Change from the previous version of this doc:** it used to quote "You can tune instructions by
adding emphasis (e.g., 'IMPORTANT' or 'YOU MUST') to improve adherence." That sentence is no longer
on the page; the current guidance reverses it.

### 1.5 Rules that can't have exceptions belong in enforcement, not emphasis

> "If Claude keeps ignoring a line that *is* in `CLAUDE.md`, adding IMPORTANT probably won't fix it. Either the file has grown long enough that the line gets lost, or the line is a rule that can't have exceptions, in which case it belongs in a hook."
> — Best Practices for Claude Code, note under "Keep CLAUDE.md short"

> "Claude treats CLAUDE.md files and auto memory as context. They aren't enforced configuration."
> — How Claude remembers your project

### 1.6 Move narrow content out of the always-loaded file

> "If an entry is a multi-step procedure or only matters for one part of the codebase, move it to a skill or a path-scoped rule instead."
> — How Claude remembers your project

Path-scoped rules are `.claude/rules/*.md` files with `paths:` frontmatter; "A path-scoped rule loads
when Claude uses the Read, Write, or Edit tool on a matching file." Skills "only load when you
invoke them or when Claude determines they're relevant." (Both from the memory page.)

### 1.7 Imports

`@path` imports are expanded at launch. "Relative paths resolve relative to the file containing the
import... Imported files can recursively import other files, with a maximum depth of four hops."
Imports inside code spans or fenced blocks are ignored. (Memory page; the previous version of this
doc said five hops.)

### 1.8 AGENTS.md is read natively

> "Claude Code can read `AGENTS.md` as your project instructions, so a repository already set up for other coding agents works without adding a `CLAUDE.md`, an import, or a setting."
> — How Claude remembers your project, "AGENTS.md"

> "By default, Claude reads `AGENTS.md` only when you have no `CLAUDE.md` in your working directory or above it."
> — same section

Details from the same section (paraphrased):

- Requires Claude Code v2.1.277 or later. Before v2.1.281, some sessions (for example Amazon Bedrock,
  or telemetry disabled) still read `CLAUDE.md` only; the fix is to update or to import AGENTS.md
  from a `CLAUDE.md`.
- A `CLAUDE.local.md` above the working directory also counts as "a CLAUDE.md" for the fallback
  check. `~/.claude/CLAUDE.md`, the managed `CLAUDE.md`, and `.claude/rules/` do not, and keep
  loading alongside AGENTS.md.
- The `/config` setting **Project instructions** selects `claude-md-or-agents-md` (default),
  `claude-md-and-agents-md`, `claude-md`, or `managed-only`.
- A subdirectory's `AGENTS.md` loads on demand when Claude reads a file there and that directory has
  no `CLAUDE.md` of its own. `AGENTS.local.md`, `AGENTS.override.md`, and `.agents/` are not read.
- A `CLAUDE.md` → `AGENTS.md` symlink works, but Edit and Write refuse to write through it, and on
  Windows it can check out as a plain text file.

### 1.9 Auditing instruction files

> "Claude looks for problems such as instructions written for older models, references to files or commands that don't exist, and files that contradict each other. You get a report of findings with proposed edits, and nothing in your files changes until you ask Claude to apply them."
> — How Claude remembers your project, "Audit your instruction files"

Run `/doctor prompt-audit` (all instruction files) or `/doctor prompt-audit <path>` (one file). It
needs Claude Code v2.1.283 or later (Skills page). Plain `/doctor` separately proposes trims for
content Claude can derive from the codebase, "such as directory layouts, dependency lists, and
architecture overviews" (memory page, troubleshooting section — that passage came from a summarised
part of the fetch and was not checked verbatim).

### 1.10 Auto memory

Auto memory is written by Claude, stored outside the repo in `~/.claude/projects/<project>/memory/`,
and only the first 200 lines / 25 KB of `MEMORY.md` load at session start; topic files load on
demand. "Claude skips anything it can derive from the codebase." (Memory page.) It complements the
instructions file; it does not replace it.

---

## 2. OpenAI guidance (Codex and the `AGENTS.md` open format)

OpenAI co-created the `AGENTS.md` open format (now stewarded by the Agentic AI Foundation under
the Linux Foundation) and documents its usage in Codex's best-practices and configuration guides.

### 2.1 Role and format

> "Think of AGENTS.md as a README for agents: a dedicated, predictable place to provide the context and instructions to help AI coding agents work on your project."
> — [AGENTS.md](https://agents.md/)

> "AGENTS.md is just standard Markdown. Use any headings you like; the agent simply parses the text you provide."
> — [AGENTS.md FAQ](https://agents.md/)

- Separates agent-focused operational detail (build steps, tests, conventions) from `README.md` so
  `README.md` stays concise for human contributors.
- Any `AGENTS.md` works across the ecosystem (Codex, Claude Code, Gemini CLI, Google Jules,
  Android Studio, GitHub Copilot, Cursor, etc.).

### 2.2 What to include

From [Codex Best practices](https://learn.chatgpt.com/guides/best-practices) ("Make guidance reusable with AGENTS.md"):

> "A good AGENTS.md covers:
> - repo layout and important directories
> - How to run the project
> - Build, test, and lint commands
> - Engineering conventions and PR expectations
> - Constraints and do-not rules
> - What done means and how to verify work"

The [AGENTS.md](https://agents.md/) FAQ notes that if testing commands are listed in `AGENTS.md`,
"The agent will attempt to execute relevant programmatic checks and fix failures before finishing
the task."

### 2.3 Keep it short, practical, and split when large

> "Keep it practical. A short, accurate AGENTS.md is more useful than a long file full of vague rules. Start with the basics, then add new rules only after you notice repeated mistakes."
> — [Codex Best practices](https://learn.chatgpt.com/guides/best-practices)

> "If AGENTS.md starts getting too large, keep the main file concise and reference task-specific markdown files for things like planning, code review, or architecture."
> — [Codex Best practices](https://learn.chatgpt.com/guides/best-practices)

> "When Codex makes the same mistake twice, ask it for a retrospective and update AGENTS.md. Guidance stays practical and based on real friction."
> — [Codex Best practices](https://learn.chatgpt.com/guides/best-practices)

### 2.4 Code review rules and CI separation

From [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) ("Add code review rules"):

> "Keep rules concise, explain the behavior to flag and any safe path or exception, and reserve formatting and lint checks for CI."

### 2.5 Discovery, hierarchy, and size cap

From [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md):

- **Hierarchy:** Global (`~/.codex/AGENTS.md` or `AGENTS.override.md`) → project root down to
  the current working directory. Files closer to the working directory appear later in the combined
  prompt and override earlier guidance.
- **Overrides:** In any directory, `AGENTS.override.md` takes precedence over `AGENTS.md` and
  fallback filenames; Codex includes at most one file per directory.
- **Combined size limit:** Codex stops adding instruction files once the combined size reaches
  `project_doc_max_bytes` (`32 KiB` by default).
- **Skills vs. `AGENTS.md`:** Repeatable multi-step workflows belong in `SKILL.md` skills
  (`.agents/skills/` or `$HOME/.agents/skills`), not overloaded into `AGENTS.md`.

---

## 3. Google guidance (Gemini CLI and Android Studio)

Google documents project-context files across Gemini CLI (`GEMINI.md`, configurable to read
`AGENTS.md`) and Android Studio (`AGENTS.md` natively).

### 3.1 Keep it focused, actionable, and concise

> "Keep it focused: Avoid adding excessive content to GEMINI.md. Keep instructions actionable and relevant to code generation."
> — [Manage context and memory (Gemini CLI)](https://geminicli.com/docs/cli/tutorials/memory-management/)

> "Review often: Periodically check your GEMINI.md files to remove outdated rules."
> — [Manage context and memory (Gemini CLI)](https://geminicli.com/docs/cli/tutorials/memory-management/)

The [Gemini CLI extension best practices](https://geminicli.com/docs/extensions/best-practices/)
similarly advise:

> "Be concise: Avoid dumping exhaustive documentation into the file. Use clear, direct language."

### 3.2 Negative constraints

> "Use negative constraints: Explicitly telling the agent what not to do (for example, 'Do not use class components') is often more effective than vague positive instructions."
> — [Manage context and memory (Gemini CLI)](https://geminicli.com/docs/cli/tutorials/memory-management/)

### 3.3 Hierarchy, JIT loading, and `AGENTS.md` precedence

From [Provide context with GEMINI.md files](https://geminicli.com/docs/cli/gemini-md/) and
[Customize the agent using AGENTS.md files (Android Studio)](https://developer.android.com/studio/gemini/agent-files):

- **Hierarchy:** Global (`~/.gemini/GEMINI.md`) → workspace/ancestor directories → Just-in-time
  (JIT) subdirectory files scanned when tools access a directory.
- **Filename configuration & precedence:** Gemini CLI defaults to `GEMINI.md` and can be
  configured in `settings.json` via `"context": { "fileName": ["AGENTS.md", "CONTEXT.md", "GEMINI.md"] }`.
  In Android Studio, `AGENTS.md` is read natively, and if both `GEMINI.md` and `AGENTS.md` exist
  in the same directory, `GEMINI.md` takes precedence.
- **Modularization via `@` imports:** Both Gemini CLI and Android Studio support `@./path/to/file.md`
  imports inside context files.
- **Skills vs. `AGENTS.md`:** `AGENTS.md` is added to every prompt to influence general behavior,
  whereas skills represent on-demand expertise for specific tasks.

---

## 4. Cross-vendor synthesis

| Dimension | Anthropic (Claude Code) | OpenAI (Codex / `AGENTS.md`) | Google (Gemini CLI / Android Studio) |
|---|---|---|---|
| **Length & focus** | Target `< 200` lines; shorter = higher adherence | Short and accurate; `32 KiB` combined `project_doc_max_bytes` cap | Keep focused; avoid excessive content or exhaustive docs |
| **Core content** | Exact test/lint commands, non-obvious decisions, gotchas, repeated corrections | Setup, build/test/lint commands, conventions, constraints, what "done" means | Actionable rules relevant to code generation |
| **What to omit** | Architecture/layout derivable from repo; `IMPORTANT`/ALL-CAPS; keep-going lines | Vague rules; formatting/lint rules better enforced by CI | Exhaustive documentation; outdated rules (review periodically) |
| **Splitting large docs** | Link to docs or move narrow procedures to path-scoped rules / skills | Keep main file concise; link task-specific Markdown files; nested `AGENTS.md` | Modularize via `@` imports; use skills for task-specific expertise |
| **Constraint framing** | Say what to do instead of what not to do; give the reason | Explain behavior to flag + safe path / exception | Concrete negative constraints ("Do not use X") beat vague positive instructions |
| **File precedence** | Reads `AGENTS.md` only if no `CLAUDE.md` / `CLAUDE.local.md` exists above/at cwd | `AGENTS.override.md` > `AGENTS.md` > fallback names; closest dir wins | In Android Studio, `GEMINI.md` > `AGENTS.md` in same dir; Gemini CLI defaults to `GEMINI.md` (configurable via `context.fileName`) |

---

## 5. Model-generation prompting changes (Claude API docs)

These pages target API prompts, but the same habits appear in instruction files. Quotes are from the
two prompting pages listed under Sources; a fetch of the main page returned only its first part
verbatim, so items from the rest are paraphrased.

- **Emphasis:** "Where you might have said 'CRITICAL: You MUST use this tool when...,' you can use
  more normal prompting such as 'Use this tool when...' instead." (Prompting best practices)
- **Over-prompting:** "Remove over-prompting. Tools that undertriggered in previous models are likely
  to trigger appropriately now. Instructions such as 'If in doubt, use [tool]' cause
  overtriggering." (Prompting best practices)
- **Give the reason, not just the rule:** the page's example replaces "NEVER use ellipses" with the
  context "Your response will be read aloud by a text-to-speech engine", because Claude "can
  generalize from the explanation." (Prompting best practices)
- **Say what to do:** "Tell Claude what to do instead of what not to do." (Prompting best practices)
- **Verification rituals:** "If your prompt contains explicit verification instructions... remove
  them: instructions like these cause over-verification on Claude Opus 5." (Prompting Claude Opus 5)
- **Scope:** "Claude Opus 5 can also expand the scope of a task, adding steps that weren't
  requested." The suggested counter-instruction is "Deliver what was asked, at the scope intended."
  (Prompting Claude Opus 5)
- **Subagents:** "Do not delegate work you can finish yourself in a handful of tool calls, and do not
  use subagents to verify or double-check your own work." (Prompting Claude Opus 5, sample prompt)
- **Review prompts:** wording like "only report high-severity issues" or "be conservative" may make
  the model report less; the page suggests reporting everything and filtering in a separate pass.
  (Prompting Claude Opus 5, paraphrased)
- **Thinking cues:** the Opus 5.5 guide suggests removing "think carefully" instructions from chat
  system prompts, and says to lower the effort setting rather than prompt for less thinking.
  (paraphrased)

---

## 6. Talk: "Your Old Prompts Are Making Claude Worse" (Lance Martin, Anthropic)

**Provenance: secondary coverage only.** The talk video, transcript, and every write-up page were
unreachable from the authoring environment; the points below come from search-result summaries of
third-party write-ups, so nothing here is quoted and figures are unverified.

- **Where:** published on the AI Engineer YouTube channel; one listing dates it 6 November 2026.
  Write-ups disagree on whether it was given at the AI Engineer World's Fair.
- **Core idea — "prompt debt":** prompts accumulate debt like code. Lines added to compensate for an
  older model's weaknesses — "think step by step", "be maximally thorough", verification rituals,
  scratchpad scaffolding, contradictory instructions — now cost tokens and can make output worse on
  current models.
- **Audit tooling:** he demonstrated prompt-audit commands in Claude Code and the Claude API skill
  that flag these patterns (the documented command is `/doctor prompt-audit`, §1.9).
- **Cost:** summaries attribute large savings ("up to 72%" in one, "up to 90%" in another) to
  combining prompt audits, prompt caching, and effort settings; the figures disagree and are not
  confirmed against the talk.
- **Effort vs model size:** a larger model at low effort is often cheaper and better than a smaller
  model at high effort; start low and raise effort only where it measurably helps.

Secondary sources (unverified): [StartupHub write-up](https://www.startuphub.ai/ai-news/artificial-intelligence/2026/your-old-claude-prompts-are-costing-you-twice),
[Podwise listing](https://podwise.ai/episodes/9341165),
[Developers Digest](https://www.developersdigest.tech/blog/lance-martin-old-prompts-making-claude-worse-ai-engineer-2026),
[BigGo summary](https://finance.biggo.com/podcast/9e959996eab5d7c8).
