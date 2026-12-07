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
| Readiness | `readiness` policy: `gate` (`Degraded` fails `/ready` under `admin.readiness: services`) or `advisory` |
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

- A registry-internal lifecycle capability (`health`, `stop`) that
  filter code cannot reach.
- A typed filter-facing reference that is bound to a live service
  at pipeline activation and is never bound in validation mode.
- Services survive a reload when their configuration is unchanged,
  or when the factory says the change can be applied in place.
- A changed or removed service is stopped only after the last
  filter pipeline generation that references it has drained.
- Startup, readiness, stop, and config-change behavior are
  service-defined policies with operator overrides.
- `--validate` and `--dump` remain side-effect-free.
- A generation-tagged admin snapshot with no handle or lease.
- The existing public filter registration methods keep working.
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
}
```

`ServiceHandle<T>` is the activated handle: an `Arc<T>` plus a
cached, non-blocking health probe. It implements `Deref<Target = T>`
for domain methods and has no lifecycle method.

```rust
#[derive(Clone)]
pub struct HealthSnapshot {
    pub state: ServiceHealth,
    pub observed_at: Option<Instant>,
}

impl<T: Send + Sync + 'static> ServiceHandle<T> {
    pub fn snapshot(&self) -> HealthSnapshot;
    pub fn health(&self) -> ServiceHealth { self.snapshot().state }
}
```

Contract: filters call `get()` from request or hook code, never from
`from_config`. That is what lets `--validate` construct filters
without services.

#### Lifecycle capability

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
    /// current; it must not perform I/O. Probe-driven services own an
    /// `ArcSwap<HealthSnapshot>` and update it from their loop.
    pub fn with_health<F>(self, probe: F) -> Self
    where F: Fn(&T) -> HealthSnapshot + Send + Sync + 'static;
    pub fn on_stop<F>(self, stop: F) -> Self
    where F: Fn(Arc<T>, StopContext) -> BoxFuture<'static, StopOutcome> + Send + Sync + 'static;
    pub(crate) fn erase(self) -> ErasedService;
}

pub(crate) struct ErasedService {
    any: Arc<dyn Any + Send + Sync>, // downcast when binding a reference
    probe: Arc<dyn Fn() -> HealthSnapshot + Send + Sync>,
    stop: Box<dyn Fn(StopContext) -> BoxFuture<'static, StopOutcome> + Send + Sync>,
    type_id: TypeId,
    type_name: &'static str,
    config: Value,         // for classify_change; never rendered
    policy: ServicePolicy, // for /ready and admin
}
```

`erase` captures the instance in the probe and stop closures. It
retains the declared config for change classification, the resolved
policy for readiness and admin, and the concrete `TypeId` and type
name for reference binding.

A domain type may have an inherent `close()` or `shutdown()` method,
but the registry never reaches it through `ServiceHandle`. There is
no `ManagedService` trait on the domain type.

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

#### Policy

Core provides the mechanics; the service creator defines the rules,
and the operator can override them per instance.

```rust
pub struct ServicePolicy {
    pub startup: StartupFailure,       // Fatal | SkipIfUnreferenced
    pub readiness: ReadinessImpact,    // Gate | Advisory
    pub startup_deadline: Duration,    // default 30s
    pub stop_deadline: Duration,       // default 10s
    pub stop_progress_grace: Duration, // default 5s
}
```

- `startup: fatal` (default): an `Err` from `create` fails startup.
- `startup: skip_if_unreferenced`: a service that no
  `filters[].service` in the same config names (known statically
  before build) is logged and omitted if it fails to construct.
- A service may start `Degraded` by returning an instance whose
  health is `Degraded` (lazy connect, backend down).
- `readiness: gate`: `Degraded` fails `/ready`.
- `readiness: advisory`: `Degraded` is visible in admin only.

#### Object-safe factories

`ServiceFactory` has an associated type, so it cannot be stored as a
trait object directly. `ErasedFactory` plus a blanket impl provides
the object-safe seam.

