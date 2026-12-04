---
issue: https://github.com/praxis-proxy/praxis/issues/782
status: proposed
repos:
  - praxis
authors:
  - esnible
stakeholders:
  - shaneutt
graduation_criteria:
  - The What? and Why? direction is accepted
  - How? section added to this file from the implementation-plan asset after review
  - Decision on inspecting plaintext HTTP inside CONNECT tunnels as a feature (PR 2 of the plan)
  - Decision on the 500-line cap for PRs 1-3 of the plan, or the split layout
  - The plan's open questions resolved or explicitly deferred
---

# TLS Interception for Forward-Proxy Tunnels

## What?

Let a forward-proxy listener decrypt chosen CONNECT tunnels so that the HTTP
filter pipeline can inspect the HTTPS requests inside them.

For a destination the operator selects, Praxis does three things:

1. It answers the client's TLS handshake with a certificate it mints for the
   CONNECT host, signed by an operator-supplied CA that the clients trust.
2. It runs each decrypted request through the listener's filter pipeline.
3. It re-encrypts the request to the origin and verifies the origin's
   certificate.

Every other tunnel stays the opaque byte relay it is today.

### Goals

- Mint a certificate per destination host, signed by an operator-supplied CA,
  and cache it.
- Let the operator choose interception or passthrough per destination,
  including a bypass for certificate-pinned services.
- Run decrypted requests through the same `HttpFilter` pipeline as
  reverse-proxy traffic.
- Re-encrypt to the origin with full certificate verification.
- Log each decision, intercepted or passthrough, with its reason.
- Protect the CA private key as rigorously as TLS private keys: file
  permissions, no logging, zeroized memory.

### Out of Scope

- Transparent interception. Clients must explicitly trust the interception CA.
- HTTP/2 CONNECT to the proxy, tracked in
  [praxis-proxy/praxis#1734](https://github.com/praxis-proxy/praxis/issues/1734).
- Client certificates (mutual TLS) carried through to the origin.

## Why?

### Motivation

On a forward-proxy listener, HTTPS traffic crosses a CONNECT tunnel as an
opaque byte stream, so policy can only act on the connection: the
`host:port` in the CONNECT request. Filters that need the request itself see
nothing inside the tunnel:

- `policy` method and path rules
- `guardrails`
- `credential_injection`
- `access_log` request fields

Agent runtimes already rely on inspecting inside TLS tunnels. OpenShell, for
example, does L7 inspection within TLS tunnels when an endpoint's policy
declares `protocol: rest`, to enforce method and path allow and deny rules.
Without interception, Praxis can't be the egress gateway for that kind of
policy.

The CONNECT runtime has shipped behind the experimental `forward-proxy` cargo
feature
([praxis-proxy/praxis#1477](https://github.com/praxis-proxy/praxis/pull/1477),
[#1479](https://github.com/praxis-proxy/praxis/pull/1479),
[#1480](https://github.com/praxis-proxy/praxis/pull/1480),
[#1484](https://github.com/praxis-proxy/praxis/pull/1484)). The spike for it,
[praxis-proxy/praxis#781](https://github.com/praxis-proxy/praxis/issues/781),
set interception aside as a separate feature needing its own proposal,
because it adds a CA, certificate minting and trust distribution.

### User Stories

- As an operator of an egress gateway for AI agents, I want method and path
  rules enforced on HTTPS API calls, so that an agent can reach only the
  endpoints its policy allows.
- As a security engineer, I want guardrails applied to the LLM API requests
  agents send over HTTPS, so that agent traffic gets the same checks as
  traffic through the reverse proxy.
- As an operator, I want certificate-pinned and sensitive destinations to
  bypass interception, so that those clients keep working and their traffic
  stays end to end.
- As an operator, I want Praxis to verify every origin's real certificate,
  so that interception never weakens a client's protection against an
  impostor origin.

### Security Considerations

- The CA private key needs the same protection as TLS private keys.
- Clients trust the interception CA only by an explicit deployment decision.
- Some destinations must never be intercepted. A configurable bypass covers
  them.
- The proxy validates the real origin certificate even though the client
  sees the minted one.

## Supporting Material

The design is drafted ahead of the How? section so that it can be reviewed
before any code is written:

- [Implementation plan](00782_tls-interception.asset-implementation-plan.md)
  covers:
  - the data path, stage by stage
  - configuration
  - certificate minting
  - the security posture
  - observability
  - a four-PR implementation stack
  - testing
  - open questions
- [Data-path diagram](00782_tls-interception.asset-data-path.svg) shows each
  stage of a CONNECT through Praxis, with the stages this work adds or
  changes in color.

Once the direction is accepted, the How? section will be written into this
file from the plan, as the proposal process asks.
