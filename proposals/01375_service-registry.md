---
issue: https://github.com/praxis-proxy/praxis/issues/1375
status: proposed
repos:
  - praxis
  - ai
authors:
  - alexsnaps
  - aslakknutsen
graduation_criteria:
  - Service lifecycle capability (health / stop) shape agreed by stakeholders
  - Startup/readiness/stop/config-change policy mechanics agreed by stakeholders, including composed `/ready` gating
  - Provisioning contract (migration-only, namespace-keyed, idempotent, forward-only, backward-compatible) agreed
  - Handle-owned instance lease (`ServiceHandle` RAII lease), bounded static service-to-service DAG (`MAX_SERVICE_DEPTH`), and cleanup-scope semantics agreed
  - Single-`ArcSwap` `ServingSnapshot` (`ServiceGeneration` + listener pipelines + `ListenerMeta` + usage) publish agreed, replacing 00011's per-listener swap and backing `/api/pipelines` (00796)
  - Design of the unified build context agreed (replaces `RegisteredFilterFactory` variants; HTTP + TCP + `ExtensionContext` support; server-scoped vs per-pipeline state split)
  - Service factory registration, 00009 Async Pipeline Activation lifecycle mapping, and CLI `--validate`/`--dump` parity integrated into `ServerComposition`
  - Public registration methods (`register`, `register_with_class`, `register_chain_binding*`) preserved or deprecated with a migration path
  - Reload sequencing (resolve/plan → leaf-first topological prepare with cascading `Restart` → pipeline activate → snapshot publish → reverse-topological retire, plus `referenced_files` watch) implemented and tested
  - Validation mode resolves service references without provisioning or constructing services, and `--dump` enforces required fail-closed `ServiceFactory::redact_config` while preserving effective config round-tripping
  - Per-process overlap counters (retiring-only `draining_instances` vs `abandoned_instances`) and global connection budget documented
  - Heartbeat probe freshness vs state-driven health for gate readiness agreed
  - Storage backend (00099) and `praxis-ai` converge onto `ServerComposition` + `ServiceRegistry` (retiring `ai/server`'s forked store provisioner)
  - Relation to 01042 (pipeline-scoped filter task supervisor) documented
  - Additive default: a config with no `services:` section behaves exactly as today, proven by test
  - A test-only service in core exercises startup, reload, drain, and stop
  - Admin `/api/services` mount/exposure policy (`admin.address` only), snapshot shape (generation-tagged, no lease), and health staleness agreed
experimental_exempt: true
experimental_exempt_reason: "Core infrastructure — touches filter construction, pipeline build, server bootstrap, and ServerComposition; additive by default (no services: config = no behavior change)"
related:
  - "00009"
  - "00011"
  - "00099"
  - "00796"
  - "01042"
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

- Is declared by name in a top-level `services:` config section.
  Filters and pipeline extensions own their own config fields and
  request services by name through the build context, and a service
  may statically declare dependencies on other services (forming a
  bounded DAG). Only transitively referenced services are
  constructed, in leaf-first topological order; services whose
  factory declares a startup migration are provisioned for each
  referenced backend namespace at process startup before `create`
  runs.
- Survives filter-chain hot-reload when its factory-owned config and
  its service dependencies are unchanged (core-owned `policy`
  updates apply without restarting the instance); a changed factory
  config or a restarted dependency restarts the instance.
- Runs its async lifecycle (`startup_migration`, `create`, probes,
  retire) on the host's shared serving runtime when available, or on a
  dedicated registry-owned runtime otherwise. A configurable
  deadline applies per service. A referenced service that fails to
  provision or construct is fatal at startup and rejects a reload.
- Can enter a `Degraded` state at or after startup. Whether that
  state gates `/ready` (composed alongside cluster health) is a
  per-service policy, so a drain-like service can be advisory while
  a hard dependency fails readiness.
- Is stopped when its factory config (or a dependency) changes on
  reload or when no pipeline, task, or dependent service references
  it, once every instance lease drops (draining dependents before
  their dependencies).

The `ServiceRegistry` maps service names to live instances,
validates the service dependency DAG, tracks instance leases across
pipelines, tasks, and dependent services, and drives the provision /
construct / stop lifecycle.

### Operational semantics

Core provides the mechanics; the service creator defines the
rules:

| Concern | Mechanism |
|---------|-----------|
| Provisioning | Factories opt into `startup_migration(&Config)` returning `(NamespaceKey, BoxFuture)`; transitively referenced migration-bearing namespaces are provisioned leaf-first at startup (idempotent, forward-only, backward-compatible). Instances returning `None` need no startup provisioning and may be added or re-pointed on reload |
| Dependencies | Static acyclic DAG (`MAX_SERVICE_DEPTH = 4`) declared in `validate_config` via `ServiceDeps`; cycles and depth violations fail validation; `ServiceCtx::service::<B>` hands `create` a leased `ServiceHandle<B>` |
| Startup failure | Unreferenced services are not dialed at startup; a transitively referenced service that fails to provision or construct is fatal (or may start `Degraded` on lazy connect when no startup migration is required) |
| Readiness | `readiness` policy: `gate` (`Degraded` or stale heartbeat fails `/ready`, composed with cluster health) or `advisory` |
| Config change | Core updates `policy` without restarting; changing `type` or restarting a dependency forces `restart`; otherwise factory classifies typed `(old, new)` config as `unchanged` or `restart` |
| Stop | Factory gets a stop context with its `stop_deadline` (bounded by the remaining process shutdown budget on exit) and reports progress, so the registry can tell a slow drain from a hung stop |
| Validation | `--validate`/`--dump` run through `ServerComposition` to resolve service names, types, and typed configs without provisioning or constructing them; references bind at pipeline activation |
| Admin view | Read-only `GET`/`HEAD` `/api/services` on `admin.address` (loopback by default unless `insecure_options.allow_public_admin: true`, DNS-rebinding `421` `Host` guard, absent on `admin.metrics_address`); generation-tagged snapshot with no service handle and no lease |
| Credentials | Supplied through `env_var`/file indirection (`referenced_files` watched on reload), never stored by core; `--dump` runs `ErasedFactory::redact_erased` (`ServiceFactory::redact_config`) on the parsed config followed by structure-preserving sensitive-leaf redaction |
| Overlap | `max_overlapping_instances >= 1` (default 2): restarting a live instance at `max == 1` returns non-retryable `RestartRequired`; otherwise `live + draining_instances >= max_overlapping_instances` returns transient `OverlapLimit` (retried on drain), while `abandoned_instances >= max_abandoned_instances` (default 1) returns `RestartRequired` |

Reload is rejected when any filter or pipeline extension references
a service that is not declared, or when a retained (removed-from-YAML)
listener holds a service that is removed or restarted by that reload.

### Tenancy

A Gateway is owned by one tenant, so a registry-global service is
safe at the gateway boundary. Services that store per-user data
must scope that data themselves; the registry does not provide
tenant isolation and does not need to.

### Goals

- Provide a registry-internal lifecycle capability (synchronous
  `health`, asynchronous `stop`) that filter code cannot reach.
- Provide a `ServiceRegistry` initialized from the `services:`
  config section. Filters and `ServerComposition` pipeline
  extensions receive a typed `ServiceRef<T>` during pipeline
  resolution; activation binds it to a concrete handle — synchronous
  at use, no factory, no async in filter code.
- Separate startup schema provisioning from runtime construction,
  keyed by backend namespace, so a config reload never runs a
  migration while migration-free services remain dynamically
  reloadable.
- Lease service instances automatically through `ServiceHandle<T>`
  ownership, so any pipeline (including nested pipelines),
  supervised task, or dependent service holding a `ServiceRef<T>` or
  `ServiceHandle<T>` keeps the backing instance alive across
  generations and drains in reverse dependency order.
- Support bounded static service-to-service DAGs (`MAX_SERVICE_DEPTH
  = 4`) so higher-level services (stores, metering sinks, flag
  caches) can share foundational connection pools or token providers
  without duplicating connections.
- Give storage backends (00099) the startup, health, background
  reaper (`ServiceCtx::spawn`), and shutdown lifecycle they need so
  `praxis-ai` can retire its forked server provisioner; this is one
  of the primary motivations.
- Let a filter hold a service reference that binds to the live
  handle at pipeline activation, so a hot-reload that does not
  change a service's factory config (including one that updates
  service `policy`) does not destroy a running connection pool or
  reset a circuit-breaker state machine.
- Keep `--validate`/`--dump` side-effect-free: resolving a
  service reference must not open a connection or run a
  migration, and `--dump` preserves redacted effective config.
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
- Compose `Degraded` and stale-heartbeat status into `/ready`
  alongside cluster health for services whose policy is
  `readiness: gate`, so a hard dependency fails readiness while an
  `advisory` service does not.
- Extend `ServerComposition` and replace the accumulating
  `RegisteredFilterFactory` variants with a unified build context
  (covering HTTP filters, TCP filters, and pipeline extensions)
  that carries `FilterRegistry`, `ServiceBuildView`, and future
  build-time dependencies, split into server-scoped and
  per-pipeline state.

### Non-Goals

- Replacing 01042 (pipeline-scoped filter task supervisor). A
  service owns backend-scoped background loops (probes, TTL
  reapers) via `ServiceCtx::spawn`, whereas 01042 supervises
  pipeline-lifetime filter tasks; the two scopes are complementary
  and their interaction is defined below.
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
- Dynamic (runtime-discovered) or cyclic service-to-service
  dependencies, or external consumers outside pipelines and
  services; service-to-service dependencies must be declared
  statically in `validate_config` (acyclic, bounded depth).
- Registry-level tenant isolation or per-route scoping. A
  service scopes its own per-user data; see Tenancy above.
- A cluster-wide connection cap. The overlap bound is per process;
  global capacity is an external limiter concern.
- Overhauling filter-config redaction across core. `--dump` requires
  each `ServiceFactory` to implement typed `redact_config` (backed by
  a structure-preserving sensitive-leaf pass covering `credentials`
  subtrees); broader filter redaction remains a separate cross-core
  concern.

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
- As a filter author, I want to run schema migrations during
  startup provisioning, before any pipeline is built, so the
  filter is never live against a stale schema and a config
  reload never migrates.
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
- As a service author, I want to choose whether `Degraded` gates
  readiness, because a drain can tolerate it and a hard
  dependency cannot.
- As a platform engineer, I want a reload that adds an
  unprovisioned migration-bearing service to fail with
  restart-required rather than run schema DDL on reload, while
  allowing migration-free services (pools, HTTP clients, caches) to
  be added dynamically on reload.
- As a service author, I want a long-running request on an older
  generation to keep my pool alive until it completes.
- As a service author doing a graceful drain, I want the
  registry to distinguish a slow-but-progressing stop from a hung
  one.
- As a platform engineer, I want `--validate` to check service
  references without connecting to production systems.

## How?

> **Note:** this is a design sketch, not a final specification.
> Type names and signatures are illustrative and can change during
> implementation.

### Experimental Phase

`experimental_exempt` is set in the frontmatter: this touches filter
construction, pipeline build, server bootstrap, and
`ServerComposition`, which cannot be prototyped in the experimental
repo without forking core.

Containment is additive rather than a build flag. A configuration
with no `services:` section creates no registry and behaves exactly
as today. Core ships only a test-only service; production
implementations live in extension crates.

### Requirements

- Namespace-keyed startup provisioning for migration-bearing
  services: schema DDL never runs on a config reload, while
  migration-free services can be added or re-pointed on reload.