```rust
pub trait ServiceFactory: Send + Sync + 'static {
    type Service: Send + Sync + 'static;

    async fn create(&self, cfg: &Value)
        -> Result<Service<Self::Service>, ServiceError>;

    /// Side-effect-free: no connection, no migration.
    fn validate_config(&self, cfg: &Value) -> Result<(), ServiceError>;

    fn policy(&self, cfg: &Value) -> ServicePolicy;

    /// Default: Unchanged if canonical fingerprints are equal, else
    /// Restart. Key order does not matter.
    fn classify_change(&self, old: &Value, new: &Value) -> ConfigChange;

    /// Only for InPlace. `service` is the live instance; use interior
    /// mutability. Validate before mutating; `Err` must leave it
    /// unchanged.
    async fn reload(&self, service: &Arc<Self::Service>, new: &Value)
        -> Result<(), ServiceError>;
}

pub enum ConfigChange { Unchanged, InPlace, Restart }
```

`ServiceFactoryRegistry` stores `Box<dyn ErasedFactory>`. The erased
service holds the type-erased instance for reference binding, the
cached health probe, and the stop closure.

`ErasedFactory::reload_erased` downcasts the erased instance and
calls this. An in-place change must not require a filter rebuild.

The `reload` contract is validate-and-prepare before mutate: if it
returns `Err`, the live instance must be unchanged.

#### Service runtime

The registry owns one dedicated OS thread running a multi-thread
Tokio runtime (two workers) for its lifetime. It hosts `create`,
`reload`, health probes, and retire tasks under a task tracker.

`prepare()` is async and runtime-agnostic: it spawns work on the
service runtime and awaits it on the caller's runtime. CLI startup
uses `runtime.block_on(prepare(...))`; reload and embeddings use
`prepare(...).await`. There is no `blocking_recv` and no nested
`block_on`.

#### Generations, leases, and retirement

Each committed configuration is a generation: a name-to-service map
plus a live-pipeline counter. Every filter pipeline that uses a
service carries a lease; dropping the pipeline drops the lease.

```rust
pub struct ServiceGeneration(Arc<GenerationState>);

pub(crate) struct GenerationState {
    id: u64,
    services: HashMap<String, Arc<ErasedService>>,
    /// service name -> listener pipelines holding a lease
    usage: RwLock<BTreeMap<String, BTreeSet<String>>>,
    live_pipelines: AtomicUsize,
    retired: AtomicBool,
    drained: Notify,
}

pub(crate) struct ServiceLease(Arc<GenerationState>);

/// Validation mode: declared name -> concrete TypeId. No instances.
pub struct ValidationMap(HashMap<String, TypeId>);
```

The lease is attached as a no-op `PipelineExtension`, once per
listener pipeline and only when that pipeline recorded a service
reference. `FilterPipeline` owns its extensions and drops them only
after the last in-flight request releases the pipeline `Arc`, so the
lease fires exactly at pipeline drain. No `Arc::strong_count` is
consulted.

One lease per listener pipeline covers nested work: branch filters
are owned inline, and the iterative request router's step pipelines
are `Arc<FilterPipeline>` owned by the IRR filter inside the
listener pipeline. An in-flight runner holds the listener pipeline's
`Arc`, so a step pipeline cannot outlive the lease.

#### Registry API

```rust
pub struct ServiceRegistry {
    current: ArcSwap<ServiceGeneration>,
    runtime: ServiceRuntime,
    factories: ServiceFactoryRegistry,
}

impl ServiceRegistry {
    /// Names/types only; no construction.
    pub fn validation(cfg: &ServicesConfig, factories: &ServiceFactoryRegistry)
        -> Result<ValidationMap, ServiceError>;

    /// Reuse Unchanged, apply InPlace, create Restart.
    pub async fn prepare(&self, cfg: &ServicesConfig)
        -> Result<PreparedServices, ServiceError>;

    /// Publish the candidate; return the previous generation.
    pub fn commit(&self, prepared: PreparedServices) -> CommitOutcome;

    /// Generation-tagged metadata for admin and /ready.
    pub fn snapshot(&self) -> ServiceSnapshot;
}

pub struct PreparedServices {
    candidate: ServiceGeneration,
    newly_created: Vec<Arc<ErasedService>>, // stopped on rollback
    restarted: BTreeSet<String>,
}

pub struct CommitOutcome { pub previous: Option<ServiceGeneration> }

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
    pub pipelines: BTreeSet<String>,
}
```

If pipeline build or activation fails after `prepare`, the caller
stops `newly_created` and drops the candidate; the live generation
and pipelines are unchanged.

