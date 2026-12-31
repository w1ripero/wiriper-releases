<div align="center">

# W I R I P E R

### Your PC. Now a console.

**Official releases and signed update feed for the WIRIPER ecosystem**

[Website](https://w1ripero.github.io/wiriper-site/) ·
[Latest Download Engine release](https://github.com/w1ripero/wiriper-releases/releases/tag/download-engine-v0.18.0) ·
[Signed update manifest](https://raw.githubusercontent.com/w1ripero/wiriper-releases/main/download-engine-update-manifest.json)

`FAST. INTELLIGENT. RELIABLE.`

</div>

---

## What is WIRIPER?

WIRIPER turns a Windows gaming PC into a console-first experience. Instead of
landing on a desktop full of windows, icons and distractions, you boot into a
full-screen, controller-first environment built around one idea: **your games,
front and center, beautifully presented, one button away.**

It is designed with the discipline of a console interface and the freedom of a
PC. A cinematic Home with your last-played game and Continue Playing rail.
Arcade, Library, Store, Social and Search in a floating glass navigation. A
status capsule, a bottom dock, Liquid Glass surfaces with a bright specular
edge, a nebula backdrop, and typography chosen to feel as calm and premium as
the best consumer electronics setup screens. Nothing is there to fill space.
Everything earns its place.

WIRIPER is not a theme and not a wallpaper. Under the glass there is a real
engine: real library detection, real metadata, real performance tooling, real
optimization with journaling and undo, real benchmarks, real diagnostics, and
now a real, independent download platform with its own background service,
database, browser integration and cryptographically signed updates.

This repository is the **official release home** of that ecosystem: release
artifacts, checksums and the signed update manifests every WIRIPER product
trusts.

---

## WIRIPER Download Engine

### FAST. INTELLIGENT. RELIABLE.

The Download Engine is a complete, independent Windows download platform,
natively integrated with the WIRIPER Launcher and equally at home as a
standalone premium Download Manager. It was built phase by phase through an
18-phase engineering program — architecture, core engine, task management,
smart queues, recovery, intelligent networking, integrity and security,
browser integration, media, batch organization, torrent evaluation, premium
UI, analytics, background service, stress testing, security audit, installer
and updater, and end-to-end validation — with every phase tested, measured
and screenshot-audited before the next one began.

One engine. Two interfaces. One shared source of truth.

- **Standalone Download Manager** — a full premium application with Overview,
  Downloads, Queues, Scheduler, Browser Integration, Media, History,
  Analytics and Settings, in exactly the WIRIPER Launcher design language.
- **Native Launcher Downloads section** — the same live tasks inside WIRIPER,
  plus a compact floating pill on Home that appears only while a download is
  active or a browser proposal is waiting, without moving a single Home
  element.
- **Background service** — the sole owner of execution, queues, scheduling,
  persistence and recovery. Close the Manager, close the Launcher: downloads
  keep going. Reopen either one and everything is exactly where it should be,
  because neither window owns the download — the engine does.

### The core engine

- Segmented Range downloading with per-segment SHA-256 verification and a
  crash-safe journal. Kill the process mid-download, restart, and only the
  missing or corrupted segments are fetched again — verified bytes are never
  downloaded twice.
- Validator discipline: strong ETag and Last-Modified with If-Range, exact
  `206`/`Content-Range` validation, and conservative behavior when a server
  cannot prove the file is unchanged. Resume is earned, never assumed.
- Bounded redirects with loop detection, HTTPS-downgrade blocking, and
  public-to-private redirect (SSRF) protection.
- Up to 32 connections with a measured Auto mode that scales up only when
  scaling actually helps — and scales back down when it does not. Speed is
  measured, not marketed.
- Large files stream with bounded memory. A 1 GiB download grows memory by
  roughly 56 MiB, not by a gigabyte.
- Accurate progress, instantaneous and smoothed speed, and honest ETA.
- Finite timeouts everywhere, system proxy by default, manual and per-task
  proxy support, and no silent direct fallback when a proxy fails.
- Retry with backoff that respects `Retry-After`, per-host circuit breakers,
  and adaptive behavior under `429`/`503` rate limiting. The engine is fast
  and polite at the same time.

### Queues, scheduling and control

- Multiple queues with per-queue concurrency, priority, speed limits,
  destination and retry policy, plus a protected Default queue.
- Deterministic scheduling with aging, so nothing starves forever.
- Real token-bucket bandwidth limiting — global, per-queue and per-task —
  measured against the cap, changeable live mid-download.
- One-time, daily and weekly schedules, timezone-aware, with explicit
  missed-schedule policies.
- Pause that genuinely holds. Resume that genuinely resumes. Cancel,
  restart, retry, bulk operations with partial-failure reporting, and a
  complete nine-state task machine with a transactional event log.

### Recovery and reliability

- Startup recovery scan reconciles the database, the journal and the partial
  file, rehashing segments before trusting them.
- Corrupt, truncated or missing segments are re-fetched alone. Orphan files
  are reported, never silently deleted. A completed task whose file vanished
  is re-queued honestly, never shown as fine.
- Disk-full and network failures surface as typed, understandable errors —
  never as a corrupt file pretending to be finished.
- Stress-tested: a thousand-task library, a flood of IPC calls and browser
  proposals, an unstable server throwing errors and truncations, a hard kill
  during a real download, and an eleven-minute soak with stable memory and
  handles. Bottlenecks found by measurement were fixed by measurement.

### Integrity and security

- SHA-256 and SHA-512 verification in a single streaming pass, checksum-file
  parsing (including published `SHASUMS256.txt` formats), constant-time hash
  comparison, and exact size validation before and after transfer.
- A hash mismatch never finalizes. The partial file is kept, the task fails
  honestly, and the check is recorded. Re-verify any completed download at
  any time to detect later corruption.
- Safe finalize: fsync, atomic no-overwrite rename, and overwrite policies
  that never silently replace your files.
- Hardened filenames and paths: Windows reserved names, alternate data
  streams, traversal, bidi control characters, double extensions, symlink
  escapes and UNC paths are all handled.
- Hardened URLs: HTTPS by default, embedded credentials stripped and never
  stored or logged, length caps, IDN/punycode handling.
- Proxy secrets live in Windows DPAPI, never in the database or logs.
- TLS certificate validation is never disabled. Downloaded and extracted
  files are never auto-executed. A matching hash is reported as exactly
  that — it is never claimed to prove a file harmless.
- Security-audited with fuzzing across IPC, manifests, magnets and native
  messaging: tens of thousands of hostile inputs, zero crashes, findings
  fixed and proven with tests, dependency vulnerabilities patched to a clean
  report.

### Browser integration

- Chrome, Edge and Firefox extensions with a **“Download with WIRIPER”**
  context menu for links, media and pages.
- Optional download interception, **off by default**. The browser download
  is cancelled only after the engine accepts the handoff; if the engine is
  offline, your browser download is left completely untouched.
- Browser proposals arrive **held** and never start until you confirm them in
  the Manager — even after a restart.
- Cookies, passwords, session tokens and authorization headers are never
  read, never sent, and are explicitly rejected by the native host. Page-URL
  sharing is opt-in and off by default. Minimal permissions, each one
  justified; no `<all_urls>`, no host permissions.

### Media module

- Direct media files and user-supplied HLS/DASH manifests for content you are
  authorized to download.
- Quality selection with height and bitrate caps, audio-language preference,
  multi-language subtitle sidecars, and audio-only mode.
- Parallel segment downloading on the same engine and database, with resume
  checkpoints, TS/fMP4 assembly and real stream-copy muxing when ffmpeg is
  available — and honest separate tracks when it is not. Muxing is never
  faked.
- DRM and encrypted streams are rejected with a typed error. No keys are
  fetched, nothing is decrypted, no paywall or platform control is bypassed.
  Live streams require explicit confirmation.

### Batch download and organization

- Preview-then-commit batch import from paste, text and CSV, with
  checksum-file pairing and a line-by-line accepted / duplicate / invalid
  report before anything is registered.
- Numbered-pattern expansion such as `file[001-050].zip`, with confirmation
  thresholds and hard caps.
- Categories with per-category folders and rules by extension, domain,
  filename and content type. Your explicit choice always wins; rules only
  fill blanks. Reorganization happens only when you ask, with a dry run
  first, and active downloads are never silently moved.
- Filename templates, duplicate detection by URL, name+size and SHA-256.
- Opt-in archive extraction, off by default: zip, 7z, rar and tar.gz with
  multipart completeness checks, zip-slip and link-entry rejection,
  compression-bomb guards, and password archives that wait for your password
  and are never brute-forced. The archive is kept by default and nothing
  extracted is ever auto-executed.

### Analytics and diagnostics

- Real transfer metrics, stored locally: today / 7-day / 30-day / all-time
  ranges, speed distribution with median and p95, success rate, failure
  reasons, retries, per-host performance with recommended connection caps,
  category and queue breakdowns, and time-of-day patterns.
- Recommendations only with measured evidence. Not enough data means
  silence, not invented advice.
- One-click diagnostics: database integrity, disk space, engine health,
  proxy, browser host registration, ffmpeg, orphan partial files — PASS /
  WARN / FAIL with real detail.
- Exportable diagnostics bundle, redacted by default: no query tokens, no
  passwords, no proxy secrets. **Zero telemetry. Everything stays on your
  PC.**

### Design

The Manager speaks exactly the Launcher's design language — the same nebula
backdrop, Liquid Glass sheets with their bright top edge, floating capsule
navigation, status capsule, bottom dock, white pill primary actions, warm
amber focus and clean Inter typography. Side by side, Launcher and Manager
read as one product, because they are one product.

No fake numbers anywhere. If the engine is offline, it says **Engine
Offline** with a Start button — never stale progress, never a spinner
pretending. Honesty is a feature.

### Torrent, honestly

Torrent metadata and magnet parsing, preview, file selection and a strict
safety policy (seeding and discovery off by default, private torrents always
protected, port forwarding never) are built and tested. The peer engine
itself is deliberately deferred until it can be verified to the same standard
as everything else. WIRIPER does not ship what it cannot prove.

---

## The Launcher around it

The Download Engine lives inside a much larger console environment:

- **Home** — cinematic last-played hero, Continue Playing rail, floating
  glass navigation, status capsule and dock, locked to the approved concept.
- **Library and Arcade** — your games presented like a console shelf, with
  real artwork and metadata.
- **Store** — deals and discovery with honest availability; when a source is
  unreachable it says so instead of inventing prices.
- **Performance tooling** — live monitoring, benchmark laboratory with
  transparent scoring formulas, a performance doctor that explains every
  recommendation with evidence, risk and rollback, and an optimizer that
  journals every change and can undo it. Defender, firewall and Windows
  Update are never disabled.
- **Welcome** — a setup experience with the calm, step-by-step feel of
  unboxing a new console, including a Persian welcome in the Sheed SemiBold
  typeface.
- **Signed updates** — the same ECDSA-signed manifest discipline protects
  WIRIPER updates: signature verified, size and SHA-256 verified, backup
  before change, health check after, automatic rollback on failure.

---

## Signed updates — how trust works here

Every product in this repository updates through a **signed JSON manifest**,
for example the Download Engine feed:

`https://raw.githubusercontent.com/w1ripero/wiriper-releases/main/download-engine-update-manifest.json`

- Manifests are signed with **ECDSA P-256**. The app embeds only the public
  key and refuses any manifest whose signature does not verify — tampered
  manifests and manifests signed with any other key are rejected, proven by
  tests.
- The signed manifest pins the package URL, exact size and SHA-256. A
  package that does not match is rejected before install.
- Applying an update requires your consent. There is no forced or silent
  install. A health check runs after applying, with automatic rollback if
  the new version does not start cleanly. Skip and remind-later are built in.
- Download Engine update-signing public-key fingerprint (SHA-256 of DER
  SubjectPublicKeyInfo):
  `7e8148876e1e9b076e59297ffeac7bd73c9cff30725a590fd0cce830e9c827f8`

**Never trust a WIRIPER manifest or package from anywhere else.**

Installers are currently unsigned, so Windows SmartScreen may warn until a
code-signing certificate exists. The signed manifest and SHA-256 checksums
still protect update integrity end to end, and every release publishes
`SHA256SUMS.txt` so you can verify what you downloaded.

---

## Current release

### WIRIPER Download Engine 0.18.0

The first signed-feed release: background service, standalone Manager, native
Launcher Downloads section, browser integration, media module, batch and
organization, analytics and diagnostics, installer and signed updater —
validated end to end with a 22-step fresh-user journey, a 74-row
evidence-linked feature matrix, and a full regression suite of 407 tests.

Assets:

- `WIRIPER-Download-Engine-0.18.0-update-win-x64.zip` — signed-update payload
- `WIRIPER-Download-Engine-0.18.0-portable-win-x64.zip` — portable build
- `download-engine-update-manifest.json` — the signed manifest
- `SHA256SUMS.txt` — checksums for verification

Download from the
[release page](https://github.com/w1ripero/wiriper-releases/releases/tag/download-engine-v0.18.0).

---

## Principles

1. **Real or it does not ship.** No fake features, no fake data, no staged
   screenshots, no invented numbers. If something is unverified, it is
   labeled unverified.
2. **Your PC stays yours.** Per-user install without admin, data preserved
   across upgrades and uninstall, downloaded files never deleted, system
   protections never disabled, every optimization reversible.
3. **Legal sources only.** No cracked-game downloading, no DRM or paywall
   bypass, no access-control evasion, server limits respected.
4. **Privacy by architecture.** No telemetry, no cookie harvesting, local
   analytics, redacted diagnostics, secrets in the OS credential store.
5. **Premium is precision.** Craftsmanship over decoration: exact geometry,
   honest states, measured performance, and design that stays locked once
   approved.

---

## Roadmap

- Real-PC, TV and controller validation of the full ecosystem.
- Code signing for installers.
- Tray presence for the background service.
- Torrent peer engine, when it can be verified to WIRIPER standard.
- More of the console dream, phase by phase, proof by proof.

---

<div align="center">

**WIRIPER — Your PC. Now a console.**

*FAST. INTELLIGENT. RELIABLE.*

</div>
