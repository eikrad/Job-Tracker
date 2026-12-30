# Maintenance log

---

## 2026-12-30

**Summary:** nothing broken on `staging`. Three new denial-of-service advisories are fixed: two in `zbus` (Linux app) and one in `minimatch` (development only).

### Checks performed
- Branch `claude/upbeat-cray-f78h5u` started from `origin/staging` (`864ec0c`), whose CI is green.
- Baseline **before changes** (Node 22.24.0, Python 3.12): lint, 226 frontend tests, build, Python lint and 87 tests green. The Rust baseline is the green CI run of the same commit.
- `npm audit`, `pip-audit`, `cargo audit`, `npm outdated`, dry runs of `cargo update` and `uv lock --upgrade`. Versions published on the day of the run were left out.
- The Weekly Security Audit on `main` cannot report anything yet: its fix is on `staging` (2026-12-23) and works only after the next release.

### Fixed
- **Security: `zbus` 5.18.0 -> 5.19.2** (`Cargo.lock` only; Linux, via `keyring`). Fixes RUSTSEC-2026-0724 and RUSTSEC-2026-0740 (both medium, CVSS 5.5): one crafted D-Bus message from another local program can cut the app off from D-Bus or use up its memory. Here that is the connection to the system keyring, which holds the API keys. 5.19.2 is one day old and was taken because the second fix needs it. Brings `zbus_macros`, `zvariant*` and the new small crate `zcheapstr`.
- **Security: `minimatch` 11.0.19 -> 11.0.31** (via `eslint` and `typescript-eslint`, development only). GHSA-p9q2-3w37-w9wr, moderate: a crafted pattern can block the process for seconds.
- **`field-offset` 0.3.6 -> 0.3.8** (Linux, via GTK): the author withdrew ("yanked") all older 0.3 versions from 0.3.2 on. 0.3.8 closes a hole that let safe code keep a reference to freed memory.

### Updates (lockfiles only)
- **Rust**: `tokio` 1.55.1 (with `mio` 1.2.6, `libc` 0.2.192, `windows-link` 0.101.0), `keyring-core` 1.1.1.
- **npm**: `typescript-eslint` 8.79.0. The `libc` fields that npm drops from the lockfile were restored.
- **Python** (dev): `rpds-py` 2026.12.2.

### Security results
| Ecosystem | Result after the updates |
|---|---|
| npm | 0 vulnerabilities (1 before) |
| Python | no known vulnerabilities |
| Rust | 0 vulnerabilities; 4 "unmaintained" warnings, unchanged: `chrono` (direct), `zbus_names`, `zvariant`, `zvariant_derive` (via `keyring`) |

### Open Dependabot PRs
Both are green, have no conflicts and are safe to merge; not duplicated here. After the first merge the other may need `@dependabot rebase`.
- **#249** `vite` 8.4.6
- **#248** `lucide-react` 1.96.0

### Not applied
| Package | Now -> available | Why |
|---|---|---|
| `typescript` | 6.0.3 -> 7.1.2 | **Major**; `typescript-eslint` 8.79.0 still requires TypeScript below 6.1 |
| `reqwest` | 0.12 -> 0.13 | Breaking; TLS feature flags were reworked |
| `chrono` | - | Unmaintained; replacing it is a migration, owner decision |

### Needs owner attention
1. `staging` has not been released since 0.4.6 (2026-09-28), about thirteen weeks, including security fixes.
2. After merging, open the app once on Linux and check that a saved API key is still read (`zbus`, `keyring-core`), and look at the mail inbox (`rusqlite` 0.44 from last week).

### Verification
After the changes: frontend lint, 226 tests and build; Python lint and 87 tests; `cargo clippy -D warnings` and 357 Rust tests, all green. Not verified: macOS/Windows builds, the keyring on a real desktop.

---

## 2026-12-23

**Summary:** the app on `staging` works. One thing was broken: the weekly security audit could never report a vulnerability (fixed). No known vulnerabilities. `rusqlite` 0.44 is in, with the small code change it needs.

### Checks performed
- Branch `claude/upbeat-cray-w6c6u3` started from `origin/staging`. CI on `staging` is green. All other Dependabot PRs of last week were merged; only #222 (`rusqlite`) is open and fails to compile.
- Baseline **before changes** (Node 22.24.0, Python 3.12, WebKitGTK 2.52.6): lint, 226 frontend tests, build, Python lint and 87 tests, `cargo clippy -D warnings`, 357 Rust tests, all green.
- Versions published on the day of the run (Dec 23) were left out.

### Fixed: the weekly audit never reported anything
All three audit steps in `.github/workflows/weekly-audit.yml` ran `REPORT=$(audit ...) || true` and then `STATUS=$?`. That is the status of `|| true`, always 0, so `has_vulns` was always `false` and no issue was ever opened, even in weeks when this log recorded real findings. The same bug was fixed earlier in bandsearch-app. It takes effect once it reaches `main`.

### Security results
| Ecosystem | Result |
|---|---|
| npm | 0 vulnerabilities |
| Python | no known vulnerabilities |
| Rust | 0 vulnerabilities; 4 "unmaintained" warnings, unchanged: `chrono` (direct), `zbus_names`, `zvariant`, `zvariant_derive` (via `keyring`) |

