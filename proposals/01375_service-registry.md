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
  - Instance lease (`FilterPipeline.service_leases` + task spawn leases) and cleanup-scope semantics agreed
  - Atomic `ServingSnapshot` (`ServiceGeneration` + listener pipelines + usage) publish agreed
  - Design of the unified build context agreed (replaces `RegisteredFilterFactory` variants; HTTP + TCP + `ExtensionContext` support; server-scoped vs per-pipeline state split)
  - Service factory registration integrated into `ServerComposition`
  - Public registration methods (`register`, `register_with_class`, `register_chain_binding*`) preserved or deprecated with a migration path
  - Reload sequencing (resolve/plan → service prepare → pipeline activate → snapshot publish, plus `referenced_files` watch) implemented and tested
  - Validation mode resolves service references without provisioning or constructing services, and `--dump` redacts sensitive service fields while preserving effective config round-tripping
  - Per-process overlap counters (`draining_instances` vs `abandoned_instances`) and global connection budget documented
  - Heartbeat probe freshness vs state-driven health for gate readiness agreed
  - Storage backend (00099) uses the service lifecycle as its connectivity and reaper-task layer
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

- Is declared by name in a top-level `services:` config section.
  Filters and pipeline extensions own their own config fields and
  request services by name through the build context; only
  referenced services are constructed. Services whose factory
  declares a startup migration are provisioned for each referenced
  backend namespace at process startup before `create` runs.
- Survives filter-chain hot-reload when its factory-owned config is
  unchanged (core-owned `policy` updates apply without restarting
  the instance); a changed factory config restarts as a new
  instance.
- Runs its async lifecycle (`provision`, `create`, probes, retire)
  on the host's shared serving runtime when available, or on a
  dedicated registry-owned runtime otherwise. A configurable
  deadline applies per service. A referenced service that fails to
  provision or construct is fatal at startup and rejects a reload.
- Can enter a `Degraded` state at or after startup. Whether that
  state gates `/ready` (composed alongside cluster health) is a
  per-service policy, so a drain-like service can be advisory while
  a hard dependency fails readiness.
- Is stopped when its factory config changes on reload or when no
  pipeline or supervised task references it, once every instance
  lease drops.

The `ServiceRegistry` maps service names to live instances,
tracks instance leases across pipelines and tasks, and drives the
provision / construct / stop lifecycle.

### Operational semantics

Core provides the mechanics; the service creator defines the
rules:

| Concern | Mechanism |
|---------|-----------|
| Provisioning | Factories opt into `requires_startup_migration`; referenced migration-bearing namespaces are provisioned at startup (idempotent, forward-only, backward-compatible). Migration-free services need no startup provisioning and may be added or re-pointed on reload |
| Startup failure | Unreferenced services are not dialed at startup; a referenced service that fails to provision or construct is fatal (or may start `Degraded` on lazy connect when no startup migration is required) |
| Readiness | `readiness` policy: `gate` (`Degraded` or stale heartbeat fails `/ready`, composed with cluster health) or `advisory` |
| Config change | Core updates `policy` without restarting; factory classifies its own config as `unchanged` or `restart` (default `restart`) |
| Stop | Factory gets a stop context with its `stop_deadline` (bounded by the remaining process shutdown budget on exit) and reports progress, so the registry can tell a slow drain from a hung stop |
| Validation | `--validate`/`--dump` resolve service names and types without provisioning or constructing them; filters and extensions receive a reference bound at pipeline activation |
| Admin view | Read-only, generation-tagged snapshot; no service handle and no lease |
| Credentials | Supplied through `env_var`/file indirection (`referenced_files` watched on reload), never stored by core; `--dump` applies recursive key redaction plus a factory `redact_config` hook |
| Overlap | Separate per-service `draining_instances` (capped by `max_overlapping_instances`, default 2; transient retry) and `abandoned_instances` (capped by `max_abandoned_instances`, default 1; restart-required) |

Reload is rejected when any filter or pipeline extension references
a service that is not declared, including a service removed by that
reload, or when a retained listener still holds one.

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
- Lease service instances via `FilterPipeline` and spawned-task
  leases, so a long request or task on an older generation keeps a
  shared pool alive across generations.
- Give storage backends (00099) the startup, health, background
  reaper (`ServiceCtx::spawn`), and shutdown lifecycle they need;
  this is one of the primary motivations.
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
- Service-to-service dependency graphs or external non-pipeline
  consumers in this iteration; pipelines (including nested
  pipelines) and their supervised tasks hold leases, while a
  service's own background tasks run inside its `ServiceCtx` scope.
- Registry-level tenant isolation or per-route scoping. A
  service scopes its own per-user data; see Tenancy above.
- A cluster-wide connection cap. The overlap bound is per process;
  global capacity is an external limiter concern.
- Overhauling filter-config redaction across core. `--dump` reuses
  core's existing recursive key redaction plus a per-factory
  `redact_config` hook on `services:`; broader filter redaction
  remains a separate cross-core concern.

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
- Filters and pipeline extensions own their service config fields and
  request services via the build context; only referenced services
  are constructed.
- A typed reference (`ServiceRef<T>`) bound at pipeline activation
  and never bound in validation mode.
- Instance-level leases stored in `FilterPipeline.service_leases`
  (propagated to nested pipelines) and acquired at spawn by
  pipeline-supervised tasks, with level-triggered drain waiting and
  no resurrection after retirement.