#### Reload sequencing

1. `prepare(new_config)` classifies each declared service:
   `Unchanged` reuses the same `Arc`; `InPlace` calls the factory's
   `reload` on the existing instance; `Restart` creates a new one.
   It runs `validate_config` for every changed entry before creating.
2. Determine which pipelines must rebuild: those whose recorded usage
   includes a restarted service, or all pipelines when usage is
   unknown.
3. Build the affected pipelines against the candidate and record
   their service references and usage.
4. Activate: bind every recorded reference to the candidate handle.
   A reference to an undeclared or removed service fails the reload
   here, before anything is published.
5. Commit the candidate generation and mark the previous one retired.
6. Swap the affected pipelines and publish metadata.
7. Retire: wait for the previous generation to drain, stop the
   services the candidate did not reuse, then drop the previous
   generation.

An `InPlace`-only reload skips pipeline rebuild entirely. Startup is
the same sequence without a previous generation. A failure at any
step before commit leaves the live generation and pipelines
untouched.

#### Validation mode

`--validate` and `--dump` call the existing startup validation path,
which builds real filters with empty registries.

- `ServiceRegistry::validation(config, factories)` returns a
  `ValidationMap` and calls `validate_config` per instance. It does
  not call `create`.
- `reference::<T>(name)` checks that the name is declared and the
  type matches, then returns an unbound `ServiceRef<T>`.
- Filters are constructed but never activated, so no handle is bound.
- `--dump` redacts `services:` with the same sensitive-field
  mechanism used for filter configs.

#### Health, readiness, and admin

Health is a cached observation, not a live probe. Services that need
a reachability check run a probe loop on the service runtime and
publish `(ServiceHealth, observed_at)`. `health()` reads that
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
`readiness: gate` fails `/ready`; `advisory` services never do.
`serving` and `upstreams` keep their current behavior and ignore
services. A combined `all` mode is a possible follow-on.

The readiness handler reads the current generation snapshot (the
same value the admin endpoint renders) and never acquires a handle
or a lease. It sees the cached `HealthSnapshot`, so `/ready` stays
non-blocking.

This is separate from the Pingora/hyper required-services startup
gate, which is not changed.

Admin exposes `GET /api/services` with a generation-tagged snapshot:
name, type, state, reason, `observed_at`, stale flag, readiness,
generation id, and the pipelines that use it. The snapshot copies
owned values out of the current generation under an `ArcSwap` load
guard. It never binds a reference, clones a handle, or takes a
lease. A service removed by a reload can therefore be stopped while
an admin request is in flight; the response is coherent for the
generation it read.

Metrics cover startup duration and count, stopped-by-outcome, reuse,
in-place reload, and current state per service.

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
    pub service_refs: &'a RefCell<Vec<ErasedRef>>,
    pub usage: &'a RefCell<BTreeSet<String>>,
}
```

`ServerBuildContext` carries server-lifetime dependencies.
`PipelineBuildState` owns the per-build mutable state that
`ChainBindingContext` carries today (resolution stack, budgets,
outbound depth, insecure options) plus service references and usage.
`ServiceBuildView` resolves references against a live generation or
the validation map. `ErasedRef` is the type-erased binder recorded
for activation: it captures the reference's slot and downcasts the
service when bound.

```rust
pub struct ServiceBuildView<'a> { mode: BuildMode<'a> }

