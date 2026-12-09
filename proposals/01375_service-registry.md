---
issue: https://github.com/praxis-proxy/praxis/issues/1375
status: proposed
repos:
  - praxis
  - ai
  - extproc
authors:
  - alexsnaps
  - aslakknutsen
graduation_criteria:
  - Service lifecycle capability (health / stop) shape agreed by stakeholders
  - Startup/readiness/stop/config-change policy mechanics agreed by stakeholders
  - Design of the unified build context agreed (replaces `RegisteredFilterFactory` variants; server-scoped vs per-pipeline state split)
  - Service factory registration integrated into `ServerComposition`
  - Public registration methods (`register`, `register_with_class`, `register_chain_binding*`) preserved or deprecated with a migration path
  - Reload sequencing (service config change → filter chain rebuild) implemented and tested
  - Validation mode resolves service references without constructing services, and `--dump` redacts `services:`
  - Storage backend (00099) uses the service lifecycle as its connectivity layer
  - Relation to 01042 (pipeline-scoped filter task supervisor) documented
  - Additive default: a config with no `services:` section behaves exactly as today, proven by test
  - A test-only service in core exercises startup, reload, drain, and stop
  - Admin `/api/services` snapshot shape (generation-tagged, no lease) and health staleness agreed
experimental_exempt: true
experimental_exempt_reason: "Core infrastructure — touches filter construction, pipeline build, server bootstrap, and ServerComposition; additive by default (no services: config = no behavior change)"
related:
  - 01042
  - 00099
stakeholders:
  - shaneutt
  - leseb
  - rikatz
---

# Service Registry

## What?

Filters that need long-lived, shared resources — database
connection pools, HTTP client pools, external SDK handles —
can only own them privately or stash them in a global static.
Owning the resource directly inside the filter struct means a
hot-reload destroys and recreates it; a global static has no
lifecycle and no operator visibility. The existing shared
registries (`KvStoreRegistry`, `SessionStoreRegistry`,
`SlowStartRegistry`) cover specific subsystems but are not a
general service abstraction.

This proposal introduces a service abstraction for long-lived,
shared resources and a `ServiceRegistry` that manages their
lifecycle independently from any individual filter chain.

A service:

- Is declared by name in a top-level `services:` config section
  and constructed before any pipeline is built.
- Survives filter-chain hot-reload when its entry is unchanged, or
  when its factory says the change can be applied in place.
- Starts up through an async factory call on a dedicated runtime
  the registry owns and keeps alive. A configurable deadline
  applies per service. A startup error is fatal unless the
  service is unreferenced and its policy allows skipping it.
- Can enter a `Degraded` state after startup. Whether that state
  gates `/ready` is a per-service policy, so a drain-like service
  can be advisory while a hard dependency fails readiness.
- Is stopped when its config changes on reload or when it is
  removed from `services:`, once no live filter pipeline
  generation still references it.

The `ServiceRegistry` maps service names to live instances,
tracks which filter pipeline generations reference each, and
drives the start / stop lifecycle.

### Operational semantics

Core provides the mechanics; the service creator defines the
rules:

| Concern | Mechanism |
|---------|-----------|
| Startup failure | `startup` policy: `fatal` (default) or `skip_if_unreferenced`; a service may also start `Degraded` |
| Readiness | `readiness` policy: `gate` (`Degraded` fails `/ready`) or `advisory` |
| Config change | Factory classifies the change as `unchanged`, `in_place`, or `restart`; the default is `restart` |
| Stop | Factory gets a stop context with its `stop_deadline` and reports progress, so the registry can tell a slow drain from a hung stop |
| Validation | `--validate`/`--dump` resolve service names and types without constructing them; filters receive a reference that is bound at pipeline activation |
| Admin view | Read-only, generation-tagged snapshot; no service handle and no lease |
| Credentials | Supplied through the same indirection filters use today (`env_var`/file), never stored by the registry; `--dump` redaction must cover `services:` |

Reload is rejected when any filter references a service that is
not declared, including a service removed by that reload.

### Tenancy

