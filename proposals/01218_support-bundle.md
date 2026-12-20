---
issue: https://github.com/praxis-proxy/praxis/issues/1218
status: proposed
repos:
  - praxis
authors:
  - Anirudh0465
graduation_criteria:
  - CLI, archive contents, redaction and partial-failure behaviour agreed
  - Implementation PRs linked from How?
  - Unit and integration tests, plus a documented example
stakeholders:
  - shaneutt
  - bartoszmajsak
epic: https://github.com/praxis-proxy/praxis/issues/1204
related:
  - https://github.com/praxis-proxy/enhancements/issues/46
---

# Support Bundle Command

## What?

A `praxis support-bundle` subcommand that collects the information needed
to troubleshoot a deployment into one sanitized `.tar.gz` archive.

### CLI

```console
praxis support-bundle -c config.yaml -o bundle.tar.gz
praxis support-bundle -c config.yaml -o -    # archive to stdout
```

- With `-o -`, only the archive goes to stdout. All messages go to stderr.
- Admin snapshots are collected only when an admin address is passed.
  Health and metrics can be served on a separate address
  (`admin.metrics_address`), so both can be given.

### Archive contents

| Item | Source |
| --- | --- |
| Version and build info | The binary running the command |
| Redacted on-disk config | Same redaction as `--dump` |
| Pipelines and stats | `/api/pipelines`, `/api/stats` |
| Health, readiness, metrics | `/healthy`, `/ready`, `/metrics` |
| Log guidance | A short text file on how to attach logs |
| Manifest | What was collected, what was not, and why |

On-disk and live data are kept in separate directories and labelled, since
the file on disk can differ from what the process has loaded.

The KV store is not collected, as it may hold sensitive values.

### Redaction

The config uses the existing `--dump` redaction. It is name-based and best
effort, so the command reminds the user to review the archive before sharing.

### Unavailable diagnostics

- A diagnostic that cannot be collected (proxy down, timeout, endpoint
  disabled, response too large) is recorded in the manifest. The rest of
  the bundle is still written.
- Every request has a bounded timeout and response size.
- If the config cannot be loaded, the bundle records the error and omits
  the config, so that no unredacted text is included.
- The command fails only if the archive itself cannot be written.

### Goals

- One command that produces one shareable archive
- Works when the proxy is down
- Usable from tools that collect over stdout

### Non-goals (deferred)

- The full running configuration
- Reload and startup findings, or anything else needing a new endpoint

## Why?

### Motivation

There is no single way to capture the state needed to help someone debug a
problem. Collecting it by hand is slow and risks sharing secrets.

### User Stories

- As an operator, I want to attach one archive to a bug report so that
  maintainers can reproduce my setup.
- As a support engineer, I want the command inside the `praxis` binary so
  that I can run it where only a release or container is available.
- As a user of collection tools, I want stdout output so that the bundle
  can be gathered without writing files in the container.
