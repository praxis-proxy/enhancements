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
  - Startup/readiness/stop/config-change policy mechanics agreed by stakeholders, including `admin.readiness: services`
  - Provisioning contract (startup-only, idempotent, forward-only, backward-compatible) agreed
  - Instance lease and cleanup-scope semantics agreed
  - Combined generation (services + pipelines + usage) publish agreed
  - Design of the unified build context agreed (replaces `RegisteredFilterFactory` variants; server-scoped vs per-pipeline state split)
  - Service factory registration integrated into `ServerComposition`
  - Public registration methods (`register`, `register_with_class`, `register_chain_binding*`) preserved or deprecated with a migration path
  - Reload sequencing (service config change → filter chain rebuild) implemented and tested
  - Validation mode resolves service references without provisioning or constructing services, and `--dump` omits factory-owned service config
  - Per-process overlap bound and global connection budget documented
  - Probe freshness for gate readiness agreed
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

- Is declared by name in a top-level `services:` config section.
  At process startup every declared service is provisioned; only
  services named by `filters[].service` are constructed.
- Survives filter-chain hot-reload when its entry is unchanged; a
  changed entry is restarted as a new instance.
- Is constructed through an async factory call on a dedicated
  runtime the registry owns and keeps alive. A configurable
  deadline applies per service. A referenced service that fails to
  provision or construct is fatal.
- Can enter a `Degraded` state after startup. Whether that state
  gates `/ready` is a per-service policy, so a drain-like service
  can be advisory while a hard dependency fails readiness.
- Is stopped when its config changes on reload or when it is
  removed from `services:`, once no pipeline or task holds an
  instance lease.

The `ServiceRegistry` maps service names to live instances,
tracks which pipelines and tasks lease each, and drives the
provision / construct / stop lifecycle.

### Operational semantics

Core provides the mechanics; the service creator defines the
rules:

| Concern | Mechanism |
|---------|-----------|
| Provisioning | At startup every declared service is provisioned (idempotent, forward-only, backward-compatible); only `filters[].service` names are constructed |
| Startup failure | A referenced service that fails is fatal; an unreferenced provisioning failure warns and leaves it unprovisioned (using it later requires a restart) |
| Readiness | `readiness` policy: `gate` (`Degraded` or stale fails `/ready` under `admin.readiness: services`) or `advisory` |
| Config change | Factory classifies the change as `unchanged` or `restart`; the default is `restart` |
| Stop | Factory gets a stop context with its `stop_deadline` and reports progress, so the registry can tell a slow drain from a hung stop |
| Validation | `--validate`/`--dump` resolve service names and types without provisioning or constructing them; filters receive a reference that is bound at pipeline activation |
| Admin view | Read-only, generation-tagged snapshot; no service handle and no lease |
| Credentials | Supplied through the same indirection filters use today (`env_var`/file), never stored by the registry; `--dump` omits factory-owned config |
| Overlap | Per-service `max_overlapping_instances` (default 2); a reload that would exceed it is rejected and retried by the watcher |

Reload is rejected when any filter references a service that is
not declared, including a service removed by that reload, or when a
retained listener still holds one.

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
- Separate startup provisioning from runtime construction, so a
  config reload can never run a migration.
- Lease service instances, so a long request on an older
  generation keeps a shared pool alive across generations.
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
- Reflect `Degraded` in `/ready` under the new `services` readiness
  mode for services whose policy gates readiness, so a hard
  dependency fails readiness while a drain-like service does not.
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
- Tracking consumers other than filter pipelines and their
  supervised tasks in this iteration; background jobs and other
  services do not hold leases.
- Registry-level tenant isolation or per-route scoping. A
  service scopes its own per-user data; see Tenancy above.
- A cluster-wide connection cap. The overlap bound is per process;
  global capacity is an external limiter concern.
- A general config-redaction model for filters and services. This
  proposal only omits factory-owned service config from `--dump`.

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
- As a platform engineer, I want a reload that adds a new service
  declaration to fail with restart-required rather than skip
  provisioning.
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

- Startup-only provisioning: schema work never runs on a config
  reload.