enum BuildMode<'a> {
    Live(&'a ServiceGeneration),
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
pub struct PreparedPipeline {
    pub listener: Arc<str>,
    pub pipeline: FilterPipeline,
    pub refs: Vec<ErasedRef>,
}
```

Activation walks the recorded binders and fills each slot; binding is
idempotent. Once every binder succeeds, it records
`usage[service].insert(listener)` for each reference and attaches the
pipeline lease, incrementing `live_pipelines`.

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
consumer in `ai` or `extproc` matches on the enum, so it is
additive today. Consider marking the enum `#[non_exhaustive]` before
the next variant.

#### Config, bounds, and credentials

```yaml
services:
  startup_deadline: 30s
  stop_deadline: 10s
  health_max_age: 30s
  instances:
    pg_pool:main:
      type: pg_pool
      policy:
        readiness: gate
        startup: fatal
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
are valid. Top-level `startup_deadline` and `stop_deadline` are
defaults; a per-instance `policy` block overrides them. The factory
validates its own fields, including `max_connections` (at least 1
and at most the existing ceiling used for clusters and listeners).

`credentials` is an example of a factory-defined field: core passes
the instance config through unchanged and does not parse it.
Credentials follow the existing filter convention: an `env_var` or
file indirection read by the factory. Core never stores or resolves
them, `--dump` redacts `services:`, and admin never renders config.
There is no global cap across services, same as clusters and
listeners today; configuration is operator-trusted.

#### Tenancy and reconciliation

A Gateway is owned by one tenant, so a gateway-global registry is
safe at that boundary. Services that store per-user data scope it
themselves; the registry provides no tenant isolation.

`KvStoreRegistry`, `SessionStoreRegistry`, and `SlowStartRegistry`
already survive reload with a candidate/publish/prune model. Keep
them as-is for now and migrate them onto the lease and policy model
later. 00099 owns the scoped, tenant-aware storage façade over a
service's connectivity.

Core ships only a test-only service that exercises startup, reuse,
in-place change, restart, drain, and hung stop. Rollout is additive:
no `services:` section means no registry and no behavior change.

### Architecture Decision Record

1. **Retirement is lease-driven.** A retired generation stops its
   exclusive services only after the last pipeline lease drops.
   `Arc::strong_count` is never used.
2. **Two-phase binding.** Filters hold `ServiceRef<T>`; the server
   binds it at activation. This keeps validation side-effect-free.
3. **Lifecycle is a capability, not a trait on the domain type.**
   Filters cannot stop a shared service because no such method
   exists.
4. **Policy is service-defined and operator-overridable.** Core
   supplies startup, readiness, stop deadline, and progress grace.
5. **`/ready` gains a `services` mode.** Under
   `admin.readiness: services`, a `Degraded` gate service fails
   readiness; advisory ones never do. `serving` and `upstreams`
   are unchanged.
6. **Change classification is service-defined.** Unchanged reuses,
   in place reloads, restart recreates and rebuilds affected
   pipelines. The default is conservative.
7. **Stop is progress-aware.** A slow drain is extended; a hung stop
   is abandoned and counted.
8. **Service runtime is a dedicated multi-thread runtime.** `create`
   and `reload` must be cancellation-safe.
9. **Placement.** The registry lives in `ServerState` alongside the
   preserved registries, not parallel to `FilterRegistry`.
10. **Compatibility.** Private variants may be replaced; public
    registration methods stay as wrappers.
11. **Additive rollout.** No `services:` section, no behavior change.
12. **ENH-099 layering.** Service is gateway-global connectivity;
    storage scoping and tenancy live in the 00099 façade.

### Open Questions

- A total bootstrap deadline across all services is deferred.
- Should unreferenced services be constructed at all? Building only
  referenced names would remove the `skip_if_unreferenced` policy.
- Which release migrates the existing core registries onto this
  model?
- Is a second worker thread enough for the service runtime, or must
  its size be configurable?
- Should the registry retain retired generations for admin history?

### Test Plan

- Unchanged service across reload: the handle target is `Arc::ptr_eq`.
- In-place change: same instance, `reload` called, no pipeline
  rebuild.
- Restart change: new instance; the old `stop` runs only after the
  old pipelines drain.
- Removed service: `stop` after drain, not before.
- Added service: available to the new pipeline, never the old.
- Undeclared or unresolved `filters[].service`: reload rejected,
  live state unchanged.
- Startup error with `fatal` fails; with `skip_if_unreferenced` and
  no reference, startup succeeds.
- `admin.readiness: services` plus `Degraded` plus
  `readiness: gate` fails `/ready`; `advisory` does not.
- `admin.readiness: serving` and `upstreams` ignore services.
- Stop: a progressing drain is extended; a hung stop is abandoned,
  counted, and does not block exit.
- `--validate` and `--dump`: no connection attempt, no migration, a
  dangling reference is rejected.
- `--dump` redacts `services:` credentials.
- No `services:` section: behavior is identical to today.
- A reference to the wrong concrete type is rejected at build time.
- Activating the same reference twice is a no-op.
- A listener pipeline with a branch or IRR step pipeline keeps the
  service generation alive until the request finishes.
- Build while a previous generation is still draining.
- The test-only core service drives all of the above.
