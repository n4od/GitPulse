# Changelog

All notable changes to **GitPulse** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Scope:** this file records what has actually shipped or landed on `main`.
Forward-looking work lives in [ROADMAP.md](./ROADMAP.md) — do not duplicate it here.
Every entry should be traceable to a roadmap task ID (`M2-05`, etc.) where one exists.

---

## [Unreleased]

### Removed

- **The dependency audit CI job.** It ran `npm audit --audit-level=high` and a
  `cargo audit` wrapper on every push and every PR. Because it reads a live
  advisory database, it could go red with no change to the tree, so it was
  removed. Run `npm audit` or `cargo audit` by hand when you want that signal.

---

## [0.8.8] — 2026-11-26

### Fixed

- **Signing out of one account no longer looks like signing out of the whole
  machine.** The backend was already right: `sign_out` removes only the active
  account and leaves the others' tokens in the keychain, because with one entry
  per account, signing out is a decision about an account rather than about the
  machine. The signed-out screen never asked, though, so it offered a bare
  sign-in and hid accounts that were still sitting right there.

  Three things were wrong at once: `useAccounts` was gated on being signed in,
  with a doc comment claiming a signed-out window has no accounts — exactly
  backwards; `AuthPanel`'s signed-out branch hardcoded a single button; and the
  accounts query cached forever, so even a fetch would have kept the account that
  had just left.

  The screen now lists the accounts this machine still has as **Continue as
  \<login\>**, which switches without a browser round trip, and keeps a plain
  sign-in underneath for a different account. With no other account stored it is
  unchanged.

---

## [0.8.7] — 2026-11-26

### Fixed

- **Private repositories, and the silent failure that hid them.** GitPulse listed
  only public repositories, and nothing was wrong with the code. The app is a
  GitHub App that had been _authorized_ but never _installed_: two separate
  grants, where authorizing only says who you are and installing is what gives
  repository access. A user access token can therefore reach the intersection of
  what the user and the app can access — which, for an uninstalled app, is public
  repositories alone. The token worked. It reached less than expected, and no
  error said so, which is what made it expensive.

  Two changes close the class of problem rather than the instance:

  - **Scopes are baked in as well as read at runtime.** `configured_client_id`
    fell back to a compile-time value through `option_env!`; `configured_scopes`
    did not. A packaged build never sees the shell environment, so an OAuth App
    release would have requested _no scopes_, received a token that works, and
    seen public repositories only — the same failure arriving by a different
    road. Both now resolve runtime-first, compile-time second, and
    `release.yml` supplies each from a repository variable.
  - **A token records which app minted it.** Reach is a property of the issuing
    app, not of the user, so repointing the client id does not upgrade the token
    already on the machine. `TokenMetadata.client_id` is written at sign-in and
    checked at startup; a mismatch — or a token stored before provenance was
    recorded, which cannot be checked — is discarded and the user signs in
    again. Discarding a working token is deliberate: keeping it is what produced
    a bug with no error attached.

  The startup line now names the scopes, which is the one place an OAuth App and
  a GitHub App can be told apart from the outside.

### Changed

- **The README leads with the OAuth App.** It has no installation step and no
  granted-repositories list, which removes the concept the user was being asked
  to hold. The trade is stated rather than hidden: `repo` is read/write over
  private repositories, there is no read-only OAuth scope, and a token that
  never expires has nothing to refresh. The GitHub App stays documented for
  anyone who wants least privilege — now including the install step it was
  missing, which is the documentation gap that caused the issue above.

---

## [0.8.6] — 2026-11-23

### Changed

- **The interface has no borders.** Every hairline outline is gone. Separation now
  comes from surface fills - `surface` for the page, `raised` for cards, `overlay`
  for raised panels - plus a new `field` fill for controls that sit on any of
  them. Only border _colour_ is removed, so `border-width` still occupies its
  pixel and nothing moved by a single pixel.
- **The Settings panel is rebuilt around its groups.** Section titles are plain
  sentences in a heavier weight rather than uppercase micro-caps - at 11px the
  caps read as one more line of body text once the hairlines are gone. Each
  group's settings indent under its title so the title leads, and every row is
  the same shape: what it does on the left, the control on the right. That is
  what puts the checkboxes, the quiet-hours field and the buttons on one right
  edge. Polling and Diagnostics became one group - the poll status was already
  the first diagnostic, and split apart neither block was thick enough to read as
  a group on its own. Clear cache closes its group instead of trailing a list.

### Fixed

- **Controls that had been relying on those hairlines.** The search field drew a
  blue ring and outline on click; browsers count a text field as
  keyboard-focusable, so it fired on a plain mouse click as well. That is gone -
  text fields now show focus with the caret and their own fill. The quiet-hours
  field and the Settings buttons sit on a `raised` panel that is the same fill
  they used, which is exactly why they went flat once the borders left; they use
  the new `field` fill and read again.

---

## [0.8.5] — 2026-11-23

### Added

- **A notification now logs which run it announced** — one line per send, with
  the run id and attempt. Without it the only evidence that a notification
  happened is a toast that has already gone, which makes "exactly once"
  impossible to check.
- **The repository social preview**, at GitHub's 1280x640, drawn from the app's
  own tokens and status vocabulary.

### Fixed

- **Quiet hours were compared against UTC, not your clock.** The window is set by
  a person — `22-07` means their evening — but the check used `Utc::now()`. On a
  machine at UTC+3 that turned it into 01:00–10:00 local: silent through the
  morning and chatty through the evening it was meant to cover. It now reads the
  local clock. Found while verifying the notification path end to end for the
  first time. (`M9-03`)
- **A failing repository badges the failing workflow, not whichever run is
  newest.** The card badged the single most recent run of any workflow, while the
  failing count covers each workflow's latest completed run. So a repository whose
  `Release` succeeded after its `CI` failed read `SUCCESS` next to a failing
  count, and disagreed with the tray. The badge, the line under it and the count
  now come from one workflow set, which makes them agree by construction. The line
  can therefore name a workflow older than the newest run, and that is the point.

---

## [0.8.4] — 2026-11-23

### Changed

- **Nothing, on purpose.** A version-only release, for the same reason `0.8.1`
  existed: `0.8.3` added progress feedback to an install, and that feedback can
  only be seen by the build _doing_ the updating — which is the older one. With
  `0.8.3` installed, this release is what it has to find, so the bar, the stages
  and the byte counts can be observed on a real transfer instead of only in
  tests. Every byte of the app is identical to `0.8.3` apart from the version
  string. (`M12-02`)

---

## [0.8.3] — 2026-11-23

### Added

- **An install now shows what it is doing.** Clicking **Install and restart** used
  to change one sentence of small text and remove the button, and then the app was
  gone — the same shape as a click that did nothing. There is now a progress bar
  with a percentage and a byte count, in three stages: **preparing** (the manifest
  is re-read before anything is fetched), **downloading**, and **installing**. The
  button stays on screen in a busy state instead of being swapped out under the
  cursor. A size the server never declared draws no bar at all, rather than an
  empty or full one. (`M12-02`)

