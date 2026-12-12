# AGENTS.md

lmmcp is one Go binary (`github.com/lmctl-ai/lmmcp`) that exposes configured MCP servers (stdio, Streamable HTTP, legacy HTTP+SSE) through REST, a CLI and JSON-lines REST over stdio, and hosts `lmcode` programs.

## Relationships

```repo-map
repo: lmctl-ai/lmmcp
depends_on: lmctl-ai/lmcode-go # Embedded lmcode runtime and standard library
tests: lmctl-ai/lmmock # Loopback fixture for MCP integration and end-to-end tests
```

## Start here

- Read `durable-memory/index.md` first (project memory: interfaces, status).
- `README.md` has usage and config; `docs/DESIGN.md` has the design.
- Code: `cmd/lmmcp` (entry point), `internal/` (packages), `examples/`, `scripts/`.

## Build and test

```sh
CGO_ENABLED=0 go build -o lmmcp ./cmd/lmmcp
go vet ./...
CGO_ENABLED=1 go test -race ./...     # needs a C compiler
```

Integration tests (`go test -tags integration ./...`) need `LMMCP_TEST_LMMOCK` and `LMMCP_TEST_PROGRAM`; see README and `scripts/prepare-mock.sh`.

## Rules for agents

- Tests use loopback mocks only; never contact real MCP servers.
- Never print or commit secrets, tokens or headers; config refuses literal header values by design.
- Keep `.github/workflows/` unchanged unless the task is about CI.
- Update `durable-memory/` when behaviour or status changes; Markdown only, no emoji, no secrets.
