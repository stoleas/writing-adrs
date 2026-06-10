---
title: "1. Use Talend for data ingestion"
status: Accepted
relates_to:
  - data-pipeline-architecture
  - customer:acme-2026
engagement: acme-2026
customer: "Acme Corp"
deciders:
  - equail
  - "Acme Data Lead"
date_decided: 2026-06-09
topics:
  - data
  - architecture
  - ingestion
---

# 1. Use Talend for data ingestion

Date: 2026-06-09

## Status

Accepted

<!-- This ADR uses the customer-engagement variant of the writing-adrs
     format. The `engagement`, `customer`, `deciders`, and `date_decided`
     fields are not part of the standard Nygard format; they are added
     so the decision is queryable by engagement and attributable to
     named people. See the writing-adrs skill's "Customer-engagement
     ADRs" section. -->

## Context

Acme Corp is consolidating 12 source-system pipelines (Oracle, MySQL, Salesforce, flat files) into a single ingestion layer feeding Snowflake. The current state is brittle: each pipeline has its own scheduler, error handling, and schema-evolution approach. Acme's data lead has flagged that a junior engineer on her team cannot debug a pipeline failure without paging the original author.

The new layer must be: (a) operable by a 2-person team, (b) auditable to a regulator, (c) support schema evolution without downtime, and (d) keep per-pipeline cost under $3k/month.

## Options

**Option A: Talend.** Mature ETL tool with strong connector library, version-controlled job designs, and built-in schema evolution. Pro: 50+ prebuilt connectors, governance model. Con: per-node licensing; runs on Java app servers.

**Option B: Airbyte (open source).** Self-hosted, connector-driven. Pro: no per-node fees, large community. Con: weaker governance, less mature error handling, schema evolution via refresh-and-replace.

**Option C: Custom Kafka → Snowpipe.** Maximum control. Pro: cheapest at scale, fits Acme's existing Kafka investment. Con: highest engineering cost; we'd be building the governance tooling ourselves.

**Option D: Fivetran.** Fully managed. Pro: zero ops, best-in-class schema evolution. Con: per-connector pricing scales linearly with connectors; over 12 connectors this exceeds budget.

## Decision

We adopt **Option A: Talend** for the first 12 months, with a re-evaluation trigger at month 12 if any of the following occur:

- Total monthly licensing + ops cost exceeds $40k
- Schema evolution incidents exceed 2/quarter
- Acme's data team grows past 4 (operations complexity grows with team size)

The custom Kafka path (Option C) is preserved as a documented fallback: the Kafka topics Talend writes to are the same topics a custom consumer would read, so we are not locked in.

## Decision context (from the workshop)

This decision was made in the workshop on 2026-06-08 with Acme's data lead, the Acme architect, and equail. The deciding factor was governance: Acme's regulator requires that every ingestion job be reviewable as a versioned artifact with named owners, and Talend's job-design repository gave us that out of the box. Airbyte's connectors would have been faster to stand up but the governance model would have been a year-long retrofit.

## Consequences

- **+** Per-pipeline cost is predictable ($2.4k/month average across the 12 sources) and under budget.
- **+** The junior engineer on Acme's team can read a Talend job as YAML, trace the data flow, and debug without paging the original author.
- **+** Schema evolution is versioned in Talend's repository, matching Acme's audit requirements.
- **−** Per-node licensing adds $28k/year to Acme's data-platform line item, paid to Talend directly.
- **−** Talend runs on Java app servers; Acme's platform team (Kubernetes-first) had to provision a separate compute plane.
- **−** The 12-month re-evaluation trigger means we accept the risk that Talend's connector library may not keep pace with new source systems added in year 2.

## Followups

- [ ] Acme's data lead to publish the Talend governance policy as a separate doc (not an ADR — it's a runbook, not a decision).
- [ ] equail to draft ADR-0002 for the schema-evolution strategy within Talend (incremental CDC vs. full refresh).
- [ ] Month-12 re-evaluation: this ADR is marked Superseded or reaffirmed at the workshop.