### Fixed

- **A failed install no longer looks like a silent one.** The re-check that
  precedes a download is a network request, and on this machine it failed on a
  transport blip with the app still on `0.8.1` — which is why the click appeared
  to do nothing. The panel now says "preparing to install" through that window
  instead of claiming to be downloading. (`M12-02`)

### Security

- **`cookie` 0.18.2 → 0.18.3**, for RUSTSEC-2026-0594. Private cookie nonces could
  repeat across a `fork()`. GitPulse never forks and never uses `PrivateJar`, and
  the advisory states outright that applications on Windows are unaffected, so
  this was not reachable here. `cookie` arrives through `tauri` itself rather than
  by choice, and the patch was published, so it is taken rather than exempted —
  an exemption list is a thing that quietly grows.

---

## [0.8.2] — 2026-11-23

### Fixed

- **"Failing" now means failing now.** The count behind the repository cards, the
  taskbar badge, the tray icon and the `failing` filter was every failure the
  cache had ever seen. A run that broke weeks ago and has passed since kept a
  repository red indefinitely — on this machine **nine stale failures kept the
  taskbar badge lit while all four repositories' latest runs were green**. It now
  counts the latest _completed_ run of each workflow, per workflow rather than per
  branch: a workflow that runs on tags would otherwise be red forever on whichever
  tag broke, since that tag never runs again. A fix still in flight does not clear
  it; a green result does. (`M9-07`)
- **The Windows taskbar overlay icon is a badge, not a blob.** The overlay reused
  the tray's full-bleed dot, but Windows scales the whole 16px canvas into a slot
  at the taskbar icon's corner, so it rendered as a 14px disc spilling 1px past
  the icon's edge. It now uses a padded variant — **10px on a 24px icon, 1px
  inside the corner**, measured on a real taskbar at 12x. The appear/clear path
  is pinned by a test. (`M9-07`)

---

## [0.8.1] — 2026-11-23

### Changed

- **Nothing, on purpose.** A version-only release. It exists so that an installed
  `0.8.0` has a newer release to find, which is the only way the update path can
  be exercised for real: `0.8.0` was the first release with an updater and could
  not update itself, so every part of "the app updates itself" was verified except
  the part that installs. This release is the subject of that test. (`M12-02`)

---

## [0.8.0] — 2026-11-22

### Added