- Filters, pipeline extensions, and services own their service
  config fields; service-to-service dependencies form a statically
  validated DAG (`MAX_SERVICE_DEPTH = 4`), and only transitively
  referenced services are provisioned or constructed (leaf-first).
- A typed reference (`ServiceRef<T>`) bound at pipeline activation
  and never bound in validation mode, plus scoped
  `ServiceCtx::service::<B>` access for declared service
  dependencies during `create`.
- Handle-owned instance leases: `ServiceHandle<T>` owns a
  `ServiceLease`, so a service stops only after every referencing
  pipeline (including nested pipelines), task, and dependent service
  finishes (`on_stop` drops the live payload immediately so upstream
  dependency leases release in reverse topological order).
- A cleanup scope (`ServiceCtx::spawn`) so probes and backend-scoped
  maintenance loops (such as TTL reapers) cannot outlive rollback or
  retirement.
- A process-shutdown path sharing one monotonic
  `shutdown_timeout_secs` wall-clock budget across listener drain and
  service retirement.
- One single `ArcSwap<ServingSnapshot>` in `praxis-server` publishing
  `ServiceGeneration`, listener pipelines, and usage atomically,
  retiring replaced instances after the swap.
- Service-defined readiness composed into `/ready` alongside cluster
  health, and strongly-typed `ServiceFactory::Config` change
  classification decoupled from core-owned `policy` updates.
- Separate per-service retiring-only `draining_instances` and
  `abandoned_instances` counters plus a documented global connection
  budget.
- Explicit distinction between state-driven health (always fresh) and
  heartbeat-backed periodic probes (`health_max_age`).
- A generation-tagged admin snapshot with no handle or lease, and
  fail-closed `--dump` redaction via required
  `ServiceFactory::redact_config` that preserves round-tripping.
- Service `referenced_files` watched alongside filter documents so
  credential/cert file rotations trigger reloads.
- Existing public filter registration methods keep working; the
  unified build context supports HTTP filters, TCP filters, and
  `ServerComposition` pipeline extensions, with composition-aware
  `--validate` and `--dump` entry points.
- A test-only service in core exercises the lifecycle end to end.

### Design

#### Two-phase references

Filters and pipeline extensions hold a `ServiceRef<T>`, not a live
handle. Construction records the reference against a validation view;
activation binds it after services are prepared and before the
snapshot is published.

```rust
#[derive(Clone)]
pub struct ServiceRef<T: Send + Sync + 'static> {
    name: Arc<str>,
    slot: Arc<OnceLock<ServiceHandle<T>>>,
}

impl<T: Send + Sync + 'static> ServiceRef<T> {
    pub fn name(&self) -> &str;
    /// Request, connection, or task access after activation.
    pub fn get(&self) -> Result<&ServiceHandle<T>, ServiceNotActive>;
    pub fn health(&self) -> Result<ServiceHealth, ServiceNotActive>;
    pub fn snapshot(&self) -> Result<HealthSnapshot, ServiceNotActive>;
    pub(crate) fn erased(&self) -> ErasedRef;
}
```

`ServiceHandle<T>` is the activated handle: an `Arc<T>`, a cached
non-blocking health probe, and an RAII `ServiceLease` keeping the
underlying instance alive for as long as the handle (or any
`ServiceRef<T>` holding it) exists. Cloning `ServiceHandle<T>`
acquires an independent lease; dropping it releases one. It
implements `Deref<Target = T>` for domain methods and exposes no
lifecycle control.

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum HealthFreshness {
    /// In-process state-driven health; `health_max_age` never expires it.
    StateDriven,
    /// Periodic heartbeat sample recorded at this instant.
    Observed(Instant),
    /// Heartbeat-backed service whose probe loop has not recorded an initial sample yet.
    NeverObserved,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct HealthSnapshot {
    pub state: ServiceHealth,
    pub freshness: HealthFreshness,
}

impl HealthSnapshot {
    pub fn is_stale(&self, now: Instant, max_age: Duration) -> bool {
        match self.freshness {
            HealthFreshness::StateDriven => false,
            HealthFreshness::Observed(at) => now.saturating_duration_since(at) > max_age,
            HealthFreshness::NeverObserved => true,
        }
    }
}

#[derive(Clone)]
pub struct ServiceHandle<T: Send + Sync + 'static> {
    inner: Arc<T>,
    probe: Arc<dyn Fn() -> HealthSnapshot + Send + Sync>,
    _lease: ServiceLease,
}

impl<T: Send + Sync + 'static> ServiceHandle<T> {
    pub fn snapshot(&self) -> HealthSnapshot;
    pub fn health(&self) -> ServiceHealth { self.snapshot().state }
}
```

Contract: filters and extension factories call `get()` from request,
connection, task, or `prepare` hooks, never during config
construction. That is what lets `--validate` and the pre-prepare plan
pass build pipelines without live services.

#### Lifecycle capability and cleanup

Lifecycle is a registry-owned capability, not a trait on the domain
type. Factories return a `Service<T>` that bundles the instance, its
health model, and the stop closure; filters never receive it.

```rust
enum HealthModel<T> {
    /// Always-fresh in-process state (default `Ready`, circuit
    /// breaker, SQLite/in-memory store); maps to `HealthFreshness::StateDriven`.
    StateDriven(Arc<dyn Fn(&T) -> ServiceHealth + Send + Sync>),
    /// Updated by a periodic `ServiceCtx::spawn` loop; `None` maps to
    /// `Degraded(BackendUnreachable)` + `HealthFreshness::NeverObserved`
    /// (stale) so neither `snapshot()` nor `health()` can fail open.
    Heartbeat(Arc<dyn Fn(&T) -> Option<(ServiceHealth, Instant)> + Send + Sync>),
}

pub struct Service<T: Send + Sync + 'static> {
    inner: Arc<T>,
    health: HealthModel<T>,
    stop: Option<Box<dyn FnOnce(Arc<T>, StopContext) -> BoxFuture<'static, Result<(), StopError>> + Send + Sync>>,
}

impl<T: Send + Sync + 'static> Service<T> {
    /// Default health is state-driven Ready; default stop returns
    /// Ok(()) immediately.
    pub fn new(inner: Arc<T>) -> Self;
    /// State-driven health read cheaply from `&T` with no I/O;
    /// exempt from `health_max_age` so idle pods stay ready.
    pub fn with_state_health<F>(self, probe: F) -> Self
    where F: Fn(&T) -> ServiceHealth + Send + Sync + 'static;
    /// Heartbeat-backed probe updated by a `ServiceCtx::spawn` task;
    /// missing or older than `health_max_age` fails gate readiness.
    pub fn with_heartbeat_health<F>(self, probe: F) -> Self
    where F: Fn(&T) -> Option<(ServiceHealth, Instant)> + Send + Sync + 'static;
    pub fn on_stop<F>(self, stop: F) -> Self
    where F: FnOnce(Arc<T>, StopContext) -> BoxFuture<'static, Result<(), StopError>> + Send + Sync + 'static;
    pub(crate) fn erase(self) -> ErasedService;
}
```

The registry creates a cleanup scope per instance before `create`,
carrying only the service handles that instance statically declared
in `validate_config`:

```rust
#[derive(Clone)]
pub struct ServiceCtx { /* cancellation + task tracker + runtime + declared deps */ }

impl ServiceCtx {
    /// Resolve a dependency declared via `ServiceDeps::require::<B>`
    /// in `validate_config`. Returns `Err(ServiceError::UndeclaredDependency { .. })`
    /// if `name` was not declared, keeping `--validate` and `create`
    /// strictly consistent.
    pub fn service<B: Send + Sync + 'static>(&self, name: &str)
        -> Result<ServiceHandle<B>, ServiceError>;

    /// Start a service-scoped background task (reachability probe,
    /// TTL reaper, connection upkeep) tracked for this instance.
    pub fn spawn<F>(&self, f: F) -> JoinHandle<F::Output>
    where
        F: Future + Send + 'static,
        F::Output: Send + 'static;
    pub fn is_cancelled(&self) -> bool;
    pub async fn cancelled(&self);
}
```

`CleanupScope` owns a `CancellationToken` and a `TaskTracker`.
Backend-scoped maintenance work — such as a storage backend's TTL
reaper (one per backend instance, rather than one per listener
pipeline) — runs through `ServiceCtx::spawn`. Rollback and retirement
run `cancel → drain → stop` inside the instance's single
`stop_deadline` window (extended once on `StopContext::progress()`
within `stop_progress_grace`, and clamped to `shutdown_deadline` on
exit); a spawned task that ignores cancellation and hangs in `drain`
times out as `StopOutcome::TimedOut` and moves into
`abandoned_instances` just like a hung `on_stop`. A factory that calls
`tokio::spawn` directly violates the contract; its task is not
tracked.

A domain type may have an inherent `close()` or `shutdown()` method,
but the registry's stop callback is not reachable through
`ServiceHandle`. Filters cannot invoke the registry's stop callback.
A service can reserve shutdown for the registry by exposing a domain
type whose public API gives filters no way to close the underlying
instance.

`StopContext` carries the deadline and a progress sink; `on_stop`
returns `Result<(), StopError>` carrying a fixed `ServiceReason` (so
driver errors containing credentials never leak into metrics or
admin), and the registry's timeout wrapper maps completion into
`StopOutcome`:

```rust
impl StopContext {
    pub fn progress(&self, step: impl Into<Cow<'static, str>>);
    pub fn remaining(&self) -> Duration;
    pub fn cancelled(&self) -> bool;
}

pub struct StopError {
    reason: ServiceReason,
}

impl StopError {
    pub fn new(reason: ServiceReason) -> Self { Self { reason } }
    pub fn reason(&self) -> ServiceReason { self.reason }
}

#[non_exhaustive]
pub enum StopOutcome {
    Stopped,
    Failed(ServiceReason),
    TimedOut { progressed: bool },
    Cancelled,
}
```

Progress is any `progress()` call; the registry records the last one.
A stop that reports progress within `stop_progress_grace` is treated
as still draining and is extended once (by up to another
`stop_deadline` on reload, and clamped to the remaining wall-clock
`shutdown_timeout_secs` budget on process exit). When `on_stop`
returns `Err(err)`, the registry records `StopOutcome::Failed(err.reason())`
in the `stopped-by-outcome` metric, logs a secret-free warning,
clears `LivePayload` (releasing upstream `ServiceHandle<B>` leases),
and decrements `draining_instances` without incrementing
`abandoned_instances` (the future terminated rather than hanging). A
stop with no progress in its window is treated as hung, abandoned,
and moved from `draining_instances` into `abandoned_instances`. A
hung service never wedges process exit.

#### Provisioning and construction

Schema migrations are a binary-version concern, not a config-change
concern. Each factory declares a typed `Config` (deserialized once by
the blanket `ErasedFactory` layer after core strips `type` and
`policy`), and factories that own persistent schemas opt into startup
provisioning keyed by physical backend namespace.

```rust
/// Maximum directed path length in the service-to-service DAG,
/// bounding sequential drain latency under `shutdown_timeout_secs`.
pub const MAX_SERVICE_DEPTH: usize = 4;

/// Collector passed to `validate_config` so a service statically
/// declares any other services it depends on.
pub struct ServiceDeps<'a> { /* records (name, TypeId) edges */ }

impl<'a> ServiceDeps<'a> {
    pub fn require<B: Send + Sync + 'static>(&mut self, name: &str)
        -> Result<(), ServiceError>;
}

/// Non-empty physical backend identity (e.g. `host:port/db`);
/// `NamespaceKey::new` rejects empty or whitespace-only strings.
#[derive(Clone, Debug, Eq, Hash, Ord, PartialEq, PartialOrd)]
pub struct NamespaceKey(String);

impl NamespaceKey {
    pub fn new(key: impl Into<String>) -> Result<Self, ServiceError>;
}

/// Bundles a non-empty `NamespaceKey` with the startup migration
/// future so a factory cannot opt into migrations without supplying a
/// per-backend key (or vice versa).
pub struct StartupMigration<'a> {
    pub namespace: NamespaceKey,
    pub run: BoxFuture<'a, Result<(), ServiceError>>,
}