- Only services named by `filters[].service` are constructed.
- A typed filter-facing reference that is bound at pipeline
  activation and never bound in validation mode.
- Instance-level leases: a service stops only when every pipeline
  and task holder has released it.
- A cleanup scope so probes and background tasks cannot outlive
  rollback or retirement.
- A process-shutdown path that stops the current generation.
- One combined generation (services, listener pipelines, usage)
  published atomically.
- Service-defined readiness and change classification.
- A per-service overlap bound and a documented global connection
  budget.
- Probe freshness so a stale cache cannot keep a gate service
  ready.
- A generation-tagged admin snapshot with no handle or lease.
- Existing public filter registration methods keep working.
- A test-only service in core exercises the lifecycle end to end.

### Design

#### Two-phase references

Filters hold a `ServiceRef<T>`, not a live handle. `from_config`
records the reference; the server binds it at pipeline activation,
after services are prepared and before the pipeline is published.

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
    /// A task that holds a reference across an await must hold a lease.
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
    /// When the probe last wrote this value.
    pub observed_at: Option<Instant>,
    /// Bumped when the probe configuration changes.
    pub epoch: u64,
}

impl<T: Send + Sync + 'static> ServiceHandle<T> {
    pub fn snapshot(&self) -> HealthSnapshot;
    pub fn health(&self) -> ServiceHealth { self.snapshot().state }
    /// Opaque token for a task that holds this reference across an
    /// await; acquired through `ServiceRef::lease`.
    pub(crate) fn lease(&self) -> ServiceLease;
}
```

The handle also carries the instance's lease token, so a task can
keep the backing service alive independently of the pipeline.

Contract: filters call `get()` from request or hook code, never from
`from_config`. That is what lets `--validate` construct filters
without services.

#### Lifecycle capability and cleanup

Lifecycle is a registry-owned capability, not a trait on the domain
type. Factories return a `Service<T>` that bundles the instance, a
health probe, and the stop closure; filters never receive it.

```rust
pub struct Service<T: Send + Sync + 'static> {
    inner: Arc<T>,
    health: Option<Arc<dyn Fn(&T) -> HealthSnapshot + Send + Sync>>,
    stop: Option<Arc<dyn Fn(Arc<T>, StopContext) -> BoxFuture<'static, StopOutcome> + Send + Sync>>,
}

impl<T: Send + Sync + 'static> Service<T> {
    /// Default probe is Ready; default stop returns Stopped immediately.
    pub fn new(inner: Arc<T>) -> Self;
    /// `probe` must be a cheap read of a snapshot the service keeps
    /// current; it must not perform I/O.
    pub fn with_health<F>(self, probe: F) -> Self
    where F: Fn(&T) -> HealthSnapshot + Send + Sync + 'static;
    pub fn on_stop<F>(self, stop: F) -> Self
    where F: Fn(Arc<T>, StopContext) -> BoxFuture<'static, StopOutcome> + Send + Sync + 'static;
    pub(crate) fn erase(self) -> ErasedService;
}
```

The registry creates a cleanup scope per instance before `create`:

```rust
pub struct ServiceCtx { /* cancellation + task tracker + runtime */ }

impl ServiceCtx {
    /// The only supported way for a service to start a background
    /// task or probe loop.
    pub fn spawn<F>(&self, f: F) -> JoinHandle<F::Output>;
    pub fn cancelled(&self) -> bool;
}
```

`CleanupScope` owns a `CancellationToken` and a `TaskTracker`.
Rollback and retirement run `cancel → drain (bounded) → stop`. A
factory that calls `tokio::spawn` directly violates the contract;
its task is not tracked.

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
as still draining and is extended once, up to the server's existing
shutdown budget (`shutdown_timeout_secs`). A stop with no progress in
that window is treated as hung, abandoned, and counted. A hung
service never wedges process exit.

#### Provisioning and construction

Migrations are a binary-version concern, not a config-change concern.
They are a separate startup phase, not part of `create`.

```rust
pub trait ServiceFactory: Send + Sync + 'static {
    type Service: Send + Sync + 'static;

    /// Process startup only. Idempotent, forward-only, and
    /// backward-compatible. Runs once before any `create`.
    async fn provision(&self, cfg: &Value) -> Result<(), ServiceError> { Ok(()) }

    /// Construct the runtime instance. Never migrates; may verify
    /// the schema is compatible and fail if it is not.
    async fn create(&self, cfg: &Value, ctx: &ServiceCtx)
        -> Result<Service<Self::Service>, ServiceError>;

    /// Side-effect-free: no connection, no migration.
    fn validate_config(&self, cfg: &Value) -> Result<(), ServiceError>;

    fn policy(&self, cfg: &Value) -> ServicePolicy;

    /// Unchanged if the canonical fingerprint matches, else Restart.
    /// The fingerprint includes the registered type and factory
    /// identity. Key order does not matter.
    fn classify_change(&self, old: &Value, new: &Value) -> ConfigChange;
}

