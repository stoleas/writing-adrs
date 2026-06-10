---
name: writing-adrs
description: >-
  Use when establishing, scaffolding, or working within a project's design
  documentation structure — Architecture Decision Records (ADRs), living
  architecture docs, problem docs, glossaries, and Now/Next/Later roadmaps.
  Triggers when a decision has crystallized from a meeting, customer
  discussion, design review, or exploratory doc and needs a point-in-time
  record. Also use when bootstrapping a new project with the full 5-document
  pattern (problem-docs + ADRs + living architecture + glossary + roadmap),
  or when auditing an existing project's design narrative for staleness.
  Generalizes the Nygard ADR format with a strict separation of mutable
  "current state" documents from immutable decision records. Suitable for
  internal projects, customer engagements, consulting work, and open source.
version: 0.2.0
author: agent
license: MIT
platforms: [linux, wsl, macos]
metadata:
  hermes:
    tags: [adr, architecture, decisions, documentation, process, design, problem-docs, glossary, roadmap]
---

# Writing ADRs and design documentation

This skill covers the **full design-narrative pattern**, not just the ADR slice. A mature project's design docs have five interlocking document types, each with a different mutability:

| Document | Purpose | Mutability | Where |
|---|---|---|---|
| **ADR** | One crystallized decision + context | Frozen once Accepted; minor annotations only | `docs/ADRs/NNNN-*.md` |
| **Living architecture doc** | Current truth — what is true *now* | Mutable, surgical edits only | `docs/architecture.md` |
| **Problem doc** | Open-ended exploration, options + trade-offs | Mutable, evolves freely | `docs/problems/<topic>.md` |
| **Glossary** | Canonical vocabulary | Append-only; new terms enter with their PR | `docs/glossary.md` |
| **Roadmap** | Now / Next / Later focus | Mutable, no dates, no versioned milestones | `docs/roadmap.md` |

**Use this skill when:**
- Bootstrapping a new project's design doc structure
- Writing, proposing, or accepting an ADR
- Recording a decision from a customer engagement or meeting
- Auditing an existing project's design narrative (e.g., when versioned "Phase N" markers go stale)
- Reconciling architectural decisions that were previously inline assertions in code or skill files

**Do NOT use for:**
- Open-ended exploration alone (a problem doc with no crystallized decision yet)
- API documentation, user guides, or runbooks (those are different skills)
- Personal note-taking without an architectural decision being made

For a worked example of bootstrapping all five document types in a single project, see `references/design-doc-structure.md` (anvil case study with file structure, line counts, the link graph, and the 9-step bootstrap technique).

Architecture Decision Records capture a single architectural decision at a moment in time. They are the canonical way to record "we decided X because Y" in a way that survives the original decision-makers, onboards new contributors, and prevents recurring arguments about settled questions.

## Overview

An ADR records exactly **one** decision. Problem docs (or discussion threads, meeting notes) explore; ADRs decide. `docs/architecture.md` and problem docs are the current state (mutable). ADRs are point-in-time records that can receive minor annotations but should not be substantially rewritten.

### ADRs are point-in-time records, not evolving documents

An ADR captures a decision and the context that existed when it was made. It is not a living design document — that role belongs to `docs/architecture.md` (or whatever living doc your project uses).

That said, accepted ADRs are **not 100% frozen**. Minor annotations after the fact are welcome and encouraged:

**Acceptable modifications to an accepted ADR:**

- Changing its `status` (e.g., from Accepted to Deprecated or Superseded)
- Adding cross-reference links to related or superseding ADRs
- Adding short notes that connect the ADR to newer decisions or clarifications
- Fixing typos, broken links, or formatting

These annotations keep ADRs useful as navigational aids rather than dead-end documents. When a reader lands on an older ADR, links to subsequent decisions help them find the current state of thinking.

**Not acceptable — write a new ADR instead:**