pub trait ServiceFactory: Send + Sync + 'static {
    type Service: Send + Sync + 'static;
    type Config: DeserializeOwned + Serialize + Send + Sync + 'static;

    /// Startup-only schema migration for persistent backends,
    /// returning `Ok(None)` (default) when this instance needs no
    /// migration (e.g. HTTP pools, caches, or `sqlite::memory:`).
    /// Idempotent, forward-only, and backward-compatible; `validate`
    /// checks the `NamespaceKey` offline without polling `run`.
    fn startup_migration<'a>(
        &'a self,
        _cfg: &'a Self::Config,
    ) -> Result<Option<StartupMigration<'a>>, ServiceError> {
        Ok(None)
    }

    /// Construct the runtime instance. Never migrates; may verify
    /// the schema is compatible and fail if it is not.
    fn create<'a>(&'a self, cfg: &'a Self::Config, ctx: &'a ServiceCtx)
        -> impl Future<Output = Result<Service<Self::Service>, ServiceError>> + Send + 'a;

    /// Cross-field bounds and static service-to-service dependencies
    /// (`deps.require::<B>(name)`). Side-effect-free: no connection,
    /// no migration.
    fn validate_config(
        &self,
        _cfg: &Self::Config,
        _deps: &mut ServiceDeps<'_>,
    ) -> Result<(), ServiceError> {
        Ok(())
    }

    /// Required, fail-closed redaction for `--dump`. Returning
    /// `Self::Config` guarantees at compile time that redacted output
    /// still round-trips through `Config::from_yaml`.
    fn redact_config(&self, cfg: &Self::Config) -> Self::Config;

    /// External files (secret files, client certs, CA bundles) read
    /// by this service; watched and hashed by the reload watcher.
    fn referenced_files(&self, _cfg: &Self::Config) -> Vec<PathBuf> { Vec::new() }

    fn policy_defaults(&self) -> ServicePolicy { ServicePolicy::default() }

    /// Compare committed and candidate typed configs for the same
    /// factory.
    fn classify_change(&self, old: &Self::Config, new: &Self::Config) -> ConfigChange;
}

pub enum ConfigChange { Unchanged, Restart }

#[non_exhaustive]
pub enum ServiceError {
    Config(String),
    UnknownService { name: String },
    TypeMismatch { name: String, expected: &'static str, actual: &'static str },
    UndeclaredDependency { name: String },
    DependencyCycle { path: Vec<String> },
    DependencyDepthExceeded { depth: usize, max: usize },
    StartupFailed { name: String, reason: ServiceReason },
    OverlapLimit { name: String, max: usize },
    RestartRequired { reason: String },
    Cancelled,
}
```

- **Dependency DAG:** `ServiceRegistry::validate` checks every
  `deps.require::<B>(name)` against declared `(name, TypeId)`,
  allows shared diamond dependencies (`A → C` and `B → C`), rejects
  cycles with the full cycle path (`a -> b -> a`), and rejects
  directed paths longer than `MAX_SERVICE_DEPTH` (`4`).
- **Startup:** the server resolves pipelines against
  `ValidatedServices` to collect direct pipeline references, then
  expands the transitive dependency closure in **leaf-first
  topological order**. Unreferenced services are neither provisioned
  nor constructed (preventing a transient blip on an unused
  declaration from poisoning pod state). For transitively referenced
  services where `startup_migration(&cfg)?` returns `Some`, `run`
  executes once per distinct `(factory_id, NamespaceKey)` under
  `startup_deadline` before `create`.
- **Failure policy:** a transitively referenced service that fails
  migration or `create` is fatal at startup and rejects a reload.
  Services returning `Ok(None)` from `startup_migration` may
  lazy-connect and start `Degraded` when their backend is temporarily
  unreachable.
- **Multi-instance:** every process start is a startup. Migration `run`
  is serialized by a service-defined lock (e.g. a database advisory
  lock) and is idempotent, forward-only, and backward-compatible, so
  old instances keep serving. A schema newer than the binary expects
  refuses startup.
- **Reload:** never runs `startup_migration` futures. Walking the
  transitive `referenced` DAG **leaves-first**, core forces `Restart`
  if `old.factory_id != new_factory.factory_id()` **or** any direct
  service dependency is in `restarted`; otherwise
  `classify_change(&old_cfg, &new_cfg)` runs. Editing `policy` alone
  returns `Unchanged` and publishes the new `ServicePolicy` without
  restarting the pool or its dependents. Instances whose
  `startup_migration(&cfg)?` is `None` may be newly added or
  re-pointed on reload; instances returning `Some` require their
  `(factory_id, NamespaceKey)` to have been provisioned at startup
  (`ServiceError::RestartRequired` otherwise).
- **Credentials:** rotation is service-defined. `referenced_files`
  feeds the config watcher's `PathFilter` and `composite_hash`
  (refreshed across reloads), so rotating a mounted secret or mTLS
  file triggers a reload even when `praxis.yaml` is unchanged;
  `classify_change` stats or hashes the credential source and returns
  `Restart`.

#### Policy

Core provides the mechanics; the service creator defines defaults via
`policy_defaults()`, and the operator can override them per instance.

```rust
pub struct ServicePolicy {
    pub readiness: ReadinessImpact,          // Gate | Advisory
    pub startup_deadline: Duration,          // default 30s
    pub stop_deadline: Duration,             // default 10s
    pub stop_progress_grace: Duration,       // default 5s
    pub health_max_age: Duration,            // default 30s
    pub max_overlapping_instances: usize,    // default 2 (min 1)
    pub max_abandoned_instances: usize,      // default 1
}
```

- A migration-free service may start `Degraded` by returning an
  instance whose health is `Degraded` (lazy connect, backend down).
- `readiness: gate`: a `Degraded` state or a heartbeat probe older
  than `health_max_age` fails `/ready` (composed alongside cluster
  readiness).
- `readiness: advisory`: visible in admin and metrics only; never
  fails `/ready`.
- Overlap accounting uses two retiring-state counters per service name
  (both `0` at healthy steady state):
  - `draining_instances`: **retiring-only** instances (replaced or
    removed by an earlier reload and still waiting on leases or within
    their stop window). `ServiceRegistry::validate` requires
    `max_overlapping_instances >= 1` (`0` is a config error). Let
    `live = usize::from(is_currently_live)` (`1` on `Restart` of a
    committed service, `0` when newly or re-referenced). Because
    replacing a live service requires `1` live + `1` candidate
    coexisting across the `ServingSnapshot` swap, `live == 1 &&
    max_overlapping_instances == 1` fails immediately with
    non-retryable `ServiceError::RestartRequired` (single-instance /
    exclusive-lock services still support `Unchanged` reloads, never
    looping watcher retries); otherwise `live + draining_instances >=
    max_overlapping_instances` (reachable only when
    `draining_instances >= 1`, including re-referencing a removed
    service that is still draining) fails with transient
    `ServiceError::OverlapLimit` (retried by the watcher).
  - `abandoned_instances`: retired instances whose `stop` hung and
    was abandoned, capped by `max_abandoned_instances`. Reaching
    `abandoned_instances >= max_abandoned_instances` rejects the
    reload with `ServiceError::RestartRequired` rather than leaking
    unbounded pools or looping transient retries forever.

#### Object-safe factories

`ServiceFactory` has associated `Service` and `Config` types, so it
cannot be stored as a trait object directly. `ErasedFactory` plus a
blanket impl parses `F::Config` once at the boundary into `Box<dyn Any
+ Send + Sync>` and boxes async methods with `BoxFuture` (matching
`on_stop`) so `Box<dyn ErasedFactory>` is `dyn`-compatible and
`Send`-bounded.

```rust
pub(crate) type ErasedConfig = Box<dyn Any + Send + Sync>;

pub(crate) trait ErasedFactory: Send + Sync + 'static {
    fn parse_and_validate_erased(&self, raw: &Value, deps: &mut ServiceDeps<'_>)
        -> Result<ErasedConfig, ServiceError>;
    fn startup_migration_erased<'a>(
        &'a self,
        cfg: &'a dyn Any,
    ) -> Result<Option<StartupMigration<'a>>, ServiceError>;
    fn create_erased<'a>(&'a self, cfg: &'a dyn Any, ctx: &'a ServiceCtx)
        -> BoxFuture<'a, Result<ErasedService, ServiceError>>;
    fn redact_erased(&self, cfg: &dyn Any) -> Result<Value, ServiceError>;
    fn referenced_files_erased(&self, cfg: &dyn Any) -> Vec<PathBuf>;
    fn policy_defaults_erased(&self) -> ServicePolicy;
    fn classify_erased(&self, old: &dyn Any, new: &dyn Any) -> ConfigChange;
    fn type_name(&self) -> &'static str;
    fn factory_id(&self) -> &'static str;
}

pub struct ServiceFactoryRegistry {
    factories: HashMap<&'static str, Box<dyn ErasedFactory>>,
}
```

```rust
struct LivePayload {
    any: Arc<dyn Any + Send + Sync>, // downcast when binding a handle
    probe: Arc<dyn Fn() -> HealthSnapshot + Send + Sync>,
    stop: Option<Box<dyn FnOnce(StopContext) -> BoxFuture<'static, Result<(), StopError>> + Send + Sync>>,
}

pub(crate) struct ErasedService {
    payload: Mutex<Option<LivePayload>>, // cleared when `stop` completes
    type_id: TypeId,
    type_name: &'static str,
    factory_id: &'static str,
    factory_config: ErasedConfig, // parsed F::Config; never rendered raw
    dependencies: BTreeSet<String>,
    cleanup: CleanupScope,
    leases: LeaseTracker,
}
```

`erase` captures `Arc<T>` inside `LivePayload`. When `on_stop`
completes, clearing `payload` drops `Arc<T>` (and therefore any
`ServiceHandle<B>` leases `T` held on upstream services) immediately,
waking `B.wait_drained()` without waiting for `Arc<ErasedService>`
metadata references to drop. `ServicePolicy` lives on `ServiceEntry`
so policy-only updates do not recreate `ErasedService`.

#### Service runtime

`ServiceRuntime` runs async service work (`provision_startup`, `create`,
`ServiceCtx::spawn` probes/reapers, and retire tasks) under a task
tracker:

- **Shared serving runtime (`RuntimeMode::Shared(Handle)`):** used
  when the host owns a single multi-thread Tokio runtime (such as
  `HyperRuntime` or an embedder-supplied `Handle`), keeping
  reactor-bound pools (`sqlx::PgPool`) and multiplexed I/O driver
  tasks on the same reactor as request workers.
- **Dedicated runtime (`RuntimeMode::Owned`):** used on backends
  whose worker runtimes are per-thread or unavailable before
  bootstrap (`Pingora`, especially `work_stealing: false`). Owns one
  OS thread driving a multi-thread Tokio runtime sized by
  `services.runtime_threads` (default 2).

`prepare()` is async and runtime-agnostic: when on `Owned`, it spawns
work on the service runtime and awaits the join handle on the
caller's runtime; CLI startup uses `block_on(prepare(...))` and
reload awaits `prepare(...)` directly, with no `blocking_recv` and no
nested `block_on`.

#### Instances, leases, and retirement

A service instance is the unit of lifetime. Every activated
`ServiceHandle<T>` owns a `ServiceLease`; the instance stops when the
lease count reaches zero after retirement. State transitions use a
`tokio::sync::watch` channel so drain waiting is level-triggered
(immune to `Notify::notify_waiters` lost-wakeup races) and retired
instances at zero leases cannot be resurrected:

```rust
#[derive(Clone, Copy)]
struct LeaseState {
    count: usize,
    retired: bool,
}