pub enum ConfigChange { Unchanged, Restart }
```

- **Startup:** `provision` runs for every declared service, under
  `startup_deadline`, before any `create`. `create` then runs only
  for services named by `filters[].service`.
- **Failure policy:** a referenced service that fails to provision or
  construct is fatal. An unreferenced service that fails to provision
  is logged and left unprovisioned; referencing it later is
  restart-required.
- **Multi-instance:** every process start is a startup. `provision`
  is serialized by a service-defined lock (e.g. a database advisory
  lock) and is idempotent, forward-only, and backward-compatible, so
  old instances keep serving. A schema newer than the binary expects
  refuses startup.
- **Reload:** never provisions. `Unchanged` reuses; `Restart` calls
  `create` only. A reload that adds a **new** service declaration is
  restart-required; a reload that references an already-declared
  service is fine because it was provisioned at startup.
- **Credentials:** rotation is service-defined. `classify_change` may
  stat or hash the credential source and return `Restart`; core does
  not track credentials.

#### Policy

Core provides the mechanics; the service creator defines the rules,
and the operator can override them per instance.

```rust
pub struct ServicePolicy {
    pub readiness: ReadinessImpact,          // Gate | Advisory
    pub startup_deadline: Duration,          // default 30s
    pub stop_deadline: Duration,             // default 10s
    pub stop_progress_grace: Duration,       // default 5s
    pub max_overlapping_instances: usize,    // default 2
}
```

- A service may start `Degraded` by returning an instance whose
  health is `Degraded` (lazy connect, backend down).
- `readiness: gate`: a stale or `Degraded` state fails `/ready`
  under `admin.readiness: services`.
- `readiness: advisory`: visible in admin only.
- `max_overlapping_instances`: current + retiring instances allowed
  for one service in this process. Exceeding it rejects the reload
  with `ServiceError::OverlapLimit`; the config watcher's existing
  pending-retry loop retries it.

#### Object-safe factories

`ServiceFactory` has an associated type, so it cannot be stored as a
trait object directly. `ErasedFactory` plus a blanket impl provides
the object-safe seam.

```rust
pub(crate) trait ErasedFactory: Send + Sync + 'static {
    async fn provision_erased(&self, cfg: &Value) -> Result<(), ServiceError>;
    async fn create_erased(&self, cfg: &Value, ctx: &ServiceCtx)
        -> Result<ErasedService, ServiceError>;
    fn validate_erased(&self, cfg: &Value) -> Result<(), ServiceError>;
    fn policy_erased(&self, cfg: &Value) -> ServicePolicy;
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
    probe: Arc<dyn Fn() -> HealthSnapshot + Send + Sync>,
    stop: Box<dyn Fn(StopContext) -> BoxFuture<'static, StopOutcome> + Send + Sync>,
    type_id: TypeId,
    type_name: &'static str,
    factory_id: &'static str,
    config: Value,         // for classify_change; never rendered
    policy: ServicePolicy,
    cleanup: CleanupScope,
    leases: AtomicUsize,
    retired: AtomicBool,
    drained: Notify,
}
```

`erase` captures the instance in the probe and stop closures. It
retains the declared config for change classification, the resolved
policy for readiness and admin, and the concrete `TypeId` and type
name for reference binding.

#### Service runtime

The registry owns one dedicated OS thread running a multi-thread
Tokio runtime (two workers) for its lifetime. It hosts `provision`,
`create`, health probes, and retire tasks under a task tracker.

`prepare()` is async and runtime-agnostic: it spawns work on the
service runtime and awaits it on the caller's runtime. CLI startup
uses `runtime.block_on(prepare(...))`; reload and embeddings use
`prepare(...).await`. There is no `blocking_recv` and no nested
`block_on`.

#### Instances, leases, and retirement

A service instance is the unit of lifetime. Every holder acquires a
lease; the instance stops when the last lease drops.

```rust
pub struct ServiceLease {
    instance: Arc<ErasedService>,
}

