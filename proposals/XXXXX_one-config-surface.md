---
issue: https://github.com/praxis-proxy/praxis/issues/XXXX
status: proposed
repos:
  - praxis
  - policy
  - ai
  - extproc
authors:
  - aslakknutsen
  - araujof
graduation_criteria:
  - A config that today uses both a filter chain and a policy document compiles to one generation and produces the same decisions
  - Every `uses:` resolves to a manifest, and a missing fact producer or a fact cycle fails the load with the edge named
  - `Identity` and `Usage` are one shared type used by both a Praxis filter and a PPE plugin
  - At least one PPE resource (the JWKS cache) is a Praxis service and survives an unrelated reload
  - A write outside a fact's window, or after its seal, is rejected at load or at the first request
  - A loop-scoped fact is promoted to request scope by a declared fold, and an unpromoted read outside the loop fails the load
  - A streamed response cannot run a message-granularity policy step without declaring buffering, and a post-commit step cannot replace the response
  - With `trace.decisions: all`, a denied request is visible in an OTel backend with its rule id and the fact versions it read
  - A decision trace carries the plan digest and fact versions, so a receiver can reconstruct the decision without re-instrumentation
  - `trace.decisions: off` adds no measurable request-path overhead
  - A transport step and a policy stage read the same parsed artifact, with a test asserting the body is parsed once
  - A policy config is no slower at p99 than today's three-parser path, and a no-policy config stays within noise of today
  - A config with none of the new sections behaves exactly as today, proven by test
  - `plan explain` and `--dump-manifests` exist and are coverage-gated
experimental_exempt: true
experimental_exempt_reason: "Spans the core build path in two repos and changes the config surface; not a single-crate prototype. Additive by default, gated per section."
related:
  - 01375
  - 00787
  - 01042
  - 01271
  - 00784
  - 00792
  - 00795
  - 00796
stakeholders:
  - shaneutt
  - leseb
---

# One Config Surface for Praxis and PPE

## What?

Praxis and PPE keep two configuration surfaces and two
lifecycles for one request. A deployment describing the same
traffic has a `filter_chains` document plus a separate policy
document referenced by `config_path`. Neither can see the
other's order, facts, or state.

This proposal makes them one document and one compiled plan.
A step is either a transport filter or a policy rule. The
compiler resolves groups and routes into one ordered plan per
route, and emits one generation containing the transport
pipeline and the policy dispatch plan.

### What changes

- **One config surface.** `filter_chains`, `plugins`, `routes`
  and `global` collapse into `groups`, `routes`, `plugins`
  (instance overrides) and `services`. The separate policy file
  and `engine_settings.dispatch` disappear; the plan is the
  dispatch rule.
- **Declared dependencies.** A capability declares typed
  `publishes` and `requires` keys. The compiler orders steps
  from those edges and rejects a missing producer, a second
  writer of a `once` fact, or a cycle at load.
- **Richer facts.** Facts are typed values — identity, usage,
  budget, upstream, verdict, taint labels — not stringly map
  entries. Each also declares a scope, a granularity and a
  presence rule, so the plan carries the type and the contract,
  not just a key.
- **Shared state.** One scoped FactBag spans both executors.
  Transport publishes usage and upstream; policy publishes
  taint, delegation and routing constraints; either side may
  read the other. Today each side re-derives.
- **A finer lifecycle.** Replace the four coarse transport
  phases with the union of transport positions and policy
  segments: `request_head`, `identity`, `admission`, `args`,
  `pre_invocation`, `response_head`, `result`,
  `post_invocation`, `complete`. A step names `at` (position)
  and optionally `stage` (segment); one implies the other.
- **Scoped and sealed facts.** Every fact declares a `scope`, a
  `granularity`, a versioning rule (`once`, `monotonic`,
  `last_write`, `fold`) and a `seal` point. Values are
  immutable; a write advances the slot to a new version. A
  transform publishes a new fact id rather than rewriting a
  payload. A write outside its window or after its seal is
  rejected, not silently applied.
- **Parse once.** One parse publishes an immutable parsed
  artifact that both executors read. No step re-parses bytes a
  previous step already produced, and a manifest that declares a
  re-parse is rejected. This is the performance claim, not the
  fact bag.
- **A shared type API.** `Identity`, `Usage`, `Budget`,
  `Upstream`, `Verdict` and the fact identifiers live in one
  crate consumed by both sides, rather than two structs that
  drift.
- **PPE abstractions in Praxis.** Adopt the pieces that already
  earn their keep: the capability manifest, plugin mode
  (sequential / transform / audit / concurrent /
  fire-and-forget), capability-gated typed views, hook
  metadata, and the compiled-route / dispatch split.
- **Services for PPE.** PPE's JWKS cache, session store,
  revocation clients, PDP cache and Vault client become Praxis
  services (01375), leased per generation, so a route change
  does not recreate them.
- **OTel decision traces.** The joined transport-and-policy
  decision trace is emitted as OTel spans and events, off by
  default, with a fixed attribute convention. There is no
  Praxis-side trace store; the collector is the viewer and the
  retention policy.