- A cleanup scope (`ServiceCtx::spawn`) so probes and backend-scoped
  maintenance loops (such as TTL reapers) cannot outlive rollback or
  retirement.
- A process-shutdown path sharing one monotonic
  `shutdown_timeout_secs` wall-clock budget across listener drain and
  service retirement.
- Lock-free `ServiceGeneration` in `ServiceRegistry` composed into a
  server-level `ServingSnapshot` (services, listener pipelines,
  usage) published atomically.
- Service-defined readiness composed into `/ready` alongside cluster
  health, and factory-config change classification decoupled from
  core-owned `policy` updates.
- Separate per-service `draining_instances` and `abandoned_instances`
  counters plus a documented global connection budget.
- Explicit distinction between state-driven health (always fresh) and
  heartbeat-backed periodic probes (`health_max_age`).
- A generation-tagged admin snapshot with no handle or lease, and
  `--dump` secret redaction that preserves round-trippable config.
- Service `referenced_files` watched alongside filter documents so
  credential/cert file rotations trigger reloads.
- Existing public filter registration methods keep working; the
  unified build context supports HTTP filters, TCP filters, and
  `ServerComposition` pipeline extensions.
- A test-only service in core exercises the lifecycle end to end.

### Design

#### Two-phase references

Filters and pipeline extensions hold a `ServiceRef<T>`, not a live
handle. Construction records the reference against a validation view;
activation binds it after services are prepared and before the
snapshot is published.

```rust
pub struct ServiceRef<T: Send + Sync + 'static> {
    name: Arc<str>,
    slot: Arc<OnceLock<ServiceHandle<T>>>,
}

impl<T: Send + Sync + 'static> ServiceRef<T> {
    pub fn name(&self) -> &str;
    /// Request-path access, after activation.
    pub fn get(&self) -> Result<&ServiceHandle<T>, ServiceNotActive>;
    pub fn health(&self) -> Result<ServiceHealth, ServiceNotActive>;
    pub fn snapshot(&self) -> Result<HealthSnapshot, ServiceNotActive>;
    /// Acquire a task-scoped lease. Fails if unbound or if the
    /// instance has already retired with zero active leases.
    pub fn lease(&self) -> Result<ServiceLease, ServiceNotActive>;
    pub(crate) fn erased(&self) -> ErasedRef;
}
```

`ServiceHandle<T>` is the activated handle: an `Arc<T>` plus a
cached, non-blocking health probe. It implements `Deref<Target = T>`
for domain methods and has no lifecycle method.

```rust
#[derive(Clone)]
pub struct HealthSnapshot {
    pub state: ServiceHealth,
    /// Present for heartbeat-backed periodic probes; `None` for
    /// state-driven health (which `health_max_age` never expires).
    pub observed_at: Option<Instant>,
}

impl<T: Send + Sync + 'static> ServiceHandle<T> {
    pub fn snapshot(&self) -> HealthSnapshot;
    pub fn health(&self) -> ServiceHealth { self.snapshot().state }
    /// Acquire an instance lease; fails once retired at zero leases.
    pub(crate) fn try_lease(&self) -> Result<ServiceLease, ServiceNotActive>;
}
```

Contract: filters and extension factories call `get()` from request,
connection, or `prepare` hooks, never during config construction.
That is what lets `--validate` and the pre-prepare plan pass build
pipelines without live services.

#### Lifecycle capability and cleanup

Lifecycle is a registry-owned capability, not a trait on the domain
type. Factories return a `Service<T>` that bundles the instance, its
health model, and the stop closure; filters never receive it.

```rust
enum HealthModel<T> {
    /// Always-fresh in-process state (default `Ready`, circuit
    /// breaker, SQLite/in-memory store); never expires on idle.
    StateDriven(Arc<dyn Fn(&T) -> ServiceHealth + Send + Sync>),
    /// Updated by a periodic `ServiceCtx::spawn` loop; `None` (no
    /// initial sample yet) or age > `health_max_age` is stale.
    Heartbeat(Arc<dyn Fn(&T) -> Option<(ServiceHealth, Instant)> + Send + Sync>),
}

pub struct Service<T: Send + Sync + 'static> {
    inner: Arc<T>,
    health: HealthModel<T>,
    stop: Option<Arc<dyn Fn(Arc<T>, StopContext) -> BoxFuture<'static, StopOutcome> + Send + Sync>>,
}

impl<T: Send + Sync + 'static> Service<T> {
    /// Default health is state-driven Ready; default stop returns
    /// Stopped immediately.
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
    where F: Fn(Arc<T>, StopContext) -> BoxFuture<'static, StopOutcome> + Send + Sync + 'static;
    pub(crate) fn erase(self) -> ErasedService;
}
```

The registry creates a cleanup scope per instance before `create`:

```rust
#[derive(Clone)]
pub struct ServiceCtx { /* cancellation + task tracker + runtime */ }

impl ServiceCtx {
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
run `cancel → drain (bounded) → stop`. A factory that calls
`tokio::spawn` directly violates the contract; its task is not
tracked.

A domain type may have an inherent `close()` or `shutdown()` method,
but the registry's stop callback is not reachable through
`ServiceHandle`. Filters cannot invoke the registry's stop callback.
A service can reserve shutdown for the registry by exposing a domain
type whose public API gives filters no way to close the underlying
instance.

`StopContext` carries the deadline and a progress sink:

```rust
impl StopContext {
    pub fn progress(&self, step: impl Into<Cow<'static, str>>);
    pub fn remaining(&self) -> Duration;
    pub fn cancelled(&self) -> bool;
}

pub enum StopOutcome {
    Stopped,
    TimedOut { progressed: bool },
    Cancelled,
}
```

Progress is any `progress()` call; the registry records the last one.
A stop that reports progress within `stop_progress_grace` is treated
as still draining and is extended once (by up to another
`stop_deadline` on reload, and clamped to the remaining wall-clock
`shutdown_timeout_secs` budget on process exit). A stop with no
progress in that window is treated as hung, abandoned, and moved from
`draining_instances` into `abandoned_instances`. A hung service never
wedges process exit.

#### Provisioning and construction

Schema migrations are a binary-version concern, not a config-change
concern. Factories that own persistent schemas opt into startup
provisioning explicitly and key it by physical backend namespace.

```rust
pub trait ServiceFactory: Send + Sync + 'static {
    type Service: Send + Sync + 'static;

    /// Whether this factory runs startup-only schema migrations.
    fn requires_startup_migration(&self) -> bool { false }

    /// Physical backend identity for migration tracking (e.g.
    /// database endpoint, database name, and table/schema set).
    fn namespace_key(&self, _cfg: &Value) -> Result<Option<String>, ServiceError> {
        Ok(None)
    }

    /// Process startup only, for referenced services whose factory
    /// requires startup migration. Idempotent, forward-only, and
    /// backward-compatible.
    fn provision(&self, _cfg: &Value)
        -> impl Future<Output = Result<(), ServiceError>> + Send
    {
        async { Ok(()) }
    }

    /// Construct the runtime instance. Never migrates; may verify
    /// the schema is compatible and fail if it is not.
    fn create(&self, cfg: &Value, ctx: &ServiceCtx)
        -> impl Future<Output = Result<Service<Self::Service>, ServiceError>> + Send;

    /// Side-effect-free: no connection, no migration.
    fn validate_config(&self, cfg: &Value) -> Result<(), ServiceError>;

    /// Redact factory-specific secret shapes in `--dump` after core's
    /// recursive `redact_sensitive_keys` pass.
    fn redact_config(&self, _cfg: &mut Value) {}

    /// External files (secret files, client certs, CA bundles) read
    /// by this service; watched and hashed by the reload watcher.
    fn referenced_files(&self, _cfg: &Value) -> Vec<PathBuf> { Vec::new() }

    fn policy_defaults(&self) -> ServicePolicy;

    /// Compare factory-owned config (core strips `type` and `policy`
    /// first). Unchanged reuses the live instance; Restart builds a
    /// replacement.
    fn classify_change(&self, old: &Value, new: &Value) -> ConfigChange;
}

pub enum ConfigChange { Unchanged, Restart }
```

- **Startup:** the server resolves pipelines against `ValidationMap`
  first to collect the exact set of referenced service names. Unreferenced
  services are neither provisioned nor constructed (preventing a
  transient blip on an unused declaration from poisoning pod state).
  For referenced services with `requires_startup_migration() == true`,
  `provision` runs once per distinct `(factory_id, namespace_key)`
  under `startup_deadline` before `create`.
- **Failure policy:** a referenced service that fails `provision` or
  `create` is fatal at startup and rejects a reload. Services with
  `requires_startup_migration() == false` may lazy-connect and start
  `Degraded` when their backend is temporarily unreachable.
- **Multi-instance:** every process start is a startup. `provision`
  is serialized by a service-defined lock (e.g. a database advisory
  lock) and is idempotent, forward-only, and backward-compatible, so
  old instances keep serving. A schema newer than the binary expects
  refuses startup.
- **Reload:** never runs `provision`. Core strips `type` and `policy`
  before calling `classify_change`, so editing `policy` alone returns
  `Unchanged` and publishes the new `ServicePolicy` without
  restarting the pool or resetting state. Services with
  `requires_startup_migration() == false` may be newly added or
  re-pointed on reload. Services with
  `requires_startup_migration() == true` may be restarted or
  referenced on reload only if their `(factory_id, namespace_key)` was
  provisioned at startup; referencing an unprovisioned migration
  namespace fails with `ServiceError::RestartRequired`.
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
    pub max_overlapping_instances: usize,    // default 2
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
- Overlap accounting uses two counters per service name:
  - `draining_instances`: live + retiring instances still draining or
    within their stop window, capped by `max_overlapping_instances`.
    Exceeding it rejects the reload with `ServiceError::OverlapLimit`
    (transient; retried by the watcher).
  - `abandoned_instances`: retired instances whose `stop` hung and
    was abandoned, capped by `max_abandoned_instances`. Exceeding it
    rejects the reload with `ServiceError::RestartRequired` rather
    than leaking unbounded pools or looping transient retries forever.

#### Object-safe factories

`ServiceFactory` has an associated type, so it cannot be stored as a
trait object directly. `ErasedFactory` boxes its async methods with
`BoxFuture` (matching `on_stop`) so `Box<dyn ErasedFactory>` is
`dyn`-compatible and `Send`-bounded.

```rust
pub(crate) trait ErasedFactory: Send + Sync + 'static {
    fn requires_startup_migration(&self) -> bool;
    fn namespace_key_erased(&self, cfg: &Value) -> Result<Option<String>, ServiceError>;
    fn provision_erased<'a>(&'a self, cfg: &'a Value)
        -> BoxFuture<'a, Result<(), ServiceError>>;
    fn create_erased<'a>(&'a self, cfg: &'a Value, ctx: &'a ServiceCtx)
        -> BoxFuture<'a, Result<ErasedService, ServiceError>>;
    fn validate_erased(&self, cfg: &Value) -> Result<(), ServiceError>;
    fn redact_erased(&self, cfg: &mut Value);
    fn referenced_files_erased(&self, cfg: &Value) -> Vec<PathBuf>;
    fn policy_defaults_erased(&self) -> ServicePolicy;
    fn classify_erased(&self, old: &Value, new: &Value) -> ConfigChange;
    fn type_name(&self) -> &'static str;
    fn factory_id(&self) -> &'static str;
}

