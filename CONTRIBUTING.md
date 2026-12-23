# Contributing to Job Tracker

Thanks for helping out. This document describes how to build the project, run checks, and open pull requests.

## Prerequisites

- **Node.js** 22.13+ (22.x) or 24, and npm (CI uses 22; the current Vitest and ESLint no longer support Node 20)
- **Rust** stable (`rustup`, `cargo`)
- **[uv](https://docs.astral.sh/uv/)** (Python 3.12+ environment manager) for contract tests and the `verify` / pre-commit hook — `npm run py:*` and `verify:python` run everything through `uv run` / `uv sync`, which installs from `pyproject.toml` / `uv.lock` automatically
- **OS packages** required by [Tauri v2](https://v2.tauri.app/start/prerequisites/) (WebKit + GTK on Linux)

On **Arch Linux**, for example:

```bash
sudo pacman -S --needed base-devel curl wget openssl gtk3 libappindicator-gtk3 librsvg webkit2gtk-4.1 patchelf
```

On **Windows**: Node.js (same versions), Rust via [rustup](https://rustup.rs/) (`x86_64-pc-windows-msvc`), and **Microsoft C++ Build Tools** with the “Desktop development with C++” workload — see [Tauri Windows prerequisites](https://v2.tauri.app/start/prerequisites/#windows). WebView2 is included on recent Windows 10/11.

## Setup

```bash
git clone https://github.com/eikrad/Job-Tracker.git
cd Job-Tracker
npm ci
```

The `prepare` script runs **Husky** and wires a **pre-commit** hook. On each commit, `npm run verify` runs automatically (frontend + Rust + Python — same intent as GitHub Actions). If hooks are missing after clone, run `npm run prepare` or `npx husky`.

To run the full suite manually anytime:

```bash
npm run verify
```

Emergency skip (avoid if possible): `HUSKY=0 git commit …`

## Running the app

| Command | Purpose |
|--------|---------|
| `npm run tauri:dev` | Full desktop app (SQLite, native APIs). **Use this for most feature work.** |
| `npm run dev` | Vite only in the browser — UI-only; no Tauri commands or DB. **AI extraction and keyring secrets require `tauri:dev`.** |
| `npm run tauri:build` | Release build (artifacts under `src-tauri/target/release/`). **Build the mail-scan sidecar first — see below.** |

### Mail-scan sidecar

The mail scanner is a Python sidecar (ADR 0002). How it is launched depends on the build:

| Build | How it runs | Needs Python installed? |
|-------|-------------|-------------------------|
| `npm run tauri:dev` | `uv run --project <repo>` against `python/` | Yes — via `uv` |
| `npm run tauri:build` | A frozen PyInstaller binary bundled as a Tauri `externalBin` | **No** |

Settings → Mail scan shows which mode is active, so "it works on my machine" is
answerable without guessing.

For a release build, use the script that does both steps:

```bash
npm run tauri:build:release
```

It freezes the sidecar, then bundles with `JOBTRACKER_SIDECAR_SHA256` set so the app
refuses a tampered or half-updated binary. `externalBin` lives in
`src-tauri/tauri.release.conf.json`, **not** in `tauri.conf.json`: Tauri requires an
`externalBin` to exist at build time, so putting it in the base config would break
`cargo build`, `npm run verify`, and CI — none of which need a frozen sidecar.

Without the pin the app still runs but reports the sidecar as *unpinned* — a dev build
should not fail on a missing hash, or nobody would keep the check.

**Verify a release build on a machine with no Python installed.** That is the whole
point of freezing it, and it is the one step that can fail on a user's machine rather
than yours.

## Tauri release bundles (Linux, AppImage)

`npm run tauri:build` compiles the Rust binary and, by default, **bundles** installers according to `bundle.targets` in [`src-tauri/tauri.conf.json`](src-tauri/tauri.conf.json).

### Artifact layout

- **Binary:** `src-tauri/target/release/<executable name>` (from `package.productName` / Tauri config).
- **Installers:** `src-tauri/target/release/bundle/<format>/` (e.g. `deb/`, `rpm/`, `nsis/`, `msi/`, `macos/`, `dmg/`).

### Why AppImage is off by default

For **AppImage**, the Tauri bundler runs **linuxdeploy**. If `linuxdeploy` is not installed, not on `PATH`, or not marked executable, you get:

```text
failed to run linuxdeploy
```

That blocks the **entire** `tauri build` when `"appimage"` (or `"all"` on Linux) is requested. This repo therefore lists explicit targets (**deb**, **rpm**, plus Windows/macOS formats) instead of `"all"`, so a normal Linux contributor build does not require linuxdeploy.

### Enabling AppImage

1. Install **linuxdeploy** and the **AppImage plugin** as described in the official guide: [Tauri — AppImage](https://v2.tauri.app/distribute/appimage/).
2. Ensure both are on **`PATH`** and executable (`chmod +x` if you downloaded release binaries).
3. Add `"appimage"` to the `bundle.targets` array in `src-tauri/tauri.conf.json`.
4. Run `npm run tauri:build` again; expect output under `src-tauri/target/release/bundle/appimage/`.

### Changing targets for your fork

You can remove formats you do not need (e.g. only `deb` on Linux) or add others Tauri supports; see [Tauri distribute](https://v2.tauri.app/distribute/) for Snap, Flatpak, AUR, etc.

## Checks before opening a PR

Pre-commit already runs **`npm run verify`** (see above). For the same steps by hand:

```bash
npm run verify
```

Equivalent piecemeal:

```bash
npm run lint && npm run test && npm run build
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test --manifest-path src-tauri/Cargo.toml
uv sync && npm run py:lint && npm run py:test
```

To mirror CI's Python job exactly (pip instead of uv): `pip install -r requirements-dev.txt && ruff check tests python && black --check tests python && isort --check-only tests python && pytest -q`.

Fix issues or explain in the PR why something is intentionally skipped.

## Branches

```
feature branch  →  staging  →  main
```

- Branch from `staging` and open pull requests against `staging`, never `main`.
- `main` is updated only by merging `staging` into it after validation, plus the release
  PR (see [docs/releasing.md](docs/releasing.md)). The **Protect main** check enforces this.
- Dependabot also targets `staging`.

## Pull requests

1. **Scope:** One logical change per PR when possible (easier review and bisect).
2. **Description:** What changed and why; link issues if any.
3. **Tests:** Add or update tests when behavior changes (Vitest, Rust `#[test]`, or pytest for `tests/`).
4. **Secrets:** Do not commit API keys, `.env` with real values, or personal data.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/). Versions and the
CHANGELOG are generated from them (see [docs/releasing.md](docs/releasing.md)), and a
check fails pull requests with a commit that lacks a prefix:

- `feat:` new user-facing behavior
- `fix:` bug fix
- `feat!:` / `fix!:` (or a `BREAKING CHANGE:` footer) incompatible change
- `perf:`, `security:`, `revert:` also appear in the CHANGELOG
- `chore:` tooling, deps, config
- `docs:` documentation only
- `test:` tests only
- `refactor:` behavior unchanged
- `build:`, `ci:`, `style:`

Example: `fix: validate import JSON before bulk insert`

Never edit the version numbers by hand; the release PR does it.

## App identifier

The Tauri **bundle identifier** is `com.github.eikrad.jobtracker` (see `src-tauri/tauri.conf.json`). If you fork for your own distribution, change it to a domain you control (e.g. `com.yourname.jobtracker`) to avoid clashes with updates and OS integration.

## Questions

Open a [GitHub issue](https://github.com/eikrad/Job-Tracker/issues) for bugs or design discussion.
