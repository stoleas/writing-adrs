# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A portable agent skill for writing Architecture Decision Records (ADRs) and maintaining the full 5-document design-narrative pattern (ADRs, living architecture doc, problem docs, glossary, roadmap). The primary deliverable is `writing-adrs/SKILL.md` — a self-contained reference that agents copy into their skills directory.

There is no build system, no test suite, and no CI in this repo. Changes are prose edits to Markdown files.

## Layout

```
writing-adrs/
├── writing-adrs/SKILL.md     # the skill — authoritative reference for the ADR format and rules
└── examples/
    ├── 0000-adr-template.md  # canonical Nygard-style template
    ├── 0001-*.md             # customer-engagement flavor (adds engagement/customer/deciders frontmatter)
    └── 0002-*.md             # generic open-source flavor
```

## Installing the Skill

```bash
# For Claude Code
cp -r writing-adrs/ ~/.claude/skills/writing-adrs/

# For Hermes Agent
cp -r writing-adrs/ ~/.hermes/skills/productivity/writing-adrs/
```

## ADR Format Rules (non-obvious)

The full rules live in `SKILL.md`. The ones most likely to be violated:

- **Filename vs. title numbering**: filenames use four-digit zero-padded numbers (`0001-foo.md`); the `title` frontmatter field and `# heading` use **no leading zeros** (`"1. Foo"`, not `"0001. Foo"`).
- **Frontmatter `status` must match `## Status` heading** in the body exactly.
- **ADR length target**: under 80 lines of content (excluding frontmatter); over 100 lines signals too many decisions or repeated context.
- **Accepted ADRs are not fully frozen**: cross-reference links, status changes, and minor annotations are acceptable. Substantially rewriting Context/Decision/Consequences is not — write a superseding ADR instead.
- **Customer-engagement variant** adds `engagement`, `customer`, `deciders`, and `date_decided` fields to frontmatter (see `examples/0001-*.md`).

## Living Doc Update Discipline

When an ADR is accepted, `docs/architecture.md` (or equivalent) must be updated **surgically**:
- Add a "Decided:" bullet with an ADR link under the relevant component
- Mark resolved open questions with `~~strikethrough~~` + ADR link
- Do NOT rewrite existing prose or restructure sections

A useful test: after editing the living doc, `git diff` each hunk should be readable in seconds. Any hunk over 5-6 lines likely indicates a rewrite, not a surgical edit.