impl ServiceLease {
    pub(crate) fn acquire(instance: &Arc<ErasedService>) -> Self {
        instance.leases.fetch_add(1, Ordering::AcqRel);
        Self { instance: Arc::clone(instance) }
    }
}

impl Drop for ServiceLease {
    fn drop(&mut self) {
        if self.instance.leases.fetch_sub(1, Ordering::AcqRel) == 1 {
            self.instance.drained.notify_waiters();
        }
    }
}
```

A pipeline that uses a service carries a `ServiceLeaseExtension`
holding one `ServiceLease` per service it uses. The extension is a
no-op `PipelineExtension` attached at activation. `FilterPipeline`
owns its extensions and drops them only after the last in-flight
request releases the pipeline `Arc`, so the lease fires exactly at
pipeline drain. A pipeline-supervised task that holds a `ServiceRef`
across an await acquires its own lease for the task's lifetime; the
lease covers task completion, not just pipeline drop.

Retirement: when a generation is replaced, every instance not reused
by the candidate is marked retired. A retire task stops it immediately
if its leases are already zero; otherwise it waits for the count to
reach zero, then runs `cleanup.shutdown` and `stop` under
`stop_deadline`. Instances reused across generations are excluded;
their leases are held by the pipelines of both generations, so a long
request on an older generation keeps the instance alive.
`Arc::strong_count` is never consulted.

#### Combined generation

Services, listener pipelines, and usage publish as one generation.

```rust
pub struct Generation(Arc<GenerationState>);

pub(crate) struct GenerationState {
    id: u64,
    services: HashMap<String, Arc<ErasedService>>,
    pipelines: HashMap<String, Arc<FilterPipeline>>, // listener -> pipeline
    /// service name -> listener pipelines holding it
    usage: RwLock<BTreeMap<String, BTreeSet<String>>>,
}
```

- One `ArcSwap<Generation>` is the serving snapshot.
- Unchanged services are the same `Arc`; unchanged listeners are the
  same `Arc<FilterPipeline>`. A config change does not recreate them.
- Retained listeners (including removed listeners that keep serving)
  keep their old pipeline in the new generation, so they stay in the
  usage map.
- `/ready`, traffic, and admin read the same generation, so readiness
  cannot turn green before traffic moves.
- `ListenerPipelines` becomes a view over the current generation, or
  the protocol handlers load the generation and select their
  listener. This is the main integration refactor.

#### Registry API

```rust
/// Validation mode: declared name -> concrete TypeId. No instances.
pub struct ValidationMap(HashMap<String, TypeId>);

struct ProvisioningState {
    provisioned: BTreeSet<String>,
    active_instances: BTreeMap<String, usize>,
}

pub struct ServiceRegistry {
    current: ArcSwap<Generation>,
    runtime: ServiceRuntime,
    factories: ServiceFactoryRegistry,
    provisioning: Mutex<ProvisioningState>,
}

impl ServiceRegistry {
    /// Validation mode: names/types only; no provisioning and no
    /// construction.
    pub fn validation(cfg: &ServicesConfig, factories: &ServiceFactoryRegistry)
        -> Result<ValidationMap, ServiceError>;

    /// Process startup, before any `create`.
    pub async fn provision(&self, cfg: &ServicesConfig) -> Result<(), ServiceError>;

    /// Reuse Unchanged, create Restart, check overlap. Never provisions.
    pub async fn prepare(&self, cfg: &ServicesConfig)
        -> Result<PreparedGeneration, ServiceError>;