pub(crate) struct LeaseTracker {
    tx: watch::Sender<LeaseState>,
}

pub(crate) struct ServiceLease {
    instance: Arc<ErasedService>,
}

impl LeaseTracker {
    pub(crate) fn try_acquire(instance: &Arc<ErasedService>) -> Option<ServiceLease> {
        let mut acquired = false;
        instance.leases.tx.send_if_modified(|s| {
            if s.retired && s.count == 0 {
                return false;
            }
            s.count += 1;
            acquired = true;
            true
        });
        acquired.then(|| ServiceLease { instance: Arc::clone(instance) })
    }

    pub(crate) fn retire(&self) {
        self.tx.send_if_modified(|s| {
            if s.retired {
                return false;
            }
            s.retired = true;
            true
        });
    }

    pub(crate) async fn wait_drained(&self) {
        let mut rx = self.tx.subscribe();
        let _ = rx.wait_for(|s| s.retired && s.count == 0).await;
    }
}

impl Clone for ServiceLease {
    fn clone(&self) -> Self {
        // Safe: `self` already holds `count >= 1`, so `!(retired && count == 0)`.
        self.instance.leases.tx.send_if_modified(|s| {
            s.count += 1;
            true
        });
        Self { instance: Arc::clone(&self.instance) }
    }
}

impl Drop for ServiceLease {
    fn drop(&mut self) {
        self.instance.leases.tx.send_if_modified(|s| {
            s.count = s.count.saturating_sub(1);
            true
        });
    }
}
```

Because `ServiceHandle<T>` itself carries `_lease: ServiceLease` —
and neither `ServiceGeneration`, `/ready`, nor `/api/services` ever
holds a `ServiceRef<T>` or `ServiceHandle<T>` — lease tracking
requires **no extra field on `FilterPipeline`**, **no
`visit_nested_pipelines` propagation**, and **no manual
`ServiceRef::lease()` call**:

- **Top-level and nested pipelines:** every filter or
  `PipelineExtension` (across top-level chains, branch chains,
  `IterativeRequestRouter` step pipelines, and
  `ChainBindingContext::bind_chain` outbound chains) owns its
  `ServiceRef<T>` (`Arc<OnceLock<ServiceHandle<T>>>`). HTTP
  (`PingoraRequestCtx`, `Flight`, `StreamingTerminalResponse`) and TCP
  (`PingoraTcpProxy`) pin `Arc<FilterPipeline>` for the full
  request/connection lifetime, so `_lease` drops only after the last
  in-flight request, stream, or connection releases that pipeline.
- **`01042` pipeline-supervised tasks:** any task that clones a
  `ServiceRef<T>` or `ServiceHandle<T>` automatically holds that
  `ServiceLease` for the task's entire lifetime; holding a reference
  across `.await` without a lease is impossible at compile time.
- **Dependent services (`A → B`):** `A` obtains a `ServiceHandle<B>`
  via `ServiceCtx::service::<B>` during `create` and stores it on
  `A`. If both `A` and `B` retire together, `B.wait_drained()` waits
  automatically until `A` drains traffic, finishes `A`'s
  `CleanupScope` and `on_stop` (e.g. flushing queued records into a
  still-open `B`), and clears `A`'s `LivePayload` — dropping
  `ServiceHandle<B>` in exact reverse topological order.

Retirement: after the new `ServingSnapshot` is published, every
instance not reused by the new generation has `retire()` called on
its `LeaseTracker` and spawns a retire task that awaits
`wait_drained()`, runs `cleanup.shutdown` and `stop` under
`stop_deadline`, and updates `draining_instances` /
`abandoned_instances`. Instances reused across generations stay
unretired; each generation's activated `ServiceRef<T>`s hold their
own `ServiceLease`s on the shared `Arc<ErasedService>`, so a long
request on an older generation keeps the instance alive across later
reloads. `Arc::strong_count` is never consulted.

#### Service generation and serving snapshot

`ServiceRegistry` stays in `praxis-filter` (preserving the `server →
protocol → filter → core → tls` crate DAG) and produces an immutable
`ServiceGeneration`. `ServingSnapshot` lives in `praxis-protocol` and
`praxis-server` drives its **single** `ArcSwap<ServingSnapshot>` so
there is never a second `ArcSwap` on `ServiceRegistry` or
`ListenerMetaStore` that could lead or lag traffic:

```rust
pub struct ServiceEntry {
    pub(crate) instance: Arc<ErasedService>,
    pub policy: ServicePolicy,
    pub created_generation: u64,
}

pub struct ServiceGeneration {
    pub id: u64,
    pub(crate) entries: HashMap<String, ServiceEntry>, // referenced live services
}

pub struct ServingSnapshot {
    pub generation_id: u64,
    pub services: Arc<ServiceGeneration>,
    pub pipelines: HashMap<String, Arc<FilterPipeline>>, // listener -> pipeline
    pub listener_meta: HashMap<String, ListenerMeta>,    // listener -> metadata
    /// service name -> listener names referencing it
    pub usage: BTreeMap<String, BTreeSet<String>>,
}

impl ServingSnapshot {
    /// Empty snapshot stored at shutdown to release all pipeline leases.
    pub fn empty(generation_id: u64) -> Self;
}
```

- **Replaces [00011](00011_dynamic-configuration-reloading.md)'s
  per-listener swap:** instead of `ListenerPipelines` storing
  `HashMap<String, Arc<ArcSwap<FilterPipeline>>>` and `PingoraHttp`,
  `HyperHttp`, and `PingoraTcp` holding per-listener
  `Arc<ArcSwap<FilterPipeline>>` slots swapped in a loop, one
  `ArcSwap<ServingSnapshot>` is the sole published serving state.
  Protocol adapters register with a snapshot-backed
  `ListenerPipelineHandle` (`Arc<ArcSwap<ServingSnapshot>>` + dense
  listener slot, keeping per-request loads O(1) lock-free with no
  `HashMap` hashing on the hot path and returning a static empty
  fallback pipeline during the post-drain `ServingSnapshot::empty`
  window while retaining zero `ServiceLease`s).
- **Migrates [00796](00796_pipeline-info-admin-endpoint.md)'s `GET
  /api/pipelines`:** `pipelines_admin` reads both `pipelines` and
  `listener_meta` from a single `ServingSnapshot` load guard rather
  than separate `ListenerPipelines` and `ListenerMetaStore`
  `ArcSwap`s, eliminating cross-listener and pipeline-vs-metadata
  tearing during reload.
- Unchanged services reuse the same `Arc<ErasedService>` with the
  current generation's `ServicePolicy`.
- Retained listeners (removed from YAML while still bound) carry
  their existing `Arc<FilterPipeline>`, `ListenerMeta`, and `usage`
  entries forward in the new `ServingSnapshot`, and their `usage` is
  folded into `direct_refs` so the services they hold remain live in
  `ServiceGeneration` (active in `/ready`, visible in `/api/services`
  and `/api/pipelines`, and never falsely marked draining).
- `/ready`, live traffic, `/api/pipelines`, and `/api/services` all
  load the same `ServingSnapshot`, so readiness and admin views cannot
  lead or lag traffic.

#### Registry API

```rust
/// Parsed configs and validated dependency DAG from Step 1, reused in
/// `provision_startup` and `prepare` without re-parsing YAML.
pub struct ValidatedServices {
    /* name -> (factory_id, TypeId, ServicePolicy, ErasedConfig, deps) */
}

impl ValidatedServices {
    /// Expand direct pipeline references across the validated DAG in
    /// leaf-first topological order.
    pub fn topological_closure(&self, direct: &BTreeSet<String>) -> Vec<String>;
}

/// Lock-free per-service retiring/abandoned counters, updated by
/// `commit_and_retire` and retire tasks and read by `GET /api/services`
/// without locking `RegistryState`.
struct OverlapTracker {
    draining_instances: AtomicUsize,  // retiring-only; 0 at steady state
    abandoned_instances: AtomicUsize, // hung stops; 0 at steady state
}

struct RegistryState {
    /// `(factory_id, NamespaceKey)` pairs migrated at startup.
    provisioned_namespaces: BTreeSet<(&'static str, NamespaceKey)>,
    /// Last committed service generation, read by serialized reloads.
    committed: Option<Arc<ServiceGeneration>>,
    /// In-flight retirement tasks from prior reloads, joined on shutdown.
    retire_tasks: JoinSet<()>,
}

pub struct ServiceRegistry {
    runtime: ServiceRuntime,
    factories: ServiceFactoryRegistry,
    overlap: DashMap<String, Arc<OverlapTracker>>,
    state: Mutex<RegistryState>,
}

impl ServiceRegistry {
    /// Parse declared `F::Config`s, run `validate_config`, and verify
    /// the service dependency DAG (types, no cycles, depth <= 4).
    pub fn validate(cfg: &ServicesConfig, factories: &ServiceFactoryRegistry)
        -> Result<ValidatedServices, ServiceError>;

    /// Process startup, in leaf-first order for referenced
    /// migration-bearing services.
    pub async fn provision_startup(
        &self,
        validated: &ValidatedServices,
        topological_refs: &[String],
    ) -> Result<(), ServiceError>;

    /// Walk `topological_refs` leaf-first: reuse Unchanged, cascade
    /// Restart across dependents, reject Restart on any service in
    /// `retained_closure` (`RestartRequired`), check migration
    /// namespaces and overlap counters, and race each `create` against
    /// `cancel`. Never provisions.
    pub async fn prepare(
        &self,
        validated: ValidatedServices,
        topological_refs: &[String],
        retained_closure: &BTreeSet<String>,
        cancel: &CancellationToken,
    ) -> Result<PreparedServiceGeneration, ServiceError>;

    /// Record the committed generation after `ServingSnapshot` swaps,
    /// and start retirement for replaced/removed instances.
    pub fn commit_and_retire(&self, prepared: PreparedServiceGeneration);

