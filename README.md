<p align="center">
  <img src="./docs/assets/banner.png" alt="GitPulse — GitHub Actions, watched locally" width="100%">
</p>

# GitPulse

<p align="center">
  <a href="https://github.com/n4od/GitPulse/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/n4od/GitPulse?style=flat-square&amp;color=34D399&amp;label=release"></a>
  <a href="https://github.com/n4od/GitPulse/releases"><img alt="Total downloads" src="https://img.shields.io/github/downloads/n4od/GitPulse/total?style=flat-square&amp;color=4C8DFF"></a>
  <img alt="Platforms: Windows, macOS, Linux" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-262A33?style=flat-square">
  <a href="https://tauri.app"><img alt="Built with Tauri 2" src="https://img.shields.io/badge/built%20with-Tauri%202-24C8DB?style=flat-square"></a>
</p>

A local-first desktop monitor for GitHub Actions workflows, deployments and
pull requests. Tauri 2 + Rust core, React 19 frontend, everything cached on
your machine.

<p align="center">
  <a href="https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-windows-x64-setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-4C8DFF?style=for-the-badge&amp;logo=windows11&amp;logoColor=white"></a>
  <a href="https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-macos-arm64.dmg"><img alt="Download for macOS on Apple Silicon" src="https://img.shields.io/badge/Download-macOS%20ARM-262A33?style=for-the-badge&amp;logo=apple&amp;logoColor=white"></a>
  <a href="https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-macos-x64.dmg"><img alt="Download for macOS on Intel" src="https://img.shields.io/badge/Download-macOS%20Intel-262A33?style=for-the-badge&amp;logo=apple&amp;logoColor=white"></a>
  <a href="https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-linux-x64.AppImage"><img alt="Download for Linux" src="https://img.shields.io/badge/Download-Linux-F5B942?style=for-the-badge&amp;logo=linux&amp;logoColor=0B0C0E"></a>
</p>

> **Installable builds for Windows, macOS and Linux.** They are unsigned, so the
> OS asks for confirmation on first launch. What is measured and what is not
> lives in [`VERIFICATION.md`](./docs/VERIFICATION.md).

## Download

The buttons above download the right file directly. Pick the installer if you
want it registered with your OS, or the portable file if you would rather just
run it.

Every asset name is **version-less** and identical in each release, so these
links keep resolving as new versions ship — they always point at the newest one.
The version you downloaded is the one in the release title, and it is inside the
package: Add/Remove Programs on Windows, Get Info on macOS, `dpkg -I` on Linux.
Each release also publishes `SHA256SUMS.txt`.