    /// Atomically publish the candidate; return the previous generation.
    pub fn commit(&self, prepared: PreparedGeneration) -> CommitOutcome;

    /// Generation-tagged metadata for admin and `/ready`.
    pub fn snapshot(&self) -> ServiceSnapshot;

    /// Retire the current generation on process exit.
    pub async fn shutdown(&self, deadline: Duration);
}

pub struct PreparedGeneration {
    candidate: Generation,
    newly_created: Vec<Arc<ErasedService>>, // stopped on rollback
    restarted: BTreeSet<String>,
}

pub struct CommitOutcome { pub previous: Option<Generation> }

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
    pub generation: u64,
    pub pipelines: BTreeSet<String>,
    pub instances: usize,
}
```

If pipeline build or activation fails after `prepare`, the caller
stops `newly_created` and drops the candidate; the live generation
and pipelines are unchanged.

#### Reload sequencing

1. `prepare(new_config)`:
   - A service name not in the provisioned set (newly declared, or
     declared but previously failed provisioning) is
     restart-required.
   - `Unchanged` reuses the same `Arc`.
   - `Restart` creates a new instance under `startup_deadline`.
   - Every changed entry runs `validate_config` first.
   - If the number of active instances for a service is already at
     `max_overlapping_instances`, fail with `OverlapLimit`.
2. Build the affected pipelines and carry forward every retained
   listener's pipeline and usage. Check retained pipelines for
   references to services removed by the new config; reject the
   reload if one exists.
3. Activate: bind every recorded reference to the candidate handle,
   acquire an instance lease per service, and attach the pipeline's
   `ServiceLeaseExtension`.
4. `commit(candidate)` swaps the combined generation atomically and
   marks non-reused instances retired.
5. Retire tasks wait for each retired instance's leases to reach
   zero, then cancel, drain, and stop it.

A failure at any step before commit stops `newly_created` and leaves
the live generation and pipelines untouched. The config watcher keeps
a failed reload pending and retries it with backoff, so an
`OverlapLimit` is not lost.

#### Process shutdown

On exit, the server stops accepting new requests, drains in-flight
requests, then calls `ServiceRegistry::shutdown`:

1. Mark every instance retired.
2. Wait for leases up to the existing shutdown budget.
3. Run each cleanup scope (`cancel → drain → stop`) under
   `stop_deadline`.
4. Bound any blocking driver close; a stop that times out does not
   wedge process exit.

A server that never reloaded still has services to stop; shutdown is
not a reload-only path.

#### Validation mode

`--validate` and `--dump` call the existing startup validation path,
which builds real filters with empty registries.

- `ServiceRegistry::validation(config, factories)` returns a
  `ValidationMap` and calls `validate_config` per instance. It does
  not call `provision` or `create`.
- `reference::<T>(name)` checks that the name is declared and the
  type matches, then returns an unbound `ServiceRef<T>`.
- Filters are constructed but never activated, so no handle is bound.
- `--dump` renders only core-owned service fields (`type`, policy,
  deadlines) and omits factory-owned config.

#### Health, readiness, and admin

Health is a cached observation, not a live probe. Services that need
a reachability check run a probe loop through `ServiceCtx::spawn` and
publish `(ServiceHealth, observed_at, epoch)`. `health()` reads that
snapshot and never blocks.

`/ready` gains a third `ReadinessMode` alongside the existing
`serving` and `upstreams`:

```rust
pub enum ReadinessMode {
    Serving,
    Upstreams,
    /// New: readiness from services whose policy is `gate`.
    Services,
}
```

In `services` mode, a `Degraded` service whose policy is
`readiness: gate` fails `/ready`; `advisory` services never do. A
snapshot older than `health_max_age` is treated as not ready, so a
stalled probe cannot keep the proxy green. `serving` and `upstreams`
keep their current behavior and ignore services. A combined `all`
mode is a possible follow-on.

The readiness handler reads the current generation snapshot (the
same value the admin endpoint renders) and never acquires a handle
or a lease. This is separate from the Pingora/hyper
required-services startup gate, which is not changed.

Admin exposes `GET /api/services` with a generation-tagged snapshot:
name, type, state, fixed reason code, `observed_at`, stale flag,
readiness, generation id, active instance count, and the pipelines
that use it. The snapshot copies owned values out of the current
generation under an `ArcSwap` load guard. It never binds a
reference, clones a handle, or takes a lease.

`Degraded` carries a fixed reason code, not a factory error string:

```rust
pub enum ServiceReason {
    BackendUnreachable,
    CredentialsRejected,
    ProbeStale,
    ShuttingDown,
    Other,
}
```

Metrics cover startup/provision duration and count,
stopped-by-outcome, reuse, restart-blocked, active instances per
service, and current state.

#### Build context

The build context is split so the unified-context refactor does not
become a god object.

```rust
pub struct ServerBuildContext<'a> {
    pub filters: &'a FilterRegistry,
    pub services: ServiceBuildView<'a>, // live or validation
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
outbound depth, insecure options) plus service references and usage.

