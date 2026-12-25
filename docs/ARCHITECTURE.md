# Architecture

Read this before moving a module boundary, adding a dependency between modules or adding a component.
Terms are defined in [CONTEXT.md](../CONTEXT.md), the reasons are in [adr/](adr/), and the full source
layout is in [agentic/references/architecture.md](../agentic/references/architecture.md).

## Overview

tumika is a daemon one person runs on their own machine. A single static binary installs itself under
systemd or launchd, serves a token-authenticated HTTP API, keeps its state in one SQLite file, manages
LLM providers and their credentials, and updates itself from signed releases. A macOS tray app shows
what the daemon reports. The two are the **component**s of a **release**: each has its own version, and a
signed **bill of materials** says which versions belong together.

## Code map

The daemon is the Go module in `source/daemon`; packages below are in its `internal/`.

```mermaid
flowchart LR
  app[desktop app] -->|HTTP| api
  api --> service
  runner --> service
  service -->|interfaces| repository
  service -->|interfaces| platform
  cli --> daemon
  daemon -.->|builds and wires| api & runner & service & repository & platform
```

| Where | Purpose | May not import |
|---|---|---|
| `domain` | the shared types | anything but the standard library and itself |
| `api` | HTTP: decode, call one service method, encode | `repository` |
| `service` | all business logic and every transaction boundary | `repository/sqlite`, `api` |
| `repository` | data access; interfaces here, the SQLite implementation in `repository/sqlite` | `service`, `api`, `runner` |
| `runner` | long-lived background work, today the update check | `repository`, `api` |
| `platform` | infrastructure: providers, sealing, service managers, releases, logging, paths | `service`, `repository`, `api`, `runner` |
| `daemon` | the composition root: the only package that wires implementations together | |
| `cli` | the `tumika` commands | `repository`, `api` |
| `bomgen` | builds bills of materials for `cmd/tumika-bom`, which signs them in CI | |

Outside the module:

- `source/desktop` is the tray app: a Rust core in `src-tauri` that talks to the daemon and a React
  popover in `src` that renders what the core hands it.
- `scripts` holds the two installers served from `get.tumika.org` and the release checks.
- `deploy` holds the shipped image, and a CI image that installs the daemon under a real systemd.

## Invariants

- **Invariant:** imports follow the table above. (ADR 0004, `depguard` in `source/daemon/.golangci.yml`)
- **Invariant:** a handler calls exactly one service method and does not branch on domain state.
  ([rule](../agentic/rules/all-business-logic-lives-in-the-service-layer.md))
- **Invariant:** each repository is handed to one service, and every other caller goes through that
  service. ([rule](../agentic/rules/a-repository-has-exactly-one-owning-service.md))
- **Invariant:** a CLI command calls services in-process only when it must work without a serving daemon.
  Any other command is an HTTP client. (ADR 0013)
- **Invariant:** no API route is served without the bearer token.
  (`TestNoRouteIsExemptFromAuthentication`)
- **Invariant:** what a provider can do is declared by the interfaces its driver implements, never by a
  flag or a switch on its ID.
  ([rule](../agentic/rules/provider-drivers-declare-capabilities-by-interface.md), the suite in
  `internal/platform/provider/providertest`)
- **Invariant:** a `claude` process is built in one place, with a scrubbed environment, no settings files
  and the pinned version by absolute path.
  ([rule](../agentic/rules/every-spawned-claude-process-is-credential-isolated.md))
- **Invariant:** a provider is given a finished prompt and returns validated output. It gets no tools and
  no access to a data source; tumika fetches and filters the data itself. (ADR 0001)
- **Invariant:** no package uses cgo. (the `no cgo` step in `.github/workflows/ci-build.yml`)
- **Invariant:** the schema changes only through a migration, committed with its regenerated `sqlc` code.
  ([rule](../agentic/rules/every-schema-change-ships-a-migration-and-regenerated-sqlc.md))
- **Invariant:** only `serve` resolves a pending update; no other command counts a boot or rolls one
  back. (ADR 0012, `TestACLICommandNeitherCountsABootNorRollsBack`)
- **Invariant:** the app holds no state of its own, runs the version its daemon's release names, and
  makes every daemon call from Rust. (ADRs 0005 and 0011)
- **Invariant:** no code from an edge build's branch runs in a job that holds a signing key or a write
  token. (ADR 0009)

## Boundaries

| Outside | Met by |
|---|---|
| API clients, the tray app among them | `internal/api` |
| The disk: one state directory with the database and the binaries | `internal/platform/paths`, `internal/repository/sqlite` |
| Keychain, `systemd-creds` | `internal/platform/secrets`, `internal/platform/tokencustody` |
| systemd, launchd | `internal/platform/servicemgr` |
| `get.tumika.org` and the release assets it names | `internal/platform/release`, `src-tauri/src/update.rs` |
| Anthropic: the API, the `claude` binary and its downloads | the drivers in `internal/platform/provider` |

What crosses each and who is trusted is in the [threat model](THREAT_MODEL.md).

## Cross-cutting concerns

- **Errors**: a service returns a sentinel error and `internal/api` maps it to a status and a code. An
  unmapped error is logged and answered as `internal`.
- **Settings**: a closed list in `internal/service/config.go`, stored in the database. A new setting needs
  no migration.
- **Logging**: every logger comes from `internal/platform/logging`, which redacts what it writes.
- **Updates**: the running binary stages, checks and renames the new one, then exits so that the
  supervisor starts it. The orderings that make this safe are in
  [self-update.md](../agentic/references/self-update.md).
- **Versions**: `release.yaml` holds the release label and each component's version. The label is never
  compared. (ADRs 0006 and 0008)
- **Releases**: the rule is that merging toleo's release pull request on `main` is the release. This
  repository does not meet it yet; [#177](https://github.com/tumika/tumika/issues/177) tracks it, and
  [releasing.md](../agentic/references/releasing.md) describes the present flow.
- **Copies that must agree**: the release keys and the release-label pattern are repeated in the app and
  the installers. Tests compare the app's copies and the daemon installer's key with the daemon's own.
- **Testing**: services run against in-memory fakes. A test never reaches the real Keychain.

## What this is not

- Not a workflow engine: workflows, connectors and approvals are defined in `CONTEXT.md` and not built.
- Not a multi-user service: there is one API token and no notion of a user.
- Not self-updating in a container: the image is what gets replaced. (ADR 0003)
- Not a user of the operator's own Claude Code install or its configuration. (ADR 0001)
