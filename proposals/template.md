---
issue: # REQUIRED - full URL of the original issue
status: proposed
repos:
  - # affected repos (e.g. praxis, operator)
authors:
  - # github handles of proposal authors
graduation_criteria:
  - # conditions that must hold before status advances
stakeholders:
  - # github handles of key stakeholders
# experimental_impl: # add link when prototype is ready
# experimental_exempt: false
# experimental_exempt_reason: ""
# supersedes: # ENH number if this replaces another proposal
# related:
#   - # ENH numbers or URLs of related proposals
# epic: # link to coordinating EPIC issue if part of a group
---

# Title

## What?

Brief description of the feature or change.

### Goals

- Goal 1
- Goal 2

## Why?

### Motivation

Why this change is needed.

### User Stories

- As a [role], I want [capability] so that [benefit].

## How?

> **Note:** do not include this section in the first
> PR. Submit What? and Why? first. Add How? in a
> follow-up PR after the proposal direction is
> accepted.

### Experimental Phase

> Before implementation begins, prototype in the
> [experimental repo]. Add the `experimental_impl`
> field to frontmatter once the prototype is ready.
>
> If this proposal cannot use the experimental repo
> (e.g. core infrastructure, operator changes), set
> `experimental_exempt: true` and provide a reason.
> See [experimental-phase.md] for details.

[experimental repo]: https://github.com/praxis-proxy/experimental
[experimental-phase.md]: ../docs/experimental-phase.md

<!-- During v0.x.x, choose one of the two formats
     below. After 1.0, the full design format is
     required. -->

<!-- Option A: PR list (v0.x.x only) -->

### Implementation

- [#NNN](link) - brief description
- [#NNN](link) - brief description

<!-- Option B: full design (always accepted) -->

### Requirements

- Requirement 1
- Requirement 2

### Design

Technical design and architecture details.