```rust
pub struct ServiceBuildView<'a> { mode: BuildMode<'a> }

enum BuildMode<'a> {
    Live(&'a Generation),
    Validation(&'a ValidationMap),
}

impl<'a> ServiceBuildView<'a> {
    pub fn reference<T: Send + Sync + 'static>(&self, name: &str)
        -> Result<ServiceRef<T>, ServiceError>;
}

pub(crate) struct ErasedRef {
    name: String,
    bind: Box<dyn Fn(&ErasedService) -> Result<(), ServiceError> + Send + Sync>,
}
```

Filters ask the build context for a reference, which records the
typed reference and the usage:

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
and activation consumes it.

```rust
pub(crate) struct PreparedPipeline {
    pub listener: String,
    pub pipeline: Arc<FilterPipeline>,
    pub refs: Vec<ErasedRef>,
}
```

Activation walks the recorded binders and fills each slot; binding is
idempotent. Once every binder succeeds, it acquires an instance
lease per service, records `usage[service].insert(listener)`, and
attaches the pipeline lease extension.

#### Public API compatibility

- `RegisteredFilterFactory` is private, so replacing its variants is
  an internal refactor.
- The public registration methods are `register`,
  `register_with_class`, `register_chain_binding`, and
  `register_chain_binding_with_class`. Keep them as thin wrappers
  over the new context path and add `register_with_context`.
- Service factories register through `ServerComposition`'s existing
  registry-factory seam. A dedicated `with_service_factories` is
  added only if that lifetime is wrong.

Nothing in this proposal requires removing or changing the signature
of an existing public registration method. Adding
`ReadinessMode::Services` is a public enum variant; no current
consumer in `ai` or `extproc` matches on the enum, so it is additive
today. Embedders with an exhaustive match on `ReadinessMode` must
handle the new variant; consider marking the enum
`#[non_exhaustive]` before the next variant.

#### Config, bounds, and credentials

```yaml
services:
  startup_deadline: 30s
  stop_deadline: 10s
  health_max_age: 30s
  max_overlapping_instances: 2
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

filters:
  - filter: db_rate_limit
    service: pg_pool:main
```

Core validates name syntax, that `type` is registered, that every
`filters[].service` resolves, and that deadlines and policy values
are valid. Top-level values are defaults; a per-instance `policy`
block overrides them. The factory validates its own fields,
including `max_connections` (at least 1 and at most the existing
ceiling used for clusters and listeners).

`credentials` is an example of a factory-defined field: core passes
the instance config through unchanged and does not parse it.
Credentials follow the existing filter convention: an `env_var` or
file indirection read by the factory. Core never stores or resolves
them, and `--dump` omits factory-owned config. The broader
filter-config redaction gap is a separate cross-core proposal.

The overlap bound is per process, not a cluster-wide guarantee.
Plan for `max replicas (including rollout surge) ×
max_overlapping_instances × max_connections`, plus config-propagation
skew. A hard global connection cap needs an external limiter; it is
out of scope.

#### Tenancy and reconciliation

A Gateway is owned by one tenant, so a gateway-global registry is
safe at that boundary. Services that store per-user data scope it
themselves; the registry provides no tenant isolation.