pub struct ServiceFactoryRegistry {
    factories: HashMap<&'static str, Box<dyn ErasedFactory>>,
}
```

```rust
pub(crate) struct ErasedService {
    any: Arc<dyn Any + Send + Sync>, // downcast when binding a reference
    probe: Arc<dyn Fn() -> (HealthSnapshot, bool) + Send + Sync>, // (snapshot, is_heartbeat)
    stop: Box<dyn Fn(StopContext) -> BoxFuture<'static, StopOutcome> + Send + Sync>,
    type_id: TypeId,
    type_name: &'static str,
    factory_id: &'static str,
    factory_config: Value, // stripped of `type` and `policy`; never rendered raw
    cleanup: CleanupScope,
    leases: LeaseTracker,
}
```

`erase` captures the instance in the probe and stop closures. It
retains the factory-owned config for change classification and the
concrete `TypeId` and type name for reference binding, while
`ServicePolicy` lives on the generation entry so policy-only updates
do not recreate `ErasedService`.

#### Service runtime

`ServiceRuntime` runs async service work (`provision`, `create`,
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

A service instance is the unit of lifetime. Every holder acquires a
`ServiceLease`; the instance stops when the count reaches zero after
retirement. State transitions use a `tokio::sync::watch` channel so
drain waiting is level-triggered (immune to `Notify::notify_waiters`
lost-wakeup races) and retired instances at zero leases cannot be
resurrected:

```rust
#[derive(Clone, Copy)]
struct LeaseState {
    count: usize,
    retired: bool,
}

pub(crate) struct LeaseTracker {
    tx: watch::Sender<LeaseState>,
}

