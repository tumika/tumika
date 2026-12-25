# Threat model

Read this before writing, reviewing or triaging code that touches access, secrets, personal data,
logging, untrusted input or network exposure. To report a vulnerability, see
[SECURITY.md](../SECURITY.md).

Go paths under `internal/` are in `source/daemon/`. ADRs are in [adr/](adr/).

## What this is and where it runs

tumika is a self-hosted personal assistant daemon. One person installs it on their own machine: under
systemd as the unprivileged account `tumika` on Linux, as a LaunchAgent in their own session on macOS,
or in a container. It serves an HTTP API, on loopback unless told otherwise, stores its state in one
SQLite file, holds the credentials of LLM providers and updates itself. A macOS tray app
(`source/desktop`) is a client of that API. This repository also builds, signs and publishes the
releases that installed daemons and apps apply to themselves.

## What we protect

1. The release signing key and the app updater key: they decide what every installed daemon and app
   runs (ADRs 0009 and 0010).
2. Provider credentials: a Claude subscription token lasts about a year and cannot be scoped, and an API
   key spends money.
3. The master key that seals those credentials (ADR 0002).
4. The API token, which grants everything the API can do.
5. The operator's billing: a run meant for the subscription must never reach API billing (ADR 0001).

## Who is trusted

- **The maintainers of this repository**, to merge and to release.
- **The operator**: the person who installs, configures and runs tumika on a machine, with everything
  their own account and an administrator can do there.
- **Whoever presents the API token**, with the whole API. There is one token and no lesser role
  (`internal/api/middleware.go`).
- **Holders of the compiled-in release keys** (`internal/platform/release/keys.go`), to say what a
  release contains (ADR 0009).
- **Anthropic's release key**, to say which `claude` binary is genuine (ADR 0001).
- **The owner's own tools**, `gt`, `toleo`, `lydite`, `inforge` and `agentic-toolkit`, which CI may run at
  a moving version as long as they keep the same owner.

Not trusted: other user accounts on the same computer, pull request content, forks, issue text and
anything fetched from the network. That includes the host that serves releases: a client believes a
document only for its signature.

Trust in a party does not extend to the content of a change under review. That is untrusted whoever
wrote it.

## Untrusted input

| Input | Enters at | Before it is used |
|---|---|---|
| A pull request, a fork or an issue | `.github/workflows` | a fork's code runs without a stored secret, and no title, body or branch name is spliced into a script |
| HTTP requests | `internal/api` | the checks under Entry points, a bounded body and strict JSON |
| Release documents from `get.tumika.org` | `internal/platform/release`, `source/desktop/src-tauri/src/bomsig.rs`, `scripts/install-daemon.sh`, `scripts/install-app.sh` | the signature is verified before the document is parsed, and it must describe the release or channel asked for |
| A release label or channel | `internal/platform/release/bom.go`, `source/desktop/src-tauri/src/pairing.rs` | matched against the strict pattern before it forms a URL |
| A downloaded daemon binary | `internal/service/update.go` | the SHA-256 from the signed document, then a pre-flight run, before it replaces anything |
| A downloaded app archive | `source/desktop/src-tauri/src/update.rs`, `scripts/install-app.sh` | the updater checks its signature against the key in `tauri.conf.json`; the installer checks the SHA-256 from the signed document |
| A downloaded `claude` binary | `internal/platform/provider/claudecode/release.go` | the SHA-256 from the manifest signed by Anthropic |
| A `claude` version in an install request | `internal/platform/provider/claudecode/install.go` | `validateVersion`, before it reaches a path or a URL |
| Text a provider or the `claude` process returns | the drivers in `internal/platform/provider` | `logging.Redact` and a length limit before it is stored or returned |
| The ref an edge build names, and everything that build produces | `.github/workflows/edge.yml` | runs only in jobs with no secret and no write token; the output is handled as data and its file names checked by `scripts/edge-check-artifact.sh` (ADR 0009) |

## Entry points

| Entry point | Who can reach it | The check in front |
|---|---|---|
| Every `/v1/` route | whoever can reach the listening address; loopback by default | `Host` allowlist, `Origin` check, then the bearer token, in that order (`internal/api/middleware.go`). No route is exempt, `/v1/health` included |
| The `tumika` command | whoever can open the state directory | directories are `0700` and the fallback key file is `0600` (`internal/platform/paths`, `internal/platform/secrets`) |
| The app's one-shot update endpoint | processes on the same Mac | an ephemeral loopback port that answers one request and carries no secret (ADR 0011) |