`KvStoreRegistry`, `SessionStoreRegistry`, and `SlowStartRegistry`
already survive reload with a candidate/publish/prune model. Keep
them as-is for now and migrate them onto the lease and policy model
later. 00099 owns the scoped, tenant-aware storage façade over a
service's connectivity.

Core ships only a test-only service that exercises provisioning,
startup, reuse, restart, drain, and hung stop. Rollout is additive:
no `services:` section means no registry and no behavior change.

### Architecture Decision Record

1. **Instance leases.** Every holder (pipeline or task) takes a lease
   on the service instance; it stops when the last lease drops.
   `Arc::strong_count` is never used.
2. **Two-phase binding.** Filters hold `ServiceRef<T>`; the server
   binds it at activation. This keeps validation side-effect-free.
3. **Lifecycle is a capability, not a trait on the domain type.**
   Filters cannot invoke the registry's stop callback.
4. **Policy is service-defined and operator-overridable.** Core
   supplies readiness, deadlines, and the overlap bound.
5. **`/ready` gains a `services` mode.** Stale or degraded gate
   services fail readiness; advisory ones never do.
6. **No in-place change.** The factory classifies `unchanged` or
   `restart`; a restart is a new instance and a rebuilt pipeline.
7. **Startup-only provisioning.** `provision` runs once per process
   before `create`, is serialized and forward-only, and never runs on
   reload. `create` never migrates.
8. **Combined generation.** Services, listener pipelines, and usage
   publish as one snapshot; unchanged objects are reused by `Arc`.
9. **Cleanup scope.** Probes and background tasks are created inside
   a registry-owned scope and cannot outlive rollback or retirement.
10. **Shutdown is explicit.** The current generation is retired on
    process exit with the same deadlines as a reload.
11. **Compatibility.** Private variants may be replaced; public
    registration methods stay as wrappers.
12. **Additive rollout.** No `services:` section, no behavior change.
13. **Overlap bound is per process.** Reject on overflow; the watcher
    retries. A global cap needs an external limiter.
14. **ENH-099 layering.** Service is gateway-global connectivity;
    storage scoping and tenancy live in the 00099 façade.

### Open Questions

- A total bootstrap deadline across all services is deferred.
- Which release migrates the existing core registries onto this
  model?
- Is a second worker thread enough for the service runtime, or must
  its size be configurable?
- Should the registry retain retired generations for admin history?
- Should the config watcher wake on instance drain instead of waiting
  for the next backoff tick?
- Is a global connection cap needed, or is the documented per-process
  budget plus an external limiter sufficient?

### Test Plan

- Provisioning runs for every declared service at startup; only
  referenced services are constructed.
- A newly declared service on reload is restart-required.
- A referenced provision/create failure is fatal; an unreferenced
  provision failure warns and leaves it unprovisioned.
- Unchanged service across reload: the handle target is `Arc::ptr_eq`.
- Restart change: new instance; the old `stop` runs only after every
  lease drops.
- A long request on an older generation keeps a reused instance
  alive; the instance is not stopped when the newer generation
  drains.
- Removed service: `stop` after every lease drops, not before.
- Added service: available to the new pipeline, never the old.
- A retained listener's usage and pipeline carry forward.
- A retained listener referencing a removed service rejects the
  reload.
- Pipeline-supervised task holding a `ServiceRef` keeps its instance
  lease until task completion.
- Cleanup scope: a probe or background task is cancelled and drained
  on rollback and retirement.
- Shutdown: the current generation retires with bounded stops.
- Combined generation: `/ready`, traffic, and admin observe one
  generation; readiness cannot lead traffic.
- Overlap bound: reload rejected at the limit; the watcher retries
  and succeeds after drain.
- Probe stale beyond `health_max_age` fails gate readiness.
- `--validate`/`--dump`: no provision, no connection, no migration; a
  dangling reference is rejected.
- `--dump` omits factory-owned service config.
- `/api/services` uses fixed reason codes and never renders config.
- No `services:` section: behavior is identical to today.
- The test-only core service drives all of the above.