pub struct ServiceLease {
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

impl Drop for ServiceLease {
    fn drop(&mut self) {
        self.instance.leases.tx.send_if_modified(|s| {
            s.count = s.count.saturating_sub(1);
            true
        });
    }
}
```

`FilterPipeline` carries a dedicated `pub(crate) service_leases:
Vec<ServiceLease>` field (not a `PipelineExtension`). At activation,
the pipeline acquires one `ServiceLease` per referenced service and
propagates leases into nested pipelines (`IterativeRequestRouter`
step pipelines and `ChainBindingContext::bind_chain` outbound chains)
via `visit_nested_pipelines`. Because HTTP (`PingoraRequestCtx`,
`Flight`, including `StreamingTerminalResponse`) and TCP
(`PingoraTcpProxy`) pin `Arc<FilterPipeline>` for the full
request/connection duration, `service_leases` drops only after the
last in-flight request or connection releases that `Arc`.

For `01042` pipeline-supervised tasks: a task that uses a
`ServiceRef<T>` acquires its `ServiceLease` **at task spawn** (while
the pipeline's own lease is active, before `FilterPipeline::drop` can
fire) and holds it until task exit, preventing any `0 → 1` race when
pipeline drop triggers task cancellation.

Retirement: when a generation commits, every instance not reused by
the new generation has `retired = true` stamped in `LeaseTracker` and
spawns a retire task that awaits `wait_drained()`, runs
`cleanup.shutdown` and `stop` under `stop_deadline`, and updates
`draining_instances` / `abandoned_instances`. Instances reused across
generations keep `retired = false` and are leased by both generations'
pipelines. `Arc::strong_count` is never consulted.

#### Service generation and serving snapshot

`ServiceRegistry` stays decoupled from `praxis-protocol` and
`ListenerPipelines` (preserving the `server → protocol → filter →
core → tls` crate DAG) and publishes an immutable, lock-free
`ServiceGeneration`. `praxis-server` composes `ServiceGeneration`,
listener pipelines, and usage into one `ServingSnapshot` behind a
single `ArcSwap`:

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
    /// service name -> listener names referencing it
    pub usage: BTreeMap<String, BTreeSet<String>>,
}
```

- One `ArcSwap<ServingSnapshot>` in `praxis-server` is the serving
  state; there is no interior `RwLock`.
- Unchanged services reuse the same `Arc<ErasedService>` with the
  current generation's `ServicePolicy`.
- Retained listeners (removed from YAML while still bound) carry
  their existing `Arc<FilterPipeline>` and `usage` entries forward in
  the new `ServingSnapshot`.
- `/ready`, traffic, and `/api/services` read the same
  `ServingSnapshot`, so readiness cannot lead or lag traffic.
- `ListenerPipelines` delegates to or is backed by `ServingSnapshot`.

#### Registry API

```rust
/// Validation mode: declared name -> concrete TypeId. No instances.
pub struct ValidationMap(HashMap<String, TypeId>);

struct OverlapCounts {
    draining_instances: usize,
    abandoned_instances: usize,
}

struct ProvisioningState {
    /// `(factory_id, namespace_key)` pairs migrated at startup.
    provisioned_namespaces: BTreeSet<(&'static str, String)>,
    overlap: BTreeMap<String, OverlapCounts>,
}

pub struct ServiceRegistry {
    current: ArcSwap<ServiceGeneration>,
    runtime: ServiceRuntime,
    factories: ServiceFactoryRegistry,
    provisioning: Mutex<ProvisioningState>,
}

impl ServiceRegistry {
    /// Validate declared names, types, policies, and factory configs
    /// without provisioning or constructing instances.
    pub fn validation(cfg: &ServicesConfig, factories: &ServiceFactoryRegistry)
        -> Result<ValidationMap, ServiceError>;

    /// Process startup, for referenced migration-bearing services.
    pub async fn provision_startup(
        &self,
        cfg: &ServicesConfig,
        referenced: &BTreeSet<String>,
    ) -> Result<(), ServiceError>;

    /// Reuse Unchanged, create Restart/new for `referenced`, check
    /// migration namespaces and overlap counters. Never provisions.
    pub async fn prepare(
        &self,
        cfg: &ServicesConfig,
        referenced: &BTreeSet<String>,
    ) -> Result<PreparedServiceGeneration, ServiceError>;

    /// Atomically publish the candidate and start retirement for
    /// non-reused instances.
    pub fn commit(&self, prepared: PreparedServiceGeneration) -> Arc<ServiceGeneration>;

    /// Retire the current generation on process exit within `remaining`.
    pub async fn shutdown(&self, remaining: Duration);
}

pub struct PreparedServiceGeneration {
    candidate: Arc<ServiceGeneration>,
    newly_created: Vec<Arc<ErasedService>>, // stopped on rollback
    restarted: BTreeSet<String>,
}

pub struct ServiceSnapshot {
    pub generation: u64,
    pub services: Vec<ServiceView>,
}

pub struct ServiceView {
    pub name: String,
    pub type_name: String,
    pub health: HealthSnapshot,
    pub stale: bool,
    pub policy: ServicePolicy,
    pub created_generation: u64,
    pub pipelines: BTreeSet<String>,
    pub draining_instances: usize,
    pub abandoned_instances: usize,
}
```

If activation fails after `prepare`, `PreparedServiceGeneration`
rolls back by cancelling and stopping `newly_created` and restoring
`draining_instances`; the live `ServingSnapshot` is untouched.

#### Reload sequencing

1. **Resolve and validate (synchronous, side-effect-free):**
   - Build `ValidationMap` via `ServiceRegistry::validation` (runs
     `validate_config` per declared service).
   - Build candidate `FilterPipeline`s, run `ServerComposition`
     `extension_factories`, and run read-only `validators` against
     `ValidationMap`, collecting `PreparedPipeline` binders, per-listener
     `usage`, and the union `referenced: BTreeSet<String>`.
   - Carry forward retained listeners' pipelines and `usage`; reject
     if any retained listener references a service removed by the new
     config.
   - Any parse, ordering, filter, or validator error aborts here
     before touching any runtime or backend pool.
2. **`service_registry.prepare(services_cfg, &referenced).await`:**
   - For each service in `referenced`: if
     `requires_startup_migration()` is `true` and its
     `(factory_id, namespace_key)` is not in
     `provisioned_namespaces`, fail with
     `ServiceError::RestartRequired`.
   - Check `abandoned_instances >= max_abandoned_instances`
     (`RestartRequired`) and `draining_instances >=
     max_overlapping_instances` (`OverlapLimit`).
   - `Unchanged` reuses the existing `Arc<ErasedService>` with the
     new `ServicePolicy`; `Restart` (or newly referenced) calls
     `create` under `startup_deadline`.
3. **Activate:** bind every recorded `ErasedRef` in each
   `PreparedPipeline` to the candidate `ServiceGeneration`, acquire a
   `ServiceLease` per referenced service, and populate
   `FilterPipeline.service_leases` (including nested pipelines via
   `visit_nested_pipelines`).
4. **Publish:** `service_registry.commit(prepared)` publishes
   `ServiceGeneration` and marks non-reused instances retired; the
   server stores the new `ServingSnapshot` into
   `ArcSwap<ServingSnapshot>` atomically and refreshes watched
   `referenced_files` (filter documents + service `referenced_files`).
5. **Retire:** background retire tasks await `wait_drained()`, run
   `cleanup.shutdown` and `stop` under `stop_deadline`, and update
   `draining_instances` / `abandoned_instances`.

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

1. Signal arrives; listener drain runs within its share of
   `shutdown_deadline`.
2. `ServiceRegistry::shutdown(remaining)` marks every live instance
   retired.
3. Awaits `wait_drained()` and runs each cleanup scope (`cancel →
   drain → stop`) concurrently, clamping each `stop_deadline` and any
   `stop_progress_grace` extension to `remaining`.
4. Bounds any blocking driver close; a stop that times out is
   abandoned and never wedges process exit.

A server that never reloaded still retires its initial generation
through this path.

#### Validation mode

`--validate` and `--dump` run Step 1 of reload sequencing directly:

- `ServiceRegistry::validation(config, factories)` builds a
  `ValidationMap` and calls `validate_config` per declared service.
  It never calls `provision` or `create`.
- `reference::<T>(name)` checks that the name is declared and the
  `TypeId` matches, returning an unbound `ServiceRef<T>`.
- Filters, nested pipelines, `ServerComposition` extensions, and
  validators all run without activation, so no handle is bound and no
  socket is opened.
- `--dump` keeps `EffectiveConfigDump.configuration` valid and
  round-trippable by running Praxis's recursive
  `redact_sensitive_keys` pass over `services.instances.*` followed by
  each factory's `redact_config(&mut Value)` hook, redacting secrets
  while keeping operational fields (`host`, `port`,
  `max_connections`) visible.

#### Health, readiness, and admin

Health is a cached observation, never live I/O on the probe path:

- **State-driven services** (`Service::new`, `with_state_health`)
  read in-process state (e.g. circuit-breaker state); `observed_at`
  is `None` and `stale` is always `false`, so idle traffic never
  expires readiness.
- **Heartbeat-backed services** (`with_heartbeat_health`) update
  `(ServiceHealth, Instant)` from a `ServiceCtx::spawn` loop; a
  missing initial timestamp or `now - observed_at > health_max_age`
  marks `stale = true`.

`/ready` composes cluster health and gate-service health from the
current `ServingSnapshot`:

- Ready (`200`) iff cluster readiness passes **and** every referenced
  service in `ServingSnapshot` with `policy.readiness == Gate` is
  `Ready` and not `stale`.
- Any `Degraded` or `stale` `Gate` service returns `503`.
- `Advisory` services and unreferenced declarations never fail
  `/ready`. When no `Gate` service is active, `/ready` behaves
  identically to today, with no new `AdminConfig` mode enum needed.

The readiness handler and `GET /api/services` read `ServingSnapshot`
under an `ArcSwap` load guard, copying owned values (`name`,
`type_name`, `health`, `stale`, `policy`, `created_generation`,
`draining_instances`, `abandoned_instances`, and referencing
`pipelines`) without cloning a `ServiceHandle` or taking a
`ServiceLease`.

`Degraded` carries a fixed reason code (preserving the underlying
reason alongside the separate `stale: bool` flag):

```rust
pub enum ServiceReason {
    BackendUnreachable,
    CredentialsRejected,
    ShuttingDown,
    Other,
}
```

Metrics cover startup/provision duration and count,
stopped-by-outcome, reuse, restart-blocked (`overlap` vs
`restart_required`), draining and abandoned instances per service,
and current state.

#### Build context

The build context is split so the unified-context refactor does not
become a god object, and is threaded through HTTP filters, TCP
filters, and `ServerComposition`'s `ExtensionContext`:

```rust
pub struct ServerBuildContext<'a> {
    pub filters: &'a FilterRegistry,
    pub services: ServiceBuildView<'a>, // validation or live generation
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
pub struct ServiceBuildView<'a> { mode: BuildMode<'a> }

enum BuildMode<'a> {
    Validation(&'a ValidationMap),
    Live(&'a ServiceGeneration),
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

Both `PipelineBuildContext` (for HTTP and TCP filter factories) and
`ExtensionContext` (for `ServerComposition` pipeline-extension
factories, such as `00099`'s scoped store façade) expose
`reference::<T>(name)`:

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
    pub pipeline: FilterPipeline,
    pub refs: Vec<ErasedRef>,
    pub usage: BTreeSet<String>,
}
```

Activation walks `refs` and fills each `OnceLock` slot, acquires one
`ServiceLease` per service in `usage`, stores them in
`pipeline.service_leases` (and nested pipelines via
`visit_nested_pipelines`), and wraps the activated `FilterPipeline`
in `Arc`. Grouped TCP listeners already require identical
`filter_chains` across a group, so the group's active pipeline holds
the group's leases. Standalone callers (`FilterRegistry::create`)
reject context-dependent filters with a clear error pointing to the
context-aware build entry point (matching `ChainBinding` today),
paired with a test helper for unit tests.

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
  `add_service_factory` or via `RegistryContext`).