    /// Retire the committed generation and await all draining retirements
    /// (bounding both `wait_drained` and `CleanupScope`) within `remaining`.
    pub async fn shutdown(&self, remaining: Duration);
}

pub struct PreparedServiceGeneration {
    pub candidate: Arc<ServiceGeneration>,
    newly_created: Vec<Arc<ErasedService>>, // stopped in `.rev()` order on rollback
    retired_on_commit: Vec<(String, Arc<ErasedService>)>,
    pub restarted: BTreeSet<String>,
}

#[non_exhaustive]
pub struct ServiceSnapshot {
    pub generation: u64,
    pub services: Vec<ServiceView>,
    /// Removed services absent from `ServingSnapshot` that still have
    /// `draining_instances > 0 || abandoned_instances > 0`.
    pub retiring_only: Vec<RetiringServiceView>,
}

#[non_exhaustive]
pub struct RetiringServiceView {
    pub name: String,
    pub draining_instances: usize,
    pub abandoned_instances: usize,
}

#[non_exhaustive]
pub struct ServiceView {
    pub name: String,
    pub type_name: String,
    pub health: HealthSnapshot,
    pub stale: bool,
    pub policy: ServicePolicy,
    pub created_generation: u64,
    pub pipelines: BTreeSet<String>,
    pub dependencies: BTreeSet<String>,
    pub dependents: BTreeSet<String>,
    pub draining_instances: usize,
    pub abandoned_instances: usize,
}
```

If `prepare` or activation fails or is cancelled partway through,
aborting `PreparedServiceGeneration` cancels and stops `newly_created`
in **reverse creation order (`.rev()`, dependents before leaves,
tracked on `retire_tasks` so shutdown bounds rollback teardown too)**
so each dependent releases its upstream `ServiceHandle<B>` leases
before `B` stops, leaving `RegistryState.committed` and the live
`ServingSnapshot` untouched.

#### Reload sequencing

This 5-step sequence implements the [Async Pipeline
Activation](https://github.com/orgs/praxis-proxy/discussions/973)
resolve → activate → publish lifecycle required by
[00009](00009_embeddable-server-composition.md): synchronous,
side-effect-free resolution in Step 1 (shared identically with
`--validate` and `--dump`), asynchronous candidate preparation and
handle activation with reverse-order teardown on partial failure in
Steps 2–3, single-generation `ServingSnapshot` publication (including
retained listeners) in Step 4, and post-publish retirement in Step 5.

1. **Resolve and validate (synchronous, side-effect-free):**
   - Run `ServiceRegistry::validate(services_cfg, factories)` to
     parse every declared `F::Config`, validate any `NamespaceKey`
     returned by `startup_migration` (dropping `run` unpolled),
     collect `ServiceDeps`, and verify the dependency DAG (valid
     `(name, TypeId)`, acyclic, depth `<= MAX_SERVICE_DEPTH`).
   - Build candidate `FilterPipeline`s, run `ServerComposition`
     `extension_factories`, and run read-only `validators` against
     the `ValidatedServices` view, collecting `PreparedPipeline`
     binders and per-listener `usage`.
   - Carry forward retained listeners' pipelines and `usage` from the
     live `ServingSnapshot`; reject with `RestartRequired` if any
     service in `retained_refs` was removed from `services.instances`.
   - Set `direct_refs = candidate_refs ∪ retained_refs` so services
     held only by a retained listener stay in `ServiceGeneration`
     (`/ready` and `/api/services`), and compute `topological_refs =
     validated.topological_closure(&direct_refs)` plus
     `retained_closure` (leaves first).
   - Any parse, cycle, depth, ordering, filter, or validator error
     aborts here before touching any runtime or backend pool.
2. **`service_registry.prepare(validated, &topological_refs, &retained_closure, &cancel).await`:**
   - Walking `topological_refs` **leaf-first**:
     - If `startup_migration` returned `Some` and `(factory_id,
       namespace)` is not in `provisioned_namespaces`, fail with
       `ServiceError::RestartRequired`.
     - Check `abandoned_instances >= max_abandoned_instances`
       (`RestartRequired`).
     - Classify as `Restart` if `old.factory_id !=
       new_factory.factory_id()`, **any direct dependency in
       `ServiceDeps` is in `restarted`**, or
       `classify_erased(&old_cfg, &new_cfg) == Restart`.
     - If classified as `Restart` and the service is in
       `retained_closure`, fail with `ServiceError::RestartRequired`
       (a retained listener's `OnceLock` cannot rebind unless the
       listener is re-declared in `listeners:`).
     - Whenever constructing a new instance (`Restart` of a live
       service with `live = 1`, or newly/re-referenced with `live =
       0`): if `live == 1 && max_overlapping_instances == 1`, fail
       with `ServiceError::RestartRequired` (atomic replacement needs
       two coexisting instances, so retrying cannot clear it); else if
       `live + draining_instances >= max_overlapping_instances`, fail
       with transient `ServiceError::OverlapLimit`.
     - `Unchanged` reuses the existing `Arc<ErasedService>` with the
       new `ServicePolicy`; `Restart` (or newly referenced) races
       `create` against `startup_deadline` and `cancel.cancelled()`
       (`Err(ServiceError::Cancelled)`) with a `ServiceCtx` carrying
       the already-prepared `ServiceHandle<B>`s of its declared
       dependencies.
3. **Activate:** bind every recorded `ErasedRef` in each
   `PreparedPipeline` to `prepared.candidate`, populating each
   `ServiceRef<T>`'s `OnceLock` with a `ServiceHandle<T>` carrying its
   `ServiceLease` (if any binder fails, dropping the aborted
   `PreparedPipeline` releases already-acquired leases via RAII).
4. **Publish:** if the shutdown publish fence is not set, store the
   new `ServingSnapshot` into `ArcSwap<ServingSnapshot>` atomically
   and refresh watched `referenced_files` (filter documents + service
   `referenced_files`); if shutdown has begun, abort and roll back
   `prepared` without overwriting `ServingSnapshot::empty`.
5. **Commit and retire:** call
   `service_registry.commit_and_retire(prepared)` **after** the
   `ServingSnapshot` swap — updating `RegistryState.committed`,
   incrementing `draining_instances` for replaced/removed instances,
   calling `LeaseTracker::retire()`, and spawning retire tasks that
   await `wait_drained()`, run `cleanup.shutdown` and `stop` under
   `stop_deadline`, and update `draining_instances` /
   `abandoned_instances`.

Transient failures (`OverlapLimit`, backend connect timeout) stay
pending in the config watcher's backoff retry loop; non-recoverable
`RestartRequired` errors log clearly.

#### Process shutdown

`ServiceRegistry` is held directly in `try_run_server_with_composition`
across `server.run_until_shutdown()`, never inside a `ServerState`
that is dropped early when `config_file` is `None` or `config-reload`
is disabled. `ai/server` migrates off never-returning `server.run()`
onto `try_run_server_with_composition` so shutdown cleanup always
runs.

One monotonic wall-clock `shutdown_deadline` (`Instant::now() +
shutdown_timeout_secs`) governs the entire process exit so sequential
phases cannot exceed Kubernetes `terminationGracePeriodSeconds`:

1. Signal arrives at `shutdown_deadline = Instant::now() +
   shutdown_timeout_secs`; listener drain (`server.run_until_shutdown()`)
   runs within its share of `shutdown_deadline`.
2. Once `run_until_shutdown()` returns, `try_run_server_with_composition`
   sets the shutdown publish fence, cancels the config-reload
   watcher's `CancellationToken` (interrupting debounce or an in-flight
   reload's `prepare` `create` immediately), and **immediately** stores
   `ServingSnapshot::empty(next_gen)` into `ArcSwap<ServingSnapshot>`
   without waiting on the watcher thread (`WatcherParams` holds
   `Arc<ArcSwap<ServingSnapshot>>`, so swapping drops the live
   snapshot's `FilterPipeline` leases right away — including on a
   server that never reloaded — and the publish fence prevents any
   racing reload from overwriting `empty`). It then joins the watcher
   bounded by `shutdown_deadline` (detaching on timeout if a buggy
   factory blocked synchronously) and computes `remaining =
   shutdown_deadline.saturating_duration_since(Instant::now())`.
3. `ServiceRegistry::shutdown(remaining)` takes `committed`, marks
   every remaining live instance retired, and awaits both those
   retirements and any in-flight reload/rollback `retire_tasks` under
   `shutdown_deadline`.
4. Each retire task bounds **both** `wait_drained()`
   (`timeout_at(shutdown_deadline, wait_drained())`) and
   `CleanupScope` (`cancel → drain → stop`, clamping `stop_deadline`
   and `stop_progress_grace` extensions to `shutdown_deadline -
   Instant::now()`). Because dependent services (`A → B`) hold
   `ServiceHandle<B>` until `A`'s `on_stop` clears `LivePayload`,
   releasing the listener snapshot drops `A`'s lease count to `0`
   immediately so `A` flushes and releases `B` top-down
   (`MAX_SERVICE_DEPTH = 4` bounds sequential depth).
5. If `wait_drained()` itself hits `shutdown_deadline` (e.g. a leaked
   task or a hung downstream dependent never dropped its lease) or
   `on_stop` times out without progress, the instance records
   `StopOutcome::TimedOut`, increments `abandoned_instances`, skips
   `on_stop` while any lease remains live (never closing a resource
   under an active holder), and returns at `shutdown_deadline` so a
   hung task or driver never wedges process exit.

A server that never reloaded swaps `ServingSnapshot::empty` and
retires its initial generation through this exact path.

#### Validation mode

`praxis-server` exposes composition-aware CLI helpers
(`validate_with_composition` and `dump_with_composition`) alongside
`try_run_server_with_composition`, so `--validate` and `--dump` in
both `praxis` and embedded distributions (`praxis-ai`) run Step 1 of
reload sequencing with the exact same `ServiceFactoryRegistry`,
`FilterRegistry`, pipeline extensions, and validators as startup:

- `ServiceRegistry::validate(config, factories)` parses every
  declared `F::Config` and calls `validate_config`. It never polls
  `startup_migration` or calls `create`.
- `reference::<T>(name)` checks that the name is declared and the
  `TypeId` matches, returning an unbound `ServiceRef<T>`.
- Filters, nested pipelines, `ServerComposition` extensions, and
  validators all run without activation, so no handle is bound and no
  socket is opened.
- `--dump` is fail-closed and single-parse, running two ordered
  passes over the already-parsed `ErasedConfig` in
  `ValidatedServices`:
  1. **Typed pass (`ErasedFactory::redact_erased(&dyn Any)`):** the
     blanket impl downcasts `cfg` to `&F::Config` (never re-parsing
     raw YAML), calls the required `ServiceFactory::redact_config` to
     produce a redacted `F::Config`, and serializes it to `Value`
     alongside core-owned `type` and `policy`.
  2. **Structure-preserving leaf pass:** core walks that serialized
     `Value` and, whenever a key or ancestor key matches the
     sensitive set (`SENSITIVE_FIELD_NAMES` plus `"credentials"`),
     replaces `String` leaves with `"[REDACTED]"` while recursing
     into `Mapping`/`Sequence` containers and preserving
     `Bool`/`Number`/`Null` shapes rather than collapsing a nested
     `credentials:` or `password:` struct to a scalar string.
  The dumped `EffectiveConfigDump.configuration` therefore redacts
  both custom paths (`credentials.file`) and nested fields
  (`credentials.password.env_var`) while round-tripping through both
  `Config::from_yaml` and `ServiceRegistry::validate`.

#### Health, readiness, and admin

Health is a cached observation (`HealthSnapshot { state, freshness }`),
never live I/O on the probe path, and exposes `HealthFreshness`
directly on `ServiceHandle::snapshot()`, `ServiceRef::snapshot()`, and
`ServiceView`:

- **State-driven services** (`Service::new`, `with_state_health`)
  read in-process state (e.g. circuit-breaker state); `freshness` is
  `HealthFreshness::StateDriven` and `is_stale` (`stale`) is always
  `false`, so idle traffic never expires readiness.
- **Heartbeat-backed services** (`with_heartbeat_health`) update
  `(ServiceHealth, Instant)` from a `ServiceCtx::spawn` loop:
  - `Some((state, at))` produces `HealthFreshness::Observed(at)` with
    `stale = now.saturating_duration_since(at) > health_max_age`.
  - `None` (no initial sample yet) produces
    `ServiceHealth::Degraded(ServiceReason::BackendUnreachable)` and
    `HealthFreshness::NeverObserved` (`stale = true`), so neither
    `snapshot()` nor `health()` can fail open before the first probe
    lands.

`/ready` (`PingoraHealthService` on `admin.metrics_address`) composes
cluster health and gate-service health from the current
`ServingSnapshot`:

- Ready (`200`) iff cluster readiness passes **and** every referenced
  service in `ServingSnapshot` with `policy.readiness == Gate` is
  `Ready` and not `stale`.
- Any `Degraded` or `stale` `Gate` service returns `503`.
- Because `admin.metrics_address` may bind to non-loopback without
  `allow_public_admin`, `/ready` follows the existing `admin.verbose`
  topology-privacy rule: when `admin.verbose: false` (default), it
  emits aggregate gate-service counts only (`total`, `healthy`,
  `degraded` — never service names or types); per-service `detail` is
  included only when `admin.verbose: true`.
- `Advisory` services and unreferenced declarations never fail
  `/ready`. When no `Gate` service is active, `/ready` behaves
  identically to today, with no new `AdminConfig` mode enum needed.

`GET /api/services` (optional `?service=<name>`, `404` when unknown;
`GET`/`HEAD` only, `405` on other methods) is mounted exclusively on
`admin.address` via `PingoraAdminService::dispatch_admin_api` (shared
by both Pingora and Hyper backends), alongside sibling `GET
/api/pipelines` ([00796](00796_pipeline-info-admin-endpoint.md)). It
inherits the existing admin surface policy — loopback bind by default
unless `insecure_options.allow_public_admin: true`, DNS-rebinding
`Host`-header enforcement (`421 Misdirected Request` on non-loopback
`Host` when bound to loopback), and no new listener or auth layer —
and is never served on `admin.metrics_address` (`PingoraHealthService`
returns `404` for all `/api/*`), keeping service names, types, health,
and dependency topology off the scrape listener.

`/ready` reads `ServingSnapshot` alone under an `ArcSwap` load guard
(`policy.readiness == Gate`, `instance` health, and `is_stale`). `GET
/api/services` combines a `ServingSnapshot` load guard
(`generation_id`, live `ServiceEntry`s, `dependencies` / derived
`dependents`, and referencing `pipelines`) with lock-free
`OverlapTracker` atomic loads (`draining_instances`,
`abandoned_instances`), emitting `retiring_only` entries for any
removed service whose `draining_instances > 0 || abandoned_instances >
0` so draining or hung removed instances never vanish from admin
visibility — all without locking `RegistryState`, cloning a
`ServiceHandle`, or taking a `ServiceLease`.

`Degraded` carries a fixed reason code (preserving the underlying
reason alongside the separate `stale: bool` flag):

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Serialize)]
#[serde(rename_all = "snake_case")]
#[non_exhaustive]
pub enum ServiceReason {
    BackendUnreachable,
    CredentialsRejected,
    ShuttingDown,
    Other,
}
```

Enum and wire stability:

- **Open taxonomies (`#[non_exhaustive]`):** `ServiceReason`,
  `StopOutcome`, `ServiceError`, and the admin view structs
  (`ServiceSnapshot`, `ServiceView`, `RetiringServiceView`) are
  `#[non_exhaustive]` (unit variants like
  `ServiceReason::BackendUnreachable` remain directly constructible by
  extension factories). Their `snake_case` `/api/services` JSON and
  Prometheus label tokens are additive-only within a major version;
  clients treat unrecognized reason strings as `other`.
- **Closed domain partitions (exhaustive):** `HealthFreshness`
  (`StateDriven | Observed(Instant) | NeverObserved`), along with
  `ServiceHealth`, `ReadinessImpact`, and `ConfigChange`, stays
  intentionally exhaustive so matches under workspace
  `deny(clippy::wildcard_enum_match_arm)` never need a `_` wildcard
  arm that could silently fail open; adding a variant requires a
  breaking release.

Metrics cover startup/provision duration and count,
stopped-by-outcome (`stopped`, `failed` by `ServiceReason`,
`timed_out`, `cancelled`), reuse, restart-blocked (`overlap` vs
`restart_required`), draining and abandoned instances per service,
and current state.

#### Build context

The build context is split so the unified-context refactor does not
become a god object, and is threaded through HTTP filters, TCP
filters, and `ServerComposition`'s `ExtensionContext`:

```rust
pub struct ServerBuildContext<'a> {
    pub filters: &'a FilterRegistry,
    pub services: ServiceBuildView<'a>, // side-effect-free ValidatedServices view
    pub subrequest_client: &'a SubRequestClient,
    pub health: &'a HealthRegistry,
    pub cluster_decls: &'a ClusterDeclarations<'a>,
}

pub struct PipelineBuildState<'a> {
    pub listener: &'a str,
    pub insecure: &'a InsecureOptions,
    pub resolution: &'a ResolutionStack,
    pub outbound_depth: usize,
    pub instance_budget: &'a Cell<usize>,
    pub branch_budget: &'a Cell<usize>,
    pub(crate) service_refs: &'a RefCell<Vec<ErasedRef>>,
    pub usage: &'a RefCell<BTreeSet<String>>,
}
```

`ServerBuildContext` carries server-lifetime dependencies.
`PipelineBuildState` owns the per-build mutable state that
`ChainBindingContext` carries today (resolution stack, budgets,
outbound depth, insecure options) plus service references and usage,
shared across branch chains, `IterativeRequestRouter` steps,
`bind_chain` outbound callouts, and `ExtensionContext` for that
listener.

```rust
pub struct ServiceBuildView<'a> {
    validated: Option<&'a ValidatedServices>, // `None` when `services:` is empty
}

impl<'a> ServiceBuildView<'a> {
    pub fn reference<T: Send + Sync + 'static>(&self, name: &str)
        -> Result<ServiceRef<T>, ServiceError>;
}

pub(crate) struct ErasedRef {
    name: String,
    bind: Box<dyn Fn(&ServiceEntry) -> Result<(), ServiceError> + Send + Sync>,
}
```

Every pipeline build path (startup, reload, `--validate`, and `--dump`)
resolves against `ValidatedServices`, while Step 3 activates
`PreparedPipeline.refs` directly against `&ServiceGeneration`. Both
`PipelineBuildContext` (for HTTP and TCP filter factories) and
`ExtensionContext` (for `ServerComposition` pipeline-extension
factories, such as `00099`'s scoped store façade) expose
`reference::<T>(name)`, and both `FilterError` and `CompositionError`
implement `From<ServiceError>` so `?` propagates directly:

```rust
impl<'a> PipelineBuildContext<'a> {
    pub fn reference<T: Send + Sync + 'static>(&self, name: &str)
        -> Result<ServiceRef<T>, ServiceError>
    {
        let r = self.server.services.reference::<T>(name)?;
        self.pipeline.service_refs.borrow_mut().push(r.erased());
        self.pipeline.usage.borrow_mut().insert(name.to_owned());
        Ok(r)
    }
}
```

The build returns a `PreparedPipeline`; the transient
`PipelineBuildState` only borrows the refs vector during the build,
and activation consumes it:

```rust
pub(crate) struct PreparedPipeline {
    pub listener: String,
    pub pipeline: Arc<FilterPipeline>,
    pub refs: Vec<ErasedRef>,
    pub usage: BTreeSet<String>,
}
```

Activation walks `refs` and fills each `OnceLock` slot with a
`ServiceHandle<T>` carrying its `ServiceLease`. Because the handle
itself owns the lease, top-level filters, branch chains,
`IterativeRequestRouter` steps, `bind_chain` outbound callouts, and
`PipelineExtension`s all hold their leases automatically through
their `ServiceRef<T>`s without mutating `FilterPipeline`. Grouped TCP
listeners already require identical `filter_chains` across a group,
so the group's active pipeline holds the group's leases. Standalone
callers (`FilterRegistry::create`) reject context-dependent filters
with a clear error pointing to the context-aware build entry point
(matching `ChainBinding` today), paired with a test helper for unit
tests.

#### Public API compatibility

- `RegisteredFilterFactory` is private, so replacing its variants is
  an internal refactor.
- Keep `register`, `register_with_class`, `register_chain_binding`,
  and `register_chain_binding_with_class` as thin wrappers over the
  unified context path, and add context-aware registration for both
  HTTP and TCP filters (`register_with_context` /
  `register_with_context_and_class` accepting HTTP or TCP context
  factories).
- `ExtensionContext` gains `reference::<T>(&self, name: &str)`
  additively; existing extension factories and validators compile
  unchanged.
- Service factories register on `ServerComposition` (e.g.
  `add_service_factory`), and `validate_with_composition` /
  `dump_with_composition` share the same composition in CLI modes.

Nothing in this proposal removes or breaks the signature of an
existing public registration method.

#### Config, bounds, and credentials

```yaml
services:
  runtime_threads: 2
  startup_deadline: 30s
  stop_deadline: 10s
  stop_progress_grace: 5s
  health_max_age: 30s
  max_overlapping_instances: 2
  max_abandoned_instances: 1
  instances:
    pg_pool:main:
      type: pg_pool
      policy:
        readiness: gate
        startup_deadline: 60s
        stop_deadline: 60s
      max_connections: 50
      credentials:
        password:
          env_var: PG_PASSWORD
      host: db.internal
      port: 5432
      database: praxis
    audit_sink:main:
      type: audit_sink
      policy:
        readiness: advisory
      pool: pg_pool:main
      batch_size: 128

listeners:
  - name: web
    address: "127.0.0.1:8080"
    filter_chains: [main]

filter_chains:
  - name: main
    filters:
      - filter: db_rate_limit
        pool_service: pg_pool:main
        audit_service: audit_sink:main
      - filter: static_response
        status: 200
```

Core validates instance name syntax, that `type` is registered, and
that deadlines, thread counts, and policy bounds are valid. Top-level
values are defaults; a per-instance `policy` block overrides them.
Core never reserves a `service` key on `FilterEntry` — each filter
owns its own config schema (so existing filters such as
`aws_sigv4_sign` with `service: bedrock` are unaffected, and a filter
may reference multiple services) and resolves names via
`ctx.reference::<T>(...)`. The service factory validates its own
fields, including `max_connections` (at least 1 and at most the
existing ceiling used for clusters and listeners).

`credentials` is an example of a factory-defined field: core strips
`type` and `policy` and deserializes the remaining mapping into
`F::Config`. Credentials follow the existing filter convention
(`env_var` or file indirection reported via `referenced_files`). Core
never stores resolved secrets, and `--dump` runs
`ErasedFactory::redact_erased` (`ServiceFactory::redact_config`) on
the parsed `F::Config` followed by the structure-preserving
sensitive-leaf pass.

The overlap bound is per process, not a cluster-wide guarantee.
Plan for `max replicas (including rollout surge) ×
max_overlapping_instances × max_connections`, plus config-propagation
skew. A hard global connection cap needs an external limiter; it is
out of scope.

#### Example: service implementation and consumer

```rust
#[derive(Clone, Deserialize, Serialize)]
#[serde(deny_unknown_fields)]
pub struct PgConfig {
    pub host: String,
    pub port: u16,
    pub database: String,
    pub max_connections: u32,
    pub credentials: PgCredentials,
}

/// Domain handle exposed to filters via `Deref` on `ServiceHandle<PgPool>`.
/// `inner` is private, so filters can query the pool but cannot close it.
pub struct PgPool {
    inner: sqlx::PgPool,
    heartbeat: Mutex<Option<(ServiceHealth, Instant)>>,
}

impl PgPool {
    pub async fn allow(&self, key: &str) -> Result<bool, PoolError> { /* ... */ }
    pub async fn insert_audit_batch(&self, batch: &[String]) -> Result<(), PoolError> { /* ... */ }
}