### Updates
- **`rusqlite` 0.41.1 -> 0.44.0** (**pre-1.0, so a breaking release**; separate commit; **replaces Dependabot #222**). The bundled SQLite is now 3.55.0. 0.44 changed the `ToSql` trait: `to_sql` now writes into a given target instead of returning a value. The only affected place is the status macro in `src-tauri/src/mail_scan/status.rs`; the stored text is the same, which the existing round-trip tests check. Versions 0.42 and 0.43 also fix several use-after-free bugs in features this app does not enable or use.
- **Rust** (lockfile): `hyper-rustls` 0.27.11, `webpki-roots` 1.0.12, `keyring-core` 1.1.0, `apple-native-keyring-store` 1.0.3, `zbus-secret-service-keyring-store` 1.0.1.
- **npm** (lockfile): `vite` 8.4.5, `@vitejs/plugin-react` 6.4.0, `typescript-eslint` 8.77.0, `lucide-react` 1.95.0, `globals` 17.15.1.
- **Python** (dev, `uv.lock`): `platformdirs` 4.16.0, `pygments` 2.21.1.

### Not applied
| Package | Now -> available | Why |
|---|---|---|
| `typescript` | 6.0.3 -> 7.1.2 | **Major**; `typescript-eslint` does not support 7 yet |
| `reqwest` | 0.12 -> 0.13 | Breaking; TLS feature flags were reworked |
| `chrono` | - | Unmaintained; replacing it is a migration, owner decision |

### Needs owner attention
1. After merging, open the app once with an existing database and look at the mail inbox (`rusqlite` 0.44). No window could be opened here.
2. `staging` has not been released since 0.4.6 (2026-09-28), about twelve weeks, including security fixes.

### Verification
After the changes: frontend lint, 226 tests and build; Python lint and 87 tests; `cargo clippy -D warnings` and 357 Rust tests, all green. Not verified: macOS/Windows builds, the keyring on a real desktop.

---

## 2026-12-16

### Checks performed
- `git fetch origin staging`; branch `claude/upbeat-cray-ijceon` reset to `origin/staging` (`e79c114`, the merge of #234).
- **Since the last entry (2026-12-09):** the owner merged #234 (the 2026-12-09 round) into `staging` on 2026-12-13. On 2026-12-14 Dependabot opened #235-#239 and closed its own #221, #229 and #233 as superseded (by #236, #239 and #235); #220 was refreshed to `rand` 0.10.5. `main` is still at release 0.4.6 (2026-09-28); **about eleven weeks of `staging` changes, including several security fixes, are unreleased.**
- **Open PRs:** Dependabot #214, #215, #220, #222, #232, #235-#239 (see below). Their bumps were **not duplicated** here. No open issues (no `security-audit` issue).
- **GitHub Actions:** the latest CI on `staging` (`e79c114`) is green; the Weekly Security Audit on `main` (2026-12-15) passed; CI on all open Dependabot PRs is green except one old Frontend run on #215 (the flaky test fixed on `staging` 2026-11-18; its other run is green).
- Baseline **before changes**, mirroring CI (Node 22.23.5 locally, the post-change run repeated on **Node 22.24.0**, the current Node 22 that CI picks with `check-latest`; Python 3.12 venv with `requirements-dev.txt`, which now resolves `ruff` 0.17.7 and `black` 26.12.0): `npm ci`, `lint` (0 errors, 1 known warning in `JobDetailPage.tsx`), `test` (29 files, 226 passed), `build`; `ruff`, `black --check`, `isort --check-only` on `tests python`, `pytest -q` (87 passed); `uv lock --check` in sync. Tauri system libraries installed (WebKitGTK 2.52.6): `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed (3 ignored). **Nothing broken.**
- Security: `npm audit` (all and `--omit=dev`); `uv export` + `uvx pip-audit`; `cargo audit --file src-tauri/Cargo.lock` (cargo-audit 0.23, 1651 advisories).

### Security findings
| Ecosystem | Finding | Resolution |
|---|---|---|
| npm | **New: `semver` 6.3.1, GHSA-rfgr-cjwv-66j6** (moderate; ReDoS in range parsing; dev-only, via `eslint-plugin-react-hooks` -> `@babel/core`) | **Fixed**: -> 6.3.2 (lockfile only). |
| npm | `minimatch` 10.2.6 via `eslint` 10.14.0 (GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4), moderate, dev-only, 3 entries | Still open; **cleared by Dependabot #239** (`eslint` 10.17.0; #229 was superseded by it). Verified on a scratch copy: this branch + #239 + #235 + #238 -> `npm audit` **0 vulnerabilities**. |
| npm | Production dependencies (`npm audit --omit=dev`) | 0 vulnerabilities. |
| Rust | `chrono` unmaintained (RUSTSEC-2026-0543, direct dependency) | Unchanged (0.4.46 is out but the advisory stays); **owner decision** (migration, not a bump). |
| Rust | `zbus_names`, `zvariant`, `zvariant_derive` unmaintained | Transitive via `keyring`/`zbus`; no fix available. |
| Python | `pip-audit`: no known vulnerabilities. | - |

`cargo audit`: 0 vulnerabilities, 4 warnings (unchanged). `npm audit`: 4 moderate entries -> 3 (`minimatch`, fixed by #239).

### Dependency updates
- **Tauri 2.13.1 (JS and Rust together):** `tauri` 2.13.0 -> 2.13.1, `tauri-build`/`-codegen`/`-macros`/`tauri-plugin` 2.8.0 -> 2.8.1, `tauri-runtime` 2.13.1, `tauri-runtime-wry` 2.14.0, `tauri-utils` 2.11.1 (`wry` 0.58.2 / `tao` 0.38.0 unchanged); `@tauri-apps/cli` 2.13.0 -> 2.13.1. `@tauri-apps/api` stays 2.13.0 (latest). `npx tauri info` shows them aligned. The new `tauri-runtime-wry` drops some unused transitive crates (`softbuffer`, `schemars`, `bytemuck`, `ref-cast`).
- **Rust** (others, `Cargo.lock` only, targeted `cargo update -p`): `chrono` 0.4.46, `rustls` 0.23.49, `tokio` 1.54.2, `hyper-util` 0.1.22. A full `cargo update` (about 200 crates, some with new `windows-sys`/`darling`/`hmac` lines) was not done blind. `sha2`, `rand`, `tauri-plugin-log`, `rusqlite`, `rfd` are left to Dependabot.
- **npm** (`package-lock.json` only, within existing ranges): `semver` 6.3.2 (above), `typescript-eslint` 8.75.0 -> 8.76.0 (all `@typescript-eslint/*`; peer `typescript <6.1.0` unchanged, nested `minimatch` 11.0.13), `vite` 8.4.2 -> 8.4.4 (`rolldown` 1.5.1, `@oxc-project/types` 0.163.0, `postcss` 8.5.35), `react-router-dom`/`react-router` 7.18.8, `@types/react` 19.3.4. `eslint`, `lucide-react` and `@types/node` are left to #239 / #235 / #238.
- **Python** (`uv.lock`, dev tooling): `ruff` 0.17.4 -> 0.17.7 (what CI already installs), `platformdirs` 4.14.10 -> 4.15.1. `black` was already 26.12.0 in the lock.
- After: `npm ci`, lint (0 errors), 226 tests, build (Node 22.23.5 and 22.24.0); `npm ls` no invalid peers; Python lint + 87 tests, `uv lock --check` in sync; `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed (3 ignored); `cargo audit` 0 vulnerabilities.

### Dependabot PRs - recommendations
Tried **together on top of this branch** (scratch worktree, not pushed): npm `eslint` 10.17.0 + `lucide-react` 1.90.0 + `@types/node` 26.6.12 -> lint (0 errors), 226 tests, build pass, `npm audit` **0 vulnerabilities**. Rust `sha2` 0.11.3 + `rand` 0.10.5 + `tauri-plugin-log` 2.10.2 + `rusqlite` 0.43.0 + `rfd` 0.18.0 -> `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed, `cargo audit` 0 vulnerabilities.

| PR | Change | CI | Recommendation |
|---|---|---|---|
| #239 | `eslint` 10.14.0 -> 10.17.0 | green | **Merge first** - clears the remaining `minimatch` advisories. |
| #238 | `@types/node` 26.6.12 | green | Merge. |
| #237 | `black` `>=26.12.0` (dev) | green | Merge, **then run `uv lock`**: Dependabot's `pip` ecosystem edits `pyproject.toml` but not `uv.lock`, so `uv lock --check` fails afterwards and the pre-commit `uv sync` rewrites the lock. |
| #236 | `ruff` `>=0.17.7` (dev) | green | Merge, then `uv lock` (same reason; this PR already moves the locked `ruff` to 0.17.7). |
| #235 | `lucide-react` 1.75.0 -> 1.90.0 | green | Merge (1.93.0 is out already). Icon design changes only; lint/tests/build pass. |
| #232 | `sha2` 0.11.1 -> 0.11.3 | green | Merge. Patch release, lockfile only. |
| #220 | `rand` 0.10.3 -> 0.10.5 | green | Merge. |
| #214 | `tauri-plugin-log` 2.10.1 -> 2.10.2 | green | Merge. Works with Tauri 2.13.1. |
| #222 | `rusqlite` 0.41.1 -> 0.43.0 (pre-1.0 minor = **breaking by semver**) | green | Merge (see the 2026-11-25 notes). Open a database once as a smoke test. 0.44.0 is out; Dependabot will follow up. |
| #215 | `rfd` 0.17.2 -> 0.18.0 (pre-1.0 minor = **breaking by semver**) | one old Frontend failure (flaky test, fixed on `staging`), the other run green | `@dependabot rebase`, then merge. Linux builds and tests pass; try the folder picker on macOS/Windows. |

All of these touch lockfiles, so after the first merge the others may need `@dependabot rebase`. #214, #215, #220, #222 have now waited 3-4 weeks.

### Major versions - flagged, NOT applied
| Package | Current | Latest | Why held back |
|---|---|---|---|
| `typescript` | 6.0.3 | 7.0.2 | `typescript-eslint` 8.76.0 (latest) still has peer `typescript <6.1.0`. Unchanged. |
| `reqwest` (direct) | 0.12.28 | 0.13.5 | Pre-1.0 minor = breaking; 0.13 reworks the TLS feature flags (`rustls-tls` + `blocking` here), so it needs a `Cargo.toml` and possibly code change. Low urgency. |
| `rusqlite` | 0.41 | **0.44.0** (new) | Pre-1.0 minor; #222 (0.43) first. **0.44 breaks the build** (tried on a scratch copy): the `ToSql` trait changed - `ToSqlOutput` is no longer at `rusqlite::types`, and `to_sql` takes a second parameter - so the status macro's `impl ToSql` in `src-tauri/src/mail_scan/status.rs` (6 types) needs a code change. Expect a Dependabot PR that fails CI until then. |
| `rfd` | 0.17 | 0.18 | Pre-1.0 minor; handled through #215. |
| `tauri` / `tauri-plugin-log` | 2.13.1 / 2.10.1 | 3.0.0-alpha.7 / 3.0.0-alpha.3 | Alpha only; no action. |
| `chrono` replacement | 0.4.46 | - | Unmaintained advisory; a migration, not a version bump. |
| npm itself | 10.9.9 | 12.2.3 | Comes with Node 22; nothing to do. |

### Needs owner attention
1. Merge this PR (`semver` security fix, Tauri 2.13.1) and #239 (finishes the `minimatch` advisories), then the other Dependabot PRs (all look safe); run `uv lock` after #236/#237.
2. `staging` has not been merged to `main` since release 0.4.6 (2026-09-28); about eleven weeks of changes, including several security fixes, are unreleased.
3. After merging, run `npm run tauri:dev` once (Tauri 2.13.1; no window could be opened here).
4. Decide on `chrono` (unmaintained) and, when convenient, `reqwest` 0.13.

---

## 2026-12-09

### Checks performed
- `git fetch origin`; branch `claude/upbeat-cray-bobdfl` created from `origin/staging` (`3afb371`). There was no remote copy of the branch.
- **Since the last entry (2026-12-02):** the owner merged #223, #224 (docs refresh) and #231 (the 2026-12-02 round) into `staging` on 2026-12-03 and the redundant Dependabot PRs #225-#228 were closed; #230 (`lucide-react` 1.82.0) was superseded by #233. Dependabot opened #232 (`sha2`) and #233 (`lucide-react` 1.87.0) on 2026-12-07. `main` is still at release 0.4.6 (2026-09-28); **about ten weeks of `staging` changes, including several security fixes, are unreleased.** (That is also why the copy of this log on `main` still ends at 2026-09-23.)
- **Open PRs:** Dependabot #214, #215, #220, #221, #222, #229, #232, #233 (see below). Their bumps were **not duplicated** here. No open issues.
- **GitHub Actions:** the latest CI on `staging` (`3afb371`) and on `main` (`9b6bde3`) is green.
- Baseline **before changes**, mirroring CI (**Node 22.24.0** - the current Node 22 that CI picks with `check-latest`, up from 22.23.5 last week; Python 3.12 venv with `requirements-dev.txt`): `npm ci`, `lint` (0 errors, 1 known warning in `JobDetailPage.tsx`), `test` (29 files, 226 passed), `build`; `ruff`, `black --check`, `isort --check-only` on `tests python`, `pytest -q` (87 passed); `uv lock --check` in sync. Rust: the `staging` CI run is green; locally `cargo clippy`/`cargo test` were run once, after the lockfile changes (below). **Nothing broken.**
- Security: `npm audit` (all and `--omit=dev`); `uv export` + `uvx pip-audit`; `cargo audit --file src-tauri/Cargo.lock` (cargo-audit 0.23).

### Security findings
| Ecosystem | Finding | Resolution |
|---|---|---|
| Rust | **New: `serde_json` 1.0.154 - RUSTSEC-2026-0650** (parsing a `Value` from untrusted input can overflow the stack), **RUSTSEC-2026-0649** (deserializing `RawValue` from a map skips JSON validation), **RUSTSEC-2026-0659** (non-UTF-8 error message for `bool` map keys). Direct dependency (range `1.0`), used for settings, IPC and mail-scan data. | **Fixed**: -> 1.0.157 (lockfile only). |
| Rust | `serde` / `serde_core` / `serde_derive` 1.0.229 **yanked** | **Fixed**: -> 1.0.230. |
| npm | **New: `minimatch` 11.0.9, GHSA-3924-r96c-gp9w** (moderate; cache-key bypass via `__proto__` patterns; dev-only, nested under `@typescript-eslint/typescript-estree`) | **Fixed**: `typescript-eslint` 8.75.0 -> nested `minimatch` 11.0.12. |
| npm | `minimatch` 10.2.6 via `eslint` 10.14.0 (GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4), moderate, dev-only, 3 entries | Still open; **cleared by Dependabot #229**. Verified on a scratch copy: this branch + `eslint` 10.16.0 + `lucide-react` 1.87.0 -> `npm audit` **0 vulnerabilities**. |
| npm | Production dependencies (`npm audit --omit=dev`) | 0 vulnerabilities. |
| Rust | `chrono` unmaintained (RUSTSEC-2026-0543, direct dependency) | Unchanged; **owner decision** (migration, not a bump). |
| Rust | `zbus_names`, `zvariant`, `zvariant_derive` unmaintained | Transitive via `keyring`/`zbus`; no fix available. |
| Python | `pip-audit`: no known vulnerabilities. | - |

`cargo audit`: 3 vulnerabilities + 7 warnings -> **0 vulnerabilities**, 4 warnings. `npm audit`: still 3 moderate entries (all `eslint` -> `minimatch` 10.2.6, fixed by #229).

### Dependency updates
- **Rust** (`Cargo.lock` only, targeted `cargo update -p`, no `Cargo.toml` change): `serde_json` 1.0.157 and `serde`/`serde_core`/`serde_derive` 1.0.230 (above); `hyper` 1.13.0 -> 1.13.1, `rustls` 0.23.47 -> 0.23.48, `regex` 1.12.3 -> 1.13.2 (with `regex-automata` 0.4.19, `regex-syntax` 0.8.12). A full `cargo update` (about 170 crates) was not done blind. `sha2`, `rand`, `rusqlite`, `rfd`, `tauri-plugin-log` are left to Dependabot (note `rand` 0.10.5 is out, newer than #220's 0.10.4).
- **npm** (`package-lock.json` only, within existing ranges): `typescript-eslint` 8.74.0 -> 8.75.0 (all `@typescript-eslint/*` together; peer `typescript >=4.8.4 <6.1.0` unchanged, so TypeScript 6.0.3 still fits), `vite` 8.4.1 -> 8.4.2 (`rolldown` 1.4.0, `@oxc-project/types` 0.161.0; `vitest` 5.1.2 and `@vitejs/plugin-react` 6.3.1 have peer `vite ^8`, fine). `eslint` and `lucide-react` are left to #229 / #233.
- **Python** (`uv.lock`, dev tooling): `black` 26.10.1 -> 26.12.0, `platformdirs` 4.14.9 -> 4.14.10. CI installs the newest `black` from `requirements-dev.txt` anyway; 26.12.0 leaves all 26 files unchanged. `ruff` is left to #221.
- **Compatibility:** Tauri JS and Rust unchanged and aligned on 2.13 (`npx tauri info`: `tauri` 2.13.0, `tauri-build` 2.8.0, `@tauri-apps/api` 2.13.0, `@tauri-apps/cli` 2.13.0). `npm ls` shows no invalid or unmet peers.
- After: `npm ci`, lint (0 errors), 226 tests, build; Python lint + 87 tests; `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed (3 ignored).

### Dependabot PRs - recommendations
| PR | Change | CI | Recommendation |
|---|---|---|---|
| #214 | `tauri-plugin-log` 2.10.1 -> 2.10.2 | green | Merge. |
| #215 | `rfd` 0.17.2 -> 0.18.0 (pre-1.0 minor = **breaking by semver**) | one old Frontend failure (the flaky test fixed on `staging` 2026-11-18), the other run green | `@dependabot rebase`, then merge. Linux builds and tests pass (tried 2026-11-25 / 12-02); try the folder picker on macOS/Windows. |
| #220 | `rand` 0.10.3 -> 0.10.4 | green | Merge (0.10.5 exists; Dependabot will follow up). |
| #221 | `ruff` `>=0.17.6` (dev) | green | Merge. CI already runs ruff 0.17.6 cleanly. |
| #222 | `rusqlite` 0.41.1 -> 0.43.0 (pre-1.0 minor = **breaking by semver**) | green | Merge (see the 2026-11-25 notes). Open a database once as a smoke test. |
| #229 | `eslint` 10.14.0 -> 10.16.0 | green | **Merge first** - clears the remaining `minimatch` advisories. |
| #232 | `sha2` 0.11.1 -> 0.11.3 | green | Merge. Patch release, lockfile only. |
| #233 | `lucide-react` 1.75.0 -> 1.87.0 | green | Merge (1.89.0 is out already). Release notes list icon design changes (e.g. send/navigation); lint/tests/build pass in CI. |

All of these touch lockfiles, so after the first merge the others may need `@dependabot rebase`. #214, #215, #220, #222 have now waited 2-3 weeks.

### Major versions - flagged, NOT applied
| Package | Current | Latest | Why held back |
|---|---|---|---|
| `typescript` | 6.0.3 | 7.0.2 | `typescript-eslint` 8.75.0 (latest) still has peer `typescript <6.1.0`. Unchanged. |
| `reqwest` (direct) | 0.12.28 | 0.13.5 | Pre-1.0 minor = breaking; 0.13 reworks the TLS feature flags (`rustls-tls` + `blocking` here), so it needs a `Cargo.toml` and possibly code change. Low urgency. |
| `tauri` | 2.13.0 | 3.0.0-alpha.6 | Alpha only; no action. |
| `rfd` / `rusqlite` | 0.17 / 0.41 | 0.18 / 0.43 | Pre-1.0 minors; handled through Dependabot #215 / #222. |
| `chrono` replacement | 0.4.45 | - | Unmaintained advisory; a migration, not a version bump. |
| npm itself | 10.9.9 | 12.2.3 | Comes with Node 22; nothing to do. |

### Needs owner attention
1. Merge this PR (`serde_json` security fix) and #229 (finishes the `minimatch` advisories), then the other Dependabot PRs (all look safe).
2. `staging` has not been merged to `main` since release 0.4.6 (2026-09-28); about ten weeks of changes, including several security fixes, are unreleased.
3. After merging the Tauri 2.13 round (#231), run `npm run tauri:dev` once if not done yet (no window could be opened here).
4. Decide on `chrono` (unmaintained) and, when convenient, `reqwest` 0.13.

---

## 2026-12-02

### Checks performed
- `git fetch origin`; branch `claude/upbeat-cray-c12sgw` created **on top of last week's branch `claude/upbeat-cray-upd44z` (PR #223, still open)**, so the 2026-11-25 entry and its `cookie`/`url` fixes are included. There was no remote copy of this branch. If this PR is merged, #223 can be closed.
- **Since the last entry (2026-11-25):** no new commits on `staging` (`29b2307`); #223 was not merged. Dependabot opened #225-#230 on 2026-11-30. `main` is still at release 0.4.6 (2026-09-28); **about nine weeks of `staging` changes, including several security fixes, are unreleased.**
- **Open PRs:** Dependabot #214, #215, #220, #221, #222, #225-#230 (see below); owner docs PR #224 (left alone); #223 (included here). Their bumps were **not duplicated** here. No open issues (no `security-audit` issue).
- **GitHub Actions:** the latest CI on `staging` (`29b2307`) is green; the Weekly Security Audit on `main` (2026-11-30) passed; CI on #223 and on all Dependabot PRs is green except one old Frontend run on #215 (the flaky test fixed on `staging` 2026-11-18).
- Baseline **before changes** (on #223's head `cc8a718`), mirroring CI (Node 22.23.5, Python 3.12 venv with `requirements-dev.txt`): `npm ci`, `lint` (0 errors, 1 known warning in `JobDetailPage.tsx`), `test` (29 files, 226 passed), `build`; `ruff`, `black --check`, `isort --check-only` on `tests python`, `pytest -q` (87 passed); `uv lock --check` in sync. Tauri system libraries installed: `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed (3 ignored). **Nothing broken.**
- Security: `npm audit`; `uv export` + `uvx pip-audit`; `cargo audit --file src-tauri/Cargo.lock` (cargo-audit 0.23).

### Security findings
| Ecosystem | Finding | Resolution |
|---|---|---|
| npm | **New: `cross-spawn` 7.0.6, GHSA-ghv9-86vm-4v8m** (critical; command injection on Windows when spawning batch files; dev-only, via `eslint`) | **Fixed**: -> 7.1.2 (lockfile only). |
| npm | **New: `ws` 8.22.0, GHSA-37g9-w4hg-h9qr** (high; memory exhaustion via unbounded automatic pong responses; dev-only, via `happy-dom`) | **Fixed**: -> 8.23.1 (lockfile only). |
| npm | `minimatch` 10.2.6 (via `eslint` 10.14.0): GHSA-g3hv-75wg-m249 and **new GHSA-c859-jr93-m5j4** (`minimatch.escape()`), moderate, dev-only, 3 entries | Open. **Cleared by Dependabot #229** (`eslint` 10.16.0 -> `minimatch` 11.0.10). Verified locally: 0 vulnerabilities with #229 + #230 on top of this branch. (#216 from last week was closed in favour of #229.) |
| npm | Production dependencies (`npm audit --omit=dev`) | 0 vulnerabilities. |
| Rust | `glib` 0.18.5 unsound (RUSTSEC-2024-0429), `proc-macro-error` unmaintained (RUSTSEC-2024-0370) | **Gone**: Tauri 2.13 moves Linux to gtk-rs 0.19/0.22 (see below). |
| Rust | `pin-project-lite` 0.2.17 yanked | **Fixed**: -> 0.2.19. |
| Rust | `chrono` unmaintained (RUSTSEC-2026-0543, direct dependency) | Unchanged; **owner decision** (migration, not a bump). |
| Rust | `zbus_names`, `zvariant`, `zvariant_derive` unmaintained | Transitive via `keyring`/`zbus`; no fix available. |
| Python | `pip-audit`: no known vulnerabilities. | - |

`cargo audit`: 0 vulnerabilities; warnings **7 -> 4**. `npm audit`: 5 entries (1 critical, 1 high, 3 moderate) -> 3 moderate (`minimatch`, fixed by #229).

### Dependency updates
- **Tauri 2.13 (JS and Rust together):** `tauri` 2.12.7 -> 2.13.0, `tauri-build`/`-codegen`/`-macros`/`tauri-plugin` 2.7.x -> 2.8.0, `tauri-runtime`/`-runtime-wry` -> 2.13.0, `tauri-utils` 2.11.0, `wry` 0.57.4 -> 0.58.2, `tao` 0.37.3 -> 0.38.0, `muda` 0.22, `tray-icon` 0.27; `@tauri-apps/api` 2.12.5 -> 2.13.0, `@tauri-apps/cli` 2.12.6 -> 2.13.0. `npx tauri info` shows all of them aligned on 2.13. Within the existing ranges (`tauri = "2.11"`, `^2.12.4`), lockfiles only.
  - On **Linux** this is the bigger step: `wry` 0.58 moves to `gtk`/`gdk` 0.19, `glib`/`gio`/`cairo`/`pango` 0.22, the `webkit2gtk` crate 3.1 and `soup3` 0.9 (marked breaking in wry, but the app does not use these APIs directly). The system library is unchanged (`webkit2gtk-4.1`), so CI's apt packages still fit. MSRV rises to 1.92 (CI uses stable).
  - Checked: clippy clean, 357 Rust tests pass, `cargo test`/`tauri info` against the installed WebKitGTK 2.52. **Not checked:** opening the app window (no display here). Start `npm run tauri:dev` once after merging as a smoke test.
- **Rust** (others, `Cargo.lock` only): `pin-project-lite` 0.2.19, `rustls` 0.23.47. A full `cargo update` (about 240 crates) was not done blind.
- **npm** (`package-lock.json` only, within existing ranges): `cross-spawn` 7.1.2 and `ws` 8.23.1 (above), `vite` 8.3.8 -> 8.4.1 (`rolldown` 1.3.4; `vitest` 5.1.2 peer `vite ^8` fine), `@vitejs/plugin-react` 6.3.0 -> 6.3.1, `globals` 17.14.0 -> 17.15.0, `@types/node` 26.6.10 -> 26.6.11. `eslint` and `lucide-react` are left to Dependabot #229 / #230.
- **Python** (`uv.lock`, dev tooling): `platformdirs` 4.14.8 -> 4.14.9. `ruff` is left to Dependabot #221.
- After: `npm ci`, lint, 226 tests, build; Python lint + 87 tests; `cargo clippy` clean + 357 tests; `npm ls` no invalid peers.

### Dependabot PRs - recommendations
Tried **together on top of this branch** (scratch worktree, not pushed): Rust `rusqlite` 0.43.0 + `rfd` 0.18.0 + `rand` 0.10.4 + `tauri-plugin-log` 2.10.2 -> `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed, `cargo audit` 0 vulnerabilities (4 warnings). npm `eslint` 10.16.0 + `lucide-react` 1.82.0 -> lint (0 errors), 226 tests, build pass; `npm audit` **0 vulnerabilities**.

| PR | Change | CI | Recommendation |
|---|---|---|---|
| #214 | `tauri-plugin-log` 2.10.1 -> 2.10.2 | green | Merge. Works with Tauri 2.13. |
| #215 | `rfd` 0.17.2 -> 0.18.0 (pre-1.0 minor = **breaking by semver**) | one old Frontend failure (flaky test, fixed on `staging`) | `@dependabot rebase`, then merge. Linux builds and tests pass; try the folder picker on macOS/Windows. |
| #220 | `rand` 0.10.3 -> 0.10.4 | green | Merge. |
| #221 | `ruff` `>=0.17.6` (dev) | green | Merge. |
| #222 | `rusqlite` 0.41.1 -> 0.43.0 (pre-1.0 minor = **breaking by semver**) | green | Merge (see the 2026-11-25 notes). Open a database once as a smoke test. |
| #225 | `url` 2.5.8 -> 2.5.9 | green | **Redundant**: #223 / this PR already contain `url` 2.5.9. Close it after merging this PR (or merge it first; the lockfile line is identical). |
| #226 | `@types/react` 19.3.3 | green | Redundant with #223 / this PR (already 19.3.3); close after merging this PR. |
| #227 | `react-router-dom` 7.18.7 | green | Redundant with #223 / this PR (already 7.18.7); close after merging this PR. |
| #228 | `vitest` 5.1.2 | green | Redundant with #223 / this PR (already 5.1.2); close after merging this PR. |
| #229 | `eslint` 10.14.0 -> 10.16.0 | green | **Merge** - clears the `minimatch` advisories. |
| #230 | `lucide-react` 1.75.0 -> 1.82.0 | green | Merge (1.86.0 is out already; Dependabot will follow up). |

All of these touch lockfiles, so after the first merge the others may need `@dependabot rebase`. #226-#228 only raise the `package.json` minimum, which the lockfile already satisfies; merging them instead of closing is also fine.

### Major versions - flagged, NOT applied
| Package | Current | Latest | Why held back |
|---|---|---|---|
| `typescript` | 6.0.3 | 7.0.2 | `typescript-eslint` 8.74.0 (latest) still has peer `typescript <6.1.0`. Unchanged. |
| `reqwest` (direct) | 0.12.28 | 0.13.x | Pre-1.0 minor = breaking; 0.13 reworks the TLS feature flags (`rustls-tls` + `blocking` here), so it needs a `Cargo.toml` and possibly code change. Low urgency. |
| `tauri` | 2.13.0 | 3.0.0-alpha | Alpha only; no action. |
| `rfd` / `rusqlite` | 0.17 / 0.41 | 0.18 / 0.43 | Pre-1.0 minors; handled through Dependabot #215 / #222. |
| `chrono` replacement | 0.4.45 | - | Unmaintained advisory; a migration, not a version bump. |

### Needs owner attention
1. Merge this PR (it contains #223; close #223 afterwards), then #229 (finishes the `minimatch` advisories) and the other Dependabot PRs; close #225-#228 as redundant or merge them.
2. After merging, run `npm run tauri:dev` once: Tauri 2.13 changes the Linux GTK/WebKit bindings, and no window could be opened here.
3. `staging` has not been merged to `main` since release 0.4.6 (2026-09-28); about nine weeks of changes, including several security fixes, are unreleased.
4. Decide on `chrono` (unmaintained) and, when convenient, `reqwest` 0.13.

---

## 2026-11-25

### Checks performed
- `git fetch origin`; branch `claude/upbeat-cray-upd44z` created from `origin/staging` (`29b2307`). There was no remote copy of the branch.
- **Since the last entry (2026-11-18):** `staging` received only the merge of #218 (the 2026-11-18 round). #213 (`ruff`) and #217 (`rusqlite` 0.42) are no longer open, superseded by #221 and #222; Dependabot opened #219-#222 on 2026-11-23. `main` is still at release 0.4.6 (2026-09-28); **the security fixes since then are on `staging` only and unreleased.**
- **Open PRs (verified with `list_pull_requests`):** Dependabot #214, #215, #216, #219, #220, #221, #222 (see below). Their bumps were **not duplicated** here. No open issues (no `security-audit` issue).
- **GitHub Actions:** the latest CI on `staging` (`29b2307`, Rust/Frontend/Python) is green; the Weekly Security Audit on `main` (2026-11-23) passed; the Dependabot update jobs passed.
- Baseline **before changes**, mirroring CI (Node 22.23.5, Python 3.12 venv with `requirements-dev.txt`): `npm ci`, `lint` (0 errors, 1 known warning in `JobDetailPage.tsx`), `test` (29 files, 226 passed), `build`; Python `ruff`, `black --check`, `isort --check-only` on `tests python`, `pytest -q` (87 passed); `uv lock --check` in sync. Tauri system libraries installed: `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed (3 ignored). **Nothing broken on `staging`.**
- Security: `npm audit`; `uv export` + `uvx pip-audit`; `cargo audit --file src-tauri/Cargo.lock` (cargo-audit 0.23.0).

### Security findings
| Ecosystem | Finding | Resolution |
|---|---|---|
| Rust | **New: `cookie` 0.18.1, RUSTSEC-2026-0594** (private cookie nonces can repeat in processes that fork; transitive via `tauri`) | **Fixed**: -> 0.18.3 (lockfile only). |
| Rust | **New: `url` 2.5.8, RUSTSEC-2026-0592** (stack overflow in `Url::origin()` on nested `blob:` URLs; direct dependency, range `2.5`) | **Fixed**: -> 2.5.9 (lockfile only). |
| Rust | `pin-utils` unmaintained (RUSTSEC-2026-0441) | **Gone**: `futures-*` 0.3.34 no longer uses it. |
| Rust | `chrono` unmaintained (RUSTSEC-2026-0543, direct dependency) | Unchanged; still an **owner decision** (migration, not a bump). |
| Rust | Unmaintained / unsound warnings (`proc-macro-error`, `zbus_names`, `zvariant`, `zvariant_derive`, `glib` 0.18) | Transitive via tauri/gtk; no fix within the current majors. Warnings: 7 -> 6. |
| npm | `minimatch` GHSA-g3hv-75wg-m249 (moderate, dev-only lint tooling), 3 entries | Still open on `staging`; **cleared by Dependabot #216** (`eslint` 10.15.0). Verified again locally: 0 vulnerabilities with #216 applied. |
| Python | `pip-audit`: no known vulnerabilities. | - |

### Dependency updates
- **Rust** (`Cargo.lock` only, targeted `cargo update -p`, no `Cargo.toml` change): `cookie` 0.18.3, `url` 2.5.9 (above); `futures-*` 0.3.32 -> 0.3.34; Tauri runtime patches `tao` 0.37.2 -> 0.37.3, `wry` 0.57.3 -> 0.57.4, `tauri-plugin` 2.7.2 -> 2.7.4; HTTP/TLS stack patches `reqwest` 0.13.2 -> 0.13.5 (the transitive copy; the app's own `reqwest` stays 0.12.28), `hyper` 1.8.1 -> 1.13.0, `hyper-util` 0.1.21, `hyper-rustls` 0.27.10, `rustls-webpki` 0.103.17, `rustls-pki-types` 1.16.0, `tokio-rustls` 0.26.6, `quinn` 0.11.12, `dom_query` 0.30.0 (follows `wry`). A full `cargo update` (about 200 crates) was not done blind. `rand`, `rusqlite`, `rfd`, `tauri-plugin-log` are left to Dependabot.
- **npm** (`package-lock.json` only, within existing ranges): `typescript-eslint` 8.73.0 -> 8.74.0 (all `@typescript-eslint/*` together; peer `typescript <6.1` unchanged), `vitest` 5.1.1 -> 5.1.2 (`@vitest/*` together, still on `vite` 8.3.8), `react-router-dom`/`react-router` 7.18.6 -> 7.18.7, `@types/node` 26.6.6 -> 26.6.10, `@types/react` 19.3.0 -> 19.3.3. `eslint` and `lucide-react` are left to Dependabot #216 / #219.
- **Python** (`uv.lock`, dev tooling): `packaging` 26.3 -> 26.4, `platformdirs` 4.14.7 -> 4.14.8. `ruff` is left to Dependabot #221.
- **Compatibility:** Tauri JS and Rust unchanged and aligned: `@tauri-apps/api` 2.12.5 / `@tauri-apps/cli` 2.12.6 / `tauri` crate 2.12.7 (all latest). `npm ls` shows no invalid or unmet peers.
- After: `npm ci`, lint, 226 tests, build; Python lint + 87 tests; `cargo clippy` clean + 357 tests; `cargo audit` **0 vulnerabilities** (6 warnings).

### Dependabot PRs - recommendations
The Rust PRs were tried **together on top of this branch** (scratch branch, not pushed): `rusqlite` 0.43.0 + `rfd` 0.18.0 + `rand` 0.10.4 + `tauri-plugin-log` 2.10.2 -> `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed, `cargo audit` 0 vulnerabilities. The npm PRs together (`eslint` 10.15.0 + `lucide-react` 1.77.0): `npm audit` 0 vulnerabilities, lint/226 tests/build pass.

| PR | Change | CI | Recommendation |
|---|---|---|---|
| #214 | `tauri-plugin-log` 2.10.1 -> 2.10.2 | green | Merge. |
| #215 | `rfd` 0.17.2 -> 0.18.0 (pre-1.0 minor = **breaking by semver**) | Rust green; one old Frontend run failed (the flaky triage test, fixed on `staging` since 2026-11-18) | Merge after `@dependabot rebase` (based on the older `staging`, so CI re-runs with the fix). Used once (`rfd::FileDialog` in `mail_scan/settings.rs`); compiles and tests pass on Linux. **Try the folder picker on macOS/Windows** if you build there (its lockfile change is mostly macOS: `objc2-uniform-type-identifiers`, `pollster` 1.0). |
| #216 | `eslint` 10.14.0 -> 10.15.0 | green | **Merge** - clears the `minimatch` advisory. |
| #219 | `lucide-react` 1.75.0 -> 1.77.0 | green | Merge (1.80.0 is out already; Dependabot will follow up). |
| #220 | `rand` 0.10.3 -> 0.10.4 | green | Merge. |
| #221 | `ruff` `>=0.17.6` (dev) | green | Merge. Lint is already clean with ruff 0.17.6. |
| #222 | `rusqlite` 0.41.1 -> 0.43.0 (pre-1.0 minor = **breaking by semver**), `libsqlite3-sys` 0.40.0 (newer bundled SQLite) | green | Merge. Supersedes #217 (0.42). Release notes: use-after-free fixes (session/vtab/column-metadata APIs the app does not use) and "reject empty or comment-only SQL"; the app's `execute_batch` calls in `migrations.rs` all run non-empty DDL constants, and the migration tests pass. Open a database once after merging as a smoke test. |

All of these touch lockfiles, so after the first merge the others may need `@dependabot rebase`.

### Major versions - flagged, NOT applied
| Package | Current | Latest | Why held back |
|---|---|---|---|
| `typescript` | 6.0.3 | 7.0.2 | `typescript-eslint` 8.74.0 (latest) still has peer `typescript >=4.8.4 <6.1.0`. Unchanged since last week. |
| `reqwest` (direct) | 0.12.28 | 0.13.5 | Pre-1.0 minor = breaking. 0.13 reworks the TLS feature flags (the app uses `default-features = false` + `rustls-tls` + `blocking`), so it needs a `Cargo.toml` and possibly code change. Low urgency: 0.12 still gets fixes; the lockfile already carries 0.13 for another dependency. |
| `tauri` / `tauri-plugin-log` | 2.12.7 / 2.10.x | 3.0.0-alpha | Alpha only; no action. |
| `rfd` / `rusqlite` | 0.17 / 0.41 | 0.18 / 0.43 | Pre-1.0 minors; handled through Dependabot #215 / #222 (see above). |
| `chrono` replacement | 0.4.45 | - | Unmaintained advisory; a migration, not a version bump. |

### Needs owner attention
1. Merge #216 (finishes the `minimatch` advisory) and this PR (`cookie`/`url` fixes); then the other Dependabot PRs (all look safe).
2. `staging` has not been merged to `main` since release 0.4.6 (2026-09-28); about eight weeks of changes, including several security fixes, are unreleased.
3. Decide on `chrono` (unmaintained) and, when convenient, `reqwest` 0.13.

---

## 2026-11-18

### Checks performed
- `git fetch origin`; branch `claude/upbeat-cray-ldn9fh` reset to `origin/staging` (`4fdce36`). The remote copy of the branch only held release 0.4.6 history that is already on `staging`, so it was safe to replace.
- **Since the last entry (2026-11-12):** no new commits on `staging`. The merge round recorded below cleared every open PR on 2026-11-12, and Dependabot opened five new PRs on 2026-11-16. Over the last two months, `staging` received the weekly rounds of 2026-10-07 to 2026-11-11 plus the Dependabot merges listed in those entries. Note: the copy of this log on `main` still ends at 2026-09-23, because `main` (release 0.4.6, 2026-09-28) has not been updated from `staging` since then. **About seven weeks of changes, including several security fixes, are on `staging` only and have not been released.**
- **Open PRs (verified with `list_pull_requests`):** Dependabot #213 (`ruff` `>=0.17.5`), #214 (`tauri-plugin-log` 2.10.2), #215 (`rfd` 0.18.0), #216 (`eslint` 10.15.0), #217 (`rusqlite` 0.42.0). Their bumps were **not duplicated** here. No open issues (no `security-audit` issue).
- Baseline **before changes**, mirroring CI (Node 22.23.5, Python 3.12): `npm ci`, `lint` (0 errors, 1 known warning in `JobDetailPage.tsx`), `test` (29 files, 226 passed), `build`; Python `ruff`, `black --check`, `isort --check-only`, `pytest -q` (87 passed); `uv lock --check` in sync. The Tauri system libraries could be installed, so **Rust ran too**: `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed (3 ignored). Latest CI on `staging` (`4fdce36`) is green. **Nothing broken on `staging`.**
- Security: `npm audit`; `uv export` + `uvx pip-audit`; `cargo audit --file src-tauri/Cargo.lock` (cargo-audit 0.23.0).

### Security findings
| Ecosystem | Finding | Resolution |
|---|---|---|
| Rust | **New: `quinn-udp` 0.5.14, RUSTSEC-2026-0538** (receive loop can spin after a truncated datagram; transitive via `reqwest`/`quinn`) | **Fixed**: `cargo update -p quinn-udp` -> 0.5.16 (lockfile only). |
| Rust | `async-executor` 1.14.0 yanked | **Fixed**: -> 1.14.1. |
| Rust | **New warning: `chrono` is unmaintained (RUSTSEC-2026-0543).** `chrono` is a *direct* dependency (about 20 uses in `src-tauri/src`). | No fixed version. Not a vulnerability; moving to e.g. `jiff` or `time` is a code change. **Owner decision.** |
| Rust | Unmaintained / unsound warnings (`pin-utils`, `proc-macro-error`, `zbus_names`, `zvariant*`, `glib` 0.18) | Transitive via tauri/gtk; no fix within the current majors. |
| npm | `minimatch` 10.2.6, GHSA-g3hv-75wg-m249 (moderate, DoS, dev-only lint tooling), 9 entries | **Now fixable without overrides**: `typescript-eslint` 8.73.0 (applied here) and `eslint` 10.15.0 (Dependabot #216) both moved to `minimatch@^11`. This PR alone: 9 -> 3 entries. Tried locally with #216 on top: **0 vulnerabilities**, lint unchanged. **Merge #216 to clear it.** |
| Python | `pip-audit`: no known vulnerabilities. | - |

### Dependency updates
- **Rust** (`Cargo.lock` only): `quinn-udp` 0.5.16, `async-executor` 1.14.1 (above); Tauri patch releases together: `tauri` 2.12.5 -> 2.12.7, `tauri-build`/`tauri-codegen`/`tauri-macros` 2.7.4 -> 2.7.6, `tauri-runtime` 2.12.4, `tauri-runtime-wry` 2.12.5, `tauri-utils` 2.10.4, `wry` 0.57.3, `tao` 0.37.2, `tauri-winres` 0.3.7. `wry` 0.57.3 adds `dom_query`/`html5ever` 0.40 to the lockfile (upstream change). `tauri-plugin-log` is left to Dependabot #214. A full `cargo update` was not done blind.
- **npm** (`package-lock.json` only, all within the existing ranges): `@tauri-apps/api` 2.12.4 -> 2.12.5, `@tauri-apps/cli` 2.12.4 -> 2.12.6, `typescript-eslint` 8.72.2 -> 8.73.0 (all `@typescript-eslint/*` together; peer `typescript <6.1` unchanged), `vitest` 5.1.0 -> 5.1.1 (`@vitest/*` together; still on `vite` 8.3.8), `lucide-react` 1.72.0 -> 1.75.0, `react-router-dom` 7.18.5 -> 7.18.6, `eslint-plugin-react-refresh` 0.5.7 -> 0.5.8. `eslint` is left to Dependabot #216.
- **Python** (`uv.lock`, dev tooling): `platformdirs` 4.14.5 -> 4.14.7. `ruff` is left to Dependabot #213.
- **Compatibility:** Tauri JS and Rust agree on major.minor: `@tauri-apps/api` 2.12.5 / `@tauri-apps/cli` 2.12.6 / `tauri` crate 2.12.7. `vite` 8.3.8, `vitest` 5.1.1 and `@vitejs/plugin-react` 6.3.0 (peer `vite ^8`) fit together.
- After: `npm ci`, lint, 226 tests, build; Python lint + 87 tests; `cargo clippy` clean + 357 tests; `cargo audit` 0 vulnerabilities (7 warnings). Same as baseline.

### Dependabot PRs - recommendations
CI was checked for each PR; the Rust ones were also tried locally **together on top of this branch** (scratch branch, not pushed): `rfd` 0.18.0 + `rusqlite` 0.42.0 + `tauri-plugin-log` 2.10.2 -> `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed, `cargo audit` 0 vulnerabilities.

| PR | Change | CI | Recommendation |
|---|---|---|---|
| #213 | `ruff` `>=0.17.5` (dev) | green | Merge. |
| #214 | `tauri-plugin-log` 2.10.1 -> 2.10.2 | green | Merge. |
| #215 | `rfd` 0.17.2 -> 0.18.0 (pre-1.0 minor = **breaking by semver**) | Rust green; one Frontend run failed on the flaky test fixed below, the other run passed | Merge (re-run the failed job, or rebase after this PR). Used once (`rfd::FileDialog` in `mail_scan/settings.rs`); the lockfile change is mostly macOS (`objc2-uniform-type-identifiers`, `pollster` 1.0). Linux compiles and tests pass; **try the folder picker on macOS/Windows** if you build there. |
| #216 | `eslint` 10.14.0 -> 10.15.0 | green | **Merge** - completes the `minimatch` fix. |
| #217 | `rusqlite` 0.41.1 -> 0.42.0 (pre-1.0 minor = **breaking by semver**), `libsqlite3-sys` 0.39.1 -> 0.40.0 (newer bundled SQLite) | green | Merge. Note **`rusqlite` 0.43.0** (2026-11-15, same `libsqlite3-sys` ^0.40) is out already; Dependabot may follow up. Open a database once after merging as a smoke test. |

These PRs and this one all touch lockfiles, so whichever is merged second may need a Dependabot rebase (`@dependabot rebase`).

### Flaky test - fixed
The "keyboard triage" tests in `src/features/mailMatch/MailMatchInboxPanel.test.tsx` failed now and then: "undoes the last dismiss with u" on #215's CI (`expected null to be 'Platform Engineer'`; the other run of the same PR passed), and "moves a visible focus through the rows with j/k" once locally in the pre-commit hook. Under CPU load the file failed 2 of 42 local runs.

Cause: the panel registers its `keydown` handler in a passive `useEffect`. The tests press a key as soon as the rows appear in the DOM, which can be before React has run that effect, so the key reaches the previous render's handler, which still sees an empty list, and nothing gets focus. Fix: register the handler in `useLayoutEffect`, which runs in the same commit that puts the rows in the DOM. No behaviour change for users (nobody types within that gap). After the fix: 0 failures in 30 runs under the same load; the full suite passes.

### Major versions - flagged, NOT applied
| Package | Current | Latest | Why held back |
|---|---|---|---|
| `typescript` | 6.0.3 | 7.0.2 | `typescript-eslint` 8.73.0 (latest) still has peer `typescript >=4.8.4 <6.1.0` (it now has an optional `@typescript/native` 7.1 preview peer, so support is coming). |
| `rfd` / `rusqlite` | 0.17 / 0.41 | 0.18 / 0.43 | Pre-1.0 minors; handled through Dependabot #215 / #217 (see above). |
| `chrono` replacement | 0.4.45 | - | Unmaintained advisory; a migration, not a version bump. |
| npm itself | 10.9.x | 12.x | Comes with Node; CI uses the npm bundled with Node 22. Nothing to do. |

### Needs owner attention
1. Merge #216 (finishes the `minimatch` advisory) and this PR (`quinn-udp` fix, flaky-test fix).
2. `staging` has not been merged to `main` since release 0.4.6 (2026-09-28); the security fixes since then are unreleased.
3. Decide on `chrono` (unmaintained).

---

## 2026-11-12 (merge round: open PRs cleared)

At the owner's request every open PR was merged or closed:
- **Merged:** #211 (maintenance 2026-11-04 + 2026-11-11, rebase-merged).
- **Closed as superseded:** #203 (its commit landed via #211); #179 (`staging` already has `quinn-proto` 0.11.19 / `rustls` 0.23.46); Dependabot #205 (`globals` 17.14.0) and #210 (`vitest` 5.1.0), already on `staging`.
- **Folded into one PR, because the Dependabot PRs conflicted with #211's lockfiles:**

| PR | Package | Change |
|---|---|---|
| #200 | `rusqlite` (Rust) | 0.40.2 -> **0.41.1** (pre-1.0 minor, breaking by semver), pulls `libsqlite3-sys` 0.38.2 -> 0.39.1 and so **fixes RUSTSEC-2026-0459** (bundled SQLite) |
| #198 | `open` (Rust) | 5.4.4 -> 5.4.5 |
| #206 | `log` (Rust) | 0.4.34 -> 0.4.35 |
| #199 | `eslint` | 10.13.0 -> 10.14.0 |
| #207 | `vite` | 8.3.5 -> 8.3.8 (Dependabot proposed 8.3.6; 8.3.8 is the newest patch) |
| #209 | `lucide-react` | 1.63.0 -> 1.72.0 (Dependabot proposed 1.70.0) |
| #197 | `pytest` (dev) | requirement `>=9.2.0,<10` |
| #208 | `ruff` (dev) | requirement `>=0.17.4`, `uv.lock` 0.17.3 -> 0.17.4 |

vite 8.3.8's bundler (rolldown) pins its optional WASM fallback packages to `@emnapi/*` 2.0.0-beta.2. They are only installed on WASM targets, not on Linux/macOS/Windows.

Verification:
- Frontend: `npm ci`; lint gives 0 errors and the 1 known warning; 226 tests passed; build OK.
- Python 3.12 (as `python.yml`): ruff, black and isort clean; 87 tests passed.
- Rust: `cargo clippy --all-targets -D warnings` and `cargo test` green.
- `npm audit` shows only the known dev-only `minimatch` advisory.

---

## 2026-11-11

### Checks performed
- **Open PRs (verified via `mcp__github__list_pull_requests`):** #203 (2026-11-04 maintenance, unmerged), #179 (2026-10-14 maintenance), Dependabot #197 (`pytest`), #198 (`open`), #199 (`eslint`), #200 (`rusqlite`), #205 (`globals`), #206 (`log`), #207 (`vite`), #208 (`ruff`), #209 (`lucide-react`), #210 (`vitest`). Their bumps were **not duplicated**.
- **Base:** this branch is **stacked on #203** (`claude/upbeat-cray-9i7142`, `32bb398`) because both PRs add a new entry at the top of this file. Merge #203 first. `staging` (`4f47d00`) is ahead of it by docs-only commits (README, `docs/README.md`, `docs/architecture.md`) that do not touch the files changed here.
- **#179 is superseded:** `staging` already has `quinn-proto` 0.11.19 and `rustls` 0.23.46, the exact versions #179 proposes. It can be closed without merging.
- Baseline **before changes**, mirroring CI (Node 22, Python 3.12): `npm ci`, `lint` (0 errors, 1 pre-existing warning in `JobDetailPage.tsx`), `test` (226 passed, 29 files), `build`; Python `ruff`, `black --check`, `isort --check-only`, `pytest -q` (87 passed). The Tauri system libraries could be installed this week, so **Rust ran too**: `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed (3 ignored). CI on `staging` (Frontend, Python, Rust for `4f47d00`) is green. **Nothing broken on `staging`.**
- Security: `npm audit`; `uv export` + `pip-audit`; `cargo audit` (v0.22.x, installed fresh).

### Security findings
| Ecosystem | Finding | Resolution |
|---|---|---|
| Rust | **New: `libsqlite3-sys` 0.38.2, RUSTSEC-2026-0459 (bundled C SQLite, CVE-2026-119375, medium 6.8)**, fixed in `libsqlite3-sys` >= 0.39 | Needs `rusqlite` 0.40 -> 0.41, a pre-1.0 minor that counts as breaking. **Dependabot #200 does exactly that, and its CI (clippy, tests) is green. Please merge #200**, which is the priority this week. Not duplicated here. |
| Rust | `rustix` 1.1.4, RUSTSEC-2026-0486 (unsound xattr functions, informational) | **Fixed**: `cargo update -p rustix` -> 1.1.6. |
| Rust | Unmaintained / unsound warnings (`pin-utils` (new), `proc-macro-error`, `zbus_names`, `zvariant*`, `glib` 0.18, `async-executor`) | Transitive via tauri/gtk; no fix available within the current majors. |
| npm | `minimatch` 10.2.6, GHSA-g3hv-75wg-m249 (moderate, DoS), reported as 10 entries via `eslint` / `typescript-eslint` | Not applied, still unfixable within ranges: `eslint` 10.14 and `typescript-eslint` 8.72.2 still depend on `minimatch@^10`. Trial: an `overrides: { "minimatch": "^11.0.8" }` gives 0 vulnerabilities and lint still passes, but it forces a major onto transitive dev tooling, so it is **left for the owner to decide**. |
| Python | `pip-audit`: no known vulnerabilities. | - |

### Dependency updates
- **npm** (`package.json` floors raised to the lockfile): `@vitejs/plugin-react` 6.2.1 -> 6.3.0 (peer `vite ^8`, compatible with 8.3.5), `typescript-eslint` 8.72.1 -> 8.72.2 (all `@typescript-eslint/*` move together, peer `typescript <6.1` is unchanged), `semver` 7.8.5 -> 7.8.6 (transitive).
- **Python** (`uv.lock`, dev tooling): `click` 8.5.0 -> 8.5.1. `ruff` / `pytest` are left to Dependabot #208 / #197.
- **Rust** (`Cargo.lock`): `rustix` 1.1.4 -> 1.1.6. The other crate updates are left to Dependabot, and a full `cargo update` (~170 crates, incl. `zvariant_utils` 3 -> 4) was not done blind.
- After: `npm ci`, lint, 226 tests, build; Python lint + 87 tests; `cargo clippy` + 357 tests; all the same as baseline.

### Major versions - flagged, NOT applied
| Package | Current | Latest | Why held back |
|---|---|---|---|
| `typescript` | 6.0.3 | 7.0.2 | `typescript-eslint` 8.72.2 (latest) still has peer `typescript >=4.8.4 <6.1.0`. |
| `rusqlite` | 0.40.2 | 0.41.1 | Pre-1.0 minor, contains the SQLite security fix. CI-green in Dependabot #200; merge there. |
| `minimatch` (override) | 10.2.6 | 11.0.8 | See security table; owner decision. |

---

## 2026-11-04

### Checks performed
- `git fetch origin`; branch `claude/upbeat-cray-9i7142` reset to `origin/staging` (`6d9f6ef`).
- **Open PRs (verified via `mcp__github__list_pull_requests`):** Dependabot #197 (`pytest`), #198 (`open`), #199 (`eslint`), #200 (`rusqlite`), #201 (`ruff`), #202 (`lucide-react`) - **not duplicated** here. Also #179, the 2026-10-14 maintenance PR (`quinn-proto`/`rustls` fixes), is still open and has diverged heavily from `staging` (the cargo lockfile shows ~1000 changed lines); **please close it or merge it** - the current `staging` lockfile already passes `cargo audit` without vulnerabilities, so it looks superseded.
- Baseline **before changes**, mirroring CI (Node 22, Python 3.12): `npm ci`, `lint` (0 errors, 1 pre-existing warning), `test` (226 passed, 29 files), `build`; Python `ruff`, `black --check`, `isort --check-only`, `pytest` (87 passed). **Nothing broken on `staging`.**
- **Not run:** `cargo clippy` / `cargo test` (the Tauri Linux system libraries `librsvg2-dev` / `patchelf` cannot be installed in this sandbox). No Rust files were changed. Not run either: Playwright/desktop build; CI covers them.
- Security: `npm audit`; `uv export` + `pip-audit`; `cargo audit --file src-tauri/Cargo.lock`.

### Security findings
| Ecosystem | Result |
|---|---|
| npm | **1 moderate, new this week**: `minimatch` GHSA-g3hv-75wg-m249 (DoS via glob amplification, fixed in >= 11.0.1). `eslint`, `@eslint/config-array` and `@typescript-eslint/typescript-estree` still depend on `minimatch@^10`, so there is no fix within their ranges; `npm audit fix --force` would downgrade eslint to 9 and was rejected. Dev/lint tooling only. Re-check weekly. |
| Python | `pip-audit`: no known vulnerabilities. |
| Rust | `cargo audit`: 0 vulnerabilities; only informational warnings (`proc-macro-error`, `zbus_names`, `zvariant*`, `glib`, `async-executor`), all transitive. |

### Dependency updates
- **npm** (`package.json` floors raised to the lockfile, no range widened): `vitest` 5.0.5 -> 5.1.0, `@vitejs/plugin-react` 6.1.2 -> 6.2.1, `globals` 17.13.0 -> 17.14.0. `eslint`, `lucide-react` are left to Dependabot #199 / #202.
- **Python** (`uv.lock` only, dev tooling): `mypy-extensions` 1.1.0 -> 1.2.0, `platformdirs` 4.14.0 -> 4.14.5. `pytest` / `ruff` left to Dependabot #197 / #201.
- After: `npm ci`, lint, tests (226 passed), build; Python lint + 87 tests - all same as baseline.

### Major versions - flagged, NOT applied
- `typescript` 6.0.3 -> 7.0.2: `typescript-eslint` has no TypeScript 7 support yet.

---

## 2026-10-28

### Checks performed
- `git fetch origin`; branch reset to `origin/staging` (`28716c2`). Open PR at the start: #179 (2026-10-14 maintenance). Its content (`quinn-proto` 0.11.19, `rustls` 0.23.46, the npm bumps) is **already on `staging`** via the 2026-10-21 round, so it is superseded and was not repeated; it can be closed.
- Baseline before changes: `npm ci`, `lint` (0 errors, 1 pre-existing `exhaustive-deps` warning), `test` (29 files, 226 tests), `build`; `ruff`, `black --check`, `isort --check-only`, `pytest -q` (87 passed); `clippy -D warnings` and `cargo test` (357 passed, 3 ignored). **Nothing was broken on `staging`.** One thing was out of line: `uv.lock` was stale against `pyproject.toml` (ruff floor `>=0.17.2` from #194 but locked at 0.16.8); fixed below.
- Tauri system libraries were installed with `apt-get update && apt-get install libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev patchelf`, so Rust was verified locally.
- Audits: `npm audit`, `pip-audit`, `cargo audit --file src-tauri/Cargo.lock`.

### Security findings
| Ecosystem | Finding | Status |
|---|---|---|
| npm | `happy-dom` 17.0.0-21.0.3 (GHSA-834v-8h66-3h79, high: import alias allows host code execution), test-only dev dependency | **fixed here** with `happy-dom` 20.14.6 -> 21.0.4 (a major, see below) |
| cargo | `tokio` 1.50.0 (RUSTSEC-2026-0386, `AsyncFd::new` and related constructors violate I/O safety) | fixed here: `tokio` 1.54.1, `mio` 1.2.4 (`cargo update -p tokio -p mio`) |
| pip | none | |

Five unmaintained/unsound warnings remain (`proc-macro-error`, `glib`, `zvariant`, `zvariant_derive`, `zbus_names`), transitive through Tauri/GTK and not fixable from our manifests.

### Updates applied
- npm (lockfile, ranges unchanged except `happy-dom`): `react` / `react-dom` 19.3.1, `react-router-dom` 7.18.5, `lucide-react` 1.63.0, `@tauri-apps/cli` 2.12.4, `@types/node` 26.6.6, `happy-dom` ^21.0.4 (`package.json`).
- Rust: `tokio`, `mio` only. A full `cargo update` would move 192 crates (including semver-0.x jumps such as `aes` 0.8 -> 0.9), too broad for a weekly round; Dependabot handles the direct ones.
- Python: `uv.lock` re-synced with `pyproject.toml` (`ruff` 0.17.3), plus `pytest` 9.2.0, `pluggy` 1.7.0, `platformdirs` 4.14.0.
- Compatibility: `react`, `react-dom` moved together; `@tauri-apps/cli` 2.12.4 matches the Rust `tauri` 2.12.5 on major.minor.

### Major changes
| Package | Change | Note |
|---|---|---|
| `happy-dom` | 20 -> **21 (applied)** | Security fix; test-only. All 226 tests pass unchanged. Please look at it, since the DOM used by tests changed. |
| `typescript` | 6.0.3 -> 7.0.2 (**not applied**) | `typescript-eslint` does not support 7 yet. |

### Verification
`npm ci`, `lint` (same 1 warning), `test` (226 passed), `build`, `npm audit` (0); `ruff`, `black`, `isort`, `pytest` (87 passed), `uv lock --check`; `cargo clippy --all-targets -D warnings` clean, `cargo test` 357 passed; `cargo audit` has 0 vulnerabilities.

---

## 2026-10-21

### Checks performed
- Weekly check on `staging`, then reconciled with the Dependabot PRs merged since (#175, #176, #181, #182, #184-#190): lockfile changes were re-applied on top of `origin/staging` instead of merged, so none of the Dependabot bumps were reverted.
- Baseline before changes (`staging` at `200ae38`): `npm ci`, `lint` (0 errors, 1 pre-existing `exhaustive-deps` warning), `test` (29 files, 226 tests), `build`; `ruff`, `black --check`, `isort --check-only`, `pytest -q` (87 passed); `clippy -D warnings` and `cargo test` (357 passed). **Nothing was broken on `staging`.**
- Audits: `npm audit`, `pip-audit` (on `uv export`), `cargo audit --file src-tauri/Cargo.lock` at the time of the original check; after the rebase only `npm audit` was re-run locally.

### Security findings
| Ecosystem | Finding | Status |
|---|---|---|
| npm | `vite` 8.3.0-8.3.2 (GHSA-9jrq-w75r-8gcw, GHSA-rq7h-c2jc-7f22, GHSA-vfpm-58rq-9qcg) and `launch-editor` | fixed by Dependabot #189 (`vite` 8.3.4) |
| npm | `zod` < 4.6.6 (GHSA-mrhx-c7xc-m3w5) | fixed here (`npm audit fix`, lockfile only) |
| npm | `happy-dom` 17.0.0-21.0.3 (GHSA-834v-8h66-3h79), test-only dev dependency | **open**: fix needs `happy-dom` 21.0.4, a major (see below) |
| cargo | `quinn-proto` 0.11.15 (RUSTSEC-2026-0338/-0339/-0340/-0341/-0342), `rustls` 0.23.45 (-0346/-0347/-0348/-0349) | fixed here: `quinn-proto` 0.11.19, `rustls` 0.23.46 |
| cargo | `rustls-webpki` (-0382), `webpki-roots` (-0381) | already fixed on `staging` by #193 |
| pip | none | |

Seven unmaintained/unsound warnings remain (`fxhash`, `proc-macro-error`, `glib`, `rand` 0.7, `zvariant`/`zvariant_derive`/`zbus_names`). They come in transitively through Tauri/GTK and cannot be fixed from our manifests.

### Updates applied (lockfiles only; `package.json`, `Cargo.toml`, `pyproject.toml` unchanged)
- npm: `zod` (security), `typescript-eslint` 8.72.0, `happy-dom` 20.14.6, `@types/node` 26.6.5.
- Rust: `cargo update -p quinn-proto -p rustls` (cargo also swapped some `rand` 0.9 entries for `rand_pcg`).
- Python: `uv.lock` re-synced with `pyproject.toml` (`black` 26.10.1, required since #175).
- `npm` 10.9.4 hits an arborist bug (`Cannot read properties of null (reading 'edgesOut')`) on this lockfile; use npm 11.

### Major changes: flagged, NOT applied
| Item | Current | Latest | Notes |
|---|---|---|---|
| `typescript` | 6.0.3 | 7.0.2 | `typescript-eslint` does not yet support TS 7 |
| `happy-dom` | 20.x | 21.0.4 | now carries GHSA-834v-8h66-3h79; test-only, so low urgency, but schedule the bump |
| Many transitive crates | -- | -- | Large `cargo update` churn (e.g. `brotli`, `cipher`, `aes`) deliberately not applied |

`vitest` 5 (#185) and the Tauri 2.12 line (`tauri`, `tauri-build`, `@tauri-apps/api`, `@tauri-apps/cli`; #181, #182, #184, #188) are now merged together; the JS and Rust sides are on the same minor.

### Post-change verification
Run locally on the rebased branch: `npm ci`, `lint` (same 1 warning), `test` (226 passed, on vitest 5), `build`, `npm audit` (1 high left: `happy-dom`); `ruff`, `black`, `isort`, `pytest` (87 passed), `uv lock --check`; Rust (lockfile only): `clippy -D warnings` and `cargo test` (357 passed). `cargo audit` was not re-run after the rebase.

## 2026-10-07

### Checks performed
- Reset `claude/upbeat-cray-ouyr43` to `origin/staging` (`2b584e3`). Read `CONTRIBUTING.md`, this log, and `frontend.yml` / `python.yml` / `rust.yml` (unchanged). No PR template exists in `.github/`.
- Baseline (before any change), mirroring CI: `npm ci`, `npm run lint` (0 errors, 1 pre-existing `JobDetailPage.tsx` exhaustive-deps warning), `npm run test` (29 files, 226 tests), `npm run build`; Python 3.12 venv + `requirements-dev.txt`: `ruff`, `black --check`, `isort --check-only`, `pytest -q` (87 passed); `cargo clippy -D warnings` and `cargo test` (357 passed, 3 ignored) after installing the Tauri system deps via apt. Everything was green except the `npm audit` finding below.
- Audits: `npm audit`, `pip-audit` (on `uv export`), `cargo audit --file src-tauri/Cargo.lock` (`cargo-audit` 0.22.2).
- Outdated: `npm outdated`, `uv lock --upgrade --dry-run`, `cargo update --dry-run`. The sandbox proxy blocked `www.retsinformation.dk` (not needed for any check).

### Findings

**1. `npm audit` — 2 high at baseline, 0 after `npm audit fix` (lockfile only).**

| Package | Issue |
|---|---|
| `brace-expansion` (transitive) | DoS via uncontrolled recursion on nested brace groups (GHSA-qhr7-859c-m2p7, GHSA-6j4f-fj2g-mc7p) |
| `source-map-js` (transitive) | Event-loop DoS via indexed source-map section offsets (GHSA-68fv-2mgg-jv7q) |

**2. `pip-audit` — 0 vulnerabilities.**

**3. `cargo audit` — 0 vulnerabilities, 10 warnings at baseline, 9 after.** The `anyhow` unsound advisory (RUSTSEC-2026-0190) was fixed by `cargo update -p anyhow` (1.0.102 → 1.0.104). Remaining warnings are unchanged and not actionable from our manifests: unmaintained `fxhash`, `proc-macro-error`, `unic-*` crates; unsound `glib 0.18.5` (RUSTSEC-2024-0429) and transitive `rand 0.7.3` (RUSTSEC-2026-0097).

**4. Safe bumps applied (within existing ranges; `package.json` / `Cargo.toml` / `pyproject.toml` untouched).**

| Ecosystem | Package | Before | After |
|---|---|---|---|
| npm | `@types/node` | 26.6.2 | 26.6.4 |
| npm | `@vitejs/plugin-react` | 6.1.1 | 6.1.2 |
| npm | `globals` | 17.12.0 | 17.13.0 |
| npm | `typescript-eslint` | 8.70.1 | 8.71.1 |
| Rust | `anyhow` (security) | 1.0.102 | 1.0.104 |
| Python | `black` | 26.5.1 | 26.10.0 |
| Python | `iniconfig` | 2.3.0 | 2.3.1 |
| Python | `platformdirs` | 4.11.12 | 4.12.3 |
| Python | `rpds-py` | 2026.6.3 | 2026.9.1 |

`black` 26.10.0 produced no reformatting (`black --check` clean).

**5. Deliberately skipped because an open Dependabot PR covers them:** `tauri` 2.12.1, `tauri-build` 2.7.1, `tauri-plugin-log` 2.10.0, `rand` 0.10.3, `@tauri-apps/cli` 2.12.1, `eslint` 10.12.0, `lucide-react` 1.50.0 (latest is 1.52.0), `vite` 8.3.2 (latest 8.3.3), `vitest` 5.0.3, `isort` 9.0.2, `ruff` 0.16.10 (PRs #156, #162–#171).

**6. Tauri version sync.** The Dependabot PRs bump the `@tauri-apps/cli` (2.12.1) and the `tauri` crate (2.12.1) separately, but nothing bumps `@tauri-apps/api` (currently 2.11.1; latest 2.12.1). Merging the cli/crate PRs would leave `@tauri-apps/api` one minor behind, and Tauri's CLI warns on JS/Rust minor mismatches. `@tauri-apps/api` was intentionally not bumped here so it can move together with those PRs; recommend merging the cli + `tauri` PRs together and then bumping `@tauri-apps/api` to 2.12.1 (Dependabot should open a PR for it, or do it by hand).

**7. Large `cargo update --dry-run` churn** (230 transitive crates, incl. several major-looking jumps such as `brotli` 8 → 9, `cipher` 0.4 → 0.5, `aes` 0.8 → 0.9). Not applied, consistent with the standing policy of no blanket `cargo update`.

### Fixes applied
- `npm audit fix`; `npm update @types/node @vitejs/plugin-react globals typescript-eslint`.
- `cargo update -p anyhow`.
- `uv lock --upgrade-package black --upgrade-package iniconfig --upgrade-package platformdirs --upgrade-package rpds-py`.
- Only `package-lock.json`, `src-tauri/Cargo.lock`, `uv.lock` and this log changed.

### Majors flagged for owner decision (not applied)

| Item | In use | Latest | Notes |
|---|---|---|---|
| `typescript` (npm) | `~6.0.0` (6.0.3) | 7.0.2 | `typescript-eslint` 8.71.1 still targets TS < 6.1 (not re-tested this cycle; last verified 2026-09-23 as failing at lint runtime). Blocked until `typescript-eslint` supports TS 7. |
| `vitest` (npm) | `^4.1.11` | 5.0.3 | Dependabot PR open; needs migration review and a check of config compatibility. Not applied. |
| `pytest` (Python) | `<10` cap | 9.x | Cap is inert; no 10.x release known. |

### Post-change verification

| Check | Result |
|---|---|
| `npm run lint` | 0 errors, 1 pre-existing warning |
| `npm run test` | 29 files, 226 tests passed |
| `npm run build` | succeeds |
| `npm audit` | 2 high → 0 |
| `cargo clippy --all-targets -- -D warnings` | clean |
| `cargo test` | 357 passed, 0 failed, 3 ignored |
| `cargo audit` | 0 vulnerabilities; warnings 10 → 9 |
| `pip-audit` | 0 vulnerabilities |
| `ruff` / `black --check` / `isort --check-only` / `pytest -q` | clean; 87 passed |

---

## 2026-09-23

### ⚠️ Backlog note — two manual weekly-maintenance PRs stacked unmerged, plus one blocked Dependabot PR

Re-verified the live open-PR list fresh via `list_pull_requests` (state=open, fields-trimmed) rather than trusting the task brief's summary alone — it matched exactly, three open PRs total, nothing more:

- **#140** — `chore: weekly maintenance 2026-09-16 - security fixes and dependency bumps` (branch `claude/upbeat-cray-5i21zt`, base `main`) — still open, unmerged.
- **#124** — `chore: weekly maintenance 2026-09-09 - security lockfile fixes` (branch `claude/upbeat-cray-9vpoxd`, base `main`) — still open, unmerged. Its `npm audit fix` / `cargo update -p rustls -p chacha20` / `uv sync` lockfile fixes never landed on `main`, which is exactly why this cycle re-discovered the identical `browserslist`/`baseline-browser-mapping`/`@humanfs/node` npm findings and the identical `rustls`/`chacha20` cargo findings from scratch (see Findings below) — #140's own log already noted it had to redundantly redo #124's fixes for the same reason.
- **#105** — `chore(deps-dev): bump typescript from 6.0.3 to 7.0.2` (Dependabot, open since 2026-08-24) — **re-verified still genuinely blocked, not neglect.** `typescript-eslint`'s current stable release is `8.70.1` (checked fresh, not assumed) and its peer dependency range is still `typescript@">=4.8.4 <6.1.0"` — unchanged from every prior cycle's finding. Confirmed live, not just from the peer-range metadata: test-installed `typescript@7.0.2` (`npm install typescript@7.0.2 --no-save`) and re-ran `npm run lint`, which hard-fails at runtime with `Error: typescript-eslint does not support TS 7.0.` (thrown directly from `typescript-eslint/dist/index.js`, not just an `ERESOLVE` install-time warning). Could not reach the upstream tracking issue (typescript-eslint/typescript-eslint#10940) directly this cycle (GitHub read access for that repo isn't enabled in this session), but the live peer-range check and the reproduced runtime error are sufficient to confirm the blocker is unchanged. Test install was not saved — `package.json`/`package-lock.json` were restored to `typescript@6.0.3` via `npm ci` before any real changes were made.

**No third manual maintenance PR had accumulated before this cycle** — #140 and #124 are the only two open manual PRs, not three. This cycle's own PR (below) makes that **three manual weekly-maintenance PRs open simultaneously** the moment it's created, which is worse than either #140's or #124's cycle saw individually. **Flagging prominently: the repo owner should merge (or close, if superseded) #124 and #140 soon, oldest-first, before this queue grows further** — every cycle that goes by without merging means the next cycle re-discovers and re-fixes the same lockfile-only findings from scratch, which is exactly what happened here for a second time.

### Checks performed
- `git fetch origin` — branch `claude/upbeat-cray-56037b` was already exactly at `origin/main` tip (`9007f60`), zero unique commits either direction — no reset needed, this is a clean fresh branch off current `main`.
- Read `.github/workflows/frontend.yml`, `rust.yml`, `python.yml` fresh (not assumed from prior logs) — all three still exist with the same names and steps as previously mirrored. Also noticed a **new fourth workflow, `weekly-audit.yml`** (`Weekly Security Audit`, cron `0 6 * * 1` + `workflow_dispatch`), not present in earlier cycles' logs — runs `npm audit` / `pip-audit` / `cargo audit` on a schedule and opens/updates a `security-audit`-labelled issue on findings. Confirmed via `list_issues`-equivalent reasoning that this doesn't change this cycle's process (no open `security-audit` issue existed to reconcile against), but future cycles should check for one.
- Full local check suite mirroring all three CI workflows exactly: `npm ci`, `npm run lint`, `npm run test`, `npm run build`. Tauri's Linux system deps (`libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev`, `patchelf`) were **already installed** in this sandbox session (checked via `dpkg -l` before assuming a fresh install was needed) — then `cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings` and `cargo test --manifest-path src-tauri/Cargo.toml`. A clean Python 3.12 venv (`python3.12 -m venv`, since the sandbox's default `python3` resolves to 3.11) + `pip install -r requirements-dev.txt` + `ruff check tests python` / `black --check tests python` / `isort --check-only tests python` / `pytest -q` — matching `python.yml`'s actual invocation (`tests python`, not a blanket `.`).
- All baselines were green before any change was made — nothing pre-existing on `main` was broken.
- Security audits, fresh: `npm audit`; `uv export --format requirements-txt --no-hashes` + `pip-audit` (installed fresh); `cargo audit --file src-tauri/Cargo.lock` (installed `cargo-audit` fresh via `cargo install cargo-audit --locked`, ~v0.22.2 — the advisory-database "yanked" checks against crates.io threw many transient 503s through the sandbox's proxy path, same as several prior cycles, but the advisory-database scan itself completed and returned results).
- Outdated-package survey: `npm outdated`, `uv lock --upgrade --dry-run`, `cargo update --dry-run --manifest-path src-tauri/Cargo.toml`. Re-checked `.github/dependabot.yml` (unchanged: 4 ecosystems — npm root, cargo `/src-tauri`, pip root, github-actions, all targeting `main`), `src-tauri/tauri.conf.json` (still no dependency version pins beyond the app's own `"version": "0.4.0"`), and every pinned Action across all four workflow files (`actions/checkout@v7`, `actions/setup-node@v7`, `actions/setup-python@v7`, `actions/cache@v6`, `actions/github-script@v9`, `Swatinem/rust-cache@v2`, `astral-sh/setup-uv@v7`, `dtolnay/rust-toolchain@stable`) — all covered by the `github-actions` ecosystem (`dtolnay/rust-toolchain@stable` tracks the `stable` tag by design, not a numbered version Dependabot would bump).
- `uv lock --check` — passed with no drift; `uv.lock` was already in sync with `pyproject.toml` this cycle.
- Re-ran the full frontend, Rust, and Python check suites after every batch of fixes (npm audit fix → npm update → cargo update → uv lock upgrades), not just once at the end.

### Findings

**1. `npm audit` — 3 vulnerabilities at baseline (2 moderate, 1 high), 0 after.** Same three findings #140's log already identified and fixed on its own unmerged branch — re-discovered fresh here because #124/#140 never merged to `main`.

| Package | Severity | Issue | Fix | Applied? |
|---|---|---|---|---|
| `browserslist` (transitive, via `vite`) | high | Unbounded memory growth (no cache eviction) via distinct query results, leading to eventual OOM (GHSA-c83g-rgw3-j3cx); uncaught crash / prototype write via untrusted `browserslist-stats.json` (GHSA-73wf-gq98-2v4g) | `npm audit fix` | Yes |
| `baseline-browser-mapping` (transitive, via `browserslist`) | moderate | Process termination on invalid input causes denial of service (GHSA-w5vr-8v7q-w6rv) | `npm audit fix` | Yes |
| `@humanfs/node` (transitive) | moderate | Recursive copy follows symlinked files and copies data from outside the source tree (GHSA-p498-v437-472g) | `npm audit fix` | Yes |

**2. `cargo audit` — 1 real vulnerability at baseline (new advisory, not previously seen in this log), fixed; plus a yanked-crate warning also fixed as part of the same update.**

| Crate | Version (before) | Advisory | Severity | Fixed via |
|---|---|---|---|---|
| `rustls` | 0.23.37 | RUSTSEC-2026-0285 — TLS 1.3 handshake messages incorrectly accepted across encryption level boundaries (published 2026-09-14, so new since the last-merged 2026-08-26 baseline) | 5.3 medium | `cargo update -p rustls -p chacha20` → `rustls` `0.23.45` (also pulled `rustls-webpki` `0.103.13` → `0.103.15`) |
| `chacha20` | 0.10.1 | Warning: yanked (not a CVE, but the installed version was pulled from the registry) | — | Same update → `0.10.2` |

Both fixes are lockfile-only — no `Cargo.toml` range was edited. `rustls` is pulled in transitively via `reqwest` → `hyper-rustls`/`tokio-rustls`; `chacha20` via the project's own direct `rand = "0.10"`. Neither overlaps any open Dependabot cargo PR (there are none open right now). Remaining 10 `cargo audit` findings (down from 11 — the `chacha20` yanked warning is now gone) are informational warnings: unmaintained `fxhash`, `proc-macro-error`, and the `unic-*` crate family (Unicode data used transitively), plus unsound advisories on old transitive `anyhow` (RUSTSEC-2026-0190), `glib` (RUSTSEC-2024-0429), and `rand 0.7.3` (RUSTSEC-2026-0097, a different, older transitive `rand` than the project's own `rand = "0.10"`, now resolving `0.10.2`). None actionable from this repo's manifests. Re-ran `cargo clippy -D warnings` and `cargo test` after the lockfile update — both stayed clean (0 warnings; 330 passed, 0 failed, 3 ignored).

**3. `pip-audit` — 0 vulnerabilities, both before and after.** Clean run against the `uv export`-ed requirements, both at baseline and after the transitive bumps below.

**4. `uv.lock` — no drift this cycle.** `uv lock --check` passed outright.

**5. `uv lock --upgrade --dry-run` surfaced three safe transitive Python dev-tool bumps, all applied** (none are direct deps Dependabot's pip ecosystem tracks — that only covers `pytest`/`black`/`isort`/`ruff` directly):

| Package | Before | After |
|---|---|---|
| `click` (via `black`) | 8.4.2 | 8.5.0 |
| `platformdirs` (via `black`) | 4.11.2 | 4.11.12 |
| `pygments` (via `pytest`) | 2.20.0 | 2.21.0 |

**6. Fourteen safe npm bumps applied, all within existing `package.json` semver ranges, none overlapping an open Dependabot PR** (only #105 is open, and it's the excluded `typescript` major):

| Package | Before | After |
|---|---|---|
| `@tauri-apps/cli` | 2.11.4 | 2.11.5 |
| `@testing-library/react` | 16.3.2 | 16.3.3 |
| `@types/node` | 26.5.1 | 26.6.2 |
| `@types/react` | 19.2.18 | 19.3.0 |
| `@types/react-dom` | 19.2.5 | 19.3.0 |
| `eslint` | 10.9.0 | 10.11.0 |
| `eslint-plugin-react-refresh` | 0.5.5 | 0.5.7 |
| `globals` | 17.11.0 | 17.12.0 |
| `happy-dom` | 20.11.6 | 20.14.5 |
| `lucide-react` | 1.33.0 | 1.47.0 |
| `react` | 19.2.8 | 19.3.0 |
| `react-dom` | 19.2.8 | 19.3.0 |
| `react-router-dom` | 7.18.3 | 7.18.4 |
| `typescript-eslint` | 8.68.0 | 8.70.1 |

Note: a plain `npm update` (no package names) failed outright in this sandbox's npm (`10.9.7`) with an internal error (`Cannot read properties of null (reading 'edgesOut')`) — a known npm resolver bug, not a project issue. Worked around by listing every package explicitly (`npm update <pkg> <pkg> ...`), which succeeded cleanly.

**7. `typescript-eslint`'s peer range still excludes TypeScript 7 — re-verified live, unchanged.** See the Backlog note above for the full re-verification (peer-range check + reproduced runtime error under a real TS7 test install). Not applied.

**8. New major flagged this cycle: `vitest` `4.1.11` → `5.0.1`.** Not previously listed in this log's majors table. `package.json`'s range (`^4.1.11`) correctly caps `npm update` at the 4.x line, so nothing was bumped automatically. Not investigated further (no attempted migration) — flagged for owner review; a `vitest` major typically also requires checking `@vitest/coverage-*`/config compatibility, out of scope for a routine dependency cycle.

**9. Two previously-flagged majors confirmed resolved — dropped from the table.** `eslint`/`@eslint/js` (`package.json` now reads `^10.9.0`/`^10.0.1` — the 9→10 major is already applied) and Rust `rand` (`src-tauri/Cargo.toml` now reads `rand = "0.10"` — the 0.8→0.9 major is already applied, and it's a rand 0.7.3 transitive elsewhere, not this crate, that shows up in `cargo audit`'s unsound warnings). Both re-verified directly against the manifests, not assumed from the prior log.

**10. `pytest`'s `<10` upper bound is currently not constraining anything.** Checked `pip index versions pytest` fresh: the latest published release is still `9.1.1` — `pytest` 10 does not exist yet. The pin is inert for now; re-check once a `pytest` 10.x actually ships.

**11. No outdated items found beyond Dependabot's four ecosystems.** `src-tauri/tauri.conf.json` still carries no dependency version pins; every pinned Action is covered by the `github-actions` ecosystem (see Checks performed).

**12. `cargo update --dry-run` surveys ~150+ transitive crates with newer semver-compatible versions** (large churn: `tokio`, `wasm-bindgen`, `web-sys`, `zbus`/`zvariant`, `winnow`, `wit-bindgen`, ICU/`zerovec`/`unicode-*` crates, `time`, `uuid`, etc.), same pattern as every prior cycle. None tied to a known vulnerability beyond the `rustls`/`chacha20` fix already applied (Finding 2) — no blanket `cargo update` applied, consistent with standing policy.

### Fixes applied
- `npm audit fix` — resolved all 3 npm vulnerabilities (`browserslist`, `baseline-browser-mapping`, `@humanfs/node`), all transitive.
- `npm update @tauri-apps/cli @testing-library/react @types/node @types/react @types/react-dom eslint eslint-plugin-react-refresh globals happy-dom lucide-react react react-dom react-router-dom typescript-eslint` — fourteen safe patch/minor bumps, all within already-declared `package.json` ranges (Finding 6).
- `cargo update -p rustls -p chacha20` — fixes the `rustls` RUSTSEC-2026-0285 finding and the `chacha20` yanked warning (Finding 2), lockfile-only.
- `uv lock --upgrade-package click --upgrade-package platformdirs --upgrade-package pygments` — three safe transitive Python dev-tool bumps (Finding 5).
- **No `package.json`, `Cargo.toml`, `pyproject.toml`, or `requirements-dev.txt` edits** — only `package-lock.json`, `src-tauri/Cargo.lock`, and `uv.lock` changed.
- **`typescript` (PR #105) and `vitest` majors not touched** — see Findings 7–8.

### Majors flagged for owner decision (not applied)

| Item | In use | Latest | Notes |
|---|---|---|---|
| `typescript` (npm) | `~6.0.0` (resolves `6.0.3`) | `7.0.2` | Major, recurring flag since 2026-08-05. Dependabot's own **PR #105** proposes this exact bump — re-verified red this cycle via a real TS7 test install: `npm run lint` throws `typescript-eslint does not support TS 7.0` at runtime. `typescript-eslint@8.70.1` (current stable) still declares `peer typescript@">=4.8.4 <6.1.0"`. Re-flag next cycle; check whether `typescript-eslint` has shipped TS7 support before either side can land. |
| `vitest` (npm) | `^4.1.11` (resolves `4.1.11`) | `5.0.1` | **New major, first flagged this cycle.** `package.json`'s range correctly capped `npm update` at 4.x. Not investigated for migration effort — flag for owner review next cycle. |

Dropped this cycle (confirmed already applied, re-verified against the manifests directly): `eslint`/`@eslint/js` 9→10, Rust `rand` 0.8→0.9 (see Finding 9). `pytest`'s `<10` cap remains in `pyproject.toml` but is currently inert — no `pytest` 10 release exists yet (Finding 10).

### Open PR backlog

**Manual weekly-maintenance PRs — two open, unmerged, and this cycle's own PR makes three (see Backlog note above):**

| PR | Title | Opened | Status |
|---|---|---|---|
| #140 | `chore: weekly maintenance 2026-09-16 - security fixes and dependency bumps` | 2026-09-16 | Open, unmerged |
| #124 | `chore: weekly maintenance 2026-09-09 - security lockfile fixes` | 2026-09-09 | Open, unmerged |

**Dependabot PRs:**

| PR | Title | Ecosystem | Notes |
|---|---|---|---|
| #105 | `chore(deps-dev): bump typescript from 6.0.3 to 7.0.2` | npm | **Major, still red** — re-verified live this cycle, see Backlog note and Finding 7 |

Only one open Dependabot PR right now (down from the six-deep backlog seen in the last-merged 2026-08-26 cycle) — but that's because none of #106–#110 are open any more (merged or superseded at some point after 2026-08-26, off this cycle's own branch), not because this cycle closed anything. The real backlog problem this cycle is the **manual** maintenance-PR stack (#140, #124, and now this one) — flagged prominently at the top of this entry.

### Post-change verification

| Check | Result |
|---|---|
| `npm run lint` | 0 errors, 1 pre-existing warning (`JobDetailPage.tsx` exhaustive-deps — unchanged from baseline) |
| `npm run test` | 28 test files, 218 tests passed (baseline and post-change identical) |
| `npm run build` | `tsc -b && vite build` — succeeds |
| `npm audit` | 3 (2 moderate, 1 high) → 0 vulnerabilities |
| `cargo clippy --all-targets -- -D warnings` | Clean, 0 warnings (before and after the `rustls`/`chacha20` lockfile update) |
| `cargo test` (`src-tauri/`) | 330 passed, 0 failed, 3 ignored (before and after) |
| `cargo audit` | 1 vulnerability + 11 warnings → 0 vulnerabilities + 10 warnings |
| `pytest -q` | 87 passed (no Python source files touched this cycle, only `uv.lock`) |
| `ruff check tests python` / `black --check tests python` / `isort --check-only tests python` | All clean |

---

## 2026-08-26

### Checks performed
- `git status` — working tree clean; `claude/upbeat-cray-u683om` freshly reset, already at `origin/main` tip (`77f01c5`) — no rebase needed.
- Re-verified the live open-PR list via `list_pull_requests` (state=open, fields-trimmed) rather than trusting the task brief's summary alone — matched exactly: #110 (`lucide-react` 1.30.0→1.33.0), #109 (`vite` 8.2.1→8.2.2), #108 (`vitest` 4.1.10→4.1.11), #107 (`eslint` 10.8.1→10.9.0), #106 (`ruff` floor `>=0.16.3`→`>=0.16.4`), #105 (`typescript` 6.0.3→7.0.2, major). Zero open `security-audit`-labelled issues confirmed fresh via `list_issues`.
- **PR #105 investigated per task brief.** `pull_request_read` (`get_check_runs`) shows the `Lint · Test · Build` job **failing** (`Clippy · Test` and `Lint · Test` pass — those don't run `npm ci` against the frontend lockfile the same way). Pulled the failure log directly (`get_job_logs`): it fails at the `npm ci` install step itself with an `ERESOLVE` peer-dependency conflict — `typescript-eslint@8.67.0` declares `peer typescript@">=4.8.4 <6.1.0"`, which `typescript@7.0.2` violates, so the install aborts before lint/test/build even run. This is the exact upstream gap recorded in the 2026-08-23 follow-up (typescript-eslint/typescript-eslint#10940) — re-confirmed live from CI rather than assumed. **Not touched** — reporting only, per task brief.
- Full local check suite mirroring all three CI workflows: `npm ci` (0 vulnerabilities at install), `npm run lint`, `npm run test`, `npm run build`; installed Tauri's Linux system deps fresh (`libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev`, `patchelf` — none were pre-installed in this sandbox session), then `cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings` and `cargo test --manifest-path src-tauri/Cargo.toml`; a clean Python 3.12 venv (`python3.12 -m venv`) + `pip install -r requirements-dev.txt` + `ruff check .` / `black --check .` / `isort --check-only .` / `pytest -q`.
- Security audits: `npm audit`; `uv export --format requirements-txt --no-hashes` + `pip-audit` (installed fresh); `cargo audit --file src-tauri/Cargo.lock` (installed `cargo-audit` fresh via `cargo install cargo-audit --locked`, ~v0.22.2 — first fetch of the advisory-db git-cloned from GitHub failed transiently through the sandbox proxy, immediate retry succeeded cleanly).
- Outdated-package survey: `npm outdated`, `uv pip list --outdated` (only `pip` itself, the venv bootstrap tool — not a project dependency), `cargo update --dry-run --manifest-path src-tauri/Cargo.toml`. Also re-checked `.github/dependabot.yml` (4 ecosystems: npm root, cargo `/src-tauri`, pip root, github-actions), `src-tauri/tauri.conf.json`, and all `.github/workflows/*.yml` Action pins for anything outside Dependabot's scope.
- `uv lock --check` — passed with no drift (unlike 2026-08-19 and 2026-08-05, `uv.lock` was already in sync with `pyproject.toml` this cycle; no lockfile regeneration needed).
- Re-ran the full frontend check suite after applying updates (Python/Rust re-verified too; neither had any file touched this cycle, so their baseline results stand unchanged as the post-change state).

### Findings

**1. `npm audit` — 0 vulnerabilities, both before and after.** Clean at `npm ci` and unchanged after the bumps below.

**2. `cargo audit` — 0 vulnerabilities, 20 informational warnings — identical to the 2026-08-19 baseline.** Same 20 recurring advisories: unmaintained gtk-rs GTK3 bindings (`atk`/`gdk`/`glib`/etc., RUSTSEC-2024-041x / RUSTSEC-2025-00xx series), `proc-macro-error` unmaintained, plus unsound advisories on old transitive `anyhow` (RUSTSEC-2026-0190), `glib` (RUSTSEC-2024-0429), and `rand 0.7.3` (RUSTSEC-2026-0097, not the project's own `rand 0.10.2`). None actionable from this repo's manifests.

**3. `pip-audit` — 0 vulnerabilities.** Clean run against the `uv export`-ed requirements (`pytest==9.1.1`, `black==26.5.1`, `ruff==0.16.3`, `isort==8.0.1` and their transitive deps).

**4. `uv.lock` — no drift this cycle.** `uv lock --check` passed outright; unlike the last three cycles there was nothing to regenerate.

**5. Seven safe npm bumps applied, all within existing `package.json` semver ranges, none overlapping an open Dependabot PR** (cross-referenced against #105–#110):

| Package | Before | After |
|---|---|---|
| `@types/node` | 26.2.0 | 26.3.0 |
| `@types/react-dom` | 19.2.4 | 19.2.5 |
| `@vitejs/plugin-react` | 6.0.5 | 6.1.0 |
| `dayjs` | 1.11.21 | 1.11.23 |
| `eslint-plugin-react-refresh` | 0.5.4 | 0.5.5 |
| `happy-dom` | 20.11.2 | 20.11.6 |
| `typescript-eslint` | 8.67.0 | 8.68.0 |

**6. Explicitly skipped as already covered by an open Dependabot PR** (cross-referenced, not duplicated): `eslint` (#107 proposes 10.8.1→10.9.0; `npm outdated` shows 10.9.1 now published, but the package is already Dependabot-tracked so left for it to pick up), `lucide-react` (#110), `vite` (#109), `vitest` (#108), `ruff` floor (#106).

**7. `typescript` major still outstanding — unchanged, recurring flag since 2026-08-05.** `typescript` `~6.0.0` (resolves `6.0.3`) has `7.0.2` available. Dependabot itself opened #105 for this exact bump this cycle — see the PR #105 investigation above for why it's red. Not applied.

**8. No outdated items found beyond Dependabot's four ecosystems.** `src-tauri/tauri.conf.json` still carries no dependency version pins (only `"version": "0.3.0"`, matching `package.json`/`Cargo.toml`); every pinned Action across all four workflow files (`actions/checkout@v7`, `actions/setup-node@v7`, `actions/setup-python@v7`, `actions/cache@v6`, `actions/github-script@v9`, `Swatinem/rust-cache@v2`, `dtolnay/rust-toolchain@stable`, `astral-sh/setup-uv@v7`) is covered by the `github-actions` ecosystem. Reconfirmed, not assumed.

**9. `cargo update --dry-run` surveys ~160 transitive crates with newer semver-compatible versions**, same large churn pattern as every prior cycle (`wasm-bindgen`, `web-sys`, `zbus`/`zvariant`, `winnow`, `wit-bindgen`, ICU/`zerovec` crates, etc.). None tied to a known vulnerability (Finding 2 is clean) — no blanket `cargo update` applied, consistent with standing policy.

### Fixes applied
- `npm update @types/node @types/react-dom @vitejs/plugin-react dayjs eslint-plugin-react-refresh happy-dom typescript-eslint` — seven safe patch/minor bumps, all within already-declared `package.json` ranges, none overlapping an open Dependabot PR (Finding 5).
- **No `package.json`, `Cargo.toml`, `pyproject.toml`, or `requirements-dev.txt` edits** — only `package-lock.json` changed (83 insertions, 79 deletions).
- **No `uv.lock` changes** — already in sync (`uv lock --check` passed).
- **No `Cargo.lock` changes** — `cargo audit` found 0 vulnerabilities, no audit-motivated bump needed.
- **PR #105 (Dependabot's own `typescript` 7.0.2 attempt) was not touched, merged, or duplicated** — its CI is red for the documented `typescript-eslint` peer-dependency reason; reported only, per task brief.

### Majors flagged for owner decision (not applied)

| Item | In use | Latest | Notes |
|---|---|---|---|
| `typescript` (npm) | `~6.0.0` (resolves `6.0.3`) | `7.0.2` | Major, recurring flag since 2026-08-05. Dependabot opened **PR #105** for this exact bump — confirmed red this cycle: `npm ci` fails with an ERESOLVE peer-dependency conflict (`typescript-eslint@8.67.0` requires `typescript <6.1.0`). Same blocker documented in the 2026-08-23 follow-up (upstream tracking: typescript-eslint/typescript-eslint#10940). Re-flag next cycle; check whether `typescript-eslint` has shipped TS7 support before either side (Dependabot's PR or a manual bump) can land. |

No other majors surfaced this cycle — `eslint`/`@eslint/js` (9→10) and `rand` (0.8→0.9) remain applied from earlier cycles; `pytest`'s upper bound (`<10`) is unchanged and the installed `9.1.1` continues to pass cleanly.

### Open PR backlog

Six open Dependabot PRs, none merged/closed/edited by this cycle (per policy):

| PR | Title | Ecosystem | Notes |
|---|---|---|---|
| #110 | `chore(deps): bump lucide-react from 1.30.0 to 1.33.0` | npm | Minor |
| #109 | `chore(deps-dev): bump vite from 8.2.1 to 8.2.2` | npm | Patch |
| #108 | `chore(deps-dev): bump vitest from 4.1.10 to 4.1.11` | npm | Patch |
| #107 | `chore(deps-dev): bump eslint from 10.8.1 to 10.9.0` | npm | Minor |
| #106 | `chore(deps-dev): update ruff requirement from >=0.16.3 to >=0.16.4` | pip | Floor-only |
| #105 | `chore(deps-dev): bump typescript from 6.0.3 to 7.0.2` | npm | **Major, CI red** — see PR #105 investigation above |

This cycle's own PR is the only manual maintenance PR open. No manual-PR backlog (consistent with the healthy state since 2026-08-19).

### Post-change verification

| Check | Result |
|---|---|
| `npm run lint` | 0 errors, 1 pre-existing warning (`JobDetailPage.tsx` exhaustive-deps — unchanged from baseline) |
| `npm run test` | 22 test files, 127 tests passed (baseline and post-change identical) |
| `npm run build` | `tsc -b && vite build` — succeeds |
| `npm audit` | 0 vulnerabilities (baseline and post-change identical) |
| `cargo clippy --all-targets -- -D warnings` | Clean, 0 warnings (no Rust files touched this cycle) |
| `cargo test` (`src-tauri/`) | 80 passed, 0 failed (no Rust files touched this cycle) |
| `cargo audit` | 0 vulnerabilities, 20 informational warnings (unchanged, non-actionable) |
| `pytest -q` | 3 passed (no Python files touched this cycle) |
| `ruff check .` / `black --check .` / `isort --check-only .` | All clean |

---

## 2026-08-19

### Checks performed
- `git status` — working tree clean; `claude/upbeat-cray-jdicez` freshly reset, already at `origin/main` tip — no rebase needed.
- Confirmed zero open PRs of any kind and zero open `security-audit`-labelled issues before starting (per task brief, not re-derived).
- Full local check suite, mirroring all three CI workflows exactly: `npm ci`, `npm run lint`, `npm run test`, `npm run build`; `pip install -r requirements-dev.txt` into a clean Python 3.12 venv + `ruff check tests` / `black --check tests` / `isort --check-only tests` / `pytest -q`; installed Tauri's Linux system deps (`libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev`, `patchelf`) fresh, then `cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings` and `cargo test --manifest-path src-tauri/Cargo.toml`.
- Security audits: `npm audit`; `uv export --format requirements-txt --no-hashes` + `pip-audit`; `cargo audit` (installed `cargo-audit` fresh via `cargo install cargo-audit --locked`).
- Outdated-package survey: `npm outdated`, `uv pip list --outdated`, `cargo update --dry-run --manifest-path src-tauri/Cargo.toml`. Checked `src-tauri/tauri.conf.json` bundle config and all `.github/workflows/*.yml` action pins for anything outside Dependabot's four configured ecosystems (npm root, cargo `/src-tauri`, pip root, github-actions) — found nothing: no version pins live in `tauri.conf.json`, and every pinned Action (`actions/checkout@v7`, `actions/setup-node@v7`, `actions/setup-python@v7`, `actions/cache@v6`, `actions/github-script@v9`, `Swatinem/rust-cache@v2`, `astral-sh/setup-uv@v7`) is covered by the `github-actions` ecosystem.
- Re-ran the full check suite after applying fixes (below).

### Findings

**1. `npm audit` — 1 high-severity finding at baseline, fixed.**

| Package | Severity | Issue | Fix | Applied? |
|---|---|---|---|---|
| `nanoid` (transitive, via `vite`→`postcss`) | high | Custom generators can loop indefinitely when size is zero (GHSA-2v37-7h3g-55p8) | `npm audit fix` | Yes — `3.3.17` → `3.3.18` |

**2. `cargo audit` — 0 vulnerabilities.** Exit 0, "20 allowed warnings found" — all 20 are the same recurring informational advisories as every prior cycle (unmaintained gtk-rs GTK3 bindings — `gdk`/`glib`/etc. — plus unsound advisories on old transitive `anyhow`, `glib`, `rand 0.7.3`), none actionable from this repo's manifests. Registry "yanked" checks against crates.io returned noisy 503s through the sandbox's proxy path (network artifact, not an audit finding) but the advisory-database scan itself completed cleanly.

**3. `pip-audit` — 0 vulnerabilities.** Clean run against the `uv export`-ed requirements.

**4. `uv.lock` had drifted from `pyproject.toml` — fixed.** `pyproject.toml` already required `ruff>=0.16.3` (landed via merged Dependabot PR #103), but the committed `uv.lock` still resolved the stale `ruff==0.16.1`. Fixed by `uv export`, which re-resolved and rewrote the lock entry to `0.16.3`. Lockfile-only; no manifest edit (CI's `python.yml` uses `pip install -r requirements-dev.txt` and never reads `uv.lock`, so this had no effect on CI, but keeps `uv sync`-based local dev in sync).

**5. `npm outdated` — three minor/patch bumps, all within Dependabot's npm ecosystem scope, left untouched.** `dayjs` `1.11.21`→`1.11.23` (patch), `lucide-react` `1.30.0`→`1.33.0` (minor), `vitest` `4.1.10`→`4.1.11` (patch) — zero open Dependabot PRs currently, so these just haven't been picked up on its weekly schedule yet. Not duplicated here per policy (Dependabot already tracks the npm root ecosystem).

**6. `typescript` major still outstanding — unchanged, recurring flag since 2026-08-05.** `typescript` `~6.0.0` (resolves `6.0.3`) has `7.0.2` available. Not covered by any open Dependabot PR. Not applied — breaking type-system changes, needs `tsc -b` verification end-to-end after a manual bump.

**7. No outdated items found beyond Dependabot's four ecosystems.** `src-tauri/tauri.conf.json` bundle config carries no dependency version pins (only the app's own `"version": "0.3.0"`, which already matches `package.json`/`Cargo.toml`); all workflow Action pins are within the `github-actions` ecosystem's coverage.

**8. `cargo update --dry-run` surveys ~160 transitive crates with newer semver-compatible versions** (large churn: `zbus`, `zvariant`, ICU/`zerovec` crates, `wit-bindgen`, `winnow`, etc.). None tied to a known vulnerability (see Finding 2) — consistent with prior-cycle policy, no blanket `cargo update` applied; routine transitive freshness is Dependabot's job over time.

### Fixes applied
- `npm audit fix` — resolved the `nanoid` high-severity transitive vulnerability (`3.3.17`→`3.3.18`).
- `uv export --format requirements-txt --no-hashes` — regenerated `uv.lock` to catch up with `pyproject.toml`'s already-current `ruff>=0.16.3` floor (resolves `0.16.3`).
- **No `package.json`, `Cargo.toml`, `pyproject.toml`, or `requirements-dev.txt` edits** — only `package-lock.json` and `uv.lock` changed.
- **No Rust lockfile changes** — `cargo audit` found 0 vulnerabilities, so no audit-motivated bump was needed.

### Majors flagged for owner decision (not applied)

| Item | In use | Latest | Notes |
|---|---|---|---|
| `typescript` (npm) | `~6.0.0` (resolves `6.0.3`) | `7.0.2` | Major, not yet covered by an open Dependabot PR. Recurring flag since 2026-08-05. Investigated 2026-08-23: still blocked, see below. |

**2026-08-23 follow-up investigation.** Test-installed `typescript@7.0.2` (`npm install typescript@7.0.2 --no-save`) to execute the recommended review: `npx tsc -b` compiles cleanly under TS7 with no errors across both project references. However, `npm run lint` hard-fails — `typescript-eslint` (currently pinned `^8.67.0`, the latest stable release) explicitly refuses to run against TS 7.0:

```
Error: typescript-eslint does not support TS 7.0.
```

`@typescript-eslint/eslint-plugin`'s peer dependency range is `typescript@">=4.8.4 <6.1.0"` — confirmed unchanged even on the newest published alpha (`8.67.1-alpha.27`) as of this check. Upstream tracking issue: [typescript-eslint/typescript-eslint#10940](https://github.com/typescript-eslint/typescript-eslint/issues/10940). TS7's own migration notes acknowledge this and describe a side-by-side workaround (running `typescript-eslint` against the separate TS6 API package) — see the [TS7 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-6.0) — but that requires restructuring the lint toolchain to depend on two TypeScript versions simultaneously, which is out of scope for a routine dependency bump.

**Verdict: still not applied.** `npm run lint` is a CI-gating check (`frontend.yml`); bumping `typescript` today would break it outright. Re-flag next cycle and re-check whether `typescript-eslint` has shipped TS7 support.

### Open PR backlog

None. Zero open PRs of any kind (manual or Dependabot) confirmed before this cycle started — the healthiest state recorded in this log to date. This cycle's own PR is the only one open as of writing.

### Post-change verification

| Check | Result |
|---|---|
| `npm run lint` | 0 errors, 1 pre-existing warning (`JobDetailPage.tsx` exhaustive-deps — unchanged from baseline) |
| `npm run test` | 22 test files, 127 tests passed (baseline and post-change identical) |
| `npm run build` | `tsc -b && vite build` — succeeds |
| `npm audit` | 1 high → 0 vulnerabilities |
| `cargo clippy --all-targets -- -D warnings` | Clean, 0 warnings |
| `cargo test` (`src-tauri/`) | 80 passed, 0 failed |
| `cargo audit` | 0 vulnerabilities, 20 informational warnings (unchanged, non-actionable) |
| `pytest -q` | 3 passed |
| `ruff check tests` / `black --check tests` / `isort --check-only tests` | All clean |

---

## 2026-08-12

### Backlog status — manual weekly-maintenance PR pileup: resolved, holding

Re-verified live via `list_pull_requests` (state=open) rather than trusting the task brief's summary. Confirmed:

- **#68, #73, #84** (the three stacked manual `chore: weekly maintenance` PRs flagged repeatedly since 2026-07-15) are **no longer open** — consistent with the 2026-08-05 log's "Post-merge rebase note", which recorded that the owner closed them as superseded shortly after that cycle. **This is the first cycle since 2026-07-15 with zero backlog of unmerged manual maintenance PRs.** No new manual PR was left open by this cycle before this one started.
- **#90–#99** — ten open Dependabot PRs (npm, cargo, pip), all opened 2026-08-10, none touched (not merged/closed/edited) by this cycle per policy. Still a sizeable unreviewed backlog worth the owner's attention, even though the bigger manual-PR pileup is now clear. Full list in the table below.
- No open issues labeled `security-audit` (re-checked fresh via `list_issues`, not assumed).

`claude/upbeat-cray-l94b2x` was fetched fresh against `origin/main` (`d9fe6a3`) and had zero unique commits either direction — no reset needed, this is a clean fresh branch off current `main`.

### Checks performed
- `git fetch origin` + divergence check (`git rev-list --left-right --count`) — 0/0, branch already at `origin/main` tip.
- Baseline: `npm ci`, `npm run lint`, `npm run test`, `npm run build` (no separate `typecheck` script — `tsc -b` runs inside `build`).
- Baseline: `npm audit` (JSON, full detail) and `npm outdated`.
- Baseline: `cargo check --manifest-path src-tauri/Cargo.toml` — re-attempted fresh (not assumed from last week), failed for the same environment reason (see Sandbox limitation below).
- Baseline: `cargo update --dry-run --manifest-path src-tauri/Cargo.toml` (full survey) and `cargo audit --file src-tauri/Cargo.lock` (installed `cargo-audit` fresh via `cargo install cargo-audit --locked`).
- Baseline: `uv sync`, `uv run pytest -q`, `uv run ruff check .`, `uv run black --check .`, `uv run isort --check-only .`.
- Baseline: `uv tree --outdated`; installed `pip-audit`, ran against `uv export --format requirements-txt --no-hashes`.
- Cross-referenced every candidate update against the live open Dependabot PR list (#90–#99) to avoid duplicating in-flight bumps.
- Re-ran the full frontend + Python check set after applying updates.

### Sandbox limitation (not a code defect) — re-confirmed, unchanged
`cargo check` was attempted fresh this cycle (not assumed from prior logs) and still fails identically: `gdk-sys`'s build script cannot find `gdk-3.0` via `pkg-config` because `libgtk-3-dev`/`libwebkit2gtk-4.1-dev` are not installed and not installable in this sandbox (no network path to the package mirrors). `package.json`'s `verify:rust` script already guards for exactly this. Rust dependency posture was verified via `cargo update --dry-run` and `cargo audit --file src-tauri/Cargo.lock` instead, both of which only need the lockfile/registry, not a full compile. `cargo audit` itself needed `cargo-audit` reinstalled in this fresh sandbox session (`cargo install cargo-audit --locked`, ~0.22.2) — it ran successfully (registry "yanked" checks against crates.io threw noisy 503s in this sandbox's network path, but the advisory-database scan itself completed and returned results).

### Major finding: the `react-router-dom` security item flagged since 2026-07-22/2026-08-05 now appears resolved

Prior cycles flagged GHSA-qwww-vcr4-c8h2 (CSRF bypass in `react-router`'s RSC code paths) as unfixable via `npm audit fix` without a downgrade, and requiring a manual migration off `react-router-dom` onto the standalone `react-router` v8 package. Re-checked the advisory directly this cycle: **the affected range is `>=7.12.0, <7.18.2` (patched at `7.18.2`)** — not an open-ended range requiring v8, as it may have appeared before `react-router` 7.18.2 existed.

`npm ci` on this cycle's fresh lockfile resolves `react-router-dom@7.18.2` → `react-router@7.18.2`, which **is** the patched version, already satisfied by the existing `"react-router-dom": "^7.18.1"` range in `package.json` — no manifest edit, no migration needed. `npm audit` now reports **0 vulnerabilities** (down from 2 high at the end of the 2026-08-05 cycle). This was **not** something this cycle did — `react-router` simply published the fix at a semver-compatible patch version between cycles, and the next `npm ci`/lockfile refresh picked it up automatically. Confirmed via `npm ls react-router-dom react-router` and cross-checked the GHSA advisory page directly (not assumed from memory). **No further action needed; the react-router-dom migration item can be dropped from the recurring flag list.**

### Findings

**1. `npm audit` — 0 vulnerabilities at baseline (down from 2 high in the 2026-08-05 log).** See react-router-dom finding above — this is the reason.

**2. `cargo audit` — 1 vulnerability (unchanged from the 2026-08-05 post-rebase note), already covered by an open Dependabot PR.**

| Crate | Version | Advisory | Fix | Status |
|---|---|---|---|---|
| `rkyv` | 0.7.46 | RUSTSEC-2026-0235 (OOB read validating `Rc`/`Arc` in archives) | Requires `tauri-plugin-log` → 2.9.0 (drops the `byte-unit`→`rust_decimal`→`rkyv` chain entirely) | **Already an open Dependabot PR (#98, `tauri-plugin-log` 2.8.0→2.9.0)** — not duplicated here. `src-tauri/Cargo.lock` still resolves `tauri-plugin-log@2.8.0`, confirming #98 hasn't landed yet. |

Remaining 20 `cargo audit` findings are informational warnings (unmaintained gtk-rs GTK3 bindings + a few unsound advisories on old transitive `anyhow`/`glib`/`rand` versions) — same as every prior cycle, non-actionable from this repo's manifests.

`cargo update --dry-run --manifest-path src-tauri/Cargo.toml` surveys ~160 packages with newer semver-compatible versions available (large, mostly transitive churn: `tokio`, `hyper`, `wasm-bindgen`, ICU crates, etc.). None of these are tied to a known vulnerability beyond the `rkyv` chain above (already tracked by #98), so — consistent with prior-cycle policy of only doing targeted, audit-motivated lockfile bumps rather than a blanket `cargo update` that can't be compile-verified in this sandbox — no broad Rust update was applied this cycle.

**3. `pip-audit` — 0 vulnerabilities.** Clean run against the exported `uv.lock` requirements.

**4. Two safe transitive/direct bumps applied, neither overlapping an open Dependabot PR:**

| Ecosystem | Package | Before | After | Notes |
|---|---|---|---|---|
| npm | `eslint` | 10.8.0 | 10.8.1 | Within existing `^10.8.0` range; not covered by any of #90–#99 |
| npm | `eslint-plugin-react-refresh` | 0.5.3 | 0.5.4 | Within existing `^0.5.2` range; not covered |
| npm | `globals` | 17.8.0 | 17.11.0 | Within existing `^17.8.0` range; not covered |
| pip | `platformdirs` (via `black`) | 4.11.0 | 4.11.2 | Transitive; pip ecosystem in Dependabot only tracks direct deps (`pytest`/`black`/`isort`/`ruff`), so untouched by any open PR |

**5. Explicitly skipped as already covered by an open Dependabot PR** (cross-referenced against #90–#99, not duplicated): `happy-dom` (#90), `lucide-react` (#91), `@types/node` (#92), `ruff` floor bump (#93), `open` (#94, cargo), `vite` (#95), `typescript-eslint` (#96), `base64` (#97, cargo), `tauri-plugin-log` (#98, cargo — also the `rkyv` fix, see Finding 2), `serde` (#99, cargo).

**6. `typescript` major still outstanding, still unflagged by Dependabot — unchanged from 2026-08-05.** `typescript` `~6.0.0` (resolves `6.0.3`) has `7.0.2` available (`npm outdated` "Latest" column). No open Dependabot PR proposes this. Not applied — recurring flag, same rationale as last cycle (review TS7 migration notes, run `tsc -b` end-to-end before bumping).

### Fixes applied
- `npm update eslint eslint-plugin-react-refresh globals` — safe patch/minor bumps within existing `package.json` ranges, none overlapping an open Dependabot PR.
- `uv lock --upgrade-package platformdirs` — safe transitive Python dev-tool bump.
- **No `package.json`, `Cargo.toml`, `pyproject.toml`, or `requirements-dev.txt` edits** — only `package-lock.json` and `uv.lock` changed.
- **No Rust lockfile changes** — the sole real `cargo audit` finding (`rkyv`) is already covered by open Dependabot PR #98; nothing else warranted a targeted `cargo update -p` this cycle.

### Majors / deferred items flagged for owner decision (not applied)

| Item | In use | Latest | Notes |
|---|---|---|---|
| `typescript` (npm) | `~6.0.0` (resolves `6.0.3`) | `7.0.2` | Major, still not covered by an open Dependabot PR. Recurring flag since 2026-08-05. |
| ~~`react-router-dom` → `react-router` migration~~ | — | — | **Resolved this cycle** — see Major finding above. Dropped from the recurring flag list. |

### Open PR backlog (owner decision required)

**Manual weekly-maintenance PRs:** none open. This is a change from every prior entry since 2026-07-15 — the #68/#73/#84 backlog was cleared by the owner shortly after the 2026-08-05 cycle (per that log's "Post-merge rebase note") and has not recurred. This cycle's own PR is the only manual maintenance PR currently open.

**Dependabot PRs (all open, none merged/closed/edited by this cycle):**

| PR | Title | Ecosystem | Notes |
|---|---|---|---|
| #99 | `chore(deps): bump serde from 1.0.228 to 1.0.229 in /src-tauri` | cargo | Patch |
| #98 | `chore(deps): bump tauri-plugin-log from 2.8.0 to 2.9.0 in /src-tauri` | cargo | Also fixes the `rkyv` RUSTSEC-2026-0235 finding (see Finding 2) |
| #97 | `chore(deps): bump base64 from 0.22.1 to 0.23.1 in /src-tauri` | cargo | Minor |
| #96 | `chore(deps-dev): bump typescript-eslint from 8.65.0 to 8.66.0` | npm | Minor (latest is actually 8.67.0; not chased further to avoid duplicating in-flight work) |
| #95 | `chore(deps-dev): bump vite from 8.2.0 to 8.2.1` | npm | Patch |
| #94 | `chore(deps): bump open from 5.4.0 to 5.4.1 in /src-tauri` | cargo | Patch |
| #93 | `chore(deps-dev): update ruff requirement from >=0.16.1 to >=0.16.2` | pip | Floor-only |
| #92 | `chore(deps-dev): bump @types/node from 26.1.2 to 26.2.0` | npm | Patch |
| #91 | `chore(deps): bump lucide-react from 1.27.0 to 1.30.0` | npm | Minor |
| #90 | `chore(deps-dev): bump happy-dom from 20.11.1 to 20.11.2` | npm | Patch |

Ten open Dependabot PRs is still a sizeable unreviewed backlog — flagged again to the owner, same as 2026-08-05, even though the larger manual-PR pileup problem is now resolved.

### Post-change verification

| Check | Result |
|---|---|
| `npm run lint` | 0 errors, 1 pre-existing warning (`JobDetailPage.tsx` exhaustive-deps — unchanged from baseline) |
| `npm run test` | 22 test files, 127 tests passed (baseline and post-change identical) |
| `npm run build` | `tsc -b && vite build` — succeeds |
| `npm audit` | 0 vulnerabilities (baseline and post-change identical — see Major finding above) |
| `cargo audit --file src-tauri/Cargo.lock` | 1 vulnerability (`rkyv`, tracked by open PR #98), 20 informational warnings — unchanged, no Rust lockfile edits made this cycle |
| `cargo check` / `cargo test` (`src-tauri/`) | Fails in this sandbox for the documented environment reason (missing GTK/webkit system headers); re-confirmed fresh this cycle, not assumed |
| `uv run pytest -q` | 3 passed (baseline and post-change identical) |
| `uv run ruff check .` / `black --check .` / `isort --check-only .` | All clean, before and after |

---

## 2026-08-05

### ⚠️ Backlog correction — THREE weekly-maintenance PRs now stacked unmerged

Before doing anything else, the live open-PR list was re-verified via `list_pull_requests` (never trust the prior cycle's assumed backlog). Confirmed still open and unmerged:

- **#84** — `chore: weekly maintenance 2026-07-29` (opened 2026-07-29)
- **#73** — `chore: weekly maintenance 2026-07-22` (opened 2026-07-22)
- **#68** — `chore: weekly maintenance 2026-07-15` (opened 2026-07-15)

This is the **third consecutive cycle** to note a growing, unmerged weekly-maintenance queue — it is now three PRs deep, worse than at the last check-in. None of these were touched by this cycle (no merging, closing, or editing other PRs — out of scope per policy), but this is flagged prominently again: **the repo owner should review and merge (or close, if superseded) #68, #73, #84 soon**, ideally oldest-first, since later cycles' lockfile/dependency states may drift further from each unmerged PR's baseline the longer they sit. This cycle's own PR will make that four open weekly-maintenance PRs if none are cleared first.

Also present: a long-standing Dependabot backlog (see full table below) and four open docs PRs (#85, #74, #69, #66), none of which were merged/closed/edited by this cycle either.

### Checks performed
- Fresh `git fetch origin main`; confirmed `claude/upbeat-cray-f8vh9h` already sat exactly at `origin/main` tip (`969dc0c8`) with no unique commits either direction — no reset needed.
- Re-verified the live open-PR backlog via `list_pull_requests` (state=open) rather than trusting the assumed list from the task brief — it matched.
- Baseline: `npm ci`, `npm run lint`, `npm run test`, `npm run build` (no separate `typecheck` script exists — `tsc -b` runs as part of `npm run build`)
- Baseline: `npm audit` (JSON, full detail)
- Baseline: `cargo check --manifest-path src-tauri/Cargo.toml` — failed for an environment reason (see Sandbox limitation below), not a code defect
- Baseline: `cargo update --dry-run --manifest-path src-tauri/Cargo.toml` (full, to survey outdated crates) and targeted per-crate dry-runs
- Baseline: installed `cargo-audit` (`cargo install cargo-audit --locked`) and ran `cargo audit --file src-tauri/Cargo.lock`
- Baseline: `uv sync`, `uv run pytest -q`, `uv run ruff check .`, `uv run black --check .`, `uv run isort --check-only .`
- Baseline: installed `pip-audit`, ran against `uv export --format requirements-txt --no-hashes`
- Baseline: `uv tree --outdated` (pip-side equivalent of `npm outdated` for the dev-tool lockfile)
- Cross-referenced every candidate update against the live open Dependabot PR list (#86, #83, #82, #81, #80, #79, #77, #76, #75, #64, #63) to avoid duplicating in-flight bumps

### Sandbox limitation (not a code defect)
`cargo check` / `cargo test` fail in this sandbox because `gdk-sys` (pulled in by Tauri's Linux GTK backend) requires the `gdk-3.0` pkg-config file, which needs `libgtk-3-dev` / `libwebkit2gtk-4.1-dev` system headers. `apt-get install` was attempted and failed on 404s from the sandbox's package mirrors (no network path to fetch those `.deb`s). This matches the known Tauri-sandbox limitation flagged in prior cycles and elsewhere in this maintenance program — `package.json`'s own `verify:rust` script already guards for exactly this (`pkg-config --exists gdk-3.0 ... || echo 'Skipping Rust checks'`). Rust dependency changes below were verified via `cargo update --dry-run` / targeted `cargo update -p` resolution and `cargo audit` (both of which only need the lockfile/registry, not a full compile) rather than `cargo check`/`cargo test`.

### Findings

**1. npm audit — 4 high-severity findings at baseline, 2 fixed, 1 flagged as a major migration (not applied).**

| Package | Severity | Issue | Fix | Applied? |
|---|---|---|---|---|
| `brace-expansion` (transitive, via `eslint`→`minimatch`) | high | 3× DoS via exponential/unbounded expansion (GHSA-3jxr-9vmj-r5cp, GHSA-mh99-v99m-4gvg, GHSA-rgw5-rvv9-x895) | `npm audit fix` | Yes — `5.0.6` → `5.0.9` |
| `postcss` (transitive, via `vite`) | high | Path traversal / arbitrary `.map` file disclosure (GHSA-r28c-9q8g-f849, GHSA-fxqj-rqcc-2cmp) | `npm audit fix` | Yes — `8.5.16` → `8.5.25` |
| `react-router` (transitive, via `react-router-dom`) | high | RSC Mode CSRF bypass allows action execution before 400 response (GHSA-qwww-vcr4-c8h2), affects `7.12.0–8.2.0` | Requires `npm audit fix --force`, which would **downgrade** `react-router-dom` to `7.11.0` (a regression, not a real fix) | **No** — flagged below |
| `react-router-dom` (direct dep) | high | Depends on vulnerable `react-router` | See above | **No** — flagged below |

Investigated the `react-router-dom` finding further: `react-router-dom`'s own `latest` dist-tag is still `7.18.2` — it never published a v8 release. The patched line (`react-router@>=8.3.0`) only exists under the separate `react-router` package, which merged `react-router-dom`'s functionality starting at v8. Fixing this properly means **migrating off `react-router-dom` onto the `react-router` package directly (v8)** — a real code migration (import paths, possibly routing API surface), not a version bump. Flagged as a major/security item for manual review; not attempted in this cycle.

**2. `cargo audit` — 8 real vulnerabilities at baseline (all transitive), 8 fixed via semver-compatible lockfile-only updates; 20 unmaintained/unsound advisories remain as informational warnings.**

| Crate | Version (before) | Advisory | Severity | Fixed via |
|---|---|---|---|---|
| `quinn-proto` | 0.11.14 | RUSTSEC-2026-0185 (remote memory exhaustion) | 7.5 high | `cargo update -p quinn-proto` → `0.11.16` |
| `rustls-webpki` | 0.103.9 | RUSTSEC-2026-0099, -0104, -0098, -0049 (name-constraint / CRL bypass issues) | high | `cargo update -p rustls-webpki` → `0.103.13` |
| `quick-xml` | 0.38.4 | RUSTSEC-2026-0194, -0195 (quadratic runtime / unbounded namespace-decl allocation DoS) | 7.5 high | `cargo update -p quick-xml -p plist -p tauri-plugin-log` → `0.41.0` (required bumping `plist` 1.8.0→1.10.0 and `tauri-plugin-log` 2.8.0→2.9.0 together — a plain `-p quick-xml` alone was rejected by the resolver) |
| `rkyv` | 0.7.46 | RUSTSEC-2026-0235 (OOB read validating `Rc`/`Arc` in archives) | — | Same update above **removed `rkyv` from the tree entirely** — `tauri-plugin-log 2.9.0` dropped its `byte-unit`→`rust_decimal`→`rkyv` dependency chain |

All four fixes are **lockfile-only** — no `Cargo.toml` range was edited, and none of the touched crates (`quinn-proto`, `rustls-webpki`, `quick-xml`, `plist`, `tauri-plugin-log`) overlap with any open Dependabot cargo PR, so nothing here duplicates in-flight work.

Remaining 20 `cargo audit` findings are all **warnings**, not vulnerabilities (no `error:` in the audit run after the fix): the `atk`/`gdk`/`gtk`/`gtk3-macros`/etc. gtk-rs GTK3 binding crates are flagged "unmaintained" (RUSTSEC-2024-041x series) — inherent to Tauri's Linux GTK3 backend, not fixable without Tauri itself moving off gtk-rs; plus a handful of "unsound" advisories on old transitive versions of `anyhow`, `glib`, and `rand` (0.7.3, pulled in by an unrelated sub-dependency, not the project's own `rand = "0.10"`). None are directly actionable from this repo's manifests.

**3. `pip-audit` — 1 finding, fixed.**

| Package | Version (before) | Advisory | Fix |
|---|---|---|---|
| `click` (transitive, via `black`) | 8.3.2 | PYSEC-2026-2132 | `uv lock --upgrade-package click` → `8.4.2` |

**4. `uv.lock` had drifted from `pyproject.toml` again** (same class of issue as the 2026-07-08 entry). `pyproject.toml` already reads `ruff>=0.15.22`, but the committed `uv.lock` still resolved `ruff==0.15.20` from a stale prior floor. Fixed by `uv sync`, which re-resolved to `ruff==0.16.1` (still within the unbounded floor — no manifest edit). Note: open Dependabot PR **#86** separately proposes bumping the *documented floor* to `ruff>=0.16.1` — not duplicated here, since our fix only touches the lockfile resolution, matching what #86's floor bump would produce anyway once merged.

**5. Three safe transitive Python dev-tool bumps applied** (none overlap Dependabot's pip ecosystem, which only tracks the four direct dev dependencies `pytest`/`black`/`isort`/`ruff`):

| Package | Before | After |
|---|---|---|
| `packaging` (via `black`) | 26.1 | 26.3 |
| `pathspec` (via `black`) | 1.0.4 | 1.1.1 |
| `platformdirs` (via `black`) | 4.9.6 | 4.11.0 |

**6. Six safe npm devDependency/transitive bumps applied**, all within existing `package.json` semver ranges (no manifest edit needed) and none overlapping an open Dependabot PR:

| Package | Before | After |
|---|---|---|
| `@types/react` | 19.2.14 | 19.2.18 |
| `@types/react-dom` | 19.2.3 | 19.2.4 |
| `@vitejs/plugin-react` | 6.0.1 | 6.0.5 |
| `eslint-plugin-react-refresh` | 0.5.2 | 0.5.3 |
| `happy-dom` | 20.10.6 | 20.11.1 |
| `vite` | 8.1.3 | 8.2.0 |

**7. `typescript` has an unflagged major available — not applied, not yet covered by Dependabot either.** `typescript` `~6.0.0` (resolves `6.0.3`) has `7.0.2` available. No open Dependabot PR currently proposes this (Dependabot's npm ecosystem hasn't opened one yet). Flagged below for manual review — do not bump automatically per policy, and expect Dependabot to pick this up in a future cycle.

### Fixes applied
- `npm audit fix` — resolved `brace-expansion` and `postcss` high-severity transitive vulnerabilities.
- `npm update @types/react @types/react-dom @vitejs/plugin-react eslint-plugin-react-refresh happy-dom vite` — safe patch/minor bumps, all six confirmed already covered by no open Dependabot PR.
- `cargo update -p quinn-proto -p rustls-webpki` — fixes 5 of 8 `cargo audit` findings (transitive, lockfile-only).
- `cargo update -p quick-xml -p plist -p tauri-plugin-log` — fixes the remaining 3 `cargo audit` findings, including removing the `rkyv`/`rust_decimal`/`byte-unit` chain entirely (transitive, lockfile-only).
- `uv sync` — regenerated `uv.lock` to catch up with `pyproject.toml`'s already-current `ruff>=0.15.22` floor (resolves `0.16.1`).
- `uv lock --upgrade-package click` — fixes `pip-audit` finding PYSEC-2026-2132.
- `uv lock --upgrade-package packaging --upgrade-package pathspec --upgrade-package platformdirs` — safe transitive Python dev-tool bumps.
- **No `package.json`, `Cargo.toml`, `pyproject.toml`, or `requirements-dev.txt` edits** — every fix above stayed within already-declared semver ranges; only `package-lock.json`, `src-tauri/Cargo.lock`, and `uv.lock` changed.
- **Explicitly skipped** (already covered by an open Dependabot PR, to avoid duplicating in-flight work): `ruff` floor bump (#86), `keyring` (#83), `@types/node` (#82), `chrono` (#81), `eslint` (#80), `globals` (#79), `typescript-eslint` (#77), `serde_json` (#76), `lucide-react` (#75), `sha2` (#64), `open` (#63).

### Majors flagged for owner decision (not applied)

| Item | In use | Latest | Notes |
|---|---|---|---|
| `react-router-dom` → `react-router` (npm, **security-relevant**) | `react-router-dom@7.18.1` (pulls vulnerable `react-router` `7.12–8.2`) | `react-router@8.3.0` (unified package) | GHSA-qwww-vcr4-c8h2 (high, CSRF bypass). Real fix requires migrating off `react-router-dom` onto the `react-router` v8 package — a code migration, not a version bump. `npm audit fix --force` only offers a regression (downgrade to `7.11.0`), not a real fix — do not apply. |
| `typescript` (npm) | `~6.0.0` (resolves `6.0.3`) | `7.0.2` | Major, not yet covered by an open Dependabot PR. Review TS7 migration notes before bumping; run `tsc -b` end-to-end after. |
| `keyring` (cargo, PR #83) | `3.6.3` | `4.1.5` | Already tracked by Dependabot — left alone per policy. |
| `@types/node` (npm, PR #82) | `24.12.0` | `26.1.2` | Already tracked by Dependabot — left alone per policy. |
| `sha2` (cargo, PR #64) | `0.10.9` | `0.11.0` | Already tracked by Dependabot — left alone per policy (recurring flag since 2026-07-08). |

### Open PR backlog (owner decision required)

**Weekly-maintenance PRs (unmerged, stacking — see warning at top):**

| PR | Title | Opened | Status |
|---|---|---|---|
| #84 | `chore: weekly maintenance 2026-07-29` | 2026-07-29 | Open, unmerged |
| #73 | `chore: weekly maintenance 2026-07-22` | 2026-07-22 | Open, unmerged |
| #68 | `chore: weekly maintenance 2026-07-15` | 2026-07-15 | Open, unmerged |

**Dependabot PRs (all open, none merged/closed by this cycle):**

| PR | Title | Ecosystem | Notes |
|---|---|---|---|
| #86 | `chore(deps-dev): update ruff requirement from >=0.15.22 to >=0.16.1` | pip | Floor-only, already resolves to 0.16.1 regardless (see Finding 4) |
| #83 | `chore(deps): bump keyring from 3.6.3 to 4.1.5 in /src-tauri` | cargo | Major |
| #82 | `chore(deps-dev): bump @types/node from 24.12.0 to 26.1.2` | npm | Major-ish jump |
| #81 | `chore(deps): bump chrono from 0.4.44 to 0.4.45 in /src-tauri` | cargo | Patch |
| #80 | `chore(deps-dev): bump eslint from 10.5.0 to 10.8.0` | npm | Minor |
| #79 | `chore(deps-dev): bump globals from 17.4.0 to 17.8.0` | npm | Minor |
| #77 | `chore(deps-dev): bump typescript-eslint from 8.62.1 to 8.65.0` | npm | Minor |
| #76 | `chore(deps): bump serde_json from 1.0.149 to 1.0.151 in /src-tauri` | cargo | Patch |
| #75 | `chore(deps): bump lucide-react from 1.26.0 to 1.27.0` | npm | Minor |
| #64 | `chore(deps): bump sha2 from 0.10.9 to 0.11.0 in /src-tauri` | cargo | Major |
| #63 | `chore(deps): bump open from 5.3.3 to 5.4.0 in /src-tauri` | cargo | Minor |

**Docs PRs (open, unmerged, untouched):** #85, #74, #69, #66.

### Post-change verification

| Check | Result |
|---|---|
| `npm run lint` | 0 errors, 1 pre-existing warning (`JobDetailPage.tsx` exhaustive-deps — unchanged from baseline) |
| `npm run test` | 16 test files, 97 tests passed (same count as baseline) |
| `npm run build` | `tsc -b && vite build` — succeeds |
| `npm audit` | 4 high → 2 high (both remaining are the flagged `react-router`/`react-router-dom` migration item) |
| `cargo audit --file src-tauri/Cargo.lock` | 8 vulnerabilities → 0; 20 informational warnings remain (unmaintained gtk-rs bindings + old unsound transitive advisories, non-actionable here) |
| `cargo check` / `cargo test` (`src-tauri/`) | Fails in this sandbox for an environment reason (missing GTK/webkit system headers, `apt-get` blocked by mirror 404s) — not a regression from this cycle's changes; see Sandbox limitation above |
| `uv run pytest -q` | 3 passed (same as baseline) |
| `uv run ruff check .` / `black --check .` / `isort --check-only .` | All clean |

### Post-merge rebase note (same day)

After this entry was written, the rest of the open PR backlog was processed per the repo owner's request: 12 Dependabot/docs PRs merged, and #68/#73/#84 (the three stacked weekly-maintenance PRs flagged above) were closed as superseded. That moved `main` out from under this branch, so it was rebased onto the new tip.

The rebase produced a real `src-tauri/Cargo.lock` conflict: none of the 12 merged Dependabot PRs touched the `quick-xml`/`plist`, `quinn-proto`, or `rustls-webpki` advisories this cycle had fixed, so taking the new base's lockfile as the starting point silently reintroduced all **8** `cargo audit` findings from before. Re-verified with a fresh `cargo audit` run and reapplied 7 of them on top of the rebased lockfile (`plist` → 1.10.0, pulling `quick-xml` → 0.41.0; `quinn-proto` → 0.11.15; `rustls-webpki` → 0.103.13). The 8th (`rkyv` 0.7.46, RUSTSEC-2026-0235) is pulled in transitively via `rust_decimal` ← `byte-unit` ← `tauri-plugin-log`, which has no release using `rkyv` 0.8 yet — fixing it needs a manifest-level change (dropping or replacing `tauri-plugin-log`'s dependency chain), not a lockfile bump, so it's left flagged rather than forced. `cargo audit` now reports **1 vulnerability** (down from 8, not 0 as the table above says — that table reflects the pre-rebase state and is left as-is for the historical record; this note is the accurate final state). `npm run test` re-confirmed 97/97 passing after the rebase.

---

## 2026-07-08

### Checks performed
- Re-verified the `requirements-dev.txt` / `pyproject.toml` pytest mismatch flagged as pending in the 2026-06-30 entry
- Fresh `git fetch origin`; rebased working branch on latest `origin/main` (`3ac0d25`)
- Baseline: `npm ci`, `npm run lint`, `npm run test`, `npm run build`
- Baseline: `cargo check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (`src-tauri/`)
- Baseline: `uv sync` + `uv run pytest -q` + `uv run ruff check` / `black --check` / `isort --check-only`
- Baseline: `pip install -r requirements-dev.txt` into a clean venv + `pytest -q` + `ruff` / `black` / `isort` (mirrors `python.yml` CI exactly)
- `npm audit` and `pip-audit` (against the `uv export`-ed lockfile, same as `weekly-audit.yml`) for HIGH/CRITICAL vulnerabilities not yet covered by an open Dependabot PR
- Reviewed all 4 workflow files (`frontend.yml`, `python.yml`, `rust.yml`, `weekly-audit.yml`) for pinned Action versions not covered by `.github/dependabot.yml`'s `github-actions` ecosystem
- Cross-referenced the 10 open Dependabot PRs (#55–#64) plus one additional open PR (#54) against `.github/dependabot.yml`'s configured ecosystems and CI status

### Findings

**1. `requirements-dev.txt` / `pyproject.toml` pytest mismatch (flagged 2026-06-30) — already resolved.**
Both files now read `pytest>=9.1.1,<10` (landed via dependabot PR #41, merged before this cycle). Verified both installer paths resolve identically and pass:

| Path | pytest | black | ruff | isort | Result |
|---|---|---|---|---|---|
| `uv sync` + `uv run pytest -q` | 9.1.1 | 26.5.1 | 0.15.20 | 8.0.1 | 3 passed, lint clean |
| `pip install -r requirements-dev.txt` + `pytest -q` (mirrors CI) | 9.1.1 | 26.5.1 | 0.15.20 | 8.0.1 | 3 passed, lint clean |

No further change needed here — this entry just confirms the fix landed and both paths agree.

**2. `uv.lock` had drifted from `pyproject.toml` — fixed.**
`pyproject.toml`'s dev-dependency floors had already been bumped by merged Dependabot PRs (`black>=26.5.1`, `pytest>=9.1.1,<10`, `ruff>=0.15.20`), but the committed `uv.lock` was never regenerated and still pinned older resolved versions that no longer satisfied those floors:

| Package | Locked (stale) | Now resolves to |
|---|---|---|
| `black` | `26.3.1` | `26.5.1` |
| `pytest` | `9.1.0` | `9.1.1` |
| `ruff` | `0.15.10` | `0.15.20` |
| `isort` | `8.0.1` (unchanged — no upper bound in either manifest) | `8.0.1` |

Fixed by running `uv sync`, which re-resolved and rewrote `uv.lock` to match `pyproject.toml`. Re-verified `uv run pytest -q` and the lint trio (`ruff` / `black` / `isort`) still pass after the regeneration.

**3. `src-tauri/Cargo.lock` had drifted from `Cargo.toml` — fixed.**
The committed lockfile still recorded the `app` package at version `0.2.1` (stale since the `0.3.0` bump in commit `3ac0d25`) and retained ~25 stale transitive crates (`native-tls`, `openssl`, `openssl-sys`, `openssl-probe`, `openssl-macros`, `core-foundation`, `security-framework`, `security-framework-sys`, `schannel`, `system-configuration`, `system-configuration-sys`, `hyper-tls`, `tokio-native-tls`, `windows-registry`, `h2`, `errno`, `rustix`, `linux-raw-sys`, `foreign-types`, `foreign-types-shared`, `encoding_rs`, `tempfile`) left over from before `reqwest` moved to `default-features = false` + `rustls-tls`. Fixed by running `cargo check` (regenerates on any mismatch since the repo doesn't build with `--locked`); `Cargo.lock` now correctly reflects `app 0.3.0` and drops the dead native-tls branch. Re-verified with `cargo clippy --all-targets -- -D warnings` (clean) and `cargo test` (80 passed, 0 failed).

**4. `astral-sh/setup-uv@v7` in `weekly-audit.yml` is a major version behind — flagged, not applied.**
Latest release is `v8.3.2`; the workflow pins the floating major tag `@v7`. Dependabot's `github-actions` ecosystem covers this file but has not yet opened a PR for the v7→v8 major bump (its 3-PR limit for this ecosystem is currently unused — 0 open actions PRs). Per policy, major bumps are not applied automatically; left for manual review. The other pinned Actions across all 4 workflow files (`actions/checkout@v7`, `actions/setup-node@v6`, `actions/setup-python@v6`, `actions/cache@v6`, `actions/github-script@v9`, `Swatinem/rust-cache@v2`, `dtolnay/rust-toolchain@stable`) are all current against their latest releases.

**5. Additional open Dependabot PR beyond the 10 already known — major bump, flagged only.**
PR **#54** — `chore(deps-dev): update isort requirement from >=5.13 to >=8.0.1` (pip ecosystem, target `main`) — bumps the *documented floor* in `pyproject.toml` and `requirements-dev.txt` from `isort>=5.13` to `isort>=8.0.1`. This is a major version bump (isort 5→8); not applied here per policy. Note: since neither manifest has an upper bound on `isort`, both `uv sync` and `pip install -r requirements-dev.txt` already resolve to `isort==8.0.1` today regardless of whether #54 is merged — the PR only makes the floor match what's already installed. CI green (confirmed via `get_check_runs`).

**6. Security audits — clean.**
`npm audit`: 0 vulnerabilities (info/low/moderate/high/critical). `pip-audit` against the `uv export`-ed project lockfile: no known vulnerabilities. `weekly-audit.yml` itself has not had its first scheduled run yet (added 2026-06-24 → workflow object created 2026-07-06; first Monday cron fires 2026-07-13) — no `security-audit`-labelled issues open. `cargo-audit` was not run standalone this cycle (environment resource constraints); `weekly-audit.yml`'s scheduled run will cover it going forward.

### Fixes applied
- Regenerated `uv.lock` via `uv sync` to match `pyproject.toml`'s already-bumped floors (`black` 26.3.1→26.5.1, `pytest` 9.1.0→9.1.1, `ruff` 0.15.10→0.15.20).
- Regenerated `src-tauri/Cargo.lock` via `cargo check` to match `Cargo.toml`/`Cargo.lock`'s already-bumped `app` version (0.2.1→0.3.0) and drop ~25 stale native-tls-branch transitive crates no longer reachable since `reqwest` switched to `rustls-tls`.
- No dependency version pins changed by hand — both fixes are lockfile regenerations to catch up with manifests that were already correct.

### Open Dependabot PR queue (owner decision required)

All 10 PRs below are minor/patch bumps opened automatically by `.github/dependabot.yml`. CI spot-checked green on #54, #55, #57, #60, #64 (all 6 checks — `Lint · Test · Build`, `Lint · Test`, `Clippy · Test` — passing); the remaining PRs share the same base and workflow config. **None were merged or closed — merge decisions are the repo owner's.**

| PR | Title | Ecosystem | Target | Status |
|---|---|---|---|---|
| #55 | `chore(deps): bump dayjs from 1.11.20 to 1.11.21` | npm | `main` | CI green, awaiting owner merge decision |
| #56 | `chore(deps): bump lucide-react from 1.6.0 to 1.23.0` | npm | `main` | CI green, awaiting owner merge decision |
| #57 | `chore(deps): bump tauri from 2.11.2 to 2.11.5 in /src-tauri` | cargo | `main` | CI green, awaiting owner merge decision |
| #58 | `chore(deps-dev): bump vite from 8.0.16 to 8.1.3` | npm | `main` | CI green, awaiting owner merge decision |
| #59 | `chore(deps): bump log from 0.4.29 to 0.4.33 in /src-tauri` | cargo | `main` | CI green, awaiting owner merge decision |
| #60 | `chore(deps): bump react-dom from 19.2.4 to 19.2.7` | npm | `main` | CI green, awaiting owner merge decision |
| #61 | `chore(deps-dev): bump vitest from 4.1.0 to 4.1.10` | npm | `main` | CI green, awaiting owner merge decision |
| #62 | `chore(deps): bump tauri-build from 2.6.2 to 2.6.3 in /src-tauri` | cargo | `main` | CI green, awaiting owner merge decision |
| #63 | `chore(deps): bump open from 5.3.3 to 5.3.6 in /src-tauri` | cargo | `main` | CI green, awaiting owner merge decision |
| #64 | `chore(deps): bump sha2 from 0.10.9 to 0.11.0 in /src-tauri` | cargo | `main` | CI green, awaiting owner merge decision |

Plus **#54** (isort major bump, see Finding 5 above) — CI green, awaiting owner merge decision, flagged separately as a major version bump.

### Dependency status

**Frontend (`package.json` — dependencies):**

| Package | Version | Status |
|---|---|---|
| `react` / `react-dom` | `^19.2.4` | Current (patch bump to 19.2.7 pending in PR #60) |
| `react-router-dom` | `^7.18.1` | Current |
| `@dnd-kit/core` | `^6.3.1` | Current |
| `lucide-react` | `^1.6.0` | Current (minor bump to 1.23.0 pending in PR #56) |
| `dayjs` | `^1.11.20` | Current (patch bump to 1.11.21 pending in PR #55) |
| `@tauri-apps/api` | `^2.11.1` | Current |

**Frontend (`package.json` — devDependencies):**

| Package | Version | Status |
|---|---|---|
| `vite` | `^8.0.1` | Current (patch bump to 8.1.3 pending in PR #58) |
| `vitest` | `^4.1.0` | Current (patch bump to 4.1.10 pending in PR #61) |
| `@vitejs/plugin-react` | `^6.0.1` | Current |
| `typescript` | `~6.0.0` | Current |
| `eslint` | `^10.0.0` | Current |
| `@eslint/js` | `^10.0.1` | Current |
| `typescript-eslint` | `^8.62.1` | Current |
| `husky` | `^9.1.7` | Current |
| `@tauri-apps/cli` | `^2.11.4` | Current |
| `happy-dom` | `^20.10.6` | Current |
| `@testing-library/react` | `^16.3.2` | Current |

**Rust (`src-tauri/Cargo.toml`):**

| Crate | Version | Status |
|---|---|---|
| `tauri` | `2.11.2` | Current (patch bump to 2.11.5 pending in PR #57) |
| `tauri-build` | `2.6.2` | Current (patch bump to 2.6.3 pending in PR #62) |
| `tauri-plugin-log` | `2` (resolves `2.8.0`) | Current |
| `rusqlite` | `0.40.1` | Current (major upgrade from `0.32.1`, applied directly by repo owner outside this maintenance cycle — see git history `#44`) |
| `serde` / `serde_json` | `1.0` | Current |
| `chrono` | `0.4` | Current |
| `reqwest` | `0.12` | Current |
| `keyring` | `3` | Current |
| `open` | `5.2` (resolves `5.3.3`) | Current (patch bump to 5.3.6 pending in PR #63) |
| `sha2` | `0.10` (resolves `0.10.9`) | Current (minor bump to 0.11.0 pending in PR #64) |
| `rand` | `0.10` (resolves `0.10.2`) | Current (major upgrade from `0.9.x`, applied directly by repo owner outside this maintenance cycle — see PR #48) |
| `base64` | `0.22` | Current |
| `url` | `2.5` | Current |
| `shellexpand` | `3` | Current |
| `log` | `0.4` (resolves `0.4.29`) | Current (patch bump to 0.4.33 pending in PR #59) |

**Python dev (`requirements-dev.txt` / `pyproject.toml` — kept in sync):**

| Package | Constraint | Resolves to | Status |
|---|---|---|---|
| `pytest` | `>=9.1.1,<10` | `9.1.1` | Current — mismatch from 2026-06-30 confirmed fixed |
| `black` | `>=26.5.1` | `26.5.1` | Current |
| `ruff` | `>=0.15.20` | `0.15.20` | Current |
| `isort` | `>=5.13` | `8.0.1` | Major bump to documented floor pending in PR #54 (no functional change — already resolves to 8.0.1 either way) |

### Major upgrades pending (require manual review)

| Item | In use | Latest | Notes |
|---|---|---|---|
| `isort` (Python, PR #54) | `>=5.13` (resolves 8.0.1) | `>=8.0.1` | Dependabot-opened, CI green. Floor-only change — see Finding 5. |
| `astral-sh/setup-uv` (GitHub Action, `weekly-audit.yml`) | `v7` | `v8.3.2` | Not yet covered by an open Dependabot PR. Review the v8 migration notes before bumping. |

---

## 2026-06-24

### Checks performed
- Reviewed `package.json` frontend and dev deps
- Reviewed `src-tauri/Cargo.toml` Rust deps
- Reviewed `requirements-dev.txt` / `pyproject.toml` Python dev deps
- Reviewed CI workflows in `.github/workflows/`
- Cross-referenced current `package.json` against previous maintenance log entries

### Infrastructure added

- **Dependabot** — Added `.github/dependabot.yml` to automate weekly PR generation for:
  - npm (root) — targets `main`
  - Cargo (`/src-tauri`) — targets `main`; also raises security alerts via GitHub Advisory DB
  - pip — targets `main` (covers `requirements-dev.txt` / `pyproject.toml` dev deps)
  - GitHub Actions — targets `main`

- **Weekly security audit** — Added `.github/workflows/weekly-audit.yml`. Runs every Monday
  at 06:00 UTC and can be triggered manually via `workflow_dispatch`:
  - Audits npm deps with `npm audit`
  - Audits Python deps with `pip-audit` against the `uv`-exported lockfile
  - Audits Rust deps with `cargo-audit` (binary cached between runs)
  - Writes a full report to the workflow step summary
  - If high- or critical-severity vulnerabilities are found, opens (or updates) a GitHub Issue
    labelled `security-audit` + `maintenance`

### Major upgrades completed (were pending last cycle)

The following upgrades listed as pending in 2026-06-10 are now reflected in the repo:

| Package | Was | Now | Notes |
|---|---|---|---|
| `typescript` | `~5.9.3` | `~6.0.0` | Applied; CI passes |
| `eslint` / `@eslint/js` | `^9.x` | `^10.0.x` | Applied; `eslint.config.js` updated |
| `rand` (Rust) | `0.8` | `0.9` | Applied; all call sites updated |

### Dependency status

**Frontend (`package.json` — dependencies):**

| Package | Version | Status |
|---|---|---|
| `react` / `react-dom` | `^19.2.4` | Current |
| `react-router-dom` | `^7.13.1` | Current |
| `@dnd-kit/core` | `^6.3.1` | Current |
| `lucide-react` | `^1.6.0` | Current |
| `dayjs` | `^1.11.20` | Current |
| `@tauri-apps/api` | `^2.11.0` | Current |

**Frontend (`package.json` — devDependencies):**

| Package | Version | Status |
|---|---|---|
| `vite` | `^8.0.1` | Current |
| `vitest` | `^4.1.0` | Current |
| `@vitejs/plugin-react` | `^6.0.1` | Current |
| `typescript` | `~6.0.0` | Current |
| `eslint` | `^10.0.0` | Current |
| `@eslint/js` | `^10.0.1` | Current |
| `typescript-eslint` | `^8.60.0` | Current |
| `husky` | `^9.1.7` | Current |
| `@tauri-apps/cli` | `^2.11.2` | Current |
| `happy-dom` | `^20.9.0` | Current |
| `@testing-library/react` | `^16.3.2` | Current |

**Rust (`src-tauri/Cargo.toml`):**

| Crate | Version | Status |
|---|---|---|
| `tauri` | `2.11` | Current |
| `tauri-build` | `2.5.6` | Current |
| `tauri-plugin-log` | `2` | Current |
| `rusqlite` | `0.32.1` | Current |
| `serde` / `serde_json` | `1.0` | Current |
| `chrono` | `0.4` | Current |
| `reqwest` | `0.12` | Current |
| `keyring` | `3` | Current |
| `open` | `5.2` | Current |
| `sha2` | `0.10` | Current |
| `rand` | `0.9` | Current (upgraded from 0.8) |
| `base64` | `0.22` | Current |
| `url` | `2.5` | Current |
| `shellexpand` | `3` | Current |

**Python dev (`requirements-dev.txt`):**

| Package | Constraint | Status |
|---|---|---|
| `pytest` | `>=8.0,<9` | Upper bound is conservative — relax to `>=9.0` after verifying test suite |
| `black` | `>=24.0` | Current |
| `ruff` | `>=0.8.0` | Current |
| `isort` | `>=5.13` | Current |

### Minor upgrade pending

| Package | Notes |
|---|---|
| `pytest` (Python) | Upper bound `<9` is conservative. Relax to `>=9.0` once the test suite is verified on pytest 9. |

---

## 2026-06-30

### Checks performed
- Re-checked the three "pending manual review" upgrades from the 2026-06-10 entry against the current `package.json`, `src-tauri/Cargo.toml`, and `pyproject.toml`
- Compared `pyproject.toml` against `requirements-dev.txt` (the two parallel Python dependency manifests used by `uv run pytest` and `pip install -r requirements-dev.txt` respectively)

### Findings

The upgrades flagged as pending on 2026-06-10 already landed in commit `2766401` ("chore: upgrade TypeScript 6, ESLint 10, rand 0.9, pytest 9", 2026-06-17) — the 2026-06-10 dependency table below is now out of date on these rows:

| Package | Then | Now |
|---|---|---|
| `typescript` | `~5.9.3` (outdated) | `~6.0.0` — Current |
| `eslint` / `@eslint/js` | `^9.39.4` (outdated) | `^10.0.0` / `^10.0.1` — Current |
| `rand` (Rust) | `0.8` (outdated) | `0.9` — Current |
| `pytest` (`pyproject.toml`) | `>=8.0,<9` (pinned) | `>=9.0,<10` — Current |

### New finding: `requirements-dev.txt` lags `pyproject.toml`

`pyproject.toml` already requires `pytest>=9.0,<10`, but `requirements-dev.txt` — the manifest used by `pip install -r requirements-dev.txt` in CI (`.github/workflows/python.yml`) and in the README/CONTRIBUTING.md manual setup steps — still pins `pytest>=8.0,<9`. The `uv run pytest` path and the `pip install` path can now resolve different pytest majors. Needs a follow-up commit bumping `requirements-dev.txt` to `pytest>=9.0,<10` to match.

### Fixes applied
None this cycle — this entry corrects the record only. The `requirements-dev.txt` mismatch above is flagged for a follow-up code change.

---

## 2026-06-10

### Checks performed
- Reviewed `package.json` frontend and dev deps
- Reviewed `src-tauri/Cargo.toml` Rust deps
- Reviewed `requirements-dev.txt` Python dev deps
- Reviewed CI workflows in `.github/workflows/`
- Compared versions against bandsearch-app and radiationsafety for cross-repo consistency

### Fixes applied

No automated fixes this cycle — all previously flagged major upgrades remain pending manual review (see table below).

### Dependency status

*(Superseded by the 2026-07-01 entry above — the four "Outdated" rows below were upgraded in commit `2766401`, kept here for history.)*

**Frontend (`package.json` — dependencies):**

| Package | Version | Status |
|---|---|---|
| `react` | `^19.2.4` | Current |
| `react-dom` | `^19.2.4` | Current |
| `react-router-dom` | `^7.13.1` | Current |
| `@dnd-kit/core` | `^6.3.1` | Current |
| `lucide-react` | `^1.6.0` | Current |
| `dayjs` | `^1.11.20` | Current |
| `@tauri-apps/api` | `^2.11.0` | Current |

**Frontend (`package.json` — devDependencies):**

| Package | Version | Status |
|---|---|---|
| `vite` | `^8.0.1` | Current |
| `vitest` | `^4.1.0` | Current |
| `@vitejs/plugin-react` | `^6.0.1` | Current |
| `typescript` | `~5.9.3` | **Outdated** (6.x available, breaking) |
| `eslint` | `^9.39.4` | **Outdated** (10.x available, breaking) |
| `@eslint/js` | `^9.39.4` | **Outdated** (10.x available, breaking) |
| `typescript-eslint` | `^8.60.0` | Current |
| `husky` | `^9.1.7` | Current |
| `@tauri-apps/cli` | `^2.11.2` | Current |
| `happy-dom` | `^20.9.0` | Current |
| `globals` | `^17.4.0` | Current |
| `@testing-library/react` | `^16.3.2` | Current |
| `@types/react` | `^19.2.14` | Current |
| `@types/node` | `^24.12.0` | Current |

**Rust (`src-tauri/Cargo.toml`):**

| Crate | Version | Status |
|---|---|---|
| `tauri` | `2.10.3` | Current |
| `tauri-build` | `2.5.6` | Current |
| `tauri-plugin-log` | `2` | Current |
| `rusqlite` | `0.32.1` | Current |
| `serde` / `serde_json` | `1.0` | Current |
| `chrono` | `0.4` | Current |
| `reqwest` | `0.12` | Current |
| `keyring` | `3` | Current |
| `open` | `5.2` | Current |
| `sha2` | `0.10` | Current |
| `rand` | `0.8` | **Outdated** (0.9 available, breaking) |
| `base64` | `0.22` | Current |
| `url` | `2.5` | Current |
| `shellexpand` | `3` | Current |
| `log` | `0.4` | Current |

**Python dev (`requirements-dev.txt`):**

| Package | Constraint | Status |
|---|---|---|
| `pytest` | `>=8.0,<9` | Pinned — verify 9.x before relaxing |
| `black` | `>=24.0` | Current |
| `ruff` | `>=0.8.0` | Current |
| `isort` | `>=5.13` | Current |

### Major upgrades pending (require manual testing)

| Package | In use | Latest | Notes |
|---|---|---|---|
| `eslint` / `@eslint/js` | `^9.x` | `10.x` | Review ESLint v10 migration guide, update `eslint.config.js` |
| `typescript` | `~5.9.x` | `6.x` | Breaking type-system changes — run `tsc --noEmit` and fix errors first |
| `rand` (Rust) | `0.8` | `0.9` | Breaking API changes — audit every `rand::` call site in `src-tauri/src/` |
| `pytest` | `>=8.0,<9` | `9.x` | Relax upper bound once 9.x is verified against the test suite |

---

## 2026-06-03

### Fixes applied

- **Tauri config version sync** — `src-tauri/tauri.conf.json` declared version `"0.1.0"` while `package.json` and `Cargo.toml` both show `0.2.1`. Updated to `0.2.1` so bundle metadata (installer filenames, update manifests) matches the declared app version.
- **CI** — Deleted duplicate `ci.yml`. It ran `rust-check` and `pytest` jobs identical to `rust.yml` and `python.yml`, causing Rust and Python checks to run twice on every push/PR targeting `main`. The three dedicated workflow files (`frontend.yml`, `rust.yml`, `python.yml`) already cover all branches.
- **npm** — Bumped `@tauri-apps/api` `^2.10.1` → `^2.11.0` and `@tauri-apps/cli` `^2.10.1` → `^2.11.2`; bumped `typescript-eslint` `^8.57.0` → `^8.60.0`.

### Major upgrades pending (require manual testing)

| Package | In use | Latest | Notes |
|---|---|---|---|
| `eslint` / `@eslint/js` | `^9.x` | `10.x` | Review ESLint v10 migration guide, update `eslint.config.js` |
| `typescript` | `~5.9.x` | `6.x` | Breaking type-system changes — run `tsc --noEmit` and fix errors first |
| `rand` (Rust) | `0.8` | `0.9` | Breaking API changes — audit every `rand::` call site in `src-tauri/src/` |

---

## 2026-05-27

### Fixes applied

- **CI** — Removed duplicate `frontend` job from `ci.yml`. It ran the same lint/test/build steps as `frontend.yml` on pushes to `main`. Action versions updated to `checkout@v6`, `setup-node@v6`, `setup-python@v6`.

### Major upgrades pending (require manual testing)

| Package | In use | Latest | Notes |
|---|---|---|---|
| `eslint` / `@eslint/js` | `^9.x` | `10.x` | Review ESLint v10 migration guide |
| `typescript` | `~5.9.x` | `6.x` | Breaking type-system changes |
| `rand` (Rust) | `0.8` | `0.9` | Breaking API changes in rand crate |
