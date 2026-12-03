# Dependency Adoption Evidence — Go 1.27.4 and Go Dependency Refresh — 2026-12-03

## Scope

Move the three Go modules of this repository (`.`, `cmd/cos`, `cmd/cos-test`) to Go 1.27.4 and refresh their dependencies to the latest published releases with `go get -u ./...` and `go mod tidy`. No dependency is adopted by hand: every module path that appears in a manifest was already in this repository's Go module graphs.

Dependency manifests staged in this slice:

- `.go-version`
- `go.mod`, `go.sum`
- `cmd/cos/go.mod`, `cmd/cos/go.sum`
- `cmd/cos-test/go.mod`, `cmd/cos-test/go.sum`

Toolchain: `go1.27.4 darwin/arm64` (`/opt/homebrew/bin/go`), run with `GOTOOLCHAIN=local`. All three `go.mod` files declare `go 1.27.4`.

## What Changed

Direct dependencies:

| Module | Dependency | Before | After |
|---|---|---|---|
| `.` | `github.com/BurntSushi/toml` | v1.4.0 | v1.6.0 |
| `.` | `modernc.org/sqlite` | v1.48.2 | v1.64.0 |
| `cmd/cos` | `github.com/charmbracelet/bubbletea` | v1.3.10 | v1.3.11 |
| `cmd/cos` | `github.com/charmbracelet/huh` | v1.0.0 | v1.0.1 |
| `cmd/cos` | `github.com/charmbracelet/lipgloss` | v1.1.0 | v1.1.1 |
| `cmd/cos` | `github.com/spf13/cobra` | v1.8.1 | v1.10.2 |
| `cmd/cos-test` | `github.com/charmbracelet/bubbletea` | v1.2.4 | v1.3.11 |
| `cmd/cos-test` | `github.com/charmbracelet/lipgloss` | v1.0.0 | v1.1.1 |
| `cmd/cos-test` | `github.com/fsnotify/fsnotify` | v1.8.0 | v1.10.1 |
| `cmd/cos-test` | `github.com/spf13/cobra` | v1.8.1 | v1.10.2 |

Indirect entries moved to the versions those direct dependencies require. `cmd/cos-test` gains five indirect modules through its newer `bubbletea`/`lipgloss`: `charmbracelet/colorprofile`, `charmbracelet/x/cellbuf`, `clipperhouse/displaywidth`, `clipperhouse/uax29/v2` and `xo/terminfo`. All five were already indirect dependencies of `cmd/cos`. `cmd/cos` drops `clipperhouse/stringish`; `cmd/cos-test` drops `golang.org/x/sync`.

No Go source changed for the refresh: the three modules compile against the new versions as they are.

## License Posture

Each LICENSE/COPYING file of every module in the three module graphs (`go list -m -json all`) was searched for AGPL, GPL, LGPL, SSPL, BUSL and Elastic License text.

Observed result: 83 modules; 14 listed in the graph but never downloaded because the build does not need them; two flagged, both already in the graphs at the same version before this refresh:

- `github.com/hashicorp/golang-lru/v2@v2.0.7` is MPL-2.0; the hit is MPL's own clause naming the GPL as a secondary license.
- `github.com/mattn/go-localereader@v0.0.1` ships no LICENSE file (pulled in by `bubbletea`).

The five modules new to `cmd/cos-test` carry MIT license files.

## Closure Contract

| ADR-208 field | Evidence |
|---|---|
| Imported source and license posture | Same module paths as before, at newer releases; license check above. |
| COS target primitive | `cos` and `cos-test` CLIs and the Go validator packages, unchanged. |
| Producer | `cmd/cos`, `cmd/cos-test`, `internal/`, `pkg/`, unchanged. |
| Consumer | Operators and hooks that call the `cos` and `cos-test` binaries, unchanged. |
| Scheduler or trigger | Manual refresh. |
| Evaluator/reward signal | `go build`, `go vet` and `go test ./... -count=1` in each module. |
| Lifecycle owner | Go toolchain maintenance. |
| Contract tests | `go test ./... -count=1` in `.`, `cmd/cos` and `cmd/cos-test`. |
| Demotion path | `git revert` of this commit restores the previous manifests. |

## Validation Evidence

Run on 2026-12-03 in a worktree of `origin/main` at `cbf2b2711` with these manifests applied, in each of `.`, `cmd/cos` and `cmd/cos-test`:

```bash
GOTOOLCHAIN=local GOWORK=off go build ./...
GOTOOLCHAIN=local GOWORK=off go vet ./...
GOTOOLCHAIN=local GOWORK=off go test ./... -count=1
```

Observed result: all nine steps exit 0.

`cmd/cos` passes only together with the next commit of the same branch. `TestE2E_ProfileGenerateInspectPromoteWipe` and `TestE2E_SkillSuggestDraftPromote` copy Python files from `lib/`, which the `lib` → `cos_lib` rename (f0e370238) moved; they fail the same way on `origin/main` before this refresh, and the next commit points them at `cos_lib/`.

## Not Verified

- The Homebrew formula and any release pipeline that builds the binaries with another Go version were not run.
- The disabled `test-lanes.yml.disabled` workflow still names Go 1.23; it does not run.