pub struct PgPoolFactory;

impl ServiceFactory for PgPoolFactory {
    type Service = PgPool;
    type Config = PgConfig;

    fn startup_migration<'a>(
        &'a self,
        cfg: &'a PgConfig,
    ) -> Result<Option<StartupMigration<'a>>, ServiceError> {
        let namespace = NamespaceKey::new(format!("{}:{}/{}", cfg.host, cfg.port, cfg.database))?;
        Ok(Some(StartupMigration {
            namespace,
            run: Box::pin(run_advisory_locked_migrations(cfg)),
        }))
    }

    fn create<'a>(&'a self, cfg: &'a PgConfig, ctx: &'a ServiceCtx)
        -> impl Future<Output = Result<Service<PgPool>, ServiceError>> + Send + 'a
    {
        let probe_ctx = ctx.clone();
        async move {
            let pool = Arc::new(PgPool {
                inner: connect_pg(cfg).await?,
                heartbeat: Mutex::new(Some((ServiceHealth::Ready, Instant::now()))),
            });

            let probed = Arc::clone(&pool);
            let cancel = probe_ctx.clone();
            probe_ctx.spawn(async move {
                let mut tick = tokio::time::interval(Duration::from_secs(5));
                loop {
                    tokio::select! {
                        () = cancel.cancelled() => break,
                        _ = tick.tick() => {}
                    }
                    let state = match sqlx::query("SELECT 1").execute(&probed.inner).await {
                        Ok(_) => ServiceHealth::Ready,
                        Err(_) => ServiceHealth::Degraded(ServiceReason::BackendUnreachable),
                    };
                    *probed.heartbeat.lock().unwrap_or_else(PoisonError::into_inner) =
                        Some((state, Instant::now()));
                }
            });

            Ok(Service::new(pool)
                .with_heartbeat_health(|p| {
                    *p.heartbeat.lock().unwrap_or_else(PoisonError::into_inner)
                })
                .on_stop(|p, stop| Box::pin(async move {
                    stop.progress("closing postgres pool");
                    p.inner.close().await;
                    Ok(())
                })))
        }
    }

    fn validate_config(
        &self,
        cfg: &PgConfig,
        _deps: &mut ServiceDeps<'_>,
    ) -> Result<(), ServiceError> {
        if !(1..=MAX_POOL_CONNECTIONS).contains(&cfg.max_connections) {
            return Err(ServiceError::Config("max_connections out of bounds".into()));
        }
        Ok(())
    }

    fn redact_config(&self, cfg: &PgConfig) -> PgConfig {
        PgConfig { credentials: cfg.credentials.redacted(), ..cfg.clone() }
    }

    fn referenced_files(&self, cfg: &PgConfig) -> Vec<PathBuf> {
        cfg.credentials.referenced_files()
    }

    fn policy_defaults(&self) -> ServicePolicy {
        ServicePolicy { readiness: ReadinessImpact::Gate, ..ServicePolicy::default() }
    }

    fn classify_change(&self, old: &PgConfig, new: &PgConfig) -> ConfigChange {
        match (fingerprint_with_secret_hash(old), fingerprint_with_secret_hash(new)) {
            (Ok(a), Ok(b)) if a == b => ConfigChange::Unchanged,
            _ => ConfigChange::Restart,
        }
    }
}