The daemon does not start serving without a token configured. The `Host` check is the defence against DNS
rebinding, and no CORS header is ever set.

## Rules for CI and releases

- A stored secret must be used only through a GitHub environment, and only one protected to `main`. A tag is
  no exception. The per-job `GITHUB_TOKEN` is not a stored secret.
- Every third-party action, tool or download in CI must be pinned.
- Every release must go through toleo: merging the release pull request on `main` is the release, and no tag
  triggers one. This repository does not meet that yet;
  [#177](https://github.com/tumika/tumika/issues/177) tracks it.

## Logs, errors and telemetry

- Opaque internal IDs may be logged. A method that takes an ID assumes it is given an opaque one, so that
  ID is safe to log; passing an email address, a name or other contact detail as an ID is the caller's
  error.
- IP addresses may appear in the daemon's logs and in audit records.
- A request or user object may be logged only when redacted.
- Credentials, session and reset tokens and contact details, email addresses included, are never logged.
- A credential never reaches a log, an API response or the disk unsealed. The API returns
  `domain.CredentialMeta`, never `domain.Credential`. The rule, and the few places a secret may
  exist, are in
  [never-log-or-return-a-credential-secret](../agentic/rules/never-log-or-return-a-credential-secret.md).
- A new API token is printed once, to standard output, and never through the logger.
- An unexpected error is logged, and the response says only `internal error`
  (`internal/api/api.go`).
- The redacting log handler is a backstop for mistakes. It does not make it acceptable to pass a secret
  to a log call.

## Mechanisms to reuse

- **Redaction**: `logging.Redact` and the handler in `internal/platform/logging`. Text from a terminal
  goes through `Redact` too, because a token there can be split across lines.
- **Sealing**: `internal/platform/secrets`. Every seal and open is bound to `provider_id|kind`.
- **The API token**: `AuthService` in `internal/service/auth.go` mints and compares it; only its hash is
  stored. `internal/platform/tokencustody` is the only writer of its Keychain copy.
- **Starting `claude`**: the one constructor in `internal/platform/provider/claudecode/command.go`, which
  sets a minimal environment and refuses settings files.
- **Verifying a release**: `VerifyBOM` and `OpenBOM` in `internal/platform/release/bom.go`, and
  `bomsig::verify` in the app.
- **The app's calls to the daemon**: from Rust only. The token never reaches the webview (ADR 0005).

## Accepted risks

| Risk | Why it is accepted | Holds as long as |
|---|---|---|
| The account the daemon runs as can replace the binary it runs next | an update needs no root, and that account already owns the database and the credentials (ADR 0003) | the account is unprivileged and what is fetched is verified before it is installed |
| In a container without `TUMIKA_MASTER_KEY`, the master key is a file beside the database | a container has no key store (ADR 0002) | the file is `0600` and `/v1/health` reports the backend in use |
| An operator can open the API to the network, where the API token and a submitted credential travel unencrypted | the operator decides which network that is | the default is this computer only, opening it is an explicit choice, and the daemon warns when it is open (`internal/daemon/daemon.go`) |
| An edge daemon runs builds nobody reviewed and can move to an older version | that is what the channel is for (ADRs 0007 and 0009) | the operator chose `edge`; the default is `stable` |
| The app's updater accepts a plain-HTTP endpoint | the app hands the updater its decision over loopback (ADR 0011) | the endpoint is the app's own `127.0.0.1` address and the archive's signature is still checked |
| Dependabot's patch and minor updates merge without a person reading them | the waiting period gives a bad release time to be found | the waiting period and passing checks stay, and a major update needs a person |
| Once added, a dependency is trusted in every job, its install scripts included, even where a job publishes or signs | adding a dependency means vetting it | it was vetted when it was added |

## Out of scope

- Programs running as the operator's own account, and an administrator of the computer. Another user
  account on it is in scope.

## Judging a finding

1. Does the attacker it needs already hold a trusted position above, without going through a change
   under review? Then it is a correctness bug at most, not a vulnerability.
2. Does untrusted input reach something it can harm, without the handling stated above? Then it is a
   vulnerability.
3. Is its whole harm an accepted risk, under the stated condition? Then it is settled.
4. Is it not covered here? Say so, and judge it on its own.
