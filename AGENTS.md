# vouch0rzii — agent instructions

Voucher chain planner for event presales: a Go core, a CLI, and a static page
(Go compiled to WebAssembly) whose URL fragment is the whole state.

## Architecture

- `internal/plan` — everything that computes:
  `model.go` types and limits · `event.go` JSON format and `Normalize` ·
  `tsv.go` roster paste codec · `schedule.go` draw per tier, voucher start
  days, phase horizon (`end`), placement with pins, group chains
  (`chainGroups`) · `hungarian.go` + `assign.go` per-day assignment ·
  `plan.go` `Compute`, handovers across idle
  days, `Freeze` · `render.go` `Export`/JSON/Markdown/CSV · `svg.go` flow
  diagram · `fingerprint.go` four-emoji data version · `share.go` link state
  codec and modes (admin, view, board, collect).
- `main.go` — CLI over `run()`, tested in `main_test.go`.
- `cmd/vouch0rzii-wasm` — browser bridge; every call returns
  `{ok, errors, warnings, …}` and never throws (panics are caught).
- `web/` — `index.html`, `app.js`, `style.css`; no framework, no external
  resources. `scripts/build-web.sh` assembles `web/dist/` (gitignored) and
  injects the demo link. `app.js` only moves data between form, fragment
  and DOM; it never plans.
- `events/congress2026.json` — pseudonymised example: demo, smoke reference,
  CLI tests.

## Build & test

```sh
gofmt -l . ; go vet ./... ; GOOS=js GOARCH=wasm go vet ./cmd/vouch0rzii-wasm
go test ./...
go build -o vouch0rzii . && scripts/build-web.sh
node scripts/web-smoke.mjs            # wasm == CLI byte for byte, privacy contract
node scripts/web-browser-smoke.mjs    # headless Chrome renders every mode; skips without Chrome
node scripts/web-interact-smoke.mjs   # clicks and keys in the admin matrix via DevTools pipe; skips without Chrome
```

All of it gates a commit; CI runs the same. Trust a new test only once it was
red: before the fix, or with its line broken by hand. One mutant per operand
only for check scripts and for rules whose error costs data, access or money.

## Conventions

- Standard library only. A dependency needs a one-line reason in the PR.
- The link is the database. No storage APIs, no fetch besides the wasm, no
  external resources, the CSP stays exactly as pinned in the smoke. Modes are
  views, not access control; viewer links are frozen (every placed slot
  pinned) and never carry notes; collect links carry no roster.
- CLI and wasm share `internal/plan` and must stay byte-equal on JSON. The
  `Export` field names are the page's API.
- Deterministic: the draw depends only on seed and tier membership; the same
  input yields the same plan on every platform.
- Limits in `model.go` bound everything a link can carry. Keep them when you
  add inputs.
- English is the one language of code, comments, docs, tests and everything
  Go writes (exports, roster text, day labels, messages, the sign-up line).
  German is read on input (headers, tier words, ja/nein, weekdays) and shown
  only by the page: UI strings exist in German and English, static text in
  `index.html` as `lang="de"`/`lang="en"` pairs plus `data-en-*` attributes,
  built text in `TEXT` in `app.js`, which also relabels Go's day labels and
  `organisers` for the German page. Commits conventional (`feat:`, `fix:`,
  `refactor!:` …).
- Page changes count as unverified until the browser gate ran.