#[derive(Clone, Deserialize, PartialEq, Serialize)]
#[serde(deny_unknown_fields)]
pub struct AuditSinkConfig {
    pub pool: String,
    pub batch_size: usize,
}

/// Dependent service (`audit_sink` -> `pg_pool`): holds `ServiceHandle<PgPool>`,
/// keeping `PgPool` leased until `AuditSink`'s `on_stop` finishes its final flush.
pub struct AuditSink {
    pool: ServiceHandle<PgPool>,
    pending: Mutex<Vec<String>>,
}

impl AuditSink {
    pub fn record_denial(&self, key: String) {
        self.pending.lock().unwrap_or_else(PoisonError::into_inner).push(key);
    }
}

pub struct AuditSinkFactory;

impl ServiceFactory for AuditSinkFactory {
    type Service = AuditSink;
    type Config = AuditSinkConfig;

    fn validate_config(
        &self,
        cfg: &AuditSinkConfig,
        deps: &mut ServiceDeps<'_>,
    ) -> Result<(), ServiceError> {
        deps.require::<PgPool>(&cfg.pool)?;
        if cfg.batch_size == 0 {
            return Err(ServiceError::Config("batch_size must be >= 1".into()));
        }
        Ok(())
    }

    fn create<'a>(&'a self, cfg: &'a AuditSinkConfig, ctx: &'a ServiceCtx)
        -> impl Future<Output = Result<Service<AuditSink>, ServiceError>> + Send + 'a
    {
        async move {
            let pool = ctx.service::<PgPool>(&cfg.pool)?;
            let sink = Arc::new(AuditSink { pool, pending: Mutex::new(Vec::new()) });
            Ok(Service::new(sink).on_stop(|s, stop| Box::pin(async move {
                stop.progress("flushing pending audit records");
                let batch = mem::take(&mut *s.pending.lock().unwrap_or_else(PoisonError::into_inner));
                if !batch.is_empty() {
                    s.pool
                        .insert_audit_batch(&batch)
                        .await
                        .map_err(|_| StopError::new(ServiceReason::BackendUnreachable))?;
                }
                Ok(()) // clearing LivePayload now drops `s.pool`'s lease
            })))
        }
    }

    fn redact_config(&self, cfg: &AuditSinkConfig) -> AuditSinkConfig { cfg.clone() }

    fn policy_defaults(&self) -> ServicePolicy {
        ServicePolicy { readiness: ReadinessImpact::Advisory, ..ServicePolicy::default() }
    }

    fn classify_change(&self, old: &AuditSinkConfig, new: &AuditSinkConfig) -> ConfigChange {
        if old == new { ConfigChange::Unchanged } else { ConfigChange::Restart }
    }
}

#[derive(Deserialize)]
#[serde(deny_unknown_fields)]
struct DbRateLimitConfig {
    pool_service: String,
    audit_service: String,
}

/// Filter consumer: resolves two typed `ServiceRef`s at build time, reads them per request.
struct DbRateLimitFilter {
    pool: ServiceRef<PgPool>,
    audit: ServiceRef<AuditSink>,
}

impl DbRateLimitFilter {
    fn from_config(cfg: &Value, ctx: &PipelineBuildContext<'_>)
        -> Result<Box<dyn HttpFilter>, FilterError>
    {
        let c: DbRateLimitConfig = parse_filter_config("db_rate_limit", cfg)?;
        let pool = ctx.reference::<PgPool>(&c.pool_service)?;
        let audit = ctx.reference::<AuditSink>(&c.audit_service)?;
        Ok(Box::new(Self { pool, audit }))
    }
}

#[async_trait]
impl HttpFilter for DbRateLimitFilter {
    fn name(&self) -> &'static str { "db_rate_limit" }

