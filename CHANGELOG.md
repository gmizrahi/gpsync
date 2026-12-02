# Changelog

All notable changes to gpsync are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.2]

A maintenance release that updates dependencies. Nothing changes in how
gpsync runs.

### Changed

- **Dependencies:** `modernc.org/sqlite` 1.62.0, `golang.org/x/crypto`
  0.59.0, `golang.org/x/image` 0.48.0, `golang.org/x/oauth2` 0.38.0,
  `golang.org/x/sys` 0.50.0, `github.com/spf13/pflag` 1.1.0 and
  `gopkg.in/ini.v1` 1.68.0. `--help` looks as before: the new `pflag` would
  have shown every switch as `--all[=true|false]`. (#97)
- **The build pipelines use newer actions:** `actions/setup-go` 7.1.0 and
  `github/codeql-action` 4.39.5. (#99, #103)

## [0.8.1]

Release files now carry build provenance you can check, and the database
driver is updated. Nothing else changes in how gpsync runs.

### Added

- **Release files carry build provenance.** Each file on a release (the
  archives, the Windows installer and `checksums.txt`) now has a signed
  attestation that it was built by this repository's release workflow, which
  you can check with `gh attestation verify FILE --repo gmizrahi/gpsync`.
  `checksums.txt` is unchanged. See the README. (#91, #94)

### Changed

- **The release and test pipelines pin what they run.** Every GitHub action
  is referenced by an exact commit, and the vulnerability scanner by an exact
  version, so neither can change under a release unnoticed. (#89, #90, #93,
  #92)
- **Dependencies:** `modernc.org/sqlite` 1.61.1, a patch release that fixes
  a slowdown in 1.61.0 for statements reused with a lookup in a join. (#88)

## [0.8.0]

The media API now gives each item's file paths, so a program can apply its
own rules about where a photo lives.

### Added

- **The media API lists each item's file paths:** `first_path`, where
  gpsync first saw the content, and `paths`, every path that holds it now.
  A program can then apply its own rules about folders and names, such as
  leaving out a messaging app's received media. The paths are exactly as
  stored and, like everything else under `/api/v1`, only reach a caller
  with a valid token. (#85, #86)

## [0.7.1]

A fix for the Status page, whose Recent activity and Uploading lists kept
growing on every refresh.

### Fixed

- **Recent activity and Uploading no longer grow on every refresh.** On a
  large enough window with more recent events than fit, the Status page
  added rows on each poll until the list alone was a screen tall and the
  page scrolled. The lists now fill what's left of the window and stay
  there; on a window too short for that they keep a few rows and the page
  scrolls. (#82, #83)

## [0.7.0]

Statistics now shows how the local API is used: requests by program, what
was served, and refused requests. The dashboard's light and dark themes
are now defined in one place.

### Added

- **API usage on Statistics.** Once an API token exists, a card near the
  bottom of Statistics shows the API's requests by token, what was served
  (list pages, thumbnails from the cache or made for the request,
  originals) with sizes, refusals by reason, and how full the thumbnail
  cache is, over 7, 30 or 90 days. `gpsync stats --api` prints the same. It
  counts what kind of thing was served, never which files, and keeps 90
  days. (#76, #79)

### Changed

- **The dashboard's colours are defined once per theme token**, with CSS
  `light-dark()`, instead of in up to four places. It looks the same in
  every theme. Native controls and scrollbars now follow the chosen theme
  too. It needs a browser from mid-2024 or later (Chrome/Edge 123, Firefox
  120, Safari 17.5); the tray's own window keeps itself current. (#77, #80)
- **Dependencies:** `golang.org/x/image` 0.47.0 and `modernc.org/sqlite`
  1.61.0 (SQLite 3.54.1). (#78)

## [0.6.0]

The media API now says where and when a photo was taken: its GPS position,
its dimensions, the camera's own time zone, and where its date came from.
Files in year-and-month folders such as `2024_05 Trip` are now dated to
that month instead of January 1st.

The first scan after upgrading takes longer than usual: it reads these
details, once, for files gpsync already knew. Then run `gpsync fix-dates`
once to correct files that were dated January 1st by a year-and-month
folder.

### Added

- **The media API reports where and when, more precisely.** Items now carry
  the photo's GPS position, its dimensions, the time-zone offset the camera
  recorded, and where `captured_at` came from (EXIF, the path or the file's
  date). When the camera recorded an offset, `captured_at` is that instant,
  in that zone, instead of the EXIF time read as this PC's. Each field
  appears only when the file records it. Files already scanned get these on
  the next scan, which reads each one's EXIF once; that first scan takes
  longer than usual. (#68, #72)

### Fixed

- **Year-and-month folders date their files to that month.** A file with no
  EXIF date in a folder such as `2024_05 Trip`, `2024-05` or `202405` was
  dated January 1st of that year; it's now the 1st of the month.
  `gpsync fix-dates` corrects files already dated that way. (#73, #74)

## [0.5.0]

A local HTTP API, so another program on this PC can show the photos gpsync
knows: list them by capture time, and fetch a thumbnail or the original of
each. It answers only on this machine, and only with a token you create.

### Added

- **An HTTP API for programs on this machine, with API tokens.** A script or
  a companion app can call gpsync under `/api/v1/` with a bearer token,
  created with `gpsync token create` or from Settings. A token is shown
  once, and only its hash is stored. The API answers on loopback only and
  requires a token even when dashboard login is off. A dashboard login
  doesn't open the API, and a token doesn't open the dashboard. A program
  can rotate its own token before it expires, so it never needs a new one
  pasted in. `gpsync tray-quit` now uses the API too, with a token it mints
  for itself, so it still needs no password. See [docs/api.md](docs/api.md).
  (#67, #69)
- **A read-only media API.** A program on this machine can list the photos
  and videos gpsync knows by capture time, and fetch a thumbnail or the
  original of each, to show them in its own pages. Thumbnails are made from
  the local files only when asked for, and cached in a folder you can choose
  (`thumbnail_dir`), even inside your library, which scans then skip. A file
  that changed since it was scanned isn't served until the next scan. See
  [docs/api.md](docs/api.md). (#66, #70)

## [0.4.1]

Two security fixes. If you restore backups on Windows, the first one
matters: a restore left the files it wrote -- your Google credentials among
them -- with the folder's inherited permissions instead of owner-only ones.
In the default folder under your user profile that means administrator
accounts could read them; in a folder with looser permissions, other
accounts too.

### Fixed

- **Secrets are owner-only on every write, on every OS.** gpsync wrote
  `token.json`, `client_secret.json`, the dashboard's TLS key, restored files
  and the pre-restore safety copy in five different ways, and three leaked:
  on Linux and macOS a leftover staging file, or an existing
  `client_secret.json`, could pass its looser permissions to the secret; on
  Windows a restore left every file it wrote -- credentials included --
  readable through the folder's inherited permissions. All of them now go
  through one helper that creates the file owner-only before writing a byte.
  (#60, #64)
- **The dashboard's self-signed certificate no longer claims a key usage its
  key cannot have.** It is an ECDSA key, but the certificate also declared
  *KeyEncipherment*, which only RSA keys can do. Browsers ignore the stray
  bit; stricter TLS clients and certificate linters reject it. A certificate
  you already trust keeps working -- the fix applies the next time gpsync
  regenerates one. (#61, #63)

### Changed

- **The source pins Go 1.27.3** instead of 1.26.6, which has three
  standard-library vulnerabilities reachable from gpsync. Released binaries
  were already built with 1.27.3; this covers building from source. (#62)

## [0.4.0]

The dashboard now answers *when* and *which*: Browse shows when each file
reached its state, and every Statistics chart opens the exact files it counts.
Also a security fix -- another website could embed the dashboard -- and a
cleanup of every button in it.

Opening the ledger the first time adds one column and two triggers to it, in
milliseconds. An older gpsync can still open a ledger this version has used.

### Added

- **Browse shows when, and sorts by it.** A new column, headed by what it
  means on each tab: **Uploaded**, **Queued**, **Last failed**, **Failed**,
  **Ignored** or **Flagged**. Files recorded with *Mark as already synced*
  show the time they were marked, tagged *marked synced*, so they never read
  as uploads. Rows from before this release show "—" on every tab except
  Uploaded, which has always recorded its time. `gpsync whatis` prints the
  same moment as *Status since*. (#52, #55)
- **Click a Statistics chart to see the files behind it.** Every bar of
  *Uploaded over time* and *By capture year*, both segments of each
  *By media type* bar, and every row of the extension tables now open Browse
  showing exactly the files that element counts -- the same total, every
  time: a bar reading 931 opens 931 files. The list says what it is showing
  ("Captured in 2022 · 931 files") with a link to clear it, and keeps the
  filter while you switch tabs, sort, page, search or act on a row. Browse
  gains an **All** tab, with a Status column, for charts that count files of
  every status. On a phone, a tap still shows a bar's figures first, now
  with a *View files* link. (#53, #56)

### Fixed

- **Another website can no longer embed the dashboard.** It sent nothing
  forbidding it, so a page you visited could load it in an invisible frame and
  line a decoy button up over a real one -- Forget, Restore, Sync this folder
  now (clickjacking). The cross-site check didn't stop it, since a click
  inside the frame is a click on the dashboard's own page, and with login off
  -- the default -- there was no cookie to withhold. Every response now
  forbids framing. (#57, #58)
- **Dashboard buttons are consistent, and Browse is readable again.** Each
  Browse row's Re-check and Forget were two full-size buttons stacked on top
  of each other, doubling every row's height: the cell's layout class had
  never been given a style. They are now compact and side by side. Browse's
  two identical folder dropdowns -- one per folder action, ending at
  different points -- are one dropdown shared by both actions. Duplicates and
  Originals no longer mix two button sizes in one row, the Sign in file
  picker matches the theme, and four links that wrapped a button (invalid
  HTML, two tab stops each) are plain links. (#51, #54)

### Changed

- **modernc.org/sqlite 1.60.1**, the ledger's storage engine, with its
  matching libc. Checked against a copy of a real 79k-row ledger before
  merging: integrity check clean, every row readable. (#49)

## [0.3.3]

Two bug fixes, both about files the scan got wrong.

### Fixed

- **A file still being copied is no longer recorded, or uploaded, half
  written.** The scan took a file's size from one pass and hashed its bytes in
  another, so a file still arriving -- from a phone over MTP, or a network
  drive -- could be recorded as a state that never existed on disk and uploaded
  incomplete. The watcher's debounce didn't prevent it: an MTP copy routinely
  pauses longer than the debounce in mid-transfer. The scan now re-checks the
  file after hashing and records nothing if it changed; the next scan picks it
  up once the copy is done. (#30, #31)
- **A folder moved into a source folder is now scanned.** It was watched for
  future changes, but the files already inside it were never scanned. Moving a
  folder on the same drive is a rename, and a rename produces no event for the
  files inside, so they stayed invisible until some unrelated full scan
  happened to run. A folder *copied* in was unaffected. (#34, #35)

### Changed

- `modernc.org/sqlite` 1.58.0 → 1.59.0. (#29)

## [0.3.2]

A bug fix: backups to a cloud-sync drive failed outright.

### Fixed

- **Backups to a cloud-sync drive work again.** Backing up to `G:\My Drive`
  failed outright with "The parameter is incorrect" and wrote nothing: Google
  Drive's virtual drive has no ACLs, so the call that locks the archive to
  your account returns `ERROR_INVALID_PARAMETER` there, and that was treated
  as fatal. A destination that has no per-user permissions at all -- a
  cloud-sync folder, a FAT stick -- now gets the backup anyway, and both the
  CLI and the dashboard say that this archive could not be locked down, since
  it contains your OAuth credentials. A filesystem that *has* permissions and
  refuses is still a hard failure. (#24)

## [0.3.1]

A bug fix: a photo edited in place could be uploaded twice, with the ledger
then claiming the original had been uploaded when it never was.

### Fixed

- **An edited file no longer leaves a ledger row that uploads the wrong
  bytes.** Editing a photo in place -- a crop, a rotate, an exposure fix --
  changes its hash but keeps its path, which left the old hash's row still
  naming that path. The uploader only checks that the path exists, so that row
  would send the *edited* content under the *original* hash: the photo uploaded
  twice, and the record of the original marked uploaded when it never was.
  Every "is it still there" check was path-based, and the path was still there.
  (#22)
  - **Re-check now compares content, not existence.** A row whose path holds
    different content is reported as replaced and flagged missing, instead of
    "back on disk".
  - **`gpsync doctor` gained an invariant for it.** Queued rows pointing at a
    path that now holds different content are reported and, under `--fix`,
    forgotten -- which is what stops the wrong-bytes upload. Already-uploaded
    rows are left alone: that content really was sent, and the row is history
    worth keeping.

## [0.3.0]

Everything that needed a terminal can now be done from the dashboard, and
signing in no longer needs one at all.

### Added

- **Sign in from the dashboard.** A new page imports an existing rclone Google
  Photos remote, accepts a `client_secret.json` upload, or runs Google's
  consent flow — so installing the tray and never opening a shell is now a
  complete path. Previously the Account card could only report that you were
  not signed in. (#15, #16, closes #14)
- **Sync one folder on demand**, from Browse. Queued behind whatever the watch
  engine is already doing, and the confirmation says so. (#19)
- **Re-check and Forget, per file**, on every Browse row. Re-check reports
  whether a file is still on disk; Forget drops the ledger entry and leaves the
  file alone. (#19)
- **Fix drifted capture dates** from Statistics, where the wrong years are
  visible. The button reports how many it would correct before you press it.
  (#19)
- **Move queued originals-folder files into review** from the Originals page,
  instead of `gpsync clean-originals`. (#19)
- **Mark a folder as already synced** from the dashboard, behind a typed
  confirmation — it tells gpsync never to upload those files, so it is gated
  like a restore. (#19)
- **`gpsync stats`** — the Statistics view as a CLI command, for Linux and
  macOS where there is no tray. (#19, closes #18)

### Fixed

- **Releases no longer publish a partial asset set.** Cutting v0.2.0 failed
  twice, each time leaving a different subset of files attached while reporting
  every upload as successful. Assets are now published with `gh` and the run
  fails unless every one is present, non-empty and uploaded. (#17, closes #13)
- Published `checksums.txt` listed a file that was never a release asset: the
  checksum step globbed `gpsync-*` inside the build directory, which also holds
  the raw tray binary the Windows zip is built from. (#17)

### Security

- Folder and redirect inputs on the new dashboard actions are no longer
  accepted as free-form values. Redirect targets are built server-side from a
  fixed list, and a submitted folder selects one of the configured source
  folders rather than supplying a path — so nothing from a request reaches the
  scanner, the watch loop, or a `Location` header. Found by CodeQL. (#19)
- Google's consent flow can only be started from the machine running gpsync.
  Its callback redirects to `127.0.0.1` there, so a request from another device
  is refused with that explanation rather than started and left to fail
  silently. (#16)
- An uploaded `client_secret.json` is size-capped, stored owner-only, and a Web
  OAuth client is refused by name — it cannot use the loopback redirect. The
  refusal never echoes the secret the file contained. (#16)

## [0.2.0]

### Added

- **HTTPS for the dashboard**, off by default. `dashboard_tls_mode` is `off`,
  `self-signed` or `files`; `dashboard_https_port` is the TLS listener's port.
  HTTPS runs *alongside* HTTP rather than replacing it, so the tray keeps
  opening the dashboard locally over loopback with no certificate to trust.
- `self-signed` generates a certificate once into `~/.gpsync`, reuses it on
  every later start, and logs its SHA-256 fingerprint so the one-time browser
  warning can be checked before it is trusted. `files` serves a certificate you
  supply and never writes to it.

### Fixed

- **The watcher debounced the wrong folder on Windows.** A directory event was
  only filtered on create, so Windows' extra write on a parent directory fell
  through and debounced that directory's *parent* — for a top-level folder,
  the entire source root. Syncing could stall well beyond the debounce window.
- **Capture dates were lost when "space saver" was on.** Downscaling re-encoded
  the image and dropped its EXIF, so those uploads showed the upload date in
  Google Photos instead of the date taken. The original EXIF is now carried
  across, with orientation normalised so rotation is not applied twice.
- **TIFF files are always uploaded as the original** rather than downscaled,
  which also avoids a decoder panic in the image library.
- The Settings page now exposes the TLS fields it had already been parsing.
  Without inputs for them, an absent field read as empty, so saving Settings
  for any unrelated reason would have switched HTTPS back off.

### Security

- `client_secret.json`, `token.json` and backup archives are now readable only
  by the owner on Windows, set through an explicit ACL. Windows has no POSIX
  mode bits, so the 0600 these files already used on Linux and macOS had no
  effect there.

## [0.1.0] — first public release

gpsync syncs local photo and video folders to Google Photos and keeps a
durable ledger of what has been sent, so an interrupted run resumes instead
of starting over and a file is never uploaded twice.

### Added

**Syncing**

- Content-hash (SHA-256) deduplication: a file is uploaded once however often
  it is renamed, moved or copied, because identity is the content and not the
  path.
- `gpsync sync`, `gpsync scan` and `gpsync upload` for one-shot work, folder by
  folder, with `--media-type photos|videos|all` and glob arguments.
- `gpsync watch` for continuous syncing, reacting to filesystem events with a
  per-folder debounce and a periodic heartbeat that re-checks the backlog.
- Scanning and uploading run concurrently, so pending files start uploading
  without waiting for a full library walk to finish.
- `--smallest-first` and `--smallest-first-global` upload ordering.
- Optional local "space saver" downscaling before upload.

**Staying inside Google's limits**

- A run-wide circuit breaker that pauses the whole pipeline when Google
  throttles, on an escalating schedule up to one hour, and resumes on its own.
- Adaptive concurrency that cold-starts at one and backs off on real 429s
  rather than assuming a safe rate.
- Daily quota tracking against Google's midnight-Pacific reset.
- `gpsync throttle-log`, `--analyze` and `--csv` to see what throttling
  actually cost and how long recovery really took.

**Knowing what happened**

- A local SQLite ledger recording every file's status, failure reason,
  capture date, recorded remote quality and verification result.
- `gpsync info`, `gpsync pending`, `gpsync log`, `gpsync extensions` and
  `gpsync whatis` for reading it.
- `gpsync doctor` checks every ledger invariant this project has had a real
  bug against, with `--fix` for the unambiguous subset.
- Deleted and moved files are tracked: a moved file is repointed, a deleted one
  is confirmed missing only after a full pass proves it is gone.
- `gpsync recheck` reports missing files and permanent failures, with
  `--revalidate`, `--missing`, `--unsupported`, `--retry` and `--all` to act.

**Reviewing and correcting**

- `gpsync duplicates resolve` moves redundant copies to a trash folder, never
  deletes them.
- `gpsync precheck` sets aside files already synced before importing a folder.
- An "originals" folder review workflow, so pre-edit backup copies are never
  auto-queued.
- `gpsync fix-dates` backfills capture dates from path when EXIF is absent and
  the filesystem timestamp has drifted.
- `gpsync mark-synced` records files uploaded by other tools, with `--quality`
  and `--unmark`.
- `gpsync reupload` re-sends files recorded as storage-saver quality so Google
  merges the original in place.

**Interfaces**

- A Windows tray application with a web dashboard: live progress, statistics,
  file browsing, duplicate and originals review, backup and settings.
- `gpsync dashboard` serves the same web dashboard from the CLI on any platform.
- The dashboard is laid out for phones as well as desktop.

**Its own data**

- `gpsync backup` and `gpsync restore` snapshot and restore the ledger, settings
  and credentials.

### Security

- The dashboard binds to loopback unless authentication is enabled; a public
  bind without authentication is refused and pulled back to loopback.
- Session-cookie login with bcrypt password hashing, rate limiting and lockout
  on repeated failures.
- CSRF origin checking on every mutating endpoint.
- OAuth credentials are stored only in `~/.gpsync` at mode 0600, never in
  `config.toml`, and are never logged or printed.
- Archive extraction on restore is guarded against path traversal and
  decompression bombs.
- Continuous integration runs `go vet`, `golangci-lint`, `govulncheck` and
  CodeQL, with Dependabot enabled.

### Known limitations

These come from the Google Photos API itself, not from gpsync. See
[docs/limitations.md](docs/limitations.md).

- gpsync cannot delete anything from your Google Photos library; the API is
  append-only for third-party tools.
- gpsync cannot read back photos it did not upload.
- Album support was removed: the API rejected the very media item IDs it had
  just issued.
- Each user must create their own Google API credentials. See
  [docs/setup.md](docs/setup.md).

[Unreleased]: https://github.com/gmizrahi/gpsync/compare/v0.8.2...HEAD
[0.8.2]: https://github.com/gmizrahi/gpsync/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/gmizrahi/gpsync/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/gmizrahi/gpsync/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/gmizrahi/gpsync/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/gmizrahi/gpsync/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/gmizrahi/gpsync/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/gmizrahi/gpsync/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/gmizrahi/gpsync/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/gmizrahi/gpsync/compare/v0.3.3...v0.4.0
[0.3.3]: https://github.com/gmizrahi/gpsync/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/gmizrahi/gpsync/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/gmizrahi/gpsync/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/gmizrahi/gpsync/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/gmizrahi/gpsync/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/gmizrahi/gpsync/releases/tag/v0.1.0
