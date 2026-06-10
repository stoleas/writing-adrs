# writing-adrs

A portable, opinionated skill for writing Architecture Decision Records (ADRs) — the discipline of capturing a single architectural decision at a moment in time, with its context, alternatives, and consequences, in a way that survives the original decision-makers and prevents recurring arguments about settled questions.

The skill generalizes the format used by the [fullsend](https://github.com/fullsend-ai/fullsend) and [konflux-ci/architecture](https://github.com/konflux-ci/architecture) projects, adds a customer-engagement pattern for consulting work, and separates **mutable current-truth documents** (architecture docs, problem docs, roadmaps) from **frozen decision records** (ADRs).

## What you get

- A repeatable ADR format (Nygard-style with frontmatter and explicit status lifecycle)
- Rules for ADR length, content, and cross-references
- A pattern for keeping `docs/architecture.md` in sync with accepted ADRs
- A customer-engagement variant with attribution, customer, and engagement fields for consulting work
- A worked example showing both flavors

## Install

The skill is a single `SKILL.md` file. There are two install modes.

### For Hermes Agent (recommended)

Copy the skill into your Hermes skills directory:

```bash
# Personal skills
cp -r writing-adrs/ ~/.hermes/skills/productivity/writing-adrs/

# Or for a specific Hermes profile
cp -r writing-adrs/ ~/.hermes/profiles/<profile-name>/skills/productivity/writing-adrs/
```

Hermes automatically discovers skills under `~/.hermes/skills/<category>/<name>/SKILL.md`. The category `productivity/` is the conventional location for documentation-process skills.

Reload the agent (or restart the Hermes session) to pick up the new skill. After install, any agent that triggers on architecture or decision documentation will load it.

### For Claude Code, Codex, or other agents

Copy the skill into the agent's skills directory. The location varies by agent:

| Agent | Skills path |
|---|---|
| Claude Code | `~/.claude/skills/<name>/SKILL.md` |
| Codex CLI | `~/.codex/skills/<name>/SKILL.md` |
| Generic | `~/.config/agent/skills/<name>/SKILL.md` |

The `SKILL.md` format is portable — frontmatter conventions follow the [Agent Skills](https://agentskills.io) standard. If your agent uses a different convention, the body of the file is plain markdown and works as a reference document even without frontmatter.

### For human reference only

Read [`writing-adrs/SKILL.md`](writing-adrs/SKILL.md) directly. It is self-contained and does not require any agent to be useful.

## Use

### From an agent session

Ask the agent to "write an ADR" or "use the writing-adrs skill." The agent will:

1. Find the next available ADR number (checks `docs/ADRs/` and open PRs)
2. Read the template (or your project's `0000-adr-template.md` if present)
3. Walk through the structure: Context → Options → Decision → Consequences
4. On acceptance, surgically edit `docs/architecture.md` to reflect the decision

### From a customer engagement

When you're mid-conversation with a customer and a decision crystallizes, write an ADR right then — not the next morning. The format is short (under 80 lines), the act of writing forces clarity, and the record is queryable later. See [`examples/0001-use-talend-for-data-ingestion.md`](examples/0001-use-talend-for-data-ingestion.md) for the customer-engagement flavor.

### From a project

When the project is small (one contributor, one repo, no customer), drop the skill into the repo as `docs/ADRs/` and start using it. As the project grows, the format scales — fullsend has 45+ ADRs, konflux-ci has 50+.

## Repository layout

```
writing-adrs/
├── LICENSE                          # Apache 2.0
├── README.md                        # this file
├── writing-adrs/
│   └── SKILL.md                     # the skill (copy this into an agent's skills dir)
└── examples/
    ├── 0000-adr-template.md         # the standard Nygard-style template
    ├── 0001-use-talend-for-data-ingestion.md   # customer-engagement example
    └── 0002-adopt-event-sourcing.md            # generic open-source example
```

## Why ADRs

Modern software systems accumulate decisions faster than any one person can remember them. Six months after a decision is made, the original deciders may have moved on, the chat log is gone, the commit message is unhelpful, and the question "why aren't we using X?" comes up again in onboarding. ADRs fix this by:

- **Onboarding** — new contributors read the ADRs and know the architectural history in an hour
- **Accountability** — the decision is attributed to named people, not "we used to do X"
- **Disagreement resolution** — "why aren't we using Y?" gets a one-line answer: see ADR-NNNN
- **Audit trail** — stakeholders (customers, managers, future-you) can trace how a requirement became a design choice
- **Discipline** — the act of writing forces you to enumerate alternatives, which surfaces assumptions you didn't know you were making

## The format in 30 seconds

```markdown
---
title: "12. Use Talend for data ingestion"
status: Accepted
relates_to:
  - data-pipeline-architecture
topics:
  - data
---

# 12. Use Talend for data ingestion

Date: 2026-06-09

## Context
The customer needs to ingest ~50GB/day of structured event data into Snowflake...

## Options
- **Option A: Talend** — strong connector library, but per-node licensing.
- **Option B: Airbyte** — open source, weaker governance.
- **Option C: Custom Kafka → Snowpipe** — most control, most engineering.

## Decision
We adopt Option A (Talend) for the first year, with a re-evaluation trigger
at 12 months if ingestion volume exceeds 200GB/day.

## Consequences
- Per-node licensing adds ~$40k/year to the data-platform line item.
- Talend jobs are reviewable as YAML, not code — easier customer hand-off.
- The custom-Kafka escape hatch is preserved as a documented fallback.
```

That's it. Concise, attributable, searchable.

## Origin

The format and rules are generalized from:

- The [fullsend](https://github.com/fullsend-ai/fullsend) project's `skills/writing-adrs/SKILL.md` (Apache 2.0)
- The [konflux-ci/architecture](https://github.com/konflux-ci/architecture) ADR format and linter
- Michael Nygard's original ADR article ([Cognitect](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions))

The customer-engagement pattern is original to this repo.

## License

Apache 2.0. See [LICENSE](LICENSE).