| Platform                  | Installer                                                                                                                                                                                                | Portable                                                                                                    |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| **Windows 10/11** (x64)   | [`.exe` (NSIS)](https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-windows-x64-setup.exe) · [`.msi`](https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-windows-x64.msi) | [`.zip`](https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-windows-x64-portable.zip)       |
| **macOS** (Apple Silicon) | [`.dmg`](https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-macos-arm64.dmg)                                                                                                             | [`.tar.gz`](https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-macos-arm64-portable.tar.gz) |
| **macOS** (Intel)         | [`.dmg`](https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-macos-x64.dmg)                                                                                                               | [`.tar.gz`](https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-macos-x64-portable.tar.gz)   |
| **Linux** (x64)           | [`.deb`](https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-linux-x64.deb)                                                                                                               | [`.AppImage`](https://github.com/n4od/GitPulse/releases/latest/download/GitPulse-linux-x64.AppImage)        |

> **Unsigned builds.** Windows SmartScreen shows _More info → Run anyway_;
> macOS Gatekeeper needs right-click → **Open** the first time. There is no
> code-signing certificate behind these releases — [`RELEASING.md`](./docs/RELEASING.md)
> explains why and what signing would take.

## Screenshot

![GitPulse dashboard showing twelve repositories with passing, failing and running builds](./docs/assets/app-dashboard.png)

## Requirements

| Tool     | Version | Notes                                                             |
| -------- | ------- | ----------------------------------------------------------------- |
| Rust     | 1.77+   | MSVC toolchain on Windows                                         |
| Node     | 22+     |                                                                   |
| npm      | 11+     |                                                                   |
| WebView2 | any     | Preinstalled on Windows 11; the installer bootstraps it otherwise |

Linux also needs `libwebkit2gtk-4.1-dev`, `libappindicator3-dev`,
`librsvg2-dev`, `patchelf` and `libsecret-1-dev`.

## Getting started

```bash
npm ci
npm run tauri dev
```

On Windows, if `npm` is blocked by the PowerShell execution policy, use
`npm.cmd` instead — the `.ps1` shim cannot load under `Restricted`.

## Scripts

| Command               | What it does                                            |
| --------------------- | ------------------------------------------------------- |
| `npm run dev`         | Vite dev server on `:1420` (Tauri's `beforeDevCommand`) |
| `npm run tauri dev`   | Full desktop app with hot reload                        |
| `npm run build`       | Typecheck + production frontend bundle                  |
| `npm run tauri build` | Unsigned installers for the current OS                  |
| `npm run typecheck`   | `tsc --noEmit` over app and tooling configs             |
| `npm run lint`        | ESLint, zero warnings tolerated                         |
| `npm run test`        | Vitest                                                  |
| `npm run format`      | Prettier                                                |

Rust side:

```bash
cargo fmt   --manifest-path src-tauri/Cargo.toml --all
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test  --manifest-path src-tauri/Cargo.toml --all-targets
```

## Project layout

```
src/              React application
src/lib/ipc.ts    the only bridge to Rust
src-tauri/        Rust core (commands, auth, db, github, poller, native)
src-tauri/migrations/   SQLite migrations
docs/                   reference docs, release notes and brand assets
docs/ARCHITECTURE.md    decisions, threat model, module map
ROADMAP.md              milestones and task IDs
docs/VERIFICATION.md    what is proven, and what is not
docs/RELEASING.md       how a tag becomes installers
CHANGELOG.md            what shipped
```

## GitHub authentication

GitPulse uses the OAuth 2.0 **device flow**: no client secret ships in the binary,
and there is no personal access token to paste. You register an app, give GitPulse
its public client id, and approve the sign-in in your browser.

### 1. Register an app

Either app type works. The code branches on what GitHub's token response
actually contains, so nothing needs rebuilding to switch. They differ in one
user-visible way: **a GitHub App has to be installed; an OAuth App does not.**

**OAuth App** — recommended for a personal setup. There is no installation step
and no "granted repositories" concept: authorize once, and the token reaches
every repository you can.

1. Settings → Developer settings → **OAuth Apps** → **New OAuth App**
2. Tick **Enable Device Flow**
3. Copy the **Client ID**

An OAuth App's scope string _is_ its permission, so set `GITPULSE_GITHUB_SCOPES`
in step 2 as well. The trade to know: `repo` is **read and write** over every
private repository you can reach. There is no read-only OAuth scope, and a token
that never expires means there is nothing to refresh.

**GitHub App** — least privilege, at the cost of an installation step. Its
repository permissions can be read-only (`Actions: Read`, `Contents: Read`), and
its user tokens expire and rotate.

1. GitHub → Settings → Developer settings → **GitHub Apps** → **New GitHub App**
2. Homepage / callback URL: `http://127.0.0.1` — the device flow does not use
   them, but the form requires a value
3. Under **Identifying and authorizing users**, tick **Enable Device Flow**
4. Tick **Expire user authorization tokens** to get refresh tokens
5. Save and copy the **Client ID**. GitPulse never needs the client secret.
6. **Install it.** This is the step that is easy to miss, and skipping it is the
   usual cause of "GitPulse only shows my public repositories". Authorizing and
   installing are two separate grants: authorizing tells GitPulse who you are,
   installing is what gives it repository access. A user access token can only
   reach the intersection of what the user and the app can access, so an
   uninstalled app reaches public repositories only. Install from the app's page
   (or Developer settings → GitHub Apps → your app → **Install App**) and pick
   the repository access you want.

### 2. Configure GitPulse

```powershell
# Your app's client id. GitHub App ids start `Iv23li...`; OAuth App ids `Iv1.`.
$env:GITPULSE_GITHUB_CLIENT_ID = "<your-client-id>"
```

An OAuth App also needs scopes requested explicitly, because its permissions
come from the token rather than the app registration:

```powershell
$env:GITPULSE_GITHUB_SCOPES = "repo workflow read:user"
```

`repo` is required for private repositories and `workflow` is required to
re-run or dispatch workflows. Without them GitPulse can still read public sources.

Both variables are read at runtime, falling back to compile-time values of the
same name, so a packaged build can be repointed without a rebuild. For a release
they come from repository **variables** of the same name, which
`.github/workflows/release.yml` passes to the build.

A client id is **not** a secret — it identifies the app, not the user. The
client secret is never requested, stored, or shipped.

### Where tokens live

The access and refresh tokens go to the OS keychain (Windows Credential
Manager, macOS Keychain, Secret Service on Linux) and nowhere else — not to
SQLite, not to a config file, not to the webview. If the keychain is
unavailable, GitPulse falls back to **session-only** in-memory storage and says so
in the log; it never writes a token to disk in plaintext.

## Troubleshooting

**`Cannot find package 'esbuild'` during `npm run build`**
npm 11 skipped esbuild's postinstall. `package.json` pins the approved version
in `allowScripts`; run `npm install-scripts approve esbuild` after upgrading
esbuild.

**`npm : File npm.ps1 cannot be loaded`**
PowerShell execution policy. Use `npm.cmd`.

**Blank window on Linux**
Missing `WEBKIT_DISABLE_COMPOSITING_MODE=1` on some drivers:
`WEBKIT_DISABLE_COMPOSITING_MODE=1 npm run tauri dev`.

**Only public repositories appear in the picker**

Two causes, and the first is by far the more common:

- **A GitHub App that was authorized but never installed.** Authorizing and
  installing are separate grants, and an uninstalled app can reach public
  repositories only. Fix: install it (see step 1). You can tell this apart from
  the second cause by looking at GitHub → Settings → Applications — the app will
  be under **Authorized GitHub Apps** and absent from **Installed GitHub Apps**.
- **An OAuth App with no scopes.** Set `GITPULSE_GITHUB_SCOPES` and sign in
  again; a token issued without `repo` cannot see private repositories and never
  will.

Changing the client id signs you out on purpose: a token's reach belongs to the
app that minted it, so a token from the previous app is discarded rather than
quietly kept.

## License

MIT — see [`LICENSE`](./LICENSE).

Built and maintained by [**n4od**](https://github.com/n4od).
