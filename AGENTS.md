# AGENTS.md

Self-hosted Go + SQLite bingo app with an embedded Vue 3 / Vuetify front end. See `README.md` for the user-facing overview, API table and deploy steps; this file records the traps.

## Build and test

- The front end is embedded with `//go:embed all:dist` (`web/embed.go`). `web/dist` is gitignored and must exist before any build: run `make web` once after cloning. Edit `web/src/**`, not `web/dist`.
- `make build` runs the front end build (which includes `vue-tsc --noEmit`) then the Go binary. Do not run `go build` alone to pick up front-end changes.
- `make test` is the verification gate: `go vet . ./internal/... ./web`, `go test ./internal/... ./web`, then `npm run typecheck`. It creates a placeholder `web/dist/.gitkeep` so tests work without a full front-end build.
- Focused Go tests: `go test ./internal/bingo -run TestValidateFlow` or `go test ./internal/api -run TestBingoLifecycle`. `internal/store` has no direct tests; it is covered through the service/API tests. There is no JS test suite — typecheck only.
- Tests use real SQLite in `t.TempDir()` (no mocks) and `httptest` servers; keep it that way. `internal/bingo` tests are external (`package bingo_test`) and go through `store.Open`.
- Dev loop: `go run . -addr 127.0.0.1:8080 -db bingo-dev.db` + `cd web && npm run dev` (Vite on 5173 proxies `/api` to `:8080`). `.claude/launch.json` mirrors the Go command.
- `make linux` cross-compiles static Linux binaries into `build/` for `deploy/bingo.service`.

## Architecture constraints

- Three layers with one-way dependencies through interfaces: `internal/api` (HTTP only, depends on its local `api.Service` interface) → `internal/bingo` (domain/use cases, depends on `bingo.Repository`) → `internal/store` (SQL implementation of `bingo.Repository`). Do not put business rules in handlers or SQL in `bingo`; add repository methods to the interface and implementation.
- `main.go` wires `store.Open` → `bingo.NewService` → `api.New` + `web.Handler()`. Front-end SPA fallback lives in `web/handler.go` (missing `/assets/*` must stay 404).
- JSON API contract lives in `internal/api/dto.go` and is duplicated by hand in TypeScript in `web/src/api.ts` (interfaces + endpoint methods). Change both together; `internal/api/api_test.go` asserts required response fields.
- Store uses a single SQLite connection (`SetMaxOpenConns(1)`): a `*sql.Rows` must be closed before the next query on the same store, or the query blocks. `Store.InTx` passes a transaction-bound repository; nested `InTx` calls join the existing transaction.
- Migrations are the `migrations` slice in `internal/store/store.go`, tracked by `PRAGMA user_version`. Never edit an existing entry; append a new one.
- Timestamps are stored as UTC text `2006-01-02T15:04:05.000Z` (fixed width so lexical order is chronological); use the store's time helpers.
- Routes use Go 1.22+ `mux.HandleFunc("METHOD /api/...")` patterns. Flags `-addr`/`-db` override `BINGO_ADDR`/`BINGO_DB`.

## Conventions

- UI text, validation error messages and line names (`Ligne 1`, `Diagonale ↘`, …) are French and shown to users verbatim (API errors are `{"error": "..."}` in French). Code, comments, logs, API routes and page URLs are English.
- No authentication by design; the app is meant for a trusted network.
- Front end: Vue 3 + Vuetify 4 with `vite-plugin-vuetify` autoImport, icons from `@mdi/js` (mdi-svg), French Vuetify locale, no CDN/external network resources. No state library; router in `web/src/router.ts`, API client in `web/src/api.ts`, theme persistence in `web/src/theme.ts`.
- Go module is `bingo`; pure-Go SQLite (`modernc.org/sqlite`), no CGO (`CGO_ENABLED=0` in `Makefile`).
- Version: `var version` in `main.go` is injected via `-ldflags "-X main.version=..."` from `Makefile` (`VERSION` defaults to `git describe`); `-version` prints it and `GET /api/version` returns `{"version": "..."}`.
- CI (`.github/workflows/ci.yml`) runs `make test` and `make build` on pushes/PRs. Releases (`.github/workflows/release.yml`) trigger on `vX.Y.Z` tags and publish `bingo-linux-amd64`, `deploy/bingo.service` and `SHA256SUMS`.