A Gateway is owned by one tenant, so a registry-global service is
safe at the gateway boundary. Services that store per-user data
must scope that data themselves; the registry does not provide
tenant isolation and does not need to.

### Goals

- Provide a registry-internal lifecycle capability (synchronous
  `health`, asynchronous `stop`) that filter code cannot reach.
- Provide a `ServiceRegistry` initialized from the `services:`
  config section before any pipeline is built. Filters receive
  a typed `ServiceRef<T>`; the registry binds it to a concrete
  handle at pipeline activation — synchronous at use, no factory,
  no async in filter code.
- Give storage backends (00099) the startup, health, and shutdown
  lifecycle they need; this is one of the primary motivations.
- Let a filter hold a service reference that binds to the live
  handle at pipeline activation, so a hot-reload that does not
  change the `services:` section does not destroy a running
  connection pool or reset a circuit-breaker state machine.
- Keep `--validate`/`--dump` side-effect-free: resolving a
  service reference must not open a connection or run a
  migration.
- Include a test-only service in core that exercises the
  lifecycle end to end; production implementations live in
  extension crates.
- Enable circuit-breaker logic to live inside a service
  implementation rather than inside a per-request filter, so
  the breaker accumulates history across requests and reloads.
- Give the admin surface enough information to report which
  services are running and whether they are `Ready` or `Degraded`.
  The view is a generation-tagged snapshot; it holds no service
  handle and takes no lease.
- Reflect `Degraded` in `/ready` for services whose policy gates
  readiness, so a hard dependency fails readiness while a
  drain-like service does not.
- Extend `ServerComposition` and replace the accumulating
  `RegisteredFilterFactory` variants with a unified build context
  that carries `FilterRegistry`, `ServiceRegistry`, and future
  build-time dependencies, split into server-scoped and
  per-pipeline state.

### Non-Goals

- Replacing 01042 (pipeline-scoped filter task supervisor). A
  service has a registry-lifetime runtime, not a pipeline-scoped
  one; the two scopes are complementary and their interaction
  must be documented.
- Replacing Pingora `BackgroundService` or `server.add_service`.
  Those are process-lifetime listeners and admin endpoints.
- Defining the storage backend API. 00099 owns that; this
  proposal owns the lifecycle layer beneath it.
- Shipping production service implementations (connection pool,
  HTTP client, etc.). Core ships the infrastructure plus a
  test-only service; extension crates ship production
  implementations. Existing core registries (`KvStoreRegistry`,
  `SessionStoreRegistry`, `SlowStartRegistry`) migrate onto this
  lifecycle later.
- Tracking non-pipeline consumers (background jobs, other
  services) in this iteration; only filter pipelines hold
  lifecycle leases.
- Registry-level tenant isolation or per-route scoping. A
  service scopes its own per-user data; see Tenancy above.
- A global cap across services. Bounds are per service,
  mirroring cluster/listener `max_connections` validation.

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

Storage backends are the canonical first consumer. Issue
#1375 records that storage backends reserved alignment with
this abstraction. 00099 defines storage backend traits, a
scoped access model, and config-driven backend lifecycle; this
proposal supplies the generic lifecycle those backends can
share, so the two must converge on one model rather than two. A
Postgres-backed `SqlStore` that runs schema migrations before
the proxy accepts traffic, and surfaces a `Degraded` signal
when the database is unreachable, is exactly the use case this
proposal targets.

The scope models differ: 00099 scopes backend access to a
filter or chain, whereas this proposal's services are
gateway-global. That is sufficient because a Gateway is owned by
one tenant; services that store per-user data scope it
themselves. 00099's scoped façade sits above a service's
connection and lifecycle. That layering is a graduation
criterion, not an assumption.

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
- As a service author, I want to choose whether my service's
  startup failure is fatal and whether `Degraded` gates
  readiness, because a drain can tolerate it and a hard
  dependency cannot.
- As a service author, I want to say which config changes can be
  applied in place, so a cosmetic change does not restart my
  pool.
- As a service author doing a graceful drain, I want the
  registry to distinguish a slow-but-progressing stop from a hung
  one.
- As a platform engineer, I want `--validate` to check service
  references without connecting to production systems.