Nothing in this proposal removes or breaks the signature of an
existing public registration method.

#### Config, bounds, and credentials

```yaml
services:
  runtime_threads: 2
  startup_deadline: 30s
  stop_deadline: 10s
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

listeners:
  - name: web
    address: "127.0.0.1:8080"
    filter_chains: [main]

filter_chains:
  - name: main
    filters:
      - filter: db_rate_limit
        pool_service: pg_pool:main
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
`type` and `policy` and passes the remaining mapping to the factory.
Credentials follow the existing filter convention (`env_var` or file
indirection reported via `referenced_files`). Core never stores
resolved secrets, and `--dump` runs recursive `redact_sensitive_keys`
plus `ServiceFactory::redact_config`.

The overlap bound is per process, not a cluster-wide guarantee.
Plan for `max replicas (including rollout surge) ×
max_overlapping_instances × max_connections`, plus config-propagation
skew. A hard global connection cap needs an external limiter; it is
out of scope.

#### Example: service implementation and consumer

```rust
/// Domain handle exposed to filters via `Deref` on `ServiceHandle<PgPool>`.
/// `inner` is private, so filters can query the pool but cannot close it.
pub struct PgPool {
    inner: sqlx::PgPool,
    heartbeat: Mutex<Option<(ServiceHealth, Instant)>>,
}

