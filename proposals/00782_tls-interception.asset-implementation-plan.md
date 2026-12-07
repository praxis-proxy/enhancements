# TLS interception for forward-proxy tunnels: implementation plan (praxis-proxy/praxis#782)

Plan for [praxis-proxy/praxis#782](https://github.com/praxis-proxy/praxis/issues/782),
written 2026-12-03 against upstream `main` at `c17eea0b` and Pingora fork
0.11.4. Nothing here is implemented or prototyped. Costs marked
*unmeasured* are estimates.

This is an asset of [00782_tls-interception.md](00782_tls-interception.md).
It is How? material, drafted before that section so the design can be
reviewed before code is written.

![Issue 782 plan: TLS interception on the forward-proxy data path](00782_tls-interception.asset-data-path.svg)

## Summary

Today a CONNECT tunnel on a forward-proxy listener is an opaque byte relay:
filters see the CONNECT request and nothing after it. This plan lets an
operator choose destinations whose tunnels Praxis decrypts. For those, Praxis:

1. answers the client's TLS handshake with a certificate it mints for the
   CONNECT host, signed by an operator-supplied CA that the clients trust;
2. runs each decrypted request through the listener's existing filter
   pipeline;
3. re-encrypts the request to the origin, verifying the origin's certificate.

Tunnels not chosen for interception behave exactly as today. The work is a
proposal plus four PRs, behind a new experimental `tunnel-interception` cargo
feature that implies `forward-proxy`. The second PR inspects plaintext HTTP
inside tunnels, a step praxis-proxy/praxis#782 doesn't ask for. It lets the Pingora plumbing be
reviewed apart from the TLS and CA code; see
[Implementation stack](#implementation-stack).

## Where this starts

- **Shipped for praxis-proxy/praxis#781**, behind the experimental `forward-proxy` feature:
  - the config block and open-relay validation (praxis-proxy/praxis#1477)
  - the CONNECT runtime (praxis-proxy/praxis#1479)
  - absolute-form forwarding (praxis-proxy/praxis#1480)
  - examples and end-to-end tests (praxis-proxy/praxis#1484)
- **A proposal comes first.** praxis-proxy/praxis#781 settled that interception is a separate
  feature with its own proposal: [00782_tls-interception.md](00782_tls-interception.md).
- **Building blocks already in the tree:**
  - rustls runs on the OpenSSL provider in every build (`rustls-openssl` in
    the workspace `Cargo.toml`), and `praxis-protocol` already depends on the
    `openssl` crate. Minting with `openssl` leaves the FIPS story unchanged.
  - The tunnel pump (`pump<D, U>` in `handler/connect/tunnel.rs`) accepts any
    `AsyncRead + AsyncWrite` as its far end.
  - Absolute-form forwarding already builds a verified TLS upstream for a
    client-named `https` destination (`build_destination_upstream` in
    `handler/connect.rs`).
  - Pingora's `ServerApp::process_new` serves HTTP over any `Stream`, and the
    `IO` trait's `as_any()` lets a handler downcast its stream.
- **Prior art:** Cortex's Go TLS bridge (`rossoctl/cortex`, `core/tlsbridge`,
  read at `4c48340`). Its certificate minting carries over almost step for
  step; its default of passing traffic through unread when interception fails
  does not. See [Prior art: Cortex](#prior-art-cortex).

## Goals and non-goals

Goals (the requirements in praxis-proxy/praxis#782):

- Mint a certificate per destination host, signed by an operator-supplied CA,
  and cache it.
- Let the operator choose interception or passthrough per destination,
  including a bypass for certificate-pinned services.
- Send decrypted requests through the same `HttpFilter` pipeline as
  reverse-proxy traffic.
- Re-encrypt to the origin with full certificate verification.
- Log every decision (intercepted or passthrough, with the reason).
- Protect the CA key: file permissions, no logging, zeroized buffers.

Also in scope, though praxis-proxy/praxis#782 doesn't ask for it: inspecting plaintext HTTP inside
a CONNECT tunnel, on ports the operator lists as plaintext. It lands first
(PR 2) and is the same path minus TLS. Some clients do send plain HTTP through
CONNECT, such as `ws://` WebSockets and `curl --proxytunnel`.

Not in v1:

- HTTP/2 inside an intercepted tunnel. The proxy offers only `http/1.1`; see
  stage I7.
- HTTP/2 CONNECT to the proxy itself (praxis-proxy/praxis#1734).
- A fail-open mode.
- Hot reload of the CA, and generating a CA (Cortex's `generate_ca`).
- Filters deciding which tunnels to intercept.
- Client certificates (mutual TLS) through to the origin. They can't cross an
  intercepted tunnel, so such destinations belong on the passthrough list.

## The data path, stage by stage

The labels match the diagram:

- **A–D** are built once when the listener loads.
- **R1–R6** are the shared front of every CONNECT.
- **P1–P3** are the passthrough lane.
- **I1–I13** are the intercept lane.

### Built at listener load

**A. Config load and validation (changed).** A new
`forward_proxy.interception` block with a `tls` sub-block; see
[Configuration](#configuration). Code goes in
`crates/core/src/config/forward_proxy.rs` (or a sibling `interception.rs`),
with validation in
`crates/core/src/config/validate/forward_proxy.rs`.

**B. Interception CA and leaf minter (new).** A new module,
`crates/tls/src/intercept.rs`, behind the feature. See
[Certificate minting](#certificate-minting).

**C. Origin trust roots (new).** Pingora's rustls connector builds a peer's
root store from that peer's CA list alone
(`pingora-core/src/connectors/tls/rustls/mod.rs`), so a peer CA list
*replaces* the system roots rather than adding to them.

- `upstream_ca_bundle` should add to the system roots. So the platform roots
  and the bundle are merged into one `CachedCaCerts` at load, once.
- `CachedClusterTls` can only be built from files today (`try_from_config`).
  It needs a constructor that takes an SNI and an already-loaded
  `Arc<CachedCaCerts>`.
- Without a bundle, intercepted origins use the system roots, as absolute-form
  `https` forwarding does today.

**D. Inner HttpProxy (new).** `wire_service` (`handler/mod.rs`) builds a
second `HttpProxy` with a second `PingoraHttpHandler`.

- It shares the listener's pipeline `Arc<ArcSwap<FilterPipeline>>`,
  lifecycle handle, listener name and overload signal, so a reload reaches
  decrypted requests.
- It shares the `ForwardProxyRuntime`, which becomes an `Arc`.
- Its server options refuse CONNECT (the fork answers 405) and leave `h2c`
  off. It takes no connection semaphore, because the outer connection already
  holds a permit.
- There is one per listener, not one per tunnel: building a Pingora
  `Connector` loads the platform roots each time.
- The outer handler reaches it, together with B and C, through a new
  `InterceptRuntime`.

### Per CONNECT: the unchanged front (R1–R5)

These stages don't change:

- R1, the client connection
- R2, the Pingora HTTP session
- R3, the pipeline snapshot and `request_filter` dispatch to `connect::handle`
- R4, the CONNECT pipeline from praxis-proxy/praxis#1479 (inbound admission, request-head phase,
  request filters, the empty body's end of stream)
- R5, the `allow_destinations` gate

The CONNECT pipeline still runs once per CONNECT, and its refusals still
answer the CONNECT.

**R6. Interception decision (new).** In `open_tunnel` (`handler/connect.rs`),
after `allow_destinations` approves:

1. A port in neither `plaintext_ports` nor `tls.ports` passes through
   (reason `port`).
2. Otherwise the most specific match across the `intercept` and `passthrough`
   lists decides, with `SniMatcher` semantics: exact over wildcard, longest
   suffix first. The reason is `intercept_rule` or `passthrough_rule`.
3. With no match, `default` decides (reason `default`).

The list that holds the port fixes the tunnel's transport, TLS or plaintext,
and the transport is recorded in `TunnelMeta`. No tunnel bytes are read to
choose it; see I4.

An IP-literal destination matches no host rule, so `default` decides. Clients
send no SNI for IP addresses, so that leaf gets an IP SAN. The decision is
logged as `tunnel_interception_decision`, with destination, client, decision
and reason.

### Passthrough lane (P1–P3, unchanged)

`dial_destination` resolves and dials with the private-IP guard, response
filters run on the 200, and the pump relays opaque bytes to a `TcpStream`.
This is the praxis-proxy/praxis#1479 path as it is.

### Intercept lane

**I1. Resolve and check, no dial (changed).** `dial_destination` is split
into resolve-and-check and connect.

- The intercept path still runs the bounded resolver (`resolve_destination`)
  and the private-IP guard before the 200, answering 502 on failure. It opens
  no TCP connection.
- The first address that passes the guard is kept in `TunnelMeta`. Decrypted
  requests reach the origin through Pingora's connection pool, dialed at that
  address, so a later DNS answer can't move them.
- Consequence: an unreachable origin now gets a 200 to the CONNECT, then a
  502 inside the TLS session, instead of a 502 to the CONNECT itself. See open
  question 3.

**I2. Response filters on the 200 (reused).** `write_established` writes the
200, then the fork's tunnel mode takes over, as today.

**I3. Pump into an in-memory duplex (changed).**

- `tokio::io::duplex` gives two connected halves.
- `pump(session, &mut outer_half, idle_timeout, max_duration)` runs unchanged,
  in the same task as the inner session (I4–I13) that owns the other half. A
  dropped request drops both.
- The idle timeout, max duration and half-closes still govern the whole
  tunnel. When the pump ends, the inner session gets EOF and is dropped after
  a short grace period.
- Cost: one extra copy per byte (unmeasured). A later fork change could hand
  over the client socket, with its buffered bytes, after the 2xx and remove
  that copy.

**I4. Transport from the port (new).** The transport R6 recorded picks the
path. The client can't choose it.

- **A TLS port** (in `tls.ports`) goes to I5. rustls refuses anything that
  isn't a ClientHello, so plaintext HTTP sent to a TLS port fails the
  handshake (reason `not_tls`). It never reaches the pipeline or the origin.
- **A plaintext port** (in `plaintext_ports`) skips I5 and goes to I6. The
  inner session's parser answers bytes that aren't HTTP, a ClientHello
  included, with 400.
- **Why not detect TLS from the first bytes.** Then the client would choose the
  upstream's transport. A client that sent plaintext on a TLS port would have
  its request, and any secret a filter such as `credential_injection` added to
  it, sent to the origin in cleartext. With the transport fixed by the port, a
  TLS port's requests always reach the origin over verified TLS (I11).

**I5. TLS termination with a minted cert (new).** Each tunnel gets a
`rustls::ServerConfig`.

- It is built from the installed provider, so FIPS checks apply as they do
  for listener TLS.
- No client authentication. ALPN offers only `http/1.1`. Extended Master
  Secret is required, as on listeners. The session cache is shared across
  tunnels.
- **SNI enforcement.** The resolver (`TunnelCertResolver { host, cert }`)
  returns the cert only when `client_hello.server_name()` is absent or equals
  the CONNECT host (ASCII case-insensitive, trailing dot ignored). Otherwise
  the handshake fails with reason `sni_mismatch`.
- **Minting happens before the handshake.** The request task awaits the cert
  from B, because the CONNECT host is already known, rather than minting
  inside rustls' callback. B signs on the blocking pool, not on the request
  task; see [Certificate minting](#certificate-minting).
- The handshake runs through Pingora's
  `Acceptor::from_server_config(..).tls_handshake(..)` under a 10-second
  timeout. The timeout also bounds a client that sends nothing, such as a
  server-first protocol like SSH.
- **Failure reasons** come from rustls' typed errors:
  - an `AlertReceived` of `UnknownCA`, `BadCertificate` or
    `CertificateUnknown` is `client_rejected_ca`;
  - an `InvalidMessage` error, from bytes that aren't TLS such as plaintext
    HTTP, is `not_tls`;
  - EOF is `client_hung_up`;
  - anything else is `handshake_failed`.
- The `client_rejected_ca` warning includes the CA's SHA-256 fingerprint (as
  `openssl x509 -noout -fingerprint -sha256` prints it) and the cert path.
  This is Cortex's most useful diagnostic: it tells an operator which CA file
  a client should have loaded.
- Building a `ServerConfig` per tunnel involves no cryptography (unmeasured).
  If it shows up in profiles, cache one per host next to its cert.

**I6. `InterceptedStream` (new).** It implements Pingora's `IO` traits by
delegating to the stream under it.

- That stream is a `TlsStream` over the duplex half, or the duplex half
  itself for a plaintext tunnel.
- For a TLS tunnel, `Ssl` comes from the TLS stream, so `ctx.downstream_tls`
  is true and the TLS digest describes the minted session. A plaintext tunnel
  reports no TLS.
- `GetSocketDigest` returns the outer connection's digest, so
  `client_addr`, `server_addr`, `ip_acl` and the local address from praxis-proxy/praxis#1720
  report the real client, not the duplex.
- It carries `Arc<TunnelMeta>`: destination host and port, the transport, the
  checked dial address, the outer listener's TLS peer identity, and a tunnel
  id for log correlation.

**I7. Inner HTTP session (new).**

- The inner proxy D runs `ServerApp::process_new` on the boxed
  `InterceptedStream`, and is called again each time it hands the stream back
  for keep-alive.
- Pingora hooks don't receive the server's shutdown watch, so the loop gets
  one that never fires. Opaque tunnels already ignore graceful shutdown, as
  documented on `max_duration_secs`.
- HTTP/1.1 only in v1. `HttpSession::stream()` returns `None` on HTTP/2, so
  an HTTP/2 handler can't reach `TunnelMeta`. The follow-up is either a
  registry keyed by the socket-digest `Arc` or an extension slot on
  `SocketDigest` in the fork.

**I8. Intercepted-request dispatch (changed).** At the top of
`request_filter` (`with_body.rs`), before the CONNECT branch:

```rust
session.as_downstream().stream()
    .and_then(|stream| stream.as_any().downcast_ref::<InterceptedStream>())
```

When that finds a tunnel:

- **The request must name the CONNECT host.** Its `Host` (or an absolute-form
  authority) must be the CONNECT host. Anything else gets **421** (RFC 9110
  §15.5.20), so `Host`-based domain fronting fails. Authority parsing is
  reused from `forward_destination`.
  - A port, when present, must be the CONNECT port.
  - A missing port means the default port of the tunnel's transport (443 for
    TLS, 80 for plaintext), as the `https` and `http` schemes define it (RFC
    9110 §4.2), and that default must be the CONNECT port. So
    `curl --proxytunnel http://host/`, which sends `CONNECT host:80` and then
    `Host: host`, is accepted.
- **The request context is filled in.** `TunnelMeta` is recorded in a new
  `ctx.intercepted`, and a `TunnelIntercepted` request extension lets filters
  tell decrypted requests apart.
- **Then it runs as any request:** `request_filter::execute`.
- **`execute` keeps the outer peer identity.** Today it sets
  `ctx.peer_identity` from the session's TLS digest
  (`request_filter/pipeline.rs`). For a decrypted request, that digest
  describes the minted session, which has no client certificate, so the
  outer identity would be lost. When `ctx.intercepted` is set, `execute`
  takes `ctx.peer_identity` from `TunnelMeta` instead. A filter such as
  `peer_identity_trust` then sees the client certificate the proxy listener
  verified.

A CONNECT inside a tunnel never gets here: D refuses it with 405.

**I9. The listener pipeline on plaintext (reused code, new traffic).**

- `guardrails`, `credential_injection`, and `policy` method and path rules
  now see decrypted HTTPS for intercepted destinations.
- The pipeline already ran once on the CONNECT, so rate limits and access
  logs count both. Conditions can tell them apart by method. See open question
  2.

**I10. Upstream pinning (changed).** A decrypted request always goes to the
CONNECT destination taken from `TunnelMeta`.

- `ctx.upstream` comes from `build_destination_upstream`, dialed at the
  checked address, and `ctx.upstream_is_forward_destination` is set.
  - A TLS tunnel's upstream gets TLS, with SNI set to the CONNECT host and the
    trust list from C.
  - A plaintext tunnel's upstream is plaintext, as absolute-form `http://`
    forwarding is today.
- **A route the pipeline picked is discarded.** This differs from
  absolute-form forwarding, where a pipeline-selected upstream (`router` +
  `load_balancer`) keeps control. Any upstream and cluster a filter selected
  are cleared, and the discard is logged at debug.
  - A routed cluster can be plaintext, or set `verify: false` under
    `insecure_options.allow_tls_no_verify`. Honoring it would break I11's
    verified-origin guarantee, and make the `Host` check and the checked
    address moot.
  - Decrypted requests are origin-form, so on a listener that also routes
    origin-form traffic, the `router` can match them too. Refusing such
    requests would break that listener; discarding the route doesn't.
  - Re-routing is a follow-up; see open question 4.
- There is no second `allow_destinations` check: it ran at CONNECT time on the
  same host and port, and listener config doesn't hot-reload.
- The request is already in origin form.

**I11. Origin connection, TLS verified (changed).** This stage applies to
TLS tunnels.

- D's Pingora pool and rustls verifier are unchanged; the peer carries C's
  trust list.
- A certificate that doesn't verify answers 502 inside the tunnel and is
  logged as `origin_unverified`. v1 has no option to skip verification.
- Upstream connections are pooled across tunnels per peer (address, SNI,
  trust list), as reverse-proxy connections are.

**I12–I13 (reused).**

- Response filters, body filters, trailers and D's compression module run as
  on any response. The bytes go back through TLS, the duplex and the pump to
  the client.
- Each decrypted request writes its own access record.

**Tunnel close (changed).**

- `record_tunnel_close` adds `tunnel.intercepted` and
  `tunnel.interception_reason` filter metadata next to `tunnel.close_reason`.
  The `tunnel_close` event carries the same fields.
- Byte counts stay on the client side of the tunnel, so they are TLS bytes
  when intercepted.

## Configuration

```yaml
listeners:
  - name: egress
    address: 127.0.0.1:3128
    protocol: http
    filter_chains: [egress]
    forward_proxy:
      enabled: true
      allow_destinations:
        - host: "*.openai.com"
          port: 443
        - host: api.anthropic.com
          port: 443
      interception:
        default: passthrough
        intercept:
          - host: "*.openai.com"
          - host: api.anthropic.com
        passthrough:
          - host: files.openai.com
        tls:
          ports: [443]
          ca:
            cert_path: /etc/praxis/intercept-ca/tls.crt
            key_path: /etc/praxis/intercept-ca/tls.key
          leaf_validity_secs: 86400
          cache_entries: 1024
          upstream_ca_bundle: /etc/praxis/origin-roots.pem
```

Each port that interception can apply to is listed once, with the transport
its tunnels carry: `plaintext_ports` for plaintext HTTP, `tls.ports` for TLS.
A port in neither list tunnels as today, which is why there is no exclusion
list. Putting the TLS ports inside `tls` means a TLS port can't be listed
without the CA that serves it. PR 2 adds the block with `plaintext_ports`, and
PR 3 adds `tls`.

| Field | Default | Bounds | Meaning |
|---|---|---|---|
| `plaintext_ports` | `[]` | 1–65535 | Ports whose intercepted tunnels carry plaintext HTTP. Their requests go to the origin in plaintext, as absolute-form `http://` requests do. |
| `default` | `passthrough` | `passthrough` or `intercept` | Action for a host no rule matches. |
| `intercept`, `passthrough` | `[]` | `DestinationRule` entries | Host pattern plus optional port, with the same pattern rules as `allow_destinations` (DNS names, `*.` suffix wildcards, no IP literals). |
| `tls.ports` | required with `tls` | non-empty, 1–65535 | Ports whose intercepted tunnels carry TLS. Plaintext sent to one fails the handshake, so their requests reach the origin only over verified TLS. |
| `tls.ca.cert_path` | required with `tls` | | PEM: the signing CA, optionally followed by its issuers, which are served after the leaf. |
| `tls.ca.key_path` | required with `tls` | | PEM private key in PKCS#8, PKCS#1 or SEC1. RSA of at least 2048 bits, or EC P-256 or P-384. |
| `tls.leaf_validity_secs` | `86400` | 3600–604800 | A leaf is re-minted after this long; its `notAfter` is one hour later. |
| `tls.cache_entries` | `1024` | 1–65536 | Leaf cache size (LRU by host). |
| `tls.upstream_ca_bundle` | none | | PEM roots added to the platform roots for intercepted origins. |

Three ways to write it:

- **Intercept named APIs only:** `default: passthrough` plus an `intercept`
  list.
- **Intercept everything except pinned services:** `default: intercept` plus
  a `passthrough` list. This is Cortex's shape.
- **Nested rules:** as in the example. `*.openai.com` is intercepted but the
  more specific `files.openai.com` passes through.

The config fails to load when:

- the same host pattern and port appear in both rule lists (compared
  case-insensitively);
- the block lists no port, in `plaintext_ports` or `tls.ports`;
- a port appears in both `plaintext_ports` and `tls.ports`;
- a rule names a port that is in neither;
- the binary was built without `tunnel-interception`. Like `forward_proxy`
  without `forward-proxy`, the key is then rejected at parse.

An inert block (`forward_proxy.enabled: false`) is still checked, as the
rest of `forward_proxy` is.

With `tls` set, the CA is checked at listener load (stage B), because those
checks need OpenSSL. Loading fails when:

- the cert is not a CA;
- it lacks `keyCertSign`;
- the key doesn't match the cert;
- the CA has expired;
- the key file is world-readable.

Warnings (load continues):

- the CA expires within 30 days;
- the CA has no `nameConstraints`;
- an `intercept` rule names a host that `allow_destinations` can never admit.

Any relaxation, such as a fail-open mode or a looser key-file check, goes in
global `insecure_options`, not on the listener, so what is relaxed can be
audited in one place.

## Certificate minting

**Loading the CA**

- Both files are read into `Zeroizing<Vec<u8>>`, the pattern in
  `crates/tls/src/setup/loader.rs`.
- The cert is parsed with `X509::from_pem`, and any following certs become
  the served chain. The key is parsed with `PKey::private_key_from_pem`, which
  reads all three encodings.
- `x509-parser` (already a `praxis-tls` dependency) checks basic constraints
  and key usage. `X509::public_key()?.public_eq(&key)` checks the key matches.
- The key type gets a redacting `Debug`, and its contents are never logged.
  OpenSSL clears private key material when it frees it.
- At startup the log records the CA's subject, `notAfter` and SHA-256
  fingerprint.

**One leaf key per process.** An EC P-256 key is generated at startup and
loaded once into rustls (the provider's `key_provider.load_private_key`). The
resulting `Arc<dyn SigningKey>` is shared by every leaf's `CertifiedKey`.
Cortex does the same, for two reasons:

- generating a key costs more than signing a certificate;
- the leaf key lives in the same process as the CA key, so a separate key per
  leaf protects nothing more.

A restart gets a new key.

**Leaf fields**

- X.509 v3. Serial: 128 random bits, positive.
- Subject CN is the host; issuer is the CA's subject.
- SAN: `dNSName` for the host, or `iPAddress` for an IP-literal destination.
- `notBefore`: one hour ago, but not before the CA's `notBefore`.
- `notAfter`: now plus `leaf_validity_secs` plus one hour, but not after the
  CA's `notAfter`.
- Extensions: `basicConstraints` CA:FALSE (critical), `keyUsage`
  digitalSignature (critical), `extendedKeyUsage` serverAuth, a subject key
  identifier, and an authority key identifier from the CA.
- Signature: SHA-256, with ECDSA or RSA to match the CA key.

**Cache**

- `std::sync::Mutex<lru::LruCache<String, Arc<OnceCell<Entry>>>>`, keyed by
  the lowercased host and independent of port, with `tokio::sync::OnceCell`.
  `lru` is already in the lockfile through the Pingora fork.
- An entry holds `Arc<CertifiedKey>`, `refresh_at` and `not_after`, all as
  `SystemTime`. Rust's `Instant` stops during system suspend on Linux and
  macOS, as Go's monotonic clock does. Cortex hit that on laptops, so wall
  time is used here.
- **The lock is held only to look up or insert a cell**, never while signing
  and never across an `.await`.
  - A lookup takes the host's cell, or inserts an empty one, and releases the
    lock.
  - The request task then awaits `cell.get_or_try_init(mint)`. Concurrent
    misses for one host share one mint: the first runs it, the rest wait on
    the cell. Requests for other hosts don't wait at all.
  - A failed mint leaves the cell empty, so the next request retries it. An
    expired entry is swapped for a new cell under the lock, but only if the
    cell is still the one that expired, so it is replaced once.
- **Signing runs in `tokio::task::spawn_blocking`**, as DNS resolution does
  (`resolve_upstream` in `upstream_peer.rs`). A semaphore bounds concurrent
  mints to a small constant (4, unmeasured), so a burst of new hosts can't
  fill the blocking pool.
- **Why not Cortex's minting under the lock.** In Go, a goroutine waiting on a
  mutex is parked, and its thread runs other goroutines. In Tokio, a task
  waiting on a `std::sync::Mutex` blocks its worker thread. That stalls every
  task on the thread, cache hits and unrelated requests included. With
  `runtime.work_stealing: false`, no other worker can take those tasks over.
- **Costs (unmeasured):** tens of microseconds per mint with a P-256 CA,
  about a millisecond with RSA-2048 (cert-manager's default CA key), and
  several with RSA-4096. A hit costs one short lock hold. `spawn_blocking`
  adds a thread hand-off per miss, which is small next to an RSA signature.

**FIPS**

- Everything goes through the `openssl` crate, and `rcgen` stays a dev and
  bench dependency.
- Under the FIPS provider, P-256 key generation and ECDSA or RSA signing with
  SHA-256 are approved.
- `make fips-deps` must stay clean with the feature on.

## Security posture

v1 always fails closed:

| Condition | Outcome | Reason |
|---|---|---|
| The client's SNI names another host | handshake aborted; no cert is minted for the SNI name | `sni_mismatch` |
| `Host` names another host, or a port other than the CONNECT port | 421 | `misdirected` |
| Plaintext, or any other non-TLS bytes, on a TLS port | handshake fails, tunnel closed; nothing reaches the pipeline or the origin | `not_tls` |
| TLS, or any other non-HTTP bytes, on a plaintext port | 400 from the inner HTTP session, then closed | |
| A filter selects a route for a decrypted request | route discarded; the request goes to the CONNECT destination | |
| The client rejects the CA | connection closed, warning with the CA fingerprint; the next connection is intercepted again | `client_rejected_ca` |
| The origin's certificate doesn't verify | 502 inside the tunnel | `origin_unverified` |
| Minting fails | tunnel closed, error logged | `mint_failed` |
| CONNECT inside the tunnel | 405 from the inner proxy | |

**Why not fail open, as Cortex does by default.** Cortex gives up on
interception after a failure. A client that rejects the CA once gets its
later connections passed through unread, and those connections bypass
`policy`. If a fail-open mode is ever added, it should be a global
`insecure_options` flag.

**Pinning.**

- `allow_destinations` checks the CONNECT host.
- SNI and `Host` must both name that host.
- The origin is dialed at the address checked before the 200.
- Every decrypted request goes to that destination; a pipeline route can't
  move it.
- The port fixes the transport, so a TLS port's requests reach the origin
  only over verified TLS.

Together these rule out DNS rebinding and domain fronting through SNI or
`Host`. They also keep a secret that `credential_injection` adds on a TLS
port from leaving in cleartext. The private-IP guard is unchanged
(`allow_private_upstreams`).

**Distributing trust** to clients is the operator's job. The docs cover:

- `NODE_EXTRA_CA_CERTS`, `SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`,
  `CURL_CA_BUNDLE`, and the system store;
- the clients that can't be pointed at a CA, such as Go programs on macOS
  (which read only the keychain) and `gh`. They belong on the passthrough
  list;
- a `nameConstraints` extension on the CA, limiting it to the intercepted
  domains;
- Kubernetes Secret file modes. The default `0644` is world-readable and
  refused, so set `defaultMode: 0440` with `fsGroup`, or `0400`.

## Observability

- **Decision events:** `tunnel_interception_decision` (info), with
  destination, client, decision and reason (`port`, `intercept_rule`,
  `passthrough_rule`, `default`).
- **Failure events (warn):** `sni_mismatch`, `not_tls`,
  `client_rejected_ca`, `client_hung_up`, `handshake_failed`,
  `origin_unverified`, `mint_failed`.
- **Filter metadata:** `tunnel.intercepted` and `tunnel.interception_reason`
  next to `tunnel.close_reason`, readable by `access_log` and CloudEvents.
- **Metrics (PR 4):** labels stay bounded (listener, decision, reason); there
  is no host label.
  - `praxis_tunnel_interception_decisions_total`
  - `praxis_tls_interception_handshake_failures_total`
  - `praxis_tls_interception_certs_minted_total`
  - `praxis_tls_interception_cert_cache_lookups_total{result}`

  The names should follow the metrics conventions in proposal 00794.
- **Startup log:** the CA's subject, `notAfter` and fingerprint.

## Implementation stack

Step 0 is the proposal this plan supports, so that the design is reviewed
before any code is written. Then four PRs. Each has one theme and one kind of
reviewer, and the Stages column uses the diagram's labels.

| # | PR | Contents | Stages | Production lines |
|---|---|---|---|---|
| 1 | `feat(tls): mint certificates for intercepted tunnels` | CA loader and checks, leaf minter, leaf cache (one mint per host, signing on the blocking pool), SNI-pinned resolver, handshake-failure classification, Criterion bench, FIPS-mode test. A library only: no config, no behavior change. | B | ~600–750 |
| 2 | `feat(protocol): inspect plaintext HTTP inside CONNECT tunnels` | The `dial_destination` split and the `Arc` for `ForwardProxyRuntime`; the `forward_proxy.interception` block (`plaintext_ports`, `default`, `intercept`, `passthrough`) and the `tunnel-interception` feature; the inner proxy; the duplex; `InterceptedStream`; dispatch with the 421 check and the outer peer identity; upstream pinning; decision logging and tunnel-close metadata; example config and end-to-end test. | A, D, R6, I1–I4, I6–I10, I12–I13, tunnel close | ~550–650 |
| 3 | `feat(protocol): intercept TLS inside CONNECT tunnels` | The `interception.tls` sub-block with its `ports`; TLS ports routed to termination with a minted cert; IP SANs; origin verification with the merged trust list and the new `CachedClusterTls` constructor; `docs/operating/tls-interception.md`; example config and end-to-end test. | A (`tls`), C, I4 (TLS branch), I5, I11 | ~450–550 |
| 4 | `feat(metrics): observe tunnel interception` | Decision, handshake-failure, mint and cache counters; the CA fingerprint in rejection warnings; CA details logged at startup. | R6, I5, tunnel close | ~150–200 |

Every PR carries the tests for its own code. PRs 2 and 3 each add an example
config with a functional test, as `AGENTS.md` requires for new capabilities.
Each user-visible PR adds its CHANGELOG entry. The `tunnel-interception`
feature turns on `experimental` in the server crate and joins the Makefile's
`check-features` list in PR 2.

**Why plaintext comes first.** Everything Pingora-specific (the duplex,
`InterceptedStream`, the inner session, dispatch and pinning) works the same
with or without TLS. Landing it for plaintext tunnels first has two benefits:

- the riskiest design gets reviewed on its own, with an end-to-end test;
- PR 3 only adds the cryptography on top.

**Why this order.** PR 1 has no dependencies and can be reviewed alongside PR
2. PR 3 needs both. PR 4 can wait, or fold into PR 3 to make three PRs.

**Size.**

- In total, about 1,750–2,150 lines as CI counts them (rustdoc included), or
  1,150–1,450 lines of code.
- With tests, each diff runs about 1,200–1,800 lines. For comparison, praxis-proxy/praxis#1479
  merged at 4,686 added lines.

**The 500-line cap.** PRs 1–3 exceed CI's cap on added production lines.

- The count includes rustdoc and doctests, and drafts aren't checked.
- The praxis repo has `skip/` labels for changelog, commit signing and
  proposals, but none for PR size. This layout therefore needs a maintainer to
  agree to a waiver before the code is written.
- If the cap stands, each of PRs 1–3 splits in two along these seams:
  - PR 1 into the CA loader, and the minter with its cache;
  - PR 2 into the refactor with the config, and the inner session;
  - PR 3 into the `tls` config with termination, and the origin trust list.

**Without plaintext inspection.** If the maintainers would rather not ship
plaintext inspection, the layout becomes three PRs:

1. the library;
2. one interception PR of about 1,000 lines;
3. metrics.

That's fewer PRs, but the middle one is hard to review.

Every commit uses a conventional subject and is signed off and signed by the
human author.

## Testing

**Unit tests**

- Config: defaults, bounds, unknown fields, a pattern in both rule lists, no
  port listed, a port in both port lists, a rule port in neither, IP-literal
  patterns refused, round trip.
- Decision: the port gate and the transport it records, exact over wildcard
  across both lists, `default` in both directions, IP literals falling to
  `default`.
- CA:
  - valid RSA and EC CAs, and each key encoding;
  - refused: a leaf cert used as a CA, a key mismatch, an expired CA, a
    world-readable key.
- Minter:
  - SAN, key usage, EKU, basic constraints, validity clamping, and an IP SAN;
  - the chain verifies against the CA with OpenSSL's `X509StoreContext`;
  - cache hits, expiry by `SystemTime`, the LRU bound;
  - concurrent misses for one host mint once, and a miss for another host
    doesn't wait on them;
  - a failed mint is retried by the next request, and an expired entry is
    replaced once.
- Resolver: SNI absent, matching (with case and trailing-dot variants), and
  different.
- Handshake failure classification for each alert, and plaintext HTTP as
  `not_tls`.
- Host check:
  - matching ports;
  - a missing port on a TLS tunnel to port 443 and on a plaintext tunnel to
    port 80, using the request heads `curl --proxytunnel` sends for
    `https://host/` and `http://host/`. Loopback tests can't bind ports 80 and
    443, so the default ports are covered here;
  - a missing port on any other CONNECT port gets 421;
  - an absolute-form authority inside the tunnel;
  - a host mismatch gets 421.
- `execute` on an intercepted request: `ctx.peer_identity` comes from
  `TunnelMeta`, not from the inner TLS digest.

**Integration tests.** In
`tests/integration/tests/suite/forward_proxy_intercept.rs`, with
`allow_private_upstreams` because the origins are on loopback.

PR 2, plaintext tunnels to a plain HTTP origin:

- A client sends a plain GET through CONNECT. The origin receives a header a
  `headers` filter added, and the response reaches the client.
- A `policy` path deny inside the tunnel answers 403, and the next request on
  the same tunnel still works.
- A passthrough destination's bytes reach the origin untouched.
- A `Host` mismatch gets 421.
- A TLS ClientHello on a plaintext port gets 400, and nothing reaches the
  origin.
- With a `router` in the listener's chain whose route matches the decrypted
  request, the request still reaches the CONNECT destination, not the routed
  cluster.
- Through a proxy listener that requires client certificates,
  `peer_identity_trust` admits a decrypted request from a trusted client
  certificate and refuses one from an untrusted certificate.
- A CONNECT inside the tunnel gets 405.
- The idle timeout and max duration still end an intercepted tunnel.
- Each inspected request writes an access record, as does the tunnel.

PR 3, TLS tunnels, with a test CA from `rcgen` (dev-only) and a TLS origin
from the test utilities:

- A client that trusts the test CA sends a GET over TLS through CONNECT, and
  the filter-added header reaches the origin.
- For a passthrough destination, the client sees the origin's own
  certificate.
- An SNI mismatch fails the handshake.
- An origin with an untrusted certificate gets 502, and succeeds once
  `upstream_ca_bundle` names its CA.
- A client that doesn't trust the CA fails the handshake, and
  `client_rejected_ca` is logged.
- With `credential_injection` in the chain, a client that sends plaintext
  HTTP to a TLS port fails the handshake, and the origin receives nothing.

`upstream_ca_bundle` also solves origin trust in tests. No HTTPS absolute-form
tests exist yet, and this avoids the re-exec-with-`SSL_CERT_FILE` pattern in
`tls_health_check.rs`.

**Example configs.**

- PR 2 adds `examples/configs/security/forward-proxy-interception.yaml`.
- PR 3 adds `forward-proxy-tls-interception.yaml` beside it.

Each gets a functional test in `tests/integration/tests/suite/examples/`
covering every configured variant (an intercepted host and a passthrough
host). Then run `cargo xtask sync-example-readme --fix`.

**Benchmarks** (in `tests/benches`): minting with a P-256 CA and an RSA-2048
CA, and a cache hit. One more bench runs a burst of misses for new hosts with
an RSA-2048 CA, and measures two things meanwhile: cache-hit latency, and the
scheduling delay of an unrelated task on the same runtime.

**FIPS:** `make lint-fips`, `make test-fips` and `make fips-deps` with the
feature on, plus a test that mints with an approved CA and refuses an RSA-1024
CA.

**Docs:**

- `docs/operating/tls-interception.md`: creating a CA with
  `nameConstraints`, distributing trust per client runtime, passthrough for
  pinned services, Kubernetes file modes, and a warning that a plaintext
  port's requests leave in cleartext, along with any credential a filter
  injects;
- the field entries in `docs/operating/configuration.md`;
- an architecture note on the inner session;
- a CHANGELOG entry under `[Unreleased]`.

## Costs and risks (unmeasured)

- **Copying:** the duplex adds one copy per byte in each direction.
- **Per-tunnel setup:** one `ServerConfig` build per tunnel.
- **Minting:** a miss waits on a blocking-pool thread, and a burst of new
  hosts queues behind the mint semaphore. That's worst with an RSA-4096 CA.
- **Pipeline runs twice:** once for the CONNECT, once per decrypted request.
- **HTTP/1.1 only:** HTTP/2-only clients, gRPC among them, fail on
  intercepted hosts. Pass them through until HTTP/2 inside tunnels lands.
- **Clients that can't be pointed at a CA** fail on intercepted hosts. Pass
  them through.
- **Graceful shutdown:** intercepted tunnels ignore it, as opaque ones do.
  `max_duration_secs` bounds them.
- **Memory:** a 1024-entry cache of leaf certs of roughly 600 bytes each is
  small.

## Open questions

1. **Identity from the CONNECT.** Should a decrypted request see facts the
   CONNECT pipeline established, such as a principal authenticated from
   `Proxy-Authorization`, or filter results and metadata? v1 carries only the
   client address and the listener's TLS identity.
2. **The pipeline runs twice.** Is a doc note enough, or should decrypted
   requests get a chain of their own?
3. **Verify the origin before the 200?** Cortex's `fail_closed` mode sends a
   HEAD first. That costs one origin handshake per CONNECT, but a broken
   origin then gets a 502 on the CONNECT instead of a dead tunnel.
4. **Re-routing.** Settled for v1: a decrypted request always goes to the
   CONNECT destination, and a pipeline route is discarded (I10). Allowing a
   `router` to send decrypted requests to another cluster is a follow-up.
5. **Key-file check.** Is refusing world-readable keys strict enough, and
   does Kubernetes need an escape hatch? If so, as a global `insecure_options`
   flag.
6. **A generated CA** for laptop use, like Cortex's `generate_ca`?
7. **Plaintext inspection.** Is inspecting plaintext HTTP inside CONNECT
   tunnels wanted as a feature (PR 2)? If not, PR 2's plumbing can land
   exercised only by tests, or the three-PR layout applies.
8. **The 500-line cap.** Will the maintainers waive it for PRs 1–3, or should
   each split in two?

## Follow-ups

- HTTP/2 inside tunnels (a `TunnelMeta` path on HTTP/2, then the `h2` ALPN).
- CA hot reload through `CertWatcher`, clearing the leaf cache on each swap.
- Filters deciding which tunnels to intercept.
- Re-routing decrypted requests to a cluster. The routed upstream must meet
  the same checks as the CONNECT destination: verified TLS for a TLS port,
  and the destination rules.
- A fork change to hand over the client socket after the 2xx, removing the
  duplex copy.
- A fail-open mode behind `insecure_options`, if anyone asks for one.

## Prior art: Cortex

| Aspect | Cortex `core/tlsbridge` | This plan |
|---|---|---|
| CA source | cert-manager directory (`tls.crt`/`tls.key`), or `generate_ca` | Operator files |
| CA checks | Is a CA, has `keyCertSign`, matches its key | The same, plus expiry and file mode |
| Leaf key | One P-256 key per process | The same |
| Leaf fields | 128-bit serial, CN and SAN (IP SAN for IPs), serverAuth, 24 h plus 1 h | The same; validity configurable, and the `notBefore` margin wider |
| Cache | LRU 1024, TTL on the wall clock, minted under the lock | LRU and TTL the same; minted outside the lock, once per host, on the blocking pool |
| Signing | Go `crypto/x509` | The `openssl` crate (FIPS) |
| SNI | Mints for any SNI unless `fail_closed` | Always the CONNECT host |
| On failure | Fail open, with per-host and per-program skip sets | Fail closed |
| Which hosts | Every host on 443/8443 except a pass-through list | `plaintext_ports` and `tls.ports`, plus `default` and both rule lists |
| Serving decrypted traffic | Go `http.Server`/`http2.Server`, HTTP/2 included | Pingora's inner `HttpProxy`, HTTP/1.1 in v1 |
| Origin | HEAD probe before minting; system roots plus a bundle; optional insecure | Lazy, through Pingora's pool; system roots plus a bundle; no insecure option |
| With Praxis | Praxis mode keeps the Go bridge in front of a Praxis-based gateway | Native in Praxis |

Both projects are Apache-2.0, so a translation of Cortex code is
license-compatible as long as its notice is kept.

## References

- Praxis: `crates/protocol/src/http/pingora/handler/connect.rs`
  (`open_tunnel`, `dial_destination`, `build_destination_upstream`,
  `forward_egress`), `handler/connect/tunnel.rs` (`pump`),
  `handler/with_body.rs` (`request_filter`), `handler/mod.rs`
  (`wire_service`), `crates/tls/src/setup.rs` (listener `ServerConfig`),
  `crates/tls/src/cached.rs` (`CachedClusterTls`),
  `crates/core/src/config/forward_proxy.rs`.
- Pingora fork 0.11.4: `pingora-core/src/apps/mod.rs` (`ServerApp`,
  `HttpServerApp`), `pingora-core/src/protocols/mod.rs` (`IO`),
  `pingora-core/src/protocols/http/server.rs` (`stream()`),
  `pingora-core/src/listeners/tls/rustls/mod.rs`
  (`Acceptor::from_server_config`),
  `pingora-core/src/connectors/tls/rustls/mod.rs` (per-peer CA store).
- Cortex at `4c48340`: `core/tlsbridge/{ca,minter,terminator,decision,serve,upstream}.go`,
  `core/listener/forwardproxy/{bridging,tunnel}.go`.
- Issues: praxis-proxy/praxis#781 (CONNECT spike), praxis-proxy/praxis#782 (this), praxis-proxy/praxis#1734 (HTTP/2 CONNECT).
