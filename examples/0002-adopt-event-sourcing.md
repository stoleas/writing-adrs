---
title: "2. Adopt event sourcing for the order domain"
status: Accepted
relates_to:
  - "*"
topics:
  - architecture
  - data-modeling
  - audit
---

# 2. Adopt event sourcing for the order domain

Date: 2026-06-09

## Status

Accepted

<!-- ADRs are point-in-time records, but not fully frozen after acceptance.
     Minor annotations are welcome: cross-references to related ADRs, short
     notes linking to newer decisions, or clarifying remarks. However, do not
     substantially rewrite the Context, Decision, or Consequences sections. If
     the decision itself needs to change, write a new ADR that supersedes this
     one. For evolving design narrative, use docs/architecture.md. -->

## Context

The order domain has a regulatory requirement to retain the full history of every state change for 7 years. The current CRUD model overwrites state and relies on a separate audit-log table, but the audit log has been a source of bugs (lost entries on failed transactions, divergent timestamps between app and DB). The audit team wants the ability to reconstruct any order's history as a sequence of business events, not just row diffs.

We need a model that gives us first-class, append-only event history, can replay state at any point in time, and matches the business domain vocabulary (OrderPlaced, OrderPaid, OrderShipped) without a translation layer.

## Options

**Option A: Event sourcing.** Persist events as the source of truth; derive state by replaying events through a projector. Use EventStoreDB or Kafka with compacted topics.

**Option B: Enhanced audit log.** Keep the CRUD model, fix the audit log with two-phase commit, and improve the audit-log tooling (better diff views, write-once storage).

**Option C: Temporal tables (SQL Server / PostgreSQL).** Use the database's built-in history-table feature. Simple, but not portable and limited query expressiveness over event types.

**Option D: CRDT-style state replication.** More applicable to multi-region; doesn't directly solve the audit problem.

## Decision

We adopt **Option A: event sourcing** for the order domain specifically (not the whole system). Other domains (catalog, accounts) remain CRUD.

The order service emits events to a Kafka topic with at-least-once semantics. A projector maintains the read model in PostgreSQL. The events are the source of truth; the read model is rebuildable. We accept the eventual-consistency window (currently <500ms p99) as a tradeoff for the audit guarantee.

## Consequences

- **+** The audit team gets a queryable event stream natively; no separate audit pipeline to maintain.
- **+** Replay becomes a first-class operation: rebuilding state, debugging customer-reported issues, migrating read models without data loss.
- **+** Business events match domain language (OrderPlaced, OrderShipped), reducing the impedance mismatch.
- **−** Adds a Kafka dependency to the order service. The catalog and account services do not need Kafka and remain on the simpler CRUD stack.
- **−** Read models are eventually consistent. The current 500ms p99 lag is acceptable; we monitor it as a top-3 SLO.
- **−** Engineers must learn the event-sourcing mental model (no `UPDATE orders SET status = ...`). Onboarding material is updated to teach this for the order domain only.

## Notes

- The "infrastructure" decision (Kafka vs. EventStoreDB vs. Pulsar) is captured in [ADR 0003](0003-use-kafka-as-event-transport.md).
- The "schema" decision (Avro vs. Protobuf vs. JSON Schema) is captured in [ADR 0004](0004-use-avro-with-schema-registry.md).