impl PgPool {
    pub async fn allow(&self, key: &str) -> Result<bool, PoolError> { /* ... */ }
}

pub struct PgPoolFactory;

impl ServiceFactory for PgPoolFactory {
    type Service = PgPool;

    fn requires_startup_migration(&self) -> bool { true }

    fn namespace_key(&self, cfg: &Value) -> Result<Option<String>, ServiceError> {
        let c: PgConfig = parse_cfg(cfg)?;
        Ok(Some(format!("{}:{}/{}", c.host, c.port, c.database)))
    }

    fn provision(&self, cfg: &Value) -> impl Future<Output = Result<(), ServiceError>> + Send {
        let cfg = cfg.clone();
        async move {
            let c: PgConfig = parse_cfg(&cfg)?;
            run_advisory_locked_migrations(&c).await
        }
    }

    fn create(&self, cfg: &Value, ctx: &ServiceCtx)
        -> impl Future<Output = Result<Service<PgPool>, ServiceError>> + Send
    {
        let cfg = cfg.clone();
        let probe_ctx = ctx.clone();
        async move {
            let c: PgConfig = parse_cfg(&cfg)?;
            let pool = Arc::new(PgPool {
                inner: connect_pg(&c).await?,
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
                    StopOutcome::Stopped
                })))
        }
    }

    fn validate_config(&self, cfg: &Value) -> Result<(), ServiceError> {
        parse_cfg(cfg).map(|_| ())
    }

    fn referenced_files(&self, cfg: &Value) -> Vec<PathBuf> {
        parse_cfg(cfg).map(|c| c.credential_files()).unwrap_or_default()
    }

    fn policy_defaults(&self) -> ServicePolicy {
        ServicePolicy { readiness: ReadinessImpact::Gate, ..ServicePolicy::default() }
    }

    fn classify_change(&self, old: &Value, new: &Value) -> ConfigChange {
        match (fingerprint_with_secret_hash(old), fingerprint_with_secret_hash(new)) {
            (Ok(a), Ok(b)) if a == b => ConfigChange::Unchanged,
            _ => ConfigChange::Restart,
        }
    }
}

#[derive(Deserialize)]
#[serde(deny_unknown_fields)]
struct DbRateLimitConfig {
    pool_service: String,
}

/// Filter consumer: resolves `ServiceRef<PgPool>` at build time, reads it per request.
struct DbRateLimitFilter {
    pool: ServiceRef<PgPool>,
}

impl DbRateLimitFilter {
    fn from_config(cfg: &Value, ctx: &PipelineBuildContext<'_>)
        -> Result<Box<dyn HttpFilter>, FilterError>
    {
        let c: DbRateLimitConfig = parse_filter_config("db_rate_limit", cfg)?;
        let pool = ctx.reference::<PgPool>(&c.pool_service)?;
        Ok(Box::new(Self { pool }))
    }
}

#[async_trait]
impl HttpFilter for DbRateLimitFilter {
    fn name(&self) -> &'static str { "db_rate_limit" }