    async fn on_request(&self, ctx: &mut HttpFilterContext<'_>)
        -> Result<FilterAction, FilterError>
    {
        let pool = self.pool.get().map_err(|e| FilterError::from(e.to_string()))?;
        let key = client_key(ctx);
        if !pool.allow(key).await? {
            if let Ok(audit) = self.audit.get() {
                audit.record_denial(key.to_owned());
            }
            return Ok(FilterAction::Reject(Rejection::status(429)));
        }
        Ok(FilterAction::Continue)
    }
}

// Composition wiring in the embedding binary (shared by run, --validate, and --dump):
let composition = ServerComposition::with_registry_factory(|_ctx| {
    let mut reg = build_full_registry();
    reg.register_with_context("db_rate_limit", DbRateLimitFilter::from_config)?;
    Ok(reg)
})
.add_service_factory("pg_pool", PgPoolFactory)
.add_service_factory("audit_sink", AuditSinkFactory);
```

#### Tenancy and reconciliation

A Gateway is owned by one tenant, so a gateway-global registry is
safe at that boundary. Services that store per-user data scope it
themselves; the registry provides no tenant isolation.

Reconciliation across adjacent proposals:

- **[00009](00009_embeddable-server-composition.md) (Embeddable Server
  Composition):** supplies the Async Pipeline Activation lifecycle
  `00009` deferred (`Step 1` synchronous side-effect-free resolve →
  `Steps 2–3` async `prepare` and `PreparedPipeline::activate` with
  `.rev()` / RAII teardown of unpublished candidate resources on
  partial failure → `Step 4` coherent single-generation
  `ServingSnapshot` publication preserving retained listeners).
- **[00011](00011_dynamic-configuration-reloading.md) (Dynamic
  Configuration Reloading) &
  [00796](00796_pipeline-info-admin-endpoint.md) (`GET
  /api/pipelines`):** replaces `00011`'s per-listener
  `ArcSwap<FilterPipeline>` swap loop with one
  `ArcSwap<ServingSnapshot>` backing `ListenerPipelines`
  (`ListenerPipelineHandle`), and migrates
  `GET /api/pipelines` (`pipelines_admin`) onto that snapshot so
  `pipelines` and `listener_meta` never tear across listeners or
  reloads.
- **[01042](01042_filter-task-supervisor.md) (Pipeline-Scoped Filter
  Task Supervisor):** pipeline-scoped background tasks clone
  `ServiceRef<T>` / `ServiceHandle<T>` and automatically hold an RAII
  `ServiceLease` until the task exits, while service-scoped tasks
  (probes, backend TTL reapers) run under `ServiceCtx::spawn`.

Today `SlowStartRegistry` uses a generation/commit/prune model across
reloads, while `KvStoreRegistry` and `SessionStoreRegistry` are
process-wide `DashMap`s without generation pruning. Keep all three
as-is for now and migrate them onto this lifecycle later.

For `praxis-ai` and 00099 unification: `praxis-ai` converges onto
`praxis::try_run_server_with_composition`,
`validate_with_composition`, and `dump_with_composition`, retiring
its forked `ai/server` store lifecycle (`StoreProvisionService`,
`BackendCache`, `:9200` `StoreReadinessService`, `reaper.rs`, and the
injected `praxis_store_readiness_gate` filter). Store backends
(`Postgres`, `Sqlite`, `Valkey`, in-memory) register as
`ServiceFactory` implementations on `ServerComposition`, with 00099's
owner-scoped store façade wired via `ExtensionContext::reference` and
cross-filter table/reaper invariants checked in
`ServerComposition::add_pipeline_validator`. Existing filter-inline
store configurations in `praxis-ai` either migrate to named
`services:` entries or lower into synthetic `services.instances`
entries at `praxis-ai` config load so only one runtime lifecycle
engine (`ServiceRegistry`) exists.

Core ships only a test-only service that exercises provisioning,
startup, reuse, policy-only update, restart, drain, and hung stop.
Rollout is additive: no `services:` section means no registry and no
behavior change.

### Architecture Decision Record

1. **Handle-owned instance leases.** `ServiceHandle<T>` owns an RAII
   `ServiceLease` backed by a `watch` `LeaseTracker`, so every
   pipeline (including nested pipelines) and `01042` task holding a
   `ServiceRef<T>` or `ServiceHandle<T>` keeps the instance alive
   automatically; `Arc::strong_count` is never used and retired
   instances at zero leases cannot be resurrected.
2. **Two-phase resolve-then-prepare binding.** Pipelines and
   `ServerComposition` extensions resolve `ServiceRef<T>` against
   `ValidatedServices` first to discover exact `referenced` services,
   then `prepare` constructs only those, and activation binds slots.
   Filters own their config field names.
3. **Typed `ServiceFactory::Config` and capability isolation.** Each
   factory declares an associated `Config` parsed once at the
   `ErasedFactory` boundary; filters cannot invoke the registry's
   stop callback.
4. **Policy is decoupled from instance identity.** Core owns
   `ServicePolicy` on `ServiceEntry`, so `policy`-only edits on
   reload apply without restarting the underlying service instance,
   while changing `type` (`factory_id`) always restarts.
5. **`/ready` composes cluster health and gate services.** Any
   `Degraded` or stale-heartbeat `gate` service fails `/ready`
   alongside cluster health; state-driven health never expires on
   idle traffic.
6. **No in-place factory mutation.** Factories classify typed `(old,
   new)` configs as `unchanged` or `restart`; a restart builds a new
   instance and activates rebuilt pipelines.
7. **Namespace-keyed `StartupMigration`.** Factories opt into
   `startup_migration(&Config)` bundling a non-empty `NamespaceKey`
   and migration future in one value; startup migrates referenced
   `(factory_id, NamespaceKey)` targets once and never runs DDL on
   reload, while instances returning `None` remain dynamically
   addable/reloadable.
8. **Single `ArcSwap<ServingSnapshot>` (replacing 00011 per-listener
   swaps).** `ServiceRegistry` produces immutable `ServiceGeneration`s
   with no separate `ArcSwap`; `praxis-server` swaps one
   `ServingSnapshot` (`ServiceGeneration` + pipelines +
   `listener_meta` + usage, backing `ListenerPipelineHandle` and 00796's
   `GET /api/pipelines` under the 00009 Async Pipeline Activation
   contract) first and retires replaced instances afterward.
9. **Cleanup scope and shared runtime.** Probes and backend-scoped
   tasks (e.g. TTL reapers) run under `ServiceCtx::spawn` on the
   host's serving runtime handle when available (or a configurable
   dedicated runtime on Pingora) and cannot outlive rollback or
   retirement.
10. **Single shutdown budget and snapshot release.** `ServiceRegistry`
    lives across `run_until_shutdown()`, fences reload publication,
    cancels any in-flight reload `prepare`, swaps
    `ServingSnapshot::empty` immediately to release pipeline leases,
    bounds the watcher join, and bounds both `wait_drained()` and
    `CleanupScope` across one monotonic `shutdown_timeout_secs`
    deadline.
11. **Compatibility, CLI parity, and fail-closed redaction.**
    Existing registration methods stay as wrappers; unified context
    covers HTTP, TCP, and `ExtensionContext`; `--validate` and
    `--dump` share `ServerComposition`; `--dump` runs
    `ErasedFactory::redact_erased` (`ServiceFactory::redact_config`)
    on `ValidatedServices` followed by structure-preserving
    sensitive-leaf redaction so nested `credentials` structs still
    round-trip through `Config::from_yaml` and `ServiceRegistry::validate`.
12. **Additive rollout.** No `services:` section, no behavior change.
13. **Dual retiring-state counters and single-instance policy.**
    `max_overlapping_instances >= 1`: restarting a live service at
    `max == 1` fails non-retryably with `RestartRequired`; otherwise
    retiring-only `draining_instances` (`live + draining >=
    max_overlapping_instances` → `OverlapLimit`, retried) is tracked
    separately from `abandoned_instances` (`RestartRequired`).
14. **ENH-099 and `praxis-ai` convergence.** Service owns
    gateway-global connectivity and backend-scoped reaper tasks;
    00099 owns scoped tenancy, retiring `ai/server`'s forked store
    provisioner.
15. **Bounded static service DAG.** Services declare dependencies on
    other services via `ServiceDeps::require::<B>` in
    `validate_config` (acyclic, `MAX_SERVICE_DEPTH = 4`).
    `provision_startup`/`prepare` walk leaf-first with cascading
    `Restart`; retirement and rollback drain dependents before leaves
    via `ServiceHandle<B>` RAII leases and immediate `LivePayload` drop
    on `on_stop`.

### Open Questions

- A total bootstrap deadline across all services is deferred.
- Which release migrates `SlowStartRegistry`, `KvStoreRegistry`, and
  `SessionStoreRegistry` onto this model?
- Should the registry retain retired generations for admin history?
- Should the config watcher wake immediately on `wait_drained()`
  instead of waiting for the next backoff tick after `OverlapLimit`?
- Is a global connection cap needed, or is the documented per-process
  budget plus an external limiter sufficient?

### Test Plan

- Startup resolves transitively referenced services across filters,
  nested pipelines, `ExtensionContext`, and `ServiceDeps` in
  leaf-first topological order; unreferenced declarations are neither
  provisioned nor constructed.
- Service dependency DAG: shared diamond dependencies (`A → C`,
  `B → C`) share one `Arc::ptr_eq` instance; cycles (`a -> b -> a`),
  paths exceeding `MAX_SERVICE_DEPTH` (`4`), and undeclared
  `ServiceCtx::service::<B>` calls are rejected; restarting `C`
  cascades `Restart` to `A` and `B`, and retirement/rollback runs `A`
  and `B`'s `on_stop` (against a still-live `C`) before `C` stops.
- Migration-bearing services (`StartupMigration`): two startup
  instances of the same factory targeting distinct backends (`db_a`,
  `db_b`) both run `startup_migration` once; two instances sharing
  `db_a` migrate `db_a` only once; empty/whitespace `NamespaceKey` is
  rejected in `validate`; referencing an unprovisioned `db_c`
  namespace on reload fails with `RestartRequired`, while adding a
  migration-free instance (or `sqlite::memory:`) on reload succeeds.
- Existing filters with a domain `service:` key (e.g.
  `aws_sigv4_sign`) work unchanged with or without a `services:`
  section.
- Unchanged factory config across reload (including when `policy`
  changes): the handle target is `Arc::ptr_eq` and the updated
  `ServicePolicy` takes effect; changing `type` (`factory_id`) forces
  `Restart` even when two factories share a domain type `T`.
- Restart change (including rotation of a watched file in
  `referenced_files`): new instance; `ServingSnapshot` swaps before
  old instances are marked retired, and old `stop` runs only after
  every pipeline (including nested callout/IRR pipelines) and `01042`
  task drops its `ServiceRef<T>` / `ServiceHandle<T>`, with no lost
  wakeup and no `0 → 1` resurrection.
- A long request or streaming response on an older generation keeps a
  reused instance alive; the instance is not stopped when the newer
  generation drains.
- Removed service: `stop` runs after every handle/reference drops,
  not before.
- Retained listeners: removing the last listener referencing a
  declared service keeps that service (and its transitive
  `ServiceDeps`) in `ServingSnapshot.services`, active in `/ready`
  (`gate` degradation still returns `503`), visible on
  `/api/services`, and at `draining_instances == 0`; removing or
  restarting a service (or one of its dependencies) held by a
  retained listener rejects the reload with `RestartRequired`, and
  re-declaring the listener with a non-referencing chain un-retains
  it.
- `ServiceCtx::spawn` background tasks (probes, reapers) wake
  immediately on `cancelled()` and drain before `on_stop` on both
  rollback and retirement.
- Shutdown: `ServiceRegistry` survives across `run_until_shutdown()`
  (with or without `config_file` / `config-reload`), fences reload
  publication, cancels any in-flight reload blocked in `prepare`
  (`create`), swaps `ServingSnapshot::empty` immediately before a
  deadline-bounded watcher join so both a never-reloaded server
  (including an `A → B` DAG) and a server mid-reload observe lease
  count `0` and run `on_stop` to completion, and bounds both
  `wait_drained()` (when a leaked handle remains held) and `on_stop`
  within the shared `shutdown_timeout_secs` budget without wedging
  exit.
- `ServingSnapshot` and `HealthFreshness`: `/ready` (composing cluster
  health + `gate` services), live traffic (`ListenerPipelines`), `GET
  /api/pipelines` (`pipelines` + `listener_meta`), and `GET
  /api/services` observe one atomic `ArcSwap<ServingSnapshot>`;
  state-driven `gate` services
  report `HealthFreshness::StateDriven` (`is_stale == false`) and stay
  ready across idle periods past `health_max_age`; a heartbeat service
  whose probe loop has not yet produced a sample reports
  `HealthFreshness::NeverObserved`, `is_stale == true`, and
  `Degraded(BackendUnreachable)` on both `ServiceHandle` and `/ready`
  (`503` when `gate`) until its first `Observed(Instant)` sample, and
  aged `Observed` samples past `health_max_age` mark `stale = true`
  and fail `/ready`.
- Policy bounds, dual retiring-state counters, and stop outcomes:
  `max_overlapping_instances = 0` fails validation; at
  `max_overlapping_instances = 1`, `Unchanged` reloads succeed, a live
  `Restart` fails non-retryably with `RestartRequired`, and
  re-referencing a removed service while `draining_instances == 1`
  returns transient `OverlapLimit`; at `max >= 2`, `draining_instances`
  is `0` at steady state and `live + draining_instances >=
  max_overlapping_instances` returns `OverlapLimit` and succeeds on
  watcher retry after drain; an `on_stop` returning `Err(StopError)`
  records `StopOutcome::Failed(reason)` without rendering secrets,
  clears `LivePayload`, and decrements `draining_instances` without
  touching `abandoned_instances`; a hung stop increments
  `abandoned_instances` and trips `RestartRequired` at
  `max_abandoned_instances`.
- HTTP filters, TCP filters (including grouped TCP listeners), and
  `ServerComposition` extension factories resolve and bind
  `ServiceRef<T>`.
- `validate_with_composition` / `dump_with_composition`: no
  provision, no connection, no migration; a dangling or wrong-typed
  reference is rejected; `--dump` runs `redact_erased` on
  `ValidatedServices` followed by structure-preserving leaf
  redaction, redacting both a custom path (`credentials.file`) and a
  nested secret field (`credentials.password.env_var`) while
  round-tripping through `Config::from_yaml` and
  `ServiceRegistry::validate`.
- `/api/services` and `/ready` exposure boundary: `GET`/`HEAD`
  `/api/services` (plus `?service=<name>`) is served only on
  `admin.address` (loopback by default unless
  `insecure_options.allow_public_admin: true`, `421` on non-loopback
  `Host`, `405` on non-`GET`/`HEAD`, and `404` on
  `admin.metrics_address`), uses fixed `ServiceReason` codes alongside
  `stale: bool`, surfaces removed services with `draining_instances >
  0 || abandoned_instances > 0` under `retiring_only`, never renders
  service config, and holds no lease; `/ready` emits aggregate counts
  only unless `admin.verbose: true`.
- No `services:` section: behavior is identical to today.
- The test-only core service drives all of the above.