- Substantially rewriting Context to reflect updated understanding
- Editing the Decision to match a revised approach
- Modifying Consequences based on what actually happened
- Turning the ADR into a running log of how the decision evolved

If a decision turned out to be wrong, that is what supersession is for. The original ADR remains as a historical record of what was decided and why. For ongoing design narrative, use the living architecture doc.

### The living architecture doc is always current

Unlike ADRs, `docs/architecture.md` (or equivalent) is a **living document**. It must always reflect the current state of architectural decisions. When a new ADR is accepted (or when an ADR supersedes an older one), the living doc must be updated to reflect the latest decision. It is the single place a reader can go to understand what is true *now*, without tracing a chain of ADRs.

The living doc should be organized as **components**, each with two clearly labeled sections:

- **Decided** — bullet list of crystallized decisions, each with a link to its ADR
- **Open questions** — bullet list of unresolved questions; mark answered ones with `~~strikethrough~~` + ADR link

## When to Use

- A specific decision has emerged from a meeting, customer discussion, design review, or problem doc
- You need to frame an upcoming decision before implementing
- An ADR has been accepted and living documents need updating

Do NOT use for open-ended exploration — that belongs in problem docs, design notes, or meeting summaries.

## When ADRs are especially useful for customer engagements

When you're working with customers (consulting, pre-sales, implementation), ADRs solve a specific problem: decisions get made in conversations, emails, or workshops, and then six months later nobody remembers why. An ADR written *at the moment of the decision* with the participants, alternatives, and rationale is:

- **Onboarding** — new team members read 10 ADRs and know the whole architectural history
- **Accountability** — the decision is attributed to named people, not "we used to do X"
- **Disagreement resolution** — "why aren't we using Y?" gets a one-line answer: see ADR-NNNN
- **Audit trail** — customers and stakeholders can trace how their requirements became design decisions

**Customer-engagement ADR frontmatter** (anvil-style — copy this exactly):

```markdown
---
title: "5. Use Talend for data ingestion"
status: Accepted
relates_to:
  - engagement:rh-2026
  - problem:data-pipeline-architecture
engagement: rh-2026          # the customer slug
customer: "Acme Corp"        # the customer name
deciders:                    # who made the call (human attribution)
  - equail
  - "Acme Architect"
date_decided: 2026-06-09
topics:
  - data
  - architecture
---
```

The `engagement:`, `customer:`, `deciders:`, and `date_decided:` fields are the difference between "ADR for a project" and "ADR for a relationship." They let you later query "what did Red Hat decide about X?" or "what was decided on June 9th, 2026?" — exactly the questions that come up when a customer changes team members or you onboard a co-consultant.

**Where customer ADRs live:** If the project has a versioned doc store (Dolt, Git, a CRM), customer ADRs go in that store, indexed by `engagement` and `customer`. Plain Git works fine for the first 50 ADRs; structured query becomes valuable around 200+.

**One ADR per decision, even mid-conversation.** If a workshop yields three decisions, write three short ADRs that afternoon, not one big one. The point-in-time record is the value — if you batch them, you batch the forgetting.

## The Rules

### One decision per ADR

Each ADR decides a single thing. If you find yourself writing "Additionally, we decide..." or "We also require...", stop. That is a second ADR.

### Be concise

- **Context:** 1-3 short paragraphs. Link to problem docs / meeting notes for background instead of restating them.
- **Options (optional):** 1 paragraph per alternative, only if worth documenting.
- **Decision:** State the decision directly. A few paragraphs at most.
- **Consequences:** 3-5 bullet points. Each one sentence.
- **Total ADR length:** Aim for under 80 lines of content (excluding frontmatter). If you're over 100, you are probably deciding too many things or repeating context that already exists elsewhere.

| Section | Target | Anti-pattern |
|---------|--------|-------------|
| Context | 1-3 paragraphs | Restating entire meeting transcripts or problem docs |
| Options (if any) | 1 paragraph each | Multi-page analysis per option |
| Decision | Direct statement + brief rationale | Burying the decision in prose |
| Consequences | 3-5 one-sentence bullets | Essay-length explanations |