- **GitPulse updates itself.** A newer release is noticed at launch and installed
  when you say so. The check is one small request for a manifest; nothing is
  downloaded until you press Install, and nothing is installed unless it matches
  the signature. Settings shows the running version, the check can be turned off,
  and the palette gained "Check for updates". (`M12-02`, [ADR-022](./docs/ARCHITECTURE.md#adr-022--check-for-a-release-at-launch-and-install-only-when-asked))
- **A signed update channel, which is not the same thing as code signing.** The
  release workflow now signs every updater artifact with a minisign key and
  publishes the `latest.json` the app reads. The installers stay unsigned, so
  SmartScreen and Gatekeeper still warn on first launch - auto-update does not
  change that, and the release notes say so.

### Changed

- **Stored settings survive a new preference.** The settings blob is now
  `#[serde(default)]` at the container rather than per field, so adding a
  preference in a future version can no longer fail to parse the blob already on
  disk and silently reset every setting the user had.

---

## [0.7.0] — 2026-11-22

### Removed

- **The webhook subsystem is gone.** The local listener, the relay client, the
  signature verifier, the transport panel, five commands, the
  `webhook_deliveries` table (migration `0005` drops it) and the four crates that
  existed only for it — `axum`, `hmac`, `sha2`, `subtle`, `hex`.

  It was verified working first: a real GitHub delivery over an `ngrok` tunnel,
  signature checked, refresh queued. That verification is what argued for
  removing it — see [ADR-021](./docs/ARCHITECTURE.md#adr-021--remove-the-webhook-subsystem):

  - the **relay** transport could never verify a signature, because `smee.io`
    re-encodes the body and the signed bytes are gone by the time we see them;
  - the **local** transport needed a public URL, a tunnel and a port that stayed
    the same across restarts, which it did not;
  - and what it bought was **latency only** — the poller is the only writer by
    design, so a delivery queued a refresh and spent the same API call sooner.

  The cost is that the dashboard and notifications now update at the poll
  interval rather than within a second. The gain is that nothing listens on a
  socket any more, which is what "everything stays on your machine" was supposed
  to mean.

  **Verified, then removed** is its own kind of entry: the measurement stays in
  `VERIFICATION.md` as the reason the decision was made, not as a claim about the
  current app.

---

## [0.6.2] — 2026-11-22

The account switcher moved to where the account is. Nothing else about the
application changed.

### Changed

- **The account list moved out of Settings, onto the avatar in the header.** It
  was a section beside notifications and polling, which made "which account am I
  on?" read as a behaviour preference — and it split the three account actions
  across two places. Clicking the avatar now opens a menu listing every account,
  each with its own circular picture and the active one ticked, with
  `Add another account...` and `Sign out of <login>` below a divider. Settings is
  back to behaviour — notifications, quiet hours, window, polling, diagnostics,
  webhooks — and the command palette still offers each account by name.
- **The menu primitive gained checked rows, separators and arrow-key navigation.**
  It can now carry state rather than only actions. A checked row is a
  `menuitemcheckbox`, so a state is not announced as an action; a separator is a
  separate shape, so a "separator that does something when clicked" cannot be
  written. The repository cards' right-click menu gets the keyboard handling for
  free, and focus returns to whatever opened the menu.
- **`ContextMenuItem.icon` became `leading`**, because it now carries an account's
  picture as often as a glyph.

### Added

- **`Avatar`** — a circular picture with the account's initial as a fallback when
  the URL is absent or fails to load. The header trigger and every menu row use
  it, so the two cannot disagree about what an account looks like, and a trigger
  cannot collapse to nothing when an image 404s.

### Fixed

- **The menu could not be dismissed by the button that opened it.** Its
  outside-click handler runs in the capture phase, so pressing the trigger closed
  the menu and then reopened it. The menu now takes its trigger as an argument and
  treats clicks on it as a toggle.

---

## [0.6.1] — 2026-11-22

The application is unchanged from `0.6.0`. This release exists so that the
binaries carry a dependency the advisory database is content with.

### Security

- **`url` is now 2.5.9**, which patches
  [RUSTSEC-2026-0592](https://github.com/servo/rust-url/pull/1186): a stack
  overflow in `Url::origin()` on nested `blob:` URLs. The advisory was published
  on 2026-11-20 and turned CI red the next day against a repository that had not
  changed, because `cargo-audit` reads the advisory database on every run — worth
  knowing, because a red audit does not mean someone edited a dependency.
- **The affected function was never reachable from GitPulse.** It calls
  `Url::parse` twice — once to validate a URL before handing it to the OS opener,
  once for a base URL in the log viewer — and `Url::origin()` nowhere. So
  `0.6.0`'s binaries shipped the flaw without being able to reach it; this release
  is for whoever scans them next and should not have to reconstruct that.

### Changed

- **The dependency audit now says what it found.** It emitted only `::error`
  annotations, which the runner consumes into the UI, so the job log read
  `1 vulnerabilities` and nothing else — the crate, the advisory and the fix
  were visible only through the checks API. It now prints the finding as plain
  text as well, and ends by naming the remedy.

---

## [0.6.0] — 2026-11-22

More than one GitHub account, switchable without signing in again.

The shape is one **active** account, not several at once. Polling every account
simultaneously is a different product: a merged dashboard where `acme/api` could
be two different repositories, notifications that cannot say whose build failed,
and a webhook listener whose signing secret is per account on a single port. The
decision, and the alternatives rejected, is [ADR-020](./docs/ARCHITECTURE.md).

### Changed

- **Tokens are stored per account, not once per machine.** The keychain keys
  were fixed strings — `github-access-token` and two more — so a second account
  had nowhere to keep its tokens without overwriting the first. They are now
  `github-access-token:<login>`, with three new entries recording the accounts
  this machine knows about and which of them is active. A keychain written by
  `0.5.6` or earlier is adopted on the first read: an existing sign-in survives
  the upgrade rather than costing another round of device flow. (`M13-02`.)
- **The cache is one database per account.** `gitpulse-<login>.db`, rather than
  one `gitpulse.db` with an `account` column on every table: another account's
  rows are then not in the database to leak, so isolation is structural instead
  of a filter somebody has to remember. A database written by `0.5.6` or earlier
  is filed under the account recorded inside it — a rename, not a migration,
  after a WAL checkpoint so its un-checkpointed writes move with it — and one
  with no recorded owner is discarded. Signing out deletes that account's file
  and leaves the others where they are. (`M13-03`.)
- **The active account can be changed without signing in again.** The token
  manager holds the active account's session and loads another from the keychain
  on demand, refreshing only the account being activated — so switching costs a
  keychain read rather than a round of device flow. (`M13-04`.)
- **Accounts can be added and switched.** Settings lists every account signed in
  on this machine with the active one marked, the command palette offers each by
  name, signing out names the account it applies to, and `Add another account`
  runs the device flow without disturbing the account already signed in.
  Switching activates that account's tokens, opens its database, and only then
  publishes the new state — and the in-memory query cache is cleared whenever the
  account changes, not only when it signs out. (`M13-05`.)
- **The tray and notifications name their account.** A tooltip reading "build
  failures" is ambiguous when two accounts can both watch a repository called
  `api`, so it reads "GitPulse — n4od — build failures", and a failure
  notification is titled "Build failed — n4od". (`M13-06`.)

### Fixed

- **Cancelling a sign-in no longer signs you out of the account you are in.**
  Adding a second account means signing in again, and a cancelled, refused or
  expired flow published `SignedOut` — correct for a first sign-in, wrong once
  there was a session to return to. It now returns to the session that is still
  there; a real failure is still reported as one.

---

## [0.5.6] — 2026-11-22

No application code changed. The application is byte-for-byte the same as
`0.5.5` apart from its version string; this release is about the packaging.

### Fixed

- **Two dead assets are gone from every release.** Each release since `v0.5.0`
  had carried `GitPulse_aarch64.app.tar.gz` and `GitPulse_x64.app.tar.gz` — about
  12 MB with nothing that reads them — while a workflow comment claimed they were
  "intentionally absent". They were not. `tauri-action` packages the macOS `.app`
  into a tarball **unconditionally**; its own source says _"Other steps may
  benefit from this so we do this whether or not we want to upload it"_, and it
  then uploads what it made. No input turns that off, so the action is no longer
  given a release to upload to: it builds, and the workflow names and uploads the
  nine artifacts itself.
- **Intel macOS is no longer `x86_64` in one filename and `x64` in another.**
  `package-portable.sh` used the Rust target triple's architecture verbatim,
  while every release name says `x64`.

### Changed

- **One file per artifact.** Every artifact used to be published twice — a
  versioned copy and a version-less one — which is why a release held twenty
  assets. GitHub resolves `releases/latest/download/<file>` by _exact filename_,
  so a name can either carry the version or stay stable across releases, never
  both, and the pipeline had been doing both. There is now one name per artifact,
  and it carries no version: `GitPulse-windows-x64-setup.exe`,
  `GitPulse-macos-arm64.dmg`, and so on. The README's links therefore keep
  resolving as versions ship and need no edit per release — which is the whole
  point of a stable name.
- **The workflow no longer uses `tauri-action` to publish.** It creates the draft
  release, builds with the action, copies each bundle to its release name, and
  uploads exactly those. Tauri's own names cannot be used as release names: the
  architecture is `amd64` in a Debian package, `x64` on Windows and `x86_64` in a
  Rust target triple.
- **The `verify` job asserts the exact artifact set** — these nine names, and
  nothing else — instead of "does something match this pattern". An unexpected
  asset is a signal that the pipeline changed underneath us, and a missing one
  fails the run rather than reaching a download button. It also checks that the
  README links to all nine, because `latest/download/` 404s silently if a name
  drifts.
- **`SHA256SUMS.txt` is published with every release.** The job re-downloads all
  nine artifacts and hashes what actually arrived, rather than trusting the build
  directory. These bundles are unsigned, so a checksum is the only integrity
  signal a downloader has.

---

## [0.5.5] — 2026-11-22

One UI pass over the dashboard, and the two things it was missing underneath:
acting on a card without hovering it, and knowing _why_ a single repository is
failing. Plus a licence, which the project had gone twelve milestones without.

### Added

- **Right-click menu on a repository card.** The actions that were visible only
  on hover — refresh, copy the run URL, mute, open on GitHub — are now also a
  context menu, which is where people look for them. It closes on Escape, on a
  click outside and on scroll, and repositions itself to stay inside the window.
- **Per-repository error state, with its own retry.** A repository that cannot be
  read gets a message on its own card and a Retry that re-queues just that
  repository rather than all of them. The message clears on the next successful
  poll, so it never outlives the problem.
- **Failure detail in the run inspector.** Opening a failed repository shows the
  full message, a human title for what kind of failure it was (`No access`,
  `Rate limited`, `Repository not found`, ...) and when it happened. The card
  stays minimal on purpose — a dashboard of hundreds of cards should not grow by
  six lines because three are unhappy — so the card says _something is wrong_ and
  the inspector says _what, and when_.
- **Compact card size.** A density toggle in the header switches the grid to a
  tightened card — smaller padding, a shorter sparkline — so roughly a third
  more repositories fit on a screen. Nothing is dropped from the card, and the
  preference is remembered across restarts.
- **`Mine` filter.** Keeps only the repositories the signed-in account owns,
  alongside the state filters, so a watch list of hundreds of org repositories
  can be narrowed to your own. It is hidden when nobody is signed in, because
  then it would have no meaning.
- **A way back into the repository picker.** The picker could only be reached
  from the empty state, so once anything was tracked there was no route to add
  another repository. It now also opens from an `Add repositories` button in the
  dashboard header and a `Track repositories` command in the palette. Its
  open/closed state moved into the UI store, which is what lets the palette
  reach it — the palette is not a child of the dashboard.

### Changed

- **The project is MIT.** It had no `LICENSE` at all, which is not a neutral
  state: the default is _all rights reserved_, while the README hands out
  installers. `Cargo.toml` and `package.json` now declare the same licence, so
  they agree with the file rather than merely pointing at it. Recorded as
  ADR-019.
- **`repos.last_error` is new** (migration `0003_repo_last_error`). It holds the
  _current_ problem only — written on failure, cleared on success — and is
  distinct from the poller's global error, which still means "the sweep is
  paused" rather than "this repository is broken".
- **`repos.last_error_code` and `repos.last_error_at` are new**
  (migration `0004_repo_error_detail`). The code is `AppError::code`, the stable
  discriminator the frontend already branches on, and the timestamp is what makes
  a message actionable. All three columns are written and cleared together, so a
  success cannot leave a stale code or time behind.

---

## [0.5.3] — 2026-11-21

Fixes an account-isolation bug: the local cache had no notion of which account
owned it, so signing in as a different account still showed the previous one's
repositories.

### Fixed

- **Signing out no longer leaves the previous account's repositories on screen.**
  The cache now records which account owns it (`meta.account_login`) and is
  discarded on sign-out. A token replaced without a clean sign-out is caught on
  the next session, before the authorized state is published, so the window
  cannot paint another account's repositories even for one frame. Repositories,
  runs, jobs, deployments, pull requests and webhook deliveries are all
  account-scoped; settings are untouched.
- **A cache that predates the owner key is discarded on first launch.** Rows that
  cannot be attributed to an account are not safe to display, so upgrading
  clears the cached repository list once. It is re-populated in the picker, on
  the account that is actually signed in.
- **The in-memory query cache is cleared on sign-out too.** Previously only the
  command-palette sign-out dropped the `repos` query; signing out from Settings
  left it in React Query, which is how a card could survive the transition.

---

## [0.5.2] — 2026-11-21

One-click downloads on the README: the release pipeline now also uploads
version-less copies of every artifact, so a download link can stay stable across
releases instead of carrying the version in its filename.

### Added

- **Stable download filenames.** Each release now carries
  `GitPulse-windows-x64-setup.exe`, `GitPulse-macos-arm64.dmg`,
  `GitPulse-linux-x64.AppImage` and the rest of the set, alongside the versioned
  files. The README links to `/releases/latest/download/<name>`, which only works
  when the name never changes.
- **The verify job checks them.** A draft missing any stable-named asset is
  refused, so a broken download button fails the release instead of reaching a
  user.

---

## [0.5.1] — 2026-11-21

This release makes the published installers usable: v0.5.0 shipped without a
GitHub client id, so sign-in could not work on a fresh machine. It also carries
the dashboard restyle.

### Fixed

- **Published builds can sign in.** `release.yml` never set
  `GITPULSE_GITHUB_CLIENT_ID`, so the compile-time fallback baked in nothing and
  every installer asked for a client id it could not have. It is now supplied at
  build time from the repository variable `GITPULSE_GITHUB_CLIENT_ID`; the runtime
  override still wins, so development is unchanged.
- **The soak and idle-CPU scripts can find a binary again.** Both defaulted to
  `src-tauri/target/debug/gitpulse.exe`, which a build cleanup deletes; they now
  prefer a release build and fall back to the newest kept binary under
  `releases/`, so a measurement never fails on a missing path.
- **The idle-CPU output claimed "% of one core" while computing a percentage of
  total CPU.** The label now matches the arithmetic.

### Changed

- **The dashboard was restyled to match the design in `docs/`.** One header row
  now carries the title, watch count, state filters, search and Refresh all;
  repository cards are larger, with a **line sparkline** instead of bars, an
  uppercase status pill, and the run count beside the age and duration; a status
  bar reports what the poller is doing and what the cache holds. The palette
  moved to the emerald / amber / red values the banner and screenshots use, and
  the `live` tone (running) is amber to match.
- **The overnight soak is deliberately out of scope.** It was never run and it is
  no longer tracked as an open gap. `scripts/soak.ps1` stays available for anyone
  who wants the number, but the 250-repository / 24-hour claim is not being
  pursued and remains unproven.

---

## [0.5.0] — 2026-11-21

The first release anyone can build. Signing is deliberately absent, so it needs
no certificates and no secrets, and the pipeline produces both **installers** and
**portable** builds on all three platforms.

### Verified against GitHub

- **A real sign-in completed.** The device flow was authorised in a browser; the
  access token, refresh token and metadata are in the OS keychain, and a real
  `GET /user` returned the account.
- **Live polling works end to end.** `GET /user/repos` returned the account's
  repositories and `GET /actions/runs` returned real runs; the running app cached
  both with fresh poll timestamps. This was previously mock-only.

### Fixed

- **`rusqlite` 0.38 → 0.43**, which moves `libsqlite3-sys` from 0.36.0 to
  0.40.0 and clears **CVE-2026-119375** in its bundled SQLite. No source changes
  were needed: the test suite, clippy and the running app all pass on it.
- **CI is green on all three operating systems.** The first run failed four
  ways: clippy broke on a drifting `stable` toolchain, the audit job lacked
  `checks: write` and could not report what it found, `macos-14` is a retired
  runner label, and the macOS leg could not compile `#[cfg(target_os =
"macos")]` code that had never been built on its target platform. Details in
  the commits.
- **`webpki-root-certs` 1.0.7 → 1.0.12**, clearing the distrusted-intermediate
  advisory.
- **The Windows taskbar overlay icon is implemented.** It was recorded as
  needing Win32 calls; Tauri exposes `Window::set_overlay_icon`, and it now uses
  the same generated icon as the tray.

- **The relay died every twenty seconds.** The shared HTTP client sets a
  twenty-second _total_ timeout, which is right for an API call and fatal for an
  SSE stream: the connection was aborted and re-established on a loop, so no
  delivery could ever arrive. The relay now uses a client with a connect timeout
  but no total timeout. Found by pointing the app at a real relay.
- **A relay that re-encodes the body is now refused with a reason.** smee.io
  sends `body` as a parsed JSON object, so the bytes GitHub signed are gone and
  the signature cannot be verified. GitPulse previously said "a frame GitPulse does
  not recognise"; it now names the cause and points at the tunnel instead.
- **A network blip aborted sign-in.** Found by running the device flow against
  real GitHub, not against a mock: the first poll succeeded, the next hit a
  transport error, and the whole sign-in failed even though the device code was
  still valid for another ten minutes. Transient failures during polling are now
  retried with a bounded budget that resets on any successful poll.
- **An unknown client id reported "resource not found".** GitHub answers a 404
  for an unrecognised client id rather than an OAuth error body, so the message
  pointed at the wrong problem. It now names the setting to check and the
  registration requirement.
- **A rejected device code reported "this is a bug in GitPulse".** It is not: it
  means the code was not one GitHub issued, or it was mangled. The message now
  says the sign-in has to be restarted.

### Changed

- **Updater artifacts are deferred.** `createUpdaterArtifacts` is now `false`.
  With the updater plugin not installed, `latest.json` was being produced for
  nothing, and the flag forces a signing key — which stood between a tag and a
  set of installers. Re-enable it together with the plugin.
- **Releases are unsigned until certificates exist.** `release.yml` produces
  installers with no secrets configured. Turning signing on means adding the
  secrets _and_ the documented `env:` block — declaring a signing variable empty
  is not the same as leaving it unset, and the first release run proved it by
  failing every macOS build on an empty `APPLE_CERTIFICATE`.

### Added

- **Release pipeline:** `release.yml` builds a draft release across four targets
  on three operating systems, verifies that every expected artifact exists, and
  refuses to publish an incomplete one. It needs no secrets to produce installers.
  It ran on the `v0.5.0` tag: four build jobs and the verification job all green,
  eleven assets on the draft.
- **Portable builds, not just installers.** Each platform also ships a way to run
  GitPulse without installing it: a `.zip` holding the single Windows `.exe`, a
  `.tar.gz` of the macOS `.app`, and the Linux `.AppImage`. Packaging lives in
  `scripts/package-portable.ps1` / `.sh`, shared by CI and local builds so the two
  cannot drift.
- **`RELEASING.md`:** how a tag becomes installers, every signing secret and
  where it comes from, what an unsigned build means for whoever installs it, and
  why `v1.0.0` is still reserved.

- **`examples/live_device_flow`:** a repeatable check against real GitHub, with
  `--wait` to complete an authorisation by hand and `--errors` to verify the
  error paths. It prints the login and the token's shape, never the token.

---

## [0.4.0] — 2026-11-20

Polish and hardening: a settings panel, a command palette, and an honest account
of what is actually verified.

### Added

**Settings and polish (M10)**

- **Settings panel:** notifications, quiet hours, close-to-tray, autostart, a
  plain-language explanation of the polling interval, diagnostics, cache
  clearing, a route into the webhook panel, and sign out. (`M10-02`)
- **Optimistic settings:** a checkbox moves immediately and is restored, with an
  explanation, if the backend refuses the change. (`M10-01`)
- **Command palette:** `Ctrl`/`Cmd`+`K` opens a subsequence search over
  repositories and actions; arrows and Enter navigate, Escape dismisses.
  (`M10-03`)
- **Diagnostics:** cache size, monitored repositories, cached runs, webhook
  deliveries, remaining local budget and uptime, plus a "clear cache" that keeps
  repositories and settings. (`M10-04`)
- **Keyboard map:** the palette and its navigation, alongside the focus-visible
  treatment every control already had. (`M10-05`)

**Hardening (M11)**

- **Resource measurement scripts:** `scripts/soak.ps1` reports memory growth per
  hour against a 2 MB/h budget, and `scripts/idle-cpu.ps1` reports average CPU
  against 1%. Both are written and neither has been run. (`M11-01`, `M11-02`)
- **`VERIFICATION.md`:** every claim in the repository classified as verified
  with evidence, verified only against a mock, or not verified — with the four
  gaps that need credentials, a second platform, or a remote called out
  explicitly.
- **Dependency audit in CI:** `npm audit --audit-level=high` and
  `rustsec/audit-check`. (`M11-07`)

### Changed

- **Sign out moved into the settings panel and the palette.** It used to be a
  title-bar button beside the account name, one mis-click from logging you out.

### Security

- **Audited, not assumed:** no token-shaped strings outside test modules, exactly
  one command returns a secret (the documented webhook setup path), CSP has no
  `unsafe-eval` and no wildcards, capabilities grant only `core:default` and
  `opener:allow-open-url`, and `npm audit` reports zero vulnerabilities.
  (`M11-06`)

### Known issues

- **The settings panel and palette have not been through Lighthouse.** The
  primitives were audited at 1.00 in M1 and the new surfaces reuse the same
  tokens and roles, but "same components" is not a measurement. (`M10-06`)
- **The perf bench is not in CI** and there is no Playwright e2e suite;
  `M11-03` and `M11-04` were left open rather than half-built. The bench remains
  a manual `#/bench` run.
- **`cargo audit` could not run on the build machine** — the advisory database
  is fetched over git and that network path is blocked. It is wired into CI,
  where it will run.
- **The soak and idle-CPU scripts have not been executed,** so the 2 MB/h and
  1% claims in the roadmap are budgets, not measurements.

---

## [0.3.0] — 2026-11-20

GitPulse becomes a real desktop citizen: a tray icon that reports status at a
glance, notifications that respect attention, and webhook ingestion.

### Added

**Native integration (M9)**

- **Tray icon** with four states — idle, running, failure, sign-in required —
  drawn at runtime from the same palette the UI uses, with a matching tooltip.
  (`M9-01`)
- **Tray menu:** open, pause or resume polling, mute notifications for an hour,
  and quit. Left click toggles the window; the menu is the right-click action.
  (`M9-02`)
- **Notifications** on failure, timeout and startup failure, deduplicated per
  `(run id, attempt)` and throttled to one every ten seconds, with an optional
  quiet-hours window that may wrap midnight. (`M9-03`)
- **Single instance and window state:** a second launch focuses the existing
  window; size and position survive a restart. (`M9-05`)
- **Opt-in autostart**, off by default, applied immediately rather than at the
  next launch. (`M9-06`)
- **Close to tray:** closing the window hides it instead of exiting, which is
  what a monitor has to do to be useful. (`M9-08`)
- **macOS dock badge** showing the failure count. (`M9-07`)
- **Poller pause** that keeps the schedule intact, so resuming does not rebuild
  it.

**Webhook ingestion (M8)**

- **Local listener:** an `axum` server bound to `127.0.0.1`, addressed through an
  unguessable path segment so a stray local POST gets a 404 rather than reaching
  the verifier. (`M8-01`)
- **Signature verification:** HMAC-SHA256 over the raw bytes, compared in
  constant time, before a single byte is parsed. Malformed headers, wrong
  secrets and tampered bodies are all rejected with `401`. (`M8-02`)
- **Body limits:** GitHub's own 25 MB ceiling, enforced by the extractor before
  the body is buffered; non-JSON content types get `415`. (`M8-03`)
- **Idempotent delivery:** `X-GitHub-Delivery` is recorded, so a GitHub retry or
  a relay replay is acknowledged and ignored rather than reprocessed. (`M8-04`)
- **Fast acknowledgement:** `202` immediately, work on a spawned task, because
  GitHub retries anything slower than ten seconds. (`M8-05`)
- **Relay transport:** a long-lived SSE connection with exponential backoff,
  using the same verifier. A relay that does not forward headers produces frames
  GitPulse refuses — deliberately. (`M8-07`)
- **Tunnel support:** local mode plus a reachability check that asks a public
  URL whether it reaches this listener. (`M8-08`)
- **Webhook panel:** transport selection, copyable endpoint, secret reveal and
  rotation, delivery count and last-delivery time, tunnel test. (`M8-09`)
- **Shared keychain access:** one module now owns keychain error mapping, used by
  both token storage and the webhook secret.

### Changed

- **A delivery refreshes; it does not patch.** The router records the delivery
  and asks the poller to refresh that repository instead of applying the payload
  to the cache. One extra API request buys a single tested mapping, no second
  writer racing the poller, and a cache that cannot be left wrong by a payload
  GitPulse misreads. (`M8-06`)

### Known issues

- **No delivery from GitHub has arrived.** The verifier is tested against
  known-good HMACs and the listener against real HTTP, but GitHub's actual
  delivery — and whether a given relay forwards the headers GitPulse needs — is
  unverified.
- **Notification click does not deep-link to the run.** The notification plugin
  has no click callback, and a per-platform implementation was not written.
- **No Windows taskbar overlay icon.** The macOS dock badge is wired; the
  Windows equivalent needs Win32 calls that were not written.
- **macOS and Linux are untested.** The tray, dock badge and notification
  permission prompt are all platform-specific.

---

## [0.2.0] — 2026-11-20

Inspect runs, read their logs, and act on them.

### Added

**Runs, logs and actions (M7)**

- **Run inspector:** selecting a repository opens a panel with its recent runs,
  the jobs of the selected run, and a log viewer. Jobs and logs are fetched on
  demand — they are only interesting while someone is looking. (`M7-01`,
  `M7-02`)
- **Log viewer:** virtualised rows, a search box with a live match count,
  jump-to-first-failure, and a banner when the download hit the 5 MB cap.
  Rows cap at 20,000 to keep the viewer responsive on pathological logs.
  (`M7-03`)
- **Actions:** re-run failed, re-run all, cancel — each updating the status
  optimistically and restoring the previous card if GitHub refuses, with the
  GitHub error surfaced verbatim. (`M7-04`)
- **Dispatch:** trigger a `workflow_dispatch` with a chosen workflow and ref.
  Inputs are a validated JSON object. (`M7-05`)
- **Copy:** the whole log, or a run's URL. (`M7-06`)
- **Deployments and pull requests:** tabs in the inspector, refreshed from
  GitHub with the deployment's latest status. (`M7-07`)

### Changed

- **Job logs, not run archives.** GitHub's run-level log endpoint returns a ZIP;
  only the job endpoint returns text, so the viewer reads job logs. (`M7-01`)
- **Jobs are replaced per run.** GitHub issues new job ids on every re-run, so
  an upsert would leave the old attempt's jobs in the list; the run's jobs are
  deleted and rewritten in one transaction. (`M7-01`)

### Known issues

- None of the actions has been exercised against GitHub; they are covered
  against mocks only.

---

## [0.1.0] — 2026-11-20

The first release: sign in, choose repositories, and watch workflow status
update live.

**This is a read-only dashboard.** Inspecting runs, reading logs, re-running and
dispatching workflows arrive in `0.2.0`. A live sign-in against GitHub has not
been performed — see Known issues — so treat this as a build milestone rather
than something to install and rely on.

### Added

**Dashboard (M6)**

- **Repository grid:** a card per watched repository showing the worst status of
  its recent runs, the latest run's workflow, branch, short SHA, age and
  duration, plus a sparkline of the last ten runs coloured by outcome. (`M6-02`,
  `M6-03`)
- **Live updates:** `run://updated` carries a whole recomputed card, so the
  cache is patched in place. A build finishing for one repository does not
  refetch the other 249. (`M6-07`)
- **Filtering:** search by name and filter to failing or running, applied in the
  webview so typing is instant. (`M6-05`)
- **Repository picker:** browse what the signed-in account can see and start
  watching individual repositories, with an immediate first poll on tracking.
  (`M6-01`)
- **Rate-limit meter:** remaining hourly quota and poller state in the title bar,
  read from GitHub's own response headers rather than a local estimate. (`M6-06`)
- **Generated bindings:** `Repo`, `RepoCard`, `WorkflowRun`, `AvailableRepo`,
  `PollerStatus` and `RateLimitSnapshot` are exported from Rust with `ts-rs`;
  the UI imports them rather than redeclaring them. (`M6-01`)
- **Dev-only render bench** at `#/bench`: 250 synthetic repositories, a React
  `Profiler`, and p50/p95/max commit timings. Compiled out of production builds.
  (`M6-08`)

**Poller (M5)**

- **Scheduler:** one loop that wakes every 30 seconds, picks the repositories
  that are due, and polls them in priority order — manual refresh first, then
  repositories with a run in flight, then alphabetically. (`M5-01`)
- **Budget-aware interval:** `clamp(ceil(repos × 3600 / ceiling), 60s, 15min)`
  keeps the sweep's plan inside the hourly ceiling. (`M5-02`)
- **Manual refresh:** `repos_refresh` queues a repository ahead of the schedule;
  repeated requests while one is pending collapse into a single poll. (`M5-03`)
- **Adaptive intervals:** a repository with a run in flight polls at the floor
  interval; an idle one drifts to the budget-derived interval. (`M5-04`)
- **Diff-only events:** `run://updated` carries only runs whose `status`,
  `conclusion` or `run_attempt` changed, so a quiet poll produces no traffic to
  the UI at all. (`M5-05`)
- **Status events:** `poller://status` reports the monitored count, target
  interval, remaining local budget and the last error. (`M5-07`)
- **Graceful stops:** a rate limit, a revoked token or a signed-out session ends
  the sweep instead of retrying against every remaining repository. (`M5-03`)

**GitHub client (M4)**

- **Typed REST surface:** repositories, a repository, runs, a run, jobs,
  workflows, dispatch, re-run, re-run-failed, cancel, deployments, deployment
  statuses, open pull requests and `/rate_limit`. (`M4-06`)
- **Conditional requests:** an LRU(512) `ETag` cache sends `If-None-Match`, and
  a `304` is served from the cache with its budget token refunded — GitHub does
  not charge for a `304`, so neither do we. (`M4-02`)
- **Local request budget:** a token bucket at 70% of the hourly ceiling
  (3,500/hour, burst 30) so polling cannot starve the reserve. Waits longer
  than 30 seconds surface as `rate_limited` instead of blocking. (`M4-03`)
- **Rate-limit handling:** primary exhaustion pauses until GitHub's reset time;
  a secondary limit (`429` or `403` + `Retry-After`) pauses the _whole_ client,
  not just the request that hit it. Snapshots are pushed to the UI on
  `ratelimit://updated`. (`M4-04`)
- **Retry policy:** only `5xx` and transport failures, at most four attempts,
  exponential backoff with full jitter. A `4xx` is never retried. (`M4-05`)
- **Log download:** follows the pre-signed CDN redirect by hand and re-issues
  the request **without** the `Authorization` header, streaming the body against
  a 5 MB cap. (`M4-07`)
- **Input validation:** repository names and git refs are rejected before a URL
  is built, so a `..` or a stray `/` cannot address a different endpoint.
- **Generated types:** `RateLimitSnapshot` is exported to
  `src/lib/bindings/RateLimitSnapshot.ts` for the rate-limit meter.

**Authentication (M2)**

- **Sign in with GitHub** via the OAuth 2.0 device flow: the app requests a
  device code, opens the verification page in the default browser, and shows
  the user code with a live countdown and a copy button. No client secret ships
  and no personal access token is ever requested. (`M2-02`, `M2-04`)
- **One flow, both app types.** The token handling branches on what GitHub
  actually returns, so a GitHub App (expiring tokens plus rotating refresh
  tokens) and an OAuth App (non-expiring token, no refresh) both work with no
  code fork. (`M2-12`)
- **Token custody:** access and refresh tokens live in the OS keychain behind a
  `TokenStore` trait, held as `SecretString` in memory and never serialised to
  the frontend, the database or a log. (`M2-05`)
- **Crash-safe rotation:** the refresh token is written before the access token,
  because GitHub invalidates the old refresh token the moment it issues a new
  one — the reverse order would strand a user mid-refresh. (`M2-05`)
- **Single-flight refresh:** concurrent callers queue behind one in-flight
  refresh and re-check after acquiring the gate, so twenty simultaneous requests
  produce one network call. (`M2-06`)
- **Session validation:** `GET /user` on startup; a `401` clears the keychain
  and returns to the sign-in screen instead of looping on a dead token.
  (`M2-07`)
- **Keychain failure handling:** when the OS keychain is unavailable (a Linux
  session with no Secret Service, typically) GitPulse degrades to session-only
  in-memory storage rather than writing secrets to disk. (`M2-08`)
- **Auth UI:** a presentational `AuthPanel` covering every phase — signing out,
  requesting a code, awaiting approval, polling, denied, expired and failed —
  plus a `DeviceCodeCard` with countdown, copy and reopen-browser actions.
  (`M2-10`)
- **Generated types:** `AuthState` and `AuthSession` are exported from Rust to
  `src/lib/bindings/` with `ts-rs` and imported by the UI, so the TypeScript
  union cannot drift from the Rust enum.

**Persistence (M3)**

- **Local cache:** normalized `SQLite` schema for repositories, workflow runs,
  jobs, deployments, pull requests and webhook deliveries, with indexes on the
  dashboard's hot paths and `ON DELETE CASCADE` from a repository to everything
  it owns. (`M3-01`, `M3-02`)
- **Migrations:** forward-only `.sql` versions embedded at compile time and
  recorded in a `schema_migrations` ledger, applied automatically and
  idempotently on every launch. (`M3-03b`)
- **DAOs** for every table, all writes expressed as idempotent
  `ON CONFLICT DO UPDATE` upserts keyed on the GitHub numeric id. (`M3-04`)
- **Change detection:** `diff_runs()` fingerprints `status`, `conclusion` and
  `run_attempt` and writes only the runs that actually moved, so an unchanged
  poll produces no writes and no UI events. (`M3-05`)
- **Retention:** runs older than 90 days and deliveries older than 30 days are
  pruned on startup, with `VACUUM` throttled to once every 30 days because it
  rewrites the whole file. (`M3-06`)
- **Delivery ledger:** `X-GitHub-Delivery` ids are recorded so a replayed
  webhook is rejected rather than reprocessed. (`M3-02`)
- **Pull-request sweeping:** open pull requests not reported by the latest sync
  are removed, so a PR merged upstream stops showing as open locally. (`M3-04`)

**Design system (M1)**

- **Primitives:** `Button` (4 variants × 2 sizes, loading and disabled states),
  `Badge`, `Card` / `CardHeader` / `CardBody`, `Spinner`, `Skeleton`, `Tooltip`,
  and a toast region with a capped queue. (`M1-02`)
- **Status vocabulary:** `mapRunStatus()` maps every GitHub `status`/`conclusion`
  pair to a label, tone and pulse behaviour, plus `worstStatus()` to collapse a
  repository's runs into a single badge. `StatusBadge` and `StatusPulse` are the
  only components that render status, so the dashboard, tray and notifications
  cannot drift apart. (`M1-05`, `M1-06`)
- **App shell:** title bar, routed content area, empty state and error boundary.
  (`M1-03`)
- **Routing:** dependency-free hash router with a dev-only component gallery at
  `#/kitchen-sink` that renders every primitive in every state. (`M1-07`)
- **Motion policy:** `useMotionAllowed()` gates every looping animation on both
  `prefers-reduced-motion` and window visibility, so a hidden window does no
  animation work. (`M1-04`)
- **Dark-first palette** with status colours and radii published as Tailwind
  theme tokens. (`M1-01`)

**Foundation (M0)**

- **Project scaffold:** Tauri 2 desktop shell with React 19, TypeScript 6 and
  Tailwind CSS 4, plus a native window that starts hidden and shows on ready.
  (`M0-02`, `M0-03`, `M0-04`)
- **Typed IPC boundary:** `src/lib/ipc.ts` + `src/lib/errors.ts` normalise every
  backend failure into a `PulseError` with a stable `code`. (`M0-07`)
- **Backend error contract:** `AppError` serialises to `{ code, message,
retryable }` and redacts secrets on the way out. (`M0-07`)
- **Logging:** daily-rotating file log in the platform log directory, console
  output in debug builds, `RUST_LOG` override. (`M0-08`)
- **Secret redaction:** classic and fine-grained GitHub tokens, bearer values,
  OAuth query parameters and signature headers are scrubbed before a log line
  or error payload leaves the process. (`M0-08`)
- **System commands:** `system_info` and `system_open_url`, the latter
  allowlisted to `https://*.github.com`. (`M0-07`)
- **CI:** frontend job (typecheck, lint, tests with coverage, build, 300 KB
  gzipped budget) and a three-OS backend matrix (fmt, clippy, tests). (`M0-09`)
- **Docs:** `ARCHITECTURE.md` (decision log, threat model, module map) and
  `README.md` (setup, scripts, troubleshooting). (`M0-10`)

### Changed

- **Dashboard rendering is always virtualised.** The grid previously switched to
  a plain CSS grid below 120 cards; crossing that boundary cost **272 ms** in the
  profiler because the whole list is torn down and rebuilt in a different mode.
  One rendering path removes the cliff. (`M6-02`)
- **`RepoCard` carries its recent runs** rather than only the latest, so the
  sparkline and (in `0.2.0`) the run list need no second fetch. (`M6-03`)
- **Rate limiting** is a hand-rolled token bucket rather than `governor`, which
  models a rate but not the "GitHub said stop for 120 seconds" pause that this
  client needs. (`M4-03`)
- **Persistence architecture:** the planned 4-reader/1-writer `deadpool-sqlite`
  pool was replaced by a single `Mutex<Connection>`. `deadpool-sqlite 0.13` has
  no connection-init hook, which makes the per-connection `PRAGMA
foreign_keys = ON` impossible to set reliably — and without it every
  `ON DELETE CASCADE` in the schema is silently inert. Reasoning in
  `ARCHITECTURE.md` ADR-002. (`M3-03`)
- **Migration tooling:** `rusqlite_migration` was dropped in favour of ~40 lines
  of hand-rolled, append-only migrations, because it cannot coexist with another
  `rusqlite` version in the same dependency graph (`libsqlite3-sys` may only be
  linked once). (`M3-03b`)
- **Rust MSRV** raised from 1.77 to 1.85. Cargo's MSRV-aware resolver had been
  silently selecting a five-year-old `deadpool-sqlite` to satisfy the lower
  bound.
- **Colour tokens** adjusted to meet WCAG AA as measured, rather than by eye:
  `--color-ink-muted` `#6B7480` → `#77808C` (4.12:1 → 4.89:1) and `--color-bad`
  `#EF4444` → `#F05252` (4.48:1 → 4.80:1 on its own badge tint). (`M1-08`)
- **Test coverage scope** narrowed to logic-bearing modules (`lib/`, `stores/`,
  `components/status`), matching the roadmap gate. Coverage is 100% lines and
  branches on that scope. (`M1-08`)

### Fixed

- **Deployment column mismatch:** the first schema declared the deployments
  column as `ref` while the DAO wrote `git_ref`, which failed at runtime rather
  than at compile time. Since nothing has shipped, migration `0001_init` was
  corrected in place instead of adding a corrective migration. Caught by the
  idempotency test. (`M3-01`)

### Security

- CSP without `unsafe-eval`, no wildcard origins, `script-src 'self'`.
- Capability set limited to `core:default` and `opener:allow-open-url`; no
  `shell`, `fs` or `http` permissions granted.
- `#![forbid(unsafe_code)]` on both crate roots.
- Log directory is created with the platform default ACLs; no telemetry.
- `PRAGMA foreign_keys = ON` is applied to every connection, so cascade deletes
  cannot silently leave orphaned rows behind. (`M3-03`)
- GitHub tokens are held in the OS keychain as `SecretString` and never cross
  the IPC boundary; the webview receives only the login name and expiry.
  (`M2-05`)
- Redirects are not followed automatically, so an `Authorization` header can
  never be replayed to a third-party host such as the log CDN. (`M2-02`,
  `M4-07`)
- The repository picker re-fetches a repository from GitHub before storing it,
  so a name supplied by the webview cannot become a row that misrepresents what
  it is. (`M6-01`)
- Exactly one command returns a secret — `webhook_signing_secret` — because the
  user has to paste it into GitHub's form. No event carries one. (`M8-09`)
- Every webhook transport verifies the same HMAC over the raw body; a relay that
  does not forward headers produces frames GitPulse refuses rather than trusts.
  (`M8-07`)
- `npm audit` reports zero vulnerabilities; `cargo audit` is wired into CI.
  (`M11-06`, `M11-07`)

### Known issues

- `npm ci` requires the `allowScripts` entry for `esbuild@0.28.2`; upgrading
  esbuild without bumping that pin breaks the Vite build.
- `rusqlite` is pinned to `0.38` to match the graph's single `libsqlite3-sys`
  link. Bumping it requires bumping every other crate that links SQLite.
- The macOS and Linux CI legs have not run yet.
- No automated keyboard-only sweep of the primitives yet (deferred to M11-04).
- **No real sign-in has been performed.** The device flow is covered end to end
  against a mock GitHub, but completing it needs a registered client id, so the
  final hop (GitHub's device page, a real token, a real keychain write) is
  untested.
- **No live poll has run against GitHub,** for the same reason. The 24-hour
  soak across 250 repositories has not been performed; only the underlying
  arithmetic is tested.
- **Read-only.** Re-running, cancelling and dispatching workflows, and reading
  logs, are not implemented yet. The card's actions are refresh, copy run URL,
  mute and open on GitHub.
- Not implemented from the dashboard plan: a right-click context menu, a
  per-card error state with retry, a density toggle and the `Mine` filter.

---

<!--
ENTRY TEMPLATE — copy this block into [Unreleased] and fill it in.
Delete any heading that has no entries. Keep entries user-facing.

### Added
- **Area:** what a user can now do. (`M4-03`)

### Changed
- **Area:** what behaves differently now.

### Fixed
- **Area:** the symptom that no longer happens.

### Removed
- **Area:** what is gone and what replaces it.

### Security
- **Area:** the exposure that is closed. (CVE-style wording where applicable.)
-->

---

## Release history

| Version | Date       | Theme               | Milestones |
| ------- | ---------- | ------------------- | ---------- |
| `0.1.0` | 2026-11-20 | Read-only dashboard | M0–M6      |
| `0.2.0` | 2026-11-20 | Actions & insight   | M7         |
| `0.3.0` | 2026-11-20 | Live & native       | M8–M9      |
| `0.4.0` | 2026-11-20 | Polish & hardening  | M10–M11    |
| `0.5.0` | 2026-11-21 | Buildable release   | M12        |
| `1.0.0` | planned    | Release-ready       | M12        |

---

## How to maintain this file

1. **During work:** add entries to `[Unreleased]` in the same PR that changes behaviour.
2. **On release:** rename `[Unreleased]` to the version and date, then open a fresh empty
   `[Unreleased]` section above it.
3. **Tie it back:** reference the roadmap task ID in parentheses so the roadmap checkbox and
   the changelog entry can be reconciled in one pass.
4. **Never** log internal refactors with no user-visible effect under `Added`/`Changed`;
   those belong in the commit history.
5. **Never** let a released section change after publication. Corrections go in a new patch
   release.

### Semver policy for a desktop app

| Bump      | When                                                                                            |
| --------- | ----------------------------------------------------------------------------------------------- |
| **Major** | Local DB schema breaks without an automatic migration, or the update path requires user action. |
| **Minor** | New user-facing capability (new event types, new transports, new panels).                       |
| **Patch** | Fixes, perf work, dependency security bumps, copy changes.                                      |

---

[Unreleased]: https://github.com/n4od/GitPulse/compare/v0.5.0...HEAD
