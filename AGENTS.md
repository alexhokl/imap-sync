# AGENTS.md

Go CLI (`github.com/alexhokl/imap-sync`) that pulls messages from one IMAP
mailbox into another, deduplicating via a local state file.

## Commands

Use `task` (Taskfile.yml), not raw `go` where a task exists:

- `task build` — `go build -o /dev/null ./...`
- `task test` — `go test ./... -coverprofile=coverage.out -covermode=atomic`
- `task coverage` — runs tests then prints `go tool cover -func`
- `task lint` — `golangci-lint run` without its limits on repeated issues
- `task sec` — `gosec -exclude-generated ./...`
- Single test: `go test ./... -run TestName -v` (single package repo, no submodules)

No codegen, no migrations, no lockfile beyond `go.sum`.

## Architecture (all files at repo root, single `main` package)

- `main.go` — CLI flag/env parsing (`IMAP_SYNC_*` env vars), builds an
  `AppConfig` (either a single implicit account from legacy `--source-*`/
  `--dest-*` flags, or multiple accounts from `--config`), and loops
  sequentially over accounts via `runAccount` (one account's errors are
  logged and don't stop the rest).
- `config.go` — multi-account YAML config: `AppConfig` (one shared
  `DestHostConfig{Host,SkipTLS}` + `[]AccountConfig`), `loadConfigFile`,
  validation, and per-account default state-file derivation from the
  account name.
- `fetch.go` — `SourceClient` (source IMAP: list folders, fetch headers/full
  messages).
- `deliver.go` — `DestClient` (destination IMAP: ensure folder, append
  message).
- `state.go` — `State` (map of mailbox -> set of dedup keys), persisted as
  JSON to each account's state file (one file per account; default
  `/state/sync-state.json` for the legacy single-account path, or
  `/state/sync-state-<name>.json` per account under `--config`; `Save`
  creates missing parent directories on demand), saved after each
  folder to avoid losing progress on interruption.
- `bufio.go` — small buffered-reader helper.
- Dedup key is derived from message headers (sha256), not IMAP UID, so
  re-syncing after a UID change doesn't create duplicates.

## Multi-account model

- One destination *server* (`dest.host`/`dest.skip_tls`) is shared across all
  accounts, but each account authenticates to it with its **own** dest
  user/pass — this is what keeps accounts' folders from colliding on the
  shared server (no folder-name prefixing needed).
- `dialSourceFn`/`dialDestFn` are package-level vars (default `DialSource`/
  `DialDest`) so tests can swap in plain-TCP dialers reaching in-process
  `imapmemserver` instances without TLS — this applies per-account now, not
  just to the destination.
- Config file credentials are plaintext; treat the file itself as a secret.
- TLS verification is skippable independently on both sides: `dest.skip_tls`
  (shared, in `dest:`) and per-account `source.skip_tls` (in each account's
  `source:` block). Both default to `false`; when set they pass
  `InsecureSkipVerify` into the respective dial's `tls.Config`. The source side
  is per-account because different accounts may point at different source
  servers. The legacy single-account path has the matching
  `--source-skip-tls` / `IMAP_SYNC_SOURCE_SKIP_TLS` and
  `--dest-skip-tls` / `IMAP_SYNC_DEST_SKIP_TLS` flags.

## Testing quirks

- Tests do **not** hit real IMAP servers. `imap_test.go` spins up an
  in-process `imapmemserver` (from `go-imap/v2/imapserver/imapmemserver`) on a
  random localhost port and dials it with `DialInsecure`/`newSourceClient`/
  `newDestClient` constructors — these test-only constructors exist
  specifically to inject a pre-dialed connection, bypassing `DialSource`/
  `DialDest` (which require real TLS).
- `main.go` has a package-level `dialDestFn` var (defaults to `DialDest`) so
  tests can swap in a plain-TCP dialer reaching the fake dest server without
  TLS.
- No external services, network, or fixtures required to run the test suite.

## Runtime behavior

- `Append` runs flags through `sanitizeFlags`, stripping `\Recent` (server-owned,
  RFC 3501 §2.3.2) and `\*`; forwarding `\Recent` makes Dovecot-style servers
  reject the whole APPEND. All other flags and the internal date pass through.
- State saves after each folder, only if that folder delivered ≥1 new message —
  a mid-run interruption loses progress only for the folder in flight.
- A folder that errors is logged; the run continues (one bad mailbox doesn't
  abort the sync).
- Credential preflight: at startup, in every mode (including `--dry-run`),
  `preflightAccounts` verifies every account's source login (dial+login+close)
  and destination login (`testDestConnection`) before any folder/headers/
  messages are pulled. Any failure aborts the whole run with exit 1 — this is
  the one case where a per-account error does NOT allow the rest to continue.
- `--dry-run`: per-folder reports the "new" count that would be delivered;
  nothing is written, state is never saved. (Dest credential verification
  happens in the shared startup preflight, not in the dry-run path.)
- Re-running without deleting the state file is safe and fast — messages are
  header-fetched first, then skipped via dedup key before any full fetch/append.

## Build/release

- `Dockerfile` builds a `scratch`-based static binary image (no shell, no
  libc) — any new dependency must be pure Go / CGO_ENABLED=0 compatible.
- `cloudbuild.yaml` + `task tag` (auto-incrementing `0.1.x` git tags) drive
  releases; tags trigger the image build/push pipeline.