### Link, don't repeat

Source material exists (problem docs, meeting notes, architecture doc, related ADRs). Reference them:

```markdown
# Good
The threat model establishes least-privilege as a cross-cutting principle
(see [security-threat-model.md](../problems/security-threat-model.md)).

# Bad
[3 paragraphs restating the threat model's least-privilege section]
```

### Cross-reference other ADRs

If this decision builds on, supersedes, or relates to another ADR, say so in Context. The standard pattern is:

```markdown
## Context
...
This decision builds on [ADR 0003](0003-org-config-repo-convention.md) and is
superseded by [ADR 0045](0045-forge-portable-harness-schema.md) for harness-
portability concerns.
```

## Standard ADR Template

```markdown
---
title: "NUMBER. TITLE"
status: Accepted  # Valid values: Accepted, Proposed, Deprecated, Superseded
relates_to:
  - problem-doc-name  # filename without .md from docs/problems/, or use "*"
topics:
  - topic-tag
---

# NUMBER. TITLE

Date: YYYY-MM-DD

## Status

{Accepted | Deprecated | Superseded}

<!-- ADRs are point-in-time records, but not fully frozen after acceptance.
     Minor annotations are welcome: cross-references to related ADRs, short
     notes linking to newer decisions, or clarifying remarks. However, do not
     substantially rewrite the Context, Decision, or Consequences sections. If
     the decision itself needs to change, write a new ADR that supersedes this
     one. For evolving design narrative, use docs/architecture.md. -->

## Context

What is the issue that we're seeing that motivates this decision or change?

## Options

_Optional. Include only when there are genuine alternatives worth documenting.
For Accepted ADRs, include only if the rejected alternatives add useful
context. If the decision is obvious, skip this section._

## Decision

What is the change that we're proposing and/or doing?

## Consequences

What becomes easier or more difficult to do because of this change?
```

## File Conventions

- **Location:** `docs/ADRs/` (or wherever the project convention dictates)
- **Filename:** `NNNN-short-kebab-case-description.md` — four-digit zero-padded number + dash + slug
- **Title (in frontmatter and heading):** `"NUMBER. Title"` — **no leading zeros** in the title number; zero-padding is for filenames only
- **Numbering:** Find the next available four-digit number. Check both the merged tree AND open pull requests to avoid collisions.

## Checklist

Follow these steps in order:

1. **Find the next number.** List existing `docs/ADRs/*.md`, then check open pull requests for new ADR files. Pick the lowest unused four-digit `NNNN`.
2. **Read the template.** Use the standard template (above) — or your project's `0000-adr-template.md` if one exists.
3. **Fill in frontmatter.** `relates_to` should reference existing filenames (without `.md`) from `docs/problems/` or equivalent. Use `"*"` only for ADRs that truly apply broadly. The `status` in frontmatter must match the `## Status` heading in the body. The number in the `title` field and the `# heading` must have **no leading zeros** (e.g., `"1. Use ADRs"`, not `"0001. Use ADRs"`).
4. **Choose the right status.**
   - **Accepted** — the decision is made
   - **Proposed** — the decision is being discussed but not yet made (e.g., in a PR that's still open for review)
   - **Deprecated** — the decision is no longer relevant
   - **Superseded** — the decision has been replaced by a later ADR; link to the successor
5. **Write the ADR.** Follow the conciseness rules above.
6. **If status is Accepted, update living documents** (see below).

## Updating Living Documents After Acceptance

When an ADR is accepted, the current-state documents must reflect the decision.

### docs/architecture.md (or equivalent)

Add a "Decided:" bullet under the relevant component. Keep the existing structure — do NOT rewrite entire sections. Add a link to the ADR. Remove or annotate open questions that the ADR resolves. Add new open questions for consequences that surface new unknowns.

```markdown
## Component Name

[existing description unchanged]

**Decided:**

- Decision summary with brief phrasing ([ADR 0001](ADRs/0001-decision.md))
- Another decision ([ADR 0002](ADRs/0002-another.md))

**Open questions:**

- Remaining unanswered questions
- ~~Resolved question?~~ Decided in [ADR 0001](ADRs/0001-decision.md).
```

### Problem docs / design notes

If an ADR resolves an open question in a problem doc, annotate that question with a link to the ADR. Do NOT delete the question — mark it answered:

```markdown
- ~~How do agents access source code?~~ Decided in
  [ADR 0002](../ADRs/0002-ephemeral-sandbox-filesystems.md).
```

If the ADR partially answers a question, add a parenthetical:

```markdown
- How do we provide agents with resources? (Filesystem access decided in
  [ADR 0002](../ADRs/0002-ephemeral-sandbox-filesystems.md); tool and API
  access remain open.)
```

### What NOT to update

- Do not update documents unrelated to the ADR's `relates_to` problem areas.
- Do not rewrite sections. Make surgical additions.
- Do not change the tone or structure of existing prose.

## Customer-engagement ADRs (anvil-specific pattern)

When using ADRs to record decisions from customer engagements (anvil, ADUCkit, consulting work), use this additional frontmatter to make the decision findable by the customer and engagement:

```markdown
---
title: "5. Use Talend for data ingestion"
status: Accepted
relates_to:
  - engagement:rh-2026
  - problem:data-pipeline-architecture
engagement: rh-2026          # the customer slug
customer: "Acme Corp"        # the customer name
deciders:                    # who made the call
  - equail
  - "Acme Architect"
date_decided: 2026-06-09
topics:
  - data
  - architecture
---
```

Then in `anvil`, ADRs ingested as part of an engagement's branch can be queried by `deciders`, `customer`, or `engagement`. This is the pattern that turns meeting decisions into searchable, attributable records.

## Red Flags — Stop and Reconsider

- ADR is over 100 lines of content — probably deciding too many things
- Context section restates information from problem docs / meeting notes at length
- You wrote "Additionally, we decide..." — split into two ADRs
- You're rewriting a section of architecture.md — make a surgical edit instead
- `relates_to` lists more than 3 problem areas — the decision may be too broad
- You didn't run project linters — stop and run them
- You're substantially rewriting the Context, Decision, or Consequences of an accepted ADR — write a new superseding ADR instead
- You're turning an old ADR into a running changelog — use the living architecture doc for evolving design narrative

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Bundling multiple decisions | Split into separate ADRs |
| Verbose context | Link to problem docs / meeting notes |
| Forgetting frontmatter `relates_to` | Check template, list relevant document filenames |
| Not updating living architecture doc | Follow the update checklist above |
| Rewriting existing doc sections | Make surgical additions only |
| Skipping linters | Run project lint before committing |
| Wrong ADR number | Check existing files in `docs/ADRs/` first |
| Substantially rewriting an accepted ADR | Write a new ADR that supersedes it |
| Omitting cross-references to related ADRs | Link older ADRs to newer related decisions |
| Treating old ADRs as evolving design docs | Use `docs/architecture.md` for living narrative |
| Forgetting to update living architecture doc | It must always reflect current decisions |
| Leading zeros in title number | Use `"1. Title"` not `"0001. Title"` — zero-padded numbers are only for filenames |
| Versioned phase markers in `roadmap.md` (e.g., "Phase 6 in progress", "v0.4 roadmap") | Replace with Now/Next/Later format. Phases go stale; focus buckets don't. Update on every ADR acceptance. |
| Bootstrap ADRs that restate the code | ADRs should crystallize *decisions with alternatives*. "We use Python" is not an ADR. "We use Python over Go because the LLM tooling is mature" is. |
| Skipping the glossary | Vocab drifts. The cost of a glossary entry is one bullet; the cost of "engagement vs. project" being ambiguous in three different places is hours of agent confusion. |

## Bootstrapping a mature project's design docs in one pass

When a project already has implicit architectural decisions scattered across code, CLAUDE.md, and skill files, you can extract them into the 5-document pattern in a single session. The technique:

1. **Inventory the implicit decisions.** Read CLAUDE.md, AGENTS.md, the project's skill files, and the most-changed code modules. List every "we do X" or "we don't do Y" assertion. These are decisions that never got crystallized.

2. **Cluster by component.** Group the assertions by the part of the system they touch (data layer, branch model, ingest pipeline, etc.). These clusters become the components of `architecture.md`.

3. **Pick the 3-5 most crystallized decisions and write ADRs for them.** Aim for decisions that have *real* alternatives considered (not just "we picked Postgres because we picked Postgres"). Each ADR gets a number, a date, and a frontmatter block. Under 80 lines each.

4. **Write `architecture.md` by extracting the "Decided" bullets from your ADRs and leaving "Open questions" markers for everything else.** One component per H2, two sections per component: Decided (with ADR links) and Open questions (with strikethroughs for ADR-resolved questions).

5. **Write `glossary.md` by grepping the codebase for terms that have specific technical meanings** (often ENUM values, branch prefixes, or class names that map to concepts). Each entry: definition + pointer to the doc that uses it.

6. **Write `roadmap.md` in Now/Next/Later format.** The "Now" section lists the workstreams you're actively shipping; "Next" lists the obvious follow-ons; "Later" lists the long-horizon bets. Do NOT use versioned milestones (Phase 1, Phase 2, v0.1, v0.2) — see the pitfall below.

7. **Leave `docs/problems/` mostly empty** with one or two seed files for the open questions that are actually blocking work. Problem docs are written when a question *needs* exploration, not preemptively.

8. **Update CLAUDE.md and the project skill files to point at the new docs** with surgical edits. Remove the inline architectural assertions that are now captured in ADRs. Replace any versioned phase markers with a pointer to `roadmap.md`.

9. **Commit and push in one or two commits** using Conventional Commits format. A single `docs: scaffold design documentation` commit is fine; splitting "ADRs" from "living docs" is fine too.

This is the pattern that anvil followed. The bootstrap produced: 4 ADRs (template + 3), 1 architecture doc (152 lines, 7 components), 1 glossary (202 lines), 1 roadmap (123 lines), 2 skill/CLAUDE.md updates, ~750 lines added, 2 repos pushed. Future agents and humans enter a project with the full design history legible in 5 minutes.

## Living doc update discipline

When an ADR is accepted, the current-state documents must reflect the decision. The discipline is *surgical*:

- **DO** add a "Decided:" bullet under the relevant component, with a link to the ADR
- **DO** mark answered questions with `~~strikethrough~~` + ADR link in the Open questions list
- **DO** add new open questions that the ADR's consequences surface
- **DO NOT** rewrite the existing prose of the component
- **DO NOT** delete answered open questions (they're history)
- **DO NOT** change the tone, structure, or section ordering of the living doc

The reason: living docs become harder to read diff-by-diff as they age. A surgical edit is reviewable in seconds and the git blame still points to the right commit. A rewrite loses both.

A useful test: after editing `architecture.md`, run `git diff` and read it aloud. If any single hunk is more than 5-6 lines, you probably rewrote too much.

## Linting (optional but recommended)

If your project has an ADR linter, it should validate:
- Filename matches `NNNN-name.md` pattern with four-digit zero-padded number
- Frontmatter `status` matches `## Status` body heading
- `relates_to` references existing problem doc filenames (or is `"*"`)
- ADR numbers are unique across the merged tree + open PRs
- Title number has no leading zeros

Borrowing a linter from existing projects (e.g., the konflux-ci/architecture linter that fullsend uses) is faster than writing one. Lint in CI to catch mistakes on PRs.
