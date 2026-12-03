# Documentation Accuracy — Strict Verification Required

Project docs under `docs/`, any AI-facing instruction (`AGENTS.md`, `CLAUDE.md`), and the **XML doc comments (`///`) and behavioural inline (`//`) comments in `.cs` source** become the **absolute reference** for subsequent AI work. Loose phrasings compound across sessions; small inaccuracies mislead future work for months. This doc captures the verification discipline that authors must apply before publishing.

---

## 1. Verify by compile-test or runtime test

When documenting compiler or runtime behaviour, do not paraphrase from memory — produce a minimal reproducer and run it.

**Example.** While drafting `docs/csharp-nullable-reference-types.md` §2a ("Disallowed positions for `T?`"), each candidate row was checked against a temporary .NET 8 csproj. Three of the four original entries were rejected by the compiler with the expected error codes (CS1521 / CS8628 / CS8650). The fourth (`String?.Empty`) failed with CS0119 / CS1525 — null-conditional operator misuse, an entirely different error class — and was reclassified rather than left in the disallowed-positions table.

The cost of compiling four short programs is minutes; the cost of a wrong claim in an AI-reference doc is months of misdirected future work.

For runtime claims about framework behaviour or generated source, the analogue is: run the relevant test suite (generator tests, pure unit tests, and integration/runtime tests) and cite the actual result rather than the expected one.

**For `.cs` XML doc comments**, "verify" means confirming the documented contract (parameters, exceptions, returns, behaviour) against the member's actual implementation — reading the code path by default, escalating to a reproducer (above) only when reading cannot settle the behaviour. For members with **no body** (interface / abstract declarations), the declared / inherited contract is the source of truth: verify against it, consulting concrete implementors only to *confirm* intended behaviour — never copy implementation-specific behaviour into a public extension-point interface, and never reject a mandatory tag as "unverifiable" merely because there is no body.

---

## 2. Quote official sources verbatim, not paraphrased upward

When citing a vendor or standards body (Microsoft, Unity, the JS Redux project, JetBrains), copy the source's exact wording rather than rephrasing into stronger claims.

**Example.** A draft of `docs/csharp-nullable-reference-types.md` §2b stated:

> Microsoft endorses **exactly two** use cases for `!`.

Microsoft's actual rule is "use only when you know that you have a non-null reference"; the two scenarios cited were illustrative examples, not an exhaustive enumeration. The doc was corrected to present Microsoft's rule first, then list the two scenarios as examples — preserving the source's framing rather than tightening it.

Paraphrasing upward ("exactly two", "always", "never") often creates a false specificity that vendors do not commit to.

**A fix that *replaces* a sourced claim is itself a new claim — re-verify it against the source.** Removing one inaccuracy and substituting your own reconciliation, "rule of thumb", or inference does not inherit the original's credibility; the replacement must be checked against the source like any first-time claim. **Example.** A round-1 review fix on PR #80 swapped a UPM sample `path` rule for a synthesized "match the folder's on-disk name" inference. Re-fetching to check it exposed that Unity's own guidance is *version-dependent*: the current `docs.unity3d.com/Manual/cus-samples.html` instructs (for the *Create package* workflow) to keep the manifest path on `Samples` without a trailing tilde and lets the Package Manager resolve it after export, while the version-pinned `docs.unity3d.com/6000.2/Documentation/Manual/cus-samples.html` shows a `Samples~/`-prefixed example path. (Both source references here are paraphrased, not quoted — `WebFetch` normalizes typography, so the exact apostrophe/code formatting of the vendor sentence cannot be reproduced verbatim; per §5 that means drop the quote styling rather than ship an unverified verbatim claim.) No single flat statement holds across versions — so a synthesized rule of thumb (in either direction) is unsafe, and the only correct move is to re-fetch the version you target and hedge accordingly (§3). Confirm a correction against the source before publishing it, especially one you reasoned out rather than read.

---

## 3. Hedge explicitly when uncertain

Honest hedges preserve credibility; overclaims erode it. Acceptable hedge phrasings:

- "verified against .NET 8 SDK"
- "verified against Unity 6000.3.29f1 editmode"
- "the documentation suggests …"
- "minor framing divergence"
- "substantially aligned" (when you've checked content but not exact wording)

Avoid blanket assertions like "fully compliant with Microsoft best practice" without verification. When meaning is right but wording diverges, label the gap: distinguish **verbatim match** from **substantially aligned** from **minor framing divergence**.

---

## 4. When asked to verify, actually verify

If the user asks "does this doc fully comply with X?", do not answer from intuition. Walk each section, identify specific imprecisions, and offer to fix them.

**Example.** When asked whether a doc fully matched Microsoft's official guidance, the right response was to refuse the 100% claim, walk through the doc, identify two specific imprecisions, and offer fixes. The user accepted the fixes — confirming that "I checked and here is what I found" beats "yes, fully compliant" even when the verdict is mostly positive.

---

## 5. The italic+quote convention commits to verbatim — sweep, don't spot-check

This repo's docs use the `> *"..."*` styling for **verbatim external-source quotes**. Readers (and downstream AI sessions) treat that styling as the source's exact wording. Using it for paraphrase or unverified content is a doc-accuracy violation even if the meaning is right.

### Sweep protocol

Before publishing a doc that cites external sources:

1. **List every `> *"..."*` block** in the file.
2. For each block, **fetch the cited URL** and verify the block against the actual page text. Not the snippet from a search result — the page.
3. If a block fails verification, **paraphrase + drop the styling + flag the unverifiable state inline**:
   - Convert from `> *"..."*` to plain author prose without quote marks.
   - Add an inline note: "paraphrased; cited page returns 403 to direct fetch" or "verbatim source could not be located during fact-check".

A single doc review on a sister project surfaced **11 such issues in one file** — only 2 caught by the reviewer inline, 9 more found by the self-sweep recommended above. Pattern of issues:

- Missing or extra tail words ("at runtime", "in a scene").
- Wrong page cited for the quote (correct vendor, wrong subpage).
- Prose fabricated from structured-field content (a quote synthesised from a table cell or sidebar).
- Entire quotes whose source could not be located on any `docs.unity3d.com` / `learn.microsoft.com` / `redux.js.org` page.

### Honor research-agent provenance caveats

Research agents often flag uncertainty in a "Caveats" section:

> Unity main-site pages returned HTTP 403; quotations pulled via Google snippet excerpts — use docs.unity3d.com for verbatim-strict citation.

The synthesising author must honor those caveats explicitly: either re-verify against a fetchable source, or paraphrase + drop the italic+quote styling + flag the unverifiable state inline. Ignoring the caveat propagates Google-snippet truncations into the final doc as fake verbatim claims.

---

## 6. When porting docs from a sister project, verify every type name

Porting AI-facing docs from one C# / Unity project to another (e.g. a polished sister project's
`docs/<X>.md` adapted as the foundation for this repo's equivalent) is high-fabrication-risk. The
porting agent has read the source doc but cannot reliably tell which referenced types exist in the
target codebase and which do not — it tends to invent plausibly-named C# types that fit the rule
being illustrated, with no guarantee they exist.

**Example.** A bootstrap-core → redux-unity port of `jetbrains-public-api-annotation.md` shipped
with four fabricated class names (`AsyncThunkBase<TArgument, TResult>`, `SliceMetadata`,
`DevToolsInstrument`, `ProfilerMarkers`). A separate port of `csharp-nullable-reference-types.md`
shipped with three more (`ActionEnvelope`, `DevToolsConfig`, `ActionTraceEntry`). Each was a
plausible-looking C# type that fit the surrounding rule — and none existed in the codebase.

### Required pre-publish sweep

Before accepting a ported doc, list every type / method / namespace mentioned in its code blocks
and verify each one against the target codebase:

```bash
# For each candidate type appearing in code blocks:
git grep -l 'class <CandidateType>\b' <target-source-tree>
```

If a type is absent, either:

- **Replace with a real type** that genuinely demonstrates the rule (preferred).
- **Rewrite the example** to mark the type as hypothetical (`MyAction` / `MyConfig`), with a
  pointer to a real example file elsewhere in the codebase.
- **Remove the example** if no good substitute exists.

Do NOT leave fabricated type names in published docs — they propagate into IDE autocompletion
suggestions, future doc edits, and AI sessions that take the doc as authoritative.

### Why the porting agent fabricates

The agent reads the source doc, sees a code example illustrating a rule, knows the example must
look like real code from the target codebase, and emits its best guess. Without a verification
step, "best guess" becomes "publishable fact" in the final doc. The fix is not to ask the agent to
be more careful — it's to add a mandatory grep-verify step before any port is accepted.

---

## 7. Don't trust "(clean)" audit reports from research / Explore agents

When an audit agent reports "no findings", that is structurally **harder** to verify than a
positive-finding report. A positive report can be spot-checked claim-by-claim; a negative report
provides nothing to spot-check, and the surface-level absence of issues feels reassuring.

**Example.** During a redux-unity doc audit, Pass F (errata sweep delegated to an Explore agent)
returned "(clean)" — claiming all type / method / file-path references in 7 ported docs were
verified. A 90-second spot-check against the filesystem disproved this immediately: 8 fabricated
type names existed in the docs the agent had just declared clean. Per the rule "If a spot-check
fails, discard the entire report," the clean report was dropped and the real errata round was
performed manually.

### Required inverse spot-check for clean reports

When an audit agent reports "(clean)", do **not** treat the silence as evidence. Pick 2–3
representative claims the agent SHOULD have flagged if errata existed — typically the highest-risk
or most-load-bearing claims in the audit scope — and verify them yourself against the filesystem.

- If both inverse spot-checks pass (the claims really are correct), the clean report stands.
- If even one inverse spot-check fails (the agent missed an obvious error), discard the entire
  report and either re-run with a sharpened prompt or do the audit manually.

The asymmetry is intentional: agents are well-known to over-confidently summarise sparse evidence,
and "(clean)" reports are the most expensive failure mode because they suppress further
investigation.

---

## 8. Best-practices docs encode external authority, not preference

A `*-best-practices.md` doc — and any rule stated with best-practice authority anywhere — derives
its weight from **official guidance** (Microsoft / Unity / Anthropic / JetBrains / GitHub
docs, language standards) or **broad community/industry consensus**, NOT from this project's or this
user's preference. The whole point of a "best practice" is that it is an external, stable standard;
if it can be re-tuned to whatever a feature currently wants, it is no longer a best practice — it is
preference wearing borrowed authority.

**Rules:**

1. **Never edit a best-practices doc to make a desired feature or behaviour legal.** If a request
   conflicts with a documented best practice, the doc does NOT bend to fit the request.
2. **On conflict, warn — don't rewrite.** Proactively surface the conflict to the user, name the
   source the practice rests on, and let the **user** decide whether to deviate *for this one case*.
   A deviation is a documented one-off (in AGENTS.md / a conventions doc / the PR), never a rewrite
   of the standard itself.
3. **A `*-best-practices.md` contains ONLY externally-sourced practices.** Project / company
   conventions do not belong in a best-practices doc — not even in a clearly-labeled "project
   conventions" section. They are *our* choice (freely editable); a best practice is external
   authority. Keep them physically apart: company/project conventions live in a separate
   conventions home (a `docs/<topic>-conventions.md` or AGENTS.md); the
   best-practices doc may link to it, but does not host it.
4. **If a rule can't be sourced, it's a convention — relocate it, don't *just* relabel it in place.**
   When authoring or editing a `*-best-practices.md`, each substantive rule must cite its official /
   consensus source (ideally a verbatim `> *"..."*` quote + link per §2/§5). Anything that cannot be
   sourced — an invented number ("≤ 5-line code blocks", "~150-char description", a line-count
   ceiling), a project-specific pattern, an unattributed heuristic — is a project convention and is
   **moved out** to the conventions home. **Hedging is NOT an escape hatch for an unsourced rule.**
   The narrow hedge exception in §2/§3 covers only a *supporting factual claim* that is not itself
   the rule's authority — e.g. an uncited quantified benchmark backing a prescription that IS sourced
   — which may be sourced-or-hedged in place until verified. A *prescription* presented with
   best-practice authority that cannot be sourced is a convention and is relocated to the conventions
   home — never merely hedged to keep its borrowed authority. **The one transitional exception** (so
   relocation need not be atomic with discovery — e.g. the misclassification surfaces in a PR whose
   scope is not the relocation): the rule may be **labelled in place as a convention pending
   relocation**, but only as a *tracked bridge, never a resting state*. The label must (a) state
   plainly it is a project convention without external authority, and (b) point at the scheduled
   relocation. Absent a tracked relocation, rule 3 governs and it does not belong in the doc at all.

**Triggering incident (2026-06-04).** A session proposed amending
`docs/skill-best-practices.md`'s (since removed) "side-effect skills must set
`disable-model-invocation`" rule to make a wanted feature (an AI-invocable `/wrap-up`) legal. The user rejected it on exactly this
principle and commissioned a provenance audit of every `*-best-practices.md`. The audit confirmed
the sensitive rule was correctly Anthropic-sourced, and surfaced a handful of invented
heuristics / project patterns across other docs that read with best-practice authority. The
disposition: unsourced *claims* are corrected in place (sourced or hedged); project *conventions*
are **to be relocated** to per-topic conventions docs in a **planned follow-up PR** — the standard
itself is never changed. As of this commit, only this rule (§8) and the Roslyn provenance fix have
landed; the relocation is still pending, not done.

---

## Reviewer-side cross-check

When reviewing your own PR (or someone else's) that touches a doc with external citations, the first pass is:

```bash
grep -nE '^> \*"' <doc>
```

Every line that matches must be traceable to a fetchable source. Spot-checking 3 of 10 is not enough — past sweeps have found half the blocks needed correction. Sweep all of them.