### Fact contract

A fact descriptor is manifest-owned. An operator can read it
(`plan explain`, `--dump-manifests`) and require presence, but
cannot change its scope, widen its write window, or move its
seal. The descriptor is part of the capability digest, so
changing it is a new capability version, not a config edit.

| Scope | Lifetime | Examples |
|---|---|---|
| `session` | across requests | taint labels, delegation chain |
| `request` | one client request | identity, upstream binding, `usage.total` |
| `iteration` | one loop round | `usage.round`, `loop.action` |
| `message` | one logical message or event | `result` text, tool result |

Granularity is a separate axis: `chunk`, `message`, `round`,
`request`. A step may read a fact only when its anchor's
granularity is at least as coarse; otherwise it must declare
`buffering: true`, and the compiler rejects it if the response
is already committed.

Three rules follow:

- **Writes are windowed and sealed.** Each fact names the phases
  it may be written in and the point after which writes stop
  (`after(step)`, `end_of(phase)`, `end_of(scope)`). A later
  segment learns a value is final from `sealed(fact)`, a
  predicate — not from the value being hidden.
- **Payloads are write-once per id.** A redaction or rewrite
  publishes a new fact (`args.redacted`), so a consumer that
  requires it cannot read the raw value. Only state slots
  (headers, counters, a status) advance versions.
- **Iteration facts are promoted, not leaked.** A loop declares
  the folds that move a round value to request scope; the frame
  seals on exit and the next iteration starts clean.

```yaml
- loop: inference
  promotes:
    - { from: usage.round, to: usage.total, fold: sum }
```

### Decision traces

A decision trace answers "why did this request get this outcome"
without a Praxis-side store. It is OTel only: one span for the
request, one child span per stage, and fact reads, writes and rule
evaluations as events on the stage span. Emission is off by default
and enabled per route with `trace.decisions: off | all`; the
collector owns retention, search and the UI.

The attribute convention is fixed, because the receiver view is
only as good as the names:

| Attribute | On | Example |
|---|---|---|
| `praxis.plan.digest` | request span | `sha256:…` |
| `praxis.route` | request span | `llm:*` |
| `praxis.stage` | stage span | `pre_invocation` |
| `praxis.step` | stage span | `require-3f2a` |
| `praxis.verdict` | stage span | `allow`, `deny`, `redact`, `pending` |
| `praxis.reason.code` | stage span, on deny | `session_tainted` |
| `praxis.rule.id` | stage span | `require(role.llm)#4` |
| `praxis.fact.id`, `.version`, `.producer` | event | `usage.estimate`, `1`, `token-count` |
| `praxis.fact.value_hash` | event | `sha256:…` |

A deny sets `status = error` and `error.type = praxis.deny`; it is a
decision, not an exception. Span names are bounded
(`policy.stage`, `transport.step`), with the rule id in an
attribute — never `require(role.llm)` as a span name.

Facts record id, version, producer and a value hash by default. A
fact opts into value capture with `trace: plain`; secret-typed facts
cannot opt in. Subject ids and claims never go into baggage.

No trace store, admin endpoint or replay ships in v1. Two fields are
kept anyway — the plan digest, and the fact versions and hashes — so
a receiver-side replay can reconstruct a decision later without
re-instrumenting. The collector is expected to tail-sample so a deny
is not lost to head sampling. The durable compliance record remains
the audit log (00784); a trace is the "why", not the proof.

### Parse once, share the artifact

Today `token_count`, `token_rate_limit` and `policy` each parse the
request body, and the policy engine then rebuilds its own view from
CMF and extensions. That is three parses and a rebuild for one
request.

The merged plan makes the parsed request a fact:

- one capability or host service parses the body and publishes an
  immutable `ParsedRequest`: the CMF message, the `LlmRequest`
  parts, usage estimate, tool arguments and result;
- both executors read that fact; neither may read raw bytes to
  reconstruct what it already holds;
- the artifact is shared by `Arc`, so reuse across a transport step
  and a policy stage is a pointer copy, not a parse;
- a step that works on chunks (a stream redactor) reads the chunk,
  not the parsed artifact.

The compiler rejects a manifest that declares a re-parse of a fact
another step already produced. That is the anti-regression rule.
The win is deleting two of the three parsers; the fact bag itself is
bookkeeping measured in tens of nanoseconds.

Two costs stay explicit:

- **buffering**, when a step needs the whole message. It is opt-in
  via `buffering: true`, and the anchor rule rejects it otherwise.
- **bookkeeping**: fact writes and reads, scope push/pop, and
  sealing. These are bounded and benchmarked, not assumed.

The comparison harness (`xtask/comparison`) gains a `praxis-plan`
config beside the existing praxis, Envoy, nginx and HAProxy ones.
The gate is relative: a config with no policy and no tracing stays
within noise of today, and a policy config is no slower at p99 than
today's three-parser path. `trace.decisions: off` and an
unsubscribed tap are guard branches.

### Cost model

Three classes, and only two are on the request path:

| Class | When | Examples | Budget |
|---|---|---|---|
| compile | load / reload | parse YAML, resolve groups, topo-sort, validate, manifest digest, bind services | once per generation; never per request |
| per request | every request | generation lookup, fact read/write, scope push/pop, seal, policy stage, dispatch | bounded and benchmarked |
| per event | every chunk or loop round | per-chunk redaction, per-round facts, iteration scope | multiplied by stream or loop |

The rules that keep it there:

- **Compile work never runs per request.** No sorting, validation,
  or manifest lookup on the hot path.
- **Publication is lock-free for readers.** The generation is
  `arc-swap`ped; the per-request lookup is a load, not a lock.
- **Facts hold parsed values**, so no step re-parses (the parse-once
  rule above).
- **Sealing is a per-phase group walk**, not a check on every write.
- **A pure predicate reads the bag directly**, without entering
  plugin dispatch.
- **Buffering is the only cost that changes the shape of a request.**
  It is opt-in and visible in `plan explain`.
- **Tracing and tap are guard branches when off.** `off` is one
  atomic check, as 00792 already requires.
- **Allocations are budgeted**, not just latency. At high request
  rates, allocs/request matters more than nanoseconds: pre-size maps,
  intern fact ids, reuse scope frames.

The micro-bench set lives with the existing criterion benches: fact
publish and read, scope push/pop, a stage over N predicates, and
seal over N facts. The end-to-end gate is the comparison harness
above, reporting allocation count alongside p50 and p99.

### Goals

- One document, one validation pass, one published generation
- One ordered lifecycle that both filters and policy rules use
- Typed, scoped facts as the only channel between the two executors
- One parse per request, shared by both executors
- Compile-time work stays out of the request path
- Streaming and loops expressible without a second lifecycle
- One shared type API used by a filter and a plugin alike
- Long-lived resources owned by services, not filters
- A decision visible in a trace explains itself, not just its outcome

### Non-Goals

- Replacing APL, the PDP dialects, or the decision model
- xDS-style partial updates; a generation is published atomically
- Per-route service instances
- Migrating existing configs in one step
- A new request executor
- A Praxis-side trace store, admin trace endpoint, or replay in v1

## Why?

### Motivation

**Three parsers, three decisions.** `token_count`,
`token_rate_limit` and `policy` each parse the request body and
decide independently. `require(...)` evaluates a second view of
the same request. `filter_metadata` is untyped and unowned, so a
fact computed by one filter dies at the next boundary.

**Two documents that cannot see each other.** The chain cannot
validate the policy, and the policy cannot order against the
chain. The mitigation is prose in comments — "this must run
after the router" — which is a runtime incident waiting to
happen, not a check.

**PPE carries a parallel lifecycle.** It re-implements phases,
state and resource ownership inside one filter. Its JWKS cache,
session store and PDP caches are built per filter instance, so
an unrelated reload flushes them.

**Extensibility stops at the chain.** A filter cannot declare
what it produces or needs, so adding one is a manual splice. A
plugin cannot be placed by data dependency at all.

The cost is not only duplicated work. It is that the two halves
can disagree about the same request and nothing catches it until
a decision is wrong.

### User Stories

- As an operator, I want one file to validate and one generation
  to publish, so a bad order fails the load instead of a request.
- As a filter author, I want my declared facts to place me, so I
  do not need to know the splice index.
- As a policy author, I want `require(role.llm)` to read the
  usage the pipeline already computed, so I am not re-parsing.
- As a plugin author, I want one `Identity` and one `Usage` type,
  not two that drift.
- As a platform engineer, I want the JWKS cache to survive a
  route change.

### Open Questions

- Which repo owns the fact schema and its versioning — a shared
  crate, or PPE's extension catalog extended with transport
  facts?
- Do non-HTTP phases (TCP connect, WebSocket frames) reuse the
  `message` scope, or need a `connection` scope of their own?
- Does `http.complete` run once per iteration or once per
  request? The scope model needs one answer before
  `usage.total` can be specified.
- After the response is committed, does a deny terminate the
  stream, or only annotate it?
- Is in-place payload revision ever acceptable, or is every
  transform a new fact id?
- Do decision events ride as span events on a stage span, or as
  OTel log records correlated by `trace_id`? The convention is the
  same; backend ergonomics differ.
- Is collector tail sampling an acceptable prerequisite for
  retaining denies, or must the SDK guarantee it?
- Who owns the parse: a capability step, a host service, or the
  transport layer before the plan runs?
- Is the parsed artifact a fact (typed, scoped, versioned) or a
  side-channel `Arc` outside the bag? A fact gives provenance; a
  side channel is cheaper.
- One fact map with scope tags, or per-scope maps with a parent
  walk? The first is one lookup; the second is cheaper to seal.
- Is the performance budget absolute (microseconds) or relative
  (percent of the no-policy baseline)? Relative is fairer across
  hardware.
- How long do `run(x)` and the `capabilities:` list remain
  accepted as compatibility sugar, and what does `--validate`
  report for them?