    async fn on_request(&self, ctx: &mut HttpFilterContext<'_>)
        -> Result<FilterAction, FilterError>
    {
        let pool = self.pool.get().map_err(|e| FilterError::from(e.to_string()))?;
        if !pool.allow(client_key(ctx)).await? {
            return Ok(FilterAction::Reject(Rejection::status(429)));
        }
        Ok(FilterAction::Continue)
    }
}

// Composition wiring in the embedding binary:
let composition = ServerComposition::with_registry_factory(|_ctx| {
    let mut reg = build_full_registry();
    reg.register_with_context("db_rate_limit", DbRateLimitFilter::from_config)?;
    Ok(reg)
})
.add_service_factory("pg_pool", PgPoolFactory);
```

#### Tenancy and reconciliation

A Gateway is owned by one tenant, so a gateway-global registry is
safe at that boundary. Services that store per-user data scope it
themselves; the registry provides no tenant isolation.

Today `SlowStartRegistry` uses a generation/commit/prune model across
reloads, while `KvStoreRegistry` and `SessionStoreRegistry` are
process-wide `DashMap`s without generation pruning. Keep all three
as-is for now and migrate them onto this lifecycle later. 00099 owns
the scoped, tenant-aware storage façade (injected via
`ExtensionContext::reference`) over a service's connectivity and
`ServiceCtx::spawn` reaper loop.

Core ships only a test-only service that exercises provisioning,
startup, reuse, policy-only update, restart, drain, and hung stop.
Rollout is additive: no `services:` section means no registry and no
behavior change.

### Architecture Decision Record

1. **Instance leases on `FilterPipeline` and spawned tasks.**
   `FilterPipeline.service_leases` (including nested pipelines) and
   `01042` task-spawn leases track active holders via a
   `watch`-backed `LeaseTracker`; `Arc::strong_count` is never used
   and retired instances at zero leases cannot be resurrected.
2. **Two-phase resolve-then-prepare binding.** Pipelines and
   `ServerComposition` extensions resolve `ServiceRef<T>` against
   `ValidationMap` first to discover exact `referenced` services,
   then `prepare` constructs only those, and activation binds slots.
   Filters own their config field names.
3. **Lifecycle is a capability, not a trait on the domain type.**
   Filters cannot invoke the registry's stop callback; `ErasedFactory`
   boxes futures with `Send` bounds for object safety.
4. **Policy is decoupled from instance identity.** Core owns
   `ServicePolicy` on `ServiceEntry`, so `policy`-only edits on
   reload apply without restarting the underlying service instance.
5. **`/ready` composes cluster health and gate services.** Any
   `Degraded` or stale-heartbeat `gate` service fails `/ready`
   alongside cluster health; state-driven health never expires on
   idle traffic.
6. **No in-place factory mutation.** Factories classify their own
   config as `unchanged` or `restart`; a restart builds a new
   instance and activates rebuilt pipelines.
7. **Namespace-keyed migration provisioning.** Factories opt into
   `requires_startup_migration`; startup migrates referenced
   `(factory_id, namespace_key)` targets once and never runs DDL on
   reload, while migration-free services remain dynamically
   addable/reloadable.
8. **Decoupled `ServiceGeneration` + server `ServingSnapshot`.**
   `ServiceRegistry` owns lock-free `ServiceGeneration`; `praxis-server`
   publishes `ServingSnapshot` (`ServiceGeneration` + pipelines +
   usage) in one `ArcSwap`.
9. **Cleanup scope and shared runtime.** Probes and backend-scoped
   tasks (e.g. TTL reapers) run under `ServiceCtx::spawn` on the
   host's serving runtime handle when available (or a configurable
   dedicated runtime on Pingora) and cannot outlive rollback or
   retirement.
10. **Single shutdown budget.** `ServiceRegistry` lives across
    `run_until_shutdown()` and shares one monotonic
    `shutdown_timeout_secs` deadline with listener drain.
11. **Compatibility and redaction.** Existing registration methods
    stay as wrappers; unified context covers HTTP, TCP, and
    `ExtensionContext`; `--dump` redacts via `redact_sensitive_keys`
    + `redact_config` without breaking config round-trips.
12. **Additive rollout.** No `services:` section, no behavior change.
13. **Dual overlap counters.** Per-process `draining_instances`
    (`OverlapLimit`, retried) is tracked separately from
    `abandoned_instances` (`RestartRequired`).
14. **ENH-099 layering.** Service owns gateway-global connectivity
    and backend-scoped reaper tasks; storage scoping and tenancy live
    in the 00099 façade.

### Open Questions

- How should retained (removed-from-YAML) listeners interact with a
  restarted service versus rejecting listener removal upfront when a
  listener holds services?
- A total bootstrap deadline across all services is deferred.
- Which release migrates `SlowStartRegistry`, `KvStoreRegistry`, and
  `SessionStoreRegistry` onto this model?
- Should the registry retain retired generations for admin history?
- Should the config watcher wake immediately on `wait_drained()`
  instead of waiting for the next backoff tick after `OverlapLimit`?
- Is a global connection cap needed, or is the documented per-process
  budget plus an external limiter sufficient?

### Test Plan

- Startup resolves referenced services from filters, nested pipelines,
  and `ExtensionContext`; unreferenced declarations are neither
  provisioned nor constructed.
- Migration-bearing services provision once per `(factory_id,
  namespace_key)` at startup; referencing an unprovisioned migration
  namespace on reload fails with `RestartRequired`, while adding a
  migration-free service on reload succeeds.
- Existing filters with a domain `service:` key (e.g.
  `aws_sigv4_sign`) work unchanged with or without a `services:`
  section.
- Unchanged factory config across reload (including when `policy`
  changes): the handle target is `Arc::ptr_eq` and the updated
  `ServicePolicy` takes effect.
- Restart change (including rotation of a watched file in
  `referenced_files`): new instance; the old `stop` runs only after
  every pipeline (including nested callout/IRR pipelines) and `01042`
  task lease drops, with no lost wakeup under concurrent final-lease
  drop and no `0 → 1` resurrection after retirement.
- A long request or streaming response on an older generation keeps a
  reused instance alive; the instance is not stopped when the newer
  generation drains.
- Removed service: `stop` runs after every lease drops, not before.
- Retained listener referencing a removed service rejects the reload.
- `ServiceCtx::spawn` background tasks (probes, reapers) are
  cancelled and drained before `on_stop` on both rollback and
  retirement.
- Shutdown: `ServiceRegistry` survives across `run_until_shutdown()`
  (with or without `config_file` / `config-reload`) and retires the
  active generation within the shared `shutdown_timeout_secs` budget.
- `ServingSnapshot`: `/ready` (composing cluster health + `gate`
  services), traffic, and `/api/services` observe one atomic
  generation; state-driven `gate` services stay ready across idle
  periods past `health_max_age`, while stale heartbeat probes fail
  `/ready`.
- Dual overlap counters: `draining_instances` at
  `max_overlapping_instances` returns `OverlapLimit` and succeeds on
  watcher retry after drain; a hung stop increments
  `abandoned_instances` and trips `RestartRequired` at
  `max_abandoned_instances`.
- HTTP filters, TCP filters (including grouped TCP listeners), and
  `ServerComposition` extension factories resolve and bind
  `ServiceRef<T>`.
- `--validate`/`--dump`: no provision, no connection, no migration; a
  dangling or wrong-typed reference is rejected; `--dump` redacts
  secrets via `redact_sensitive_keys` + `redact_config` and
  round-trips through `Config::from_yaml`.
- `/api/services` uses fixed reason codes alongside `stale: bool` and
  never renders service config.
- No `services:` section: behavior is identical to today.
- The test-only core service drives all of the above.
