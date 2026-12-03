---
issue: https://github.com/praxis-proxy/praxis/issues/1375
status: proposed
repos:
  - praxis
authors:
  - alexsnaps
graduation_criteria:
  - `ManagedService` trait shape (health / stop) agreed by stakeholders
  - `PipelineBuildContext` design agreed (unified replacement for `RegisteredFilterFactory` variants)
  - Service factory registration integrated into `ServerComposition`
  - Reload sequencing (service config change → filter chain rebuild) implemented and tested
  - Storage backend (ENH-099) uses `Service` lifecycle as its connectivity layer
  - Relation to ENH-1042 (background task runtime scope) documented
experimental_exempt: true
experimental_exempt_reason: "Core infrastructure — touches filter construction, pipeline build, server bootstrap, and ServerComposition"
related:
  - 01042
  - 00099
stakeholders:
  - aslakknutsen
  - shaneutt
  - leseb
  - rikatz
---

# Service Registry

## What?

Filters that need long-lived, shared resources — database
connection pools, HTTP client pools, external SDK handles —
have no supported way to hold them today. Owning the resource
directly inside the filter struct means a hot-reload destroys
and recreates it; using a global static means no lifecycle and
no operator visibility.

This proposal introduces a `ManagedService` trait for long-lived,
shared resources and a `ServiceRegistry` that manages their
lifecycle independently from any individual filter chain.

A service:

- Is declared by name in a top-level `services:` config section,
  constructed once at server start and not recreated on
  filter-chain hot-reload.
- Survives filter-chain hot-reload as long as it remains in
  the `services:` config section unchanged.
- Starts up inside `ServiceFactory::create`, which is async.
  The registry runs all `create` calls on a dedicated bootstrap
  runtime (private OS thread + `current_thread` Tokio runtime)
  it owns and keeps alive. A configurable deadline applies per
  service; timeout or error is fatal. Filters never see a service
  that has not finished starting.
- Can enter a `Degraded` state after startup — the natural
  encapsulation point for a circuit breaker or a partial backend
  failure.
- Is stopped when its config changes on reload (see reload
  semantics below) or when it is removed from the `services:`
  section and no active pipeline holds a handle to it.

The `ServiceRegistry` maps service names to live instances,
tracks which filter pipelines reference each, and drives the
start / stop lifecycle.

### Goals

- Provide a `ManagedService` trait with synchronous `health`
  (`Ready` / `Degraded`) and async `stop`, used exclusively by
  the registry. Filter code never interacts with `ManagedService`
  directly.
- Provide a `ServiceRegistry` fully initialized from the
  `services:` config section before any pipeline is built; expose
  `ServiceRegistry::get::<ConcreteType>(name)` as the only
  filter-facing API — synchronous, no factory, no async.
- Give storage backends (ENH-099) the startup, health, and GC
  lifecycle they need; this is one of the primary motivations.
- Let a filter hold a `ServiceHandle<T>` so a hot-reload that
  does not change the `services:` section does not destroy a
  running connection pool or reset a circuit-breaker state
  machine.
- Enable circuit-breaker logic to live inside a service
  implementation rather than inside a per-request filter, so
  the breaker accumulates history across requests and reloads.
- Give the admin surface enough information to report which
  services are running and whether they are `Ready` or `Degraded`.
- Extend `ServerComposition` and replace the accumulating
  `RegisteredFilterFactory` variants with a unified
  `PipelineBuildContext` that carries `FilterRegistry`,
  `ServiceRegistry`, and future build-time dependencies.

### Non-Goals

- Replacing filter-task-supervisor (ENH-1042). A service may
  use the dedicated background runtime internally; that is
  composition, not replacement.
- Replacing Pingora `BackgroundService` or `server.add_service`.
  Those are process-lifetime listeners and admin endpoints.
- Defining the storage backend API. ENH-099 owns that; this
  proposal owns the lifecycle layer beneath it.
- Shipping any concrete service implementation (connection pool,
  HTTP client, etc.). Core provides the infrastructure; extension
  crates provide implementations.
- Multi-tenant isolation or per-route service scoping.

## Why?

### Motivation

An `HttpFilter` that needs a database connection pool has two
bad options today:

**Own the pool inside the filter struct.** The pool is created
in `from_config`, lives inside the filter, and is dropped when
the pipeline is replaced on hot-reload. A config change that
touches one unrelated filter forces every other filter to
reconstruct — including destroying and recreating connection
pools. For a Redis-backed rate limiter or a Postgres-backed
session store that flush is expensive and visible to clients.

**Use a global static.** No lifecycle, no GC, no operator
visibility. The pool never stops even when the filter is
removed from every pipeline.

Neither option supports a startup phase. A filter that must
run a schema migration or warm a local cache before serving
traffic has nowhere to block pipeline readiness until that
work completes.

Neither option supports a shared circuit breaker. A filter that
wraps an unreliable external call must reinvent open/half-open/
closed state per filter instance, losing all accumulated history
on every reload.

Neither option gives the operator visibility into what external
connections the proxy is holding, or whether any of them are
impaired.

Storage backends are the canonical first consumer. ENH-099
explicitly deferred *"Backend connectivity fields aligned with
the shared service definition once it lands"*; this is that
definition. A Postgres-backed `SqlStore` that runs schema
migrations before the proxy accepts traffic, and surfaces a
`Degraded` signal when the database is unreachable, is exactly
the use case this proposal targets.

> [!NOTE]
> See Architecture Decision Record 8.

### User Stories

- As a filter author building a database-backed rate limiter,
  I want a shared connection pool that survives filter-chain
  hot-reload so that a config change does not flush open
  connections.
- As a filter author, I want to run schema migrations inside
  `ServiceFactory::create` and have the registry refuse to
  build pipelines until they complete, so the filter is never
  live against a stale schema.
- As a filter author, I want to encapsulate a circuit breaker
  inside my service so the breaker accumulates state across
  requests and reloads without each filter instance reinventing
  open/half-open/closed tracking.
- As an operator, I want the admin endpoint to report which
  services are running and whether they are `Ready` or
  `Degraded`, without needing to inspect filter-level metrics.
- As a platform engineer doing a hot reload, I want services
  that are no longer referenced by any pipeline to be stopped
  and their resources released without a process restart.

