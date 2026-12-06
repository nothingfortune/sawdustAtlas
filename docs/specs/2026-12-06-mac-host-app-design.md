# SawdustAtlas for Mac: Local Host App — Design

Date: 2026-12-06. Status: draft for review.
Plan items: DATA-005 (shared LAN persistence), DATA-006 (conflict handling), DATA-007 (private HTTPS),
DATA-009 (authentication position), UX-005 (sync status), and the "Docker install" and "Local
persistence" research rows in [PRODUCT_PLAN.md](../plans/PRODUCT_PLAN.md). This design answers the
plan's open question "SQLite behind a small API or versioned JSON files?": one versioned JSON file.

## Purpose

Replace Docker as the way a Mac user runs SawdustAtlas. A signed, notarized macOS app runs the app on
the Mac, keeps every project on the Mac, and serves SawdustAtlas over trusted HTTPS on the shop's
Wi-Fi. A tablet or phone in the shop opens one address and gets full bench mode (offline shell,
keep-awake, storage protection) with the same projects the Mac shows.

Why: Docker Desktop is unfamiliar to most woodworkers, a plain `http://` LAN address leaves tablets
in Limited bench mode, and today the computer and tablet each keep separate projects in their own
browser. The author is an Apple-recognized developer and already ships a signed Electron app
(dollyVision), so the signing, notarization and update pipeline exists.

## Decisions taken in brainstorming

| Question | Decision |
| --- | --- |
| Platform | macOS only for now. Windows and Linux stay on Docker. |
| App framework | Electron, following dollyVision's desktop shell and release pipeline (user's call: reuse what exists). |
| HTTPS | The app is its own certificate authority. Each tablet installs and trusts its root once. |
| Who edits | One person moving between Mac and tablet. Two people editing at once is not a goal. |
| Mac unreachable | The tablet says the app isn't running and must be started to resume, and keeps showing its last copy read-only. |
| Store shape | Approach A: one workspace file with a revision number, live refresh to every device. |
| Saving | Always automatic. No save button, no "keep yours?" prompt. |
| Downloads and updates | Public: a signed DMG anyone can download, updating from a public feed. Not dollyVision's per-person token gate. |
| Mac sleep | Launches at login, stays in the menu bar with its window closed, and blocks idle system sleep (not display sleep) while any paired device is connected. Otherwise the Mac sleeps normally. |
| Devices | iPad, iPhone and Android at launch. |
| Macs | Apple Silicon and Intel: one universal build. |

## Goals

- A non-technical Mac user installs one app (drag to Applications) and never touches a terminal.
- One project store on the Mac; the Mac window and every paired device read and write it.
- Tablets get a browser-trusted `https://` address, so `describeBenchCapabilities` reports `full`.
- Saves are automatic everywhere, and no edit is ever silently lost.
- When the Mac app is down, a tablet keeps showing what it last had, read-only, and says why.
- The app updates itself (electron-updater, as dollyVision does) from a public feed.

## Non-goals

- Windows or Linux desktop apps.
- Real-time collaboration, merging, or several people editing at once.
- Editing on a tablet while the Mac is unreachable (offline edit queues, two-way sync).
- Accounts, passwords, or access from outside the local network.
- Replacing the Docker image or the plain web build. Both keep working exactly as today.

## Anti-goals (would make this a failure even if it works)

- Any path where one device's save silently replaces newer work from another device.
- A tablet on an old cached build writing an older schema over a newer store.
- Any other device on the Wi-Fi, or a web page open on the tablet, able to read or change projects
  without having been paired.
- A root certificate that could vouch for real internet sites if its key leaked.
- The Mac app starting with an empty workspace because the store file could not be read.

## Approaches considered

| | Approach | Trade-off | Outcome |
| --- | --- | --- | --- |
| A | One workspace file (today's `AtlasData`) with a revision; whole-document saves checked against the revision; the Mac pushes "now at revision N" to every device | Two devices editing different projects can still clash, which live refresh makes rare for one person. `normalizeData`, the data model and undo stay as they are. | **Chosen** |
| B | One file per project, each with its own revision | No false clashes, but every commit must compute which projects changed, undo spans files, and shop-wide allowances write through to every board anyway. Much bigger. | Rejected: cost far above the benefit for one user |
| C | Offline-first sync (local copies on every device, merged later) | Built for several people editing while disconnected. | Rejected: the user ruled out offline tablet edits |

Framework: native Swift was considered and dropped in favour of Electron, because dollyVision's
shell, signing, notarization and release workflow can be reused. Its update feed is per-person
gated, so the pattern is reused but the feed is not: SawdustAtlas gets its own public feed.

## How it works

### The pieces

1. **Host server** (Node, runs in Electron's main process): serves the built SPA from the app bundle
   and a small JSON API backed by the workspace store. Static files are served only from the bundle,
   never from the store folder, and the store folder is never served (L-0216).
2. **Workspace store** (on the Mac): `~/Library/Application Support/SawdustAtlas/` holding
   `workspace.json` (`{ revision, schemaVersion, savedAt, savedBy, data }`), `history/` (recent
   revisions) and `recovery/` (clashing saves). Writes are atomic (temp file, fsync, rename),
   patterned on dollyVision's `packages/store/src/atomic.ts`.
3. **Client seam** (in the SPA): one persistence interface replacing direct `loadData`/`saveData`
   calls in `App.tsx`, with two implementations: **local** (today's localStorage behaviour, used by
   Docker, the plain web build and `pnpm dev`) and **hosted** (talks to the host server).
4. **Mac shell** (Electron): menu-bar presence, the Mac's own SawdustAtlas window, the tablet setup
   screen (QR code), the paired-devices list, and auto-update.
5. **Certificate authority** (in the shell): creates the root and server certificates and serves the
   tablet trust profile.

### Saving and revisions

- `GET /api/workspace` returns the current file. `PUT /api/workspace` sends
  `{ baseRevision, data }`.
- The server runs every incoming document through `normalizeData` before writing, and runs the file
  through `normalizeData` when it reads it from disk (L-0165). A cast is not validation.
- If `baseRevision` equals the current revision, the server writes revision + 1 and returns it.
  Otherwise it refuses with the current revision (a clash).
- Each device keeps **at most one save in flight**. Edits made while a save is in flight are
  coalesced into one follow-up save that uses the revision the first save returned. Without this, a
  drag that fires many commits would clash with the device's own previous save.
- Every write is also copied into `history/`. Default retention is the last 50 revisions plus one
  per day for 30 days. This is the builder's call within that spirit, and it starts DATA-008.

### Live refresh and clashes (automatic, no prompts)

- The server pushes revision changes to every connected device over a server-sent event stream
  (`GET /api/events`).
- A device with nothing pending that sees a newer revision fetches it and replaces its data. **Undo
  history is cleared on that replacement.** Otherwise undo would roll another device's work back.
- **Clash rule (designer's call, to confirm):** when a save is refused, the device's rejected
  document is posted to `recovery/` (the server keeps it, named by time and device). The device then
  loads the newer revision and shows a notice: "This change clashed with a newer edit from [device].
  The newer version was kept; yours is saved as a recovery copy." The notice has a Restore action,
  which saves the recovery copy as a new revision. That goes through the same revision check, and it
  can itself be undone with the normal undo.
- **Restore replaces the whole workspace** (designer's call). The recovery copy is a full
  document, so restoring it also rolls back the other device's newer edits to unrelated projects.
  The Restore button says so ("Replace what's on the Mac with this device's version"), and the
  revision it replaces stays in `history/`, so a restore can be reversed too. Restoring single
  projects would need per-project diffs, and clashes are rare for one person, so it is deferred.
- On wake, reconnect or regained focus, a device checks the current revision **before** it accepts
  edits. That closes the common clash, where a tablet wakes with a stale screen and you start
  editing at once.

### When the Mac app is unreachable

- The hosted client keeps a **last copy** of the workspace (data plus revision) in the tablet's own
  storage, written after every successful load or save. It is kept in explicit storage, not in the
  service worker cache.
- When the event stream drops and a probe of `/api/health` fails, the app switches to **read-only**.
  A banner reads: "SawdustAtlas isn't running on [Mac name]. Open it on the Mac to keep editing.
  You're viewing your last copy." Editing controls are disabled; viewing, build steps and drawings
  still work.
- An edit already in flight when the connection dropped is held and sent when the Mac returns,
  through the normal revision check, so the clash rule covers it.
- On a cold start while the Mac is down, the app opens from the service worker cache and shows the
  last copy read-only.
- The service worker must **never cache `/api/*`**, the event stream included. Today `networkFirst`
  in `public/sw.js` caches every OK response, so `/api/` needs an explicit bypass.

### Choosing local or hosted mode

- On startup the client probes `GET /api/host`. Only a JSON body of the expected shape counts. A 404,
  HTML (nginx's SPA fallback in the Docker image) or any other shape means local mode.
- Once an origin has answered as a host, the client remembers that in its own storage. A failed
  probe at a remembered host origin means "host unreachable" (read-only), never local mode.
  Otherwise a tablet that cold-starts while the Mac is off would fall back to an empty local
  workspace.

### Version skew (designer's call)

The schema version is not enough to gate on. A field can be added without a schema bump. Also,
`normalizeData` currently drops `migrate(...).tooNew` and stamps the current version, so it never
flags too-new data. A tablet on an older build would quietly strip a new field and write the result
back. So the gate is the **app build**, not the schema:

- `/api/host` reports the host's app build id (the `__BUILD_INFO__` stamp) and
  `LATEST_SCHEMA_VERSION`. Every `PUT` carries the client's build id.
- **The server accepts writes only from a client whose build id matches its own.** It refuses any
  other with a "reload" response.
- When a device sees a different host build (in `/api/host` or on the event stream), it reloads
  itself automatically if it has nothing pending. If it has a pending edit, that edit goes to
  `recovery/` and then the device reloads, with the same notice as a clash. The host always serves
  its own bundled build, so after a Mac auto-update every device moves to the matching build without
  being asked.
- **Older app, newer workspace** (for example, someone reinstalls an older version): the server
  checks `migrate(raw).tooNew` on the file it reads. If the file is too new, the store opens
  **read-only** and the Mac window says "This workspace was saved by a newer SawdustAtlas. Update
  the app to keep editing." It never normalizes the file down and writes it back.

### Mac window

The Mac window loads the host server over loopback (`http://127.0.0.1:<port>`). Loopback is a secure
context, so the window needs no certificate and keeps working with Wi-Fi off. It uses the same hosted
client as tablets, so there is one code path. Its pairing is implicit: the shell hands the window its
device token directly.

### Network address and certificates

- **Fixed ports:** one HTTPS port for the app and one plain-HTTP port for setup only. The builder
  picks ports unlikely to clash and keeps them stable forever, because a tablet's cached app, last
  copy and home-screen icon are tied to host and port.
- **Stable name:** the app advertises its own Bonjour name (proposed `sawdust-atlas.local`), so
  renaming the Mac doesn't change the address. If that name is taken (a second Mac running the app),
  the app warns and does not quietly switch names. *(Unverified: whether iPadOS resolves a name
  registered this way. Fallback: the Mac's own `.local` name.)*
- **Root certificate:** created on first launch, private key kept in the macOS Keychain and never
  written to disk in the clear, and **name-constrained** to `.local` names and private IPv4 ranges.
  *(Unverified: whether iPadOS honours name constraints on a user-installed root.)*
- **Server certificate:** issued by the root for the Bonjour name, the Mac's `.local` name and its
  current LAN IP addresses. It is renewed automatically well before expiry and whenever the IP
  changes. Its lifetime stays within Apple's limits for TLS server certificates. *(Unverified: the
  exact limit applied to certificates under a user-installed root.)*
- **Android:** the setup page serves the root as a `.crt` for Android's "Install a certificate ›
  CA certificate" flow, with steps for that. *(Unverified: whether Chrome on Android trusts a
  user-installed root for service workers, and whether it resolves `.local` names. If it doesn't
  resolve them, the Android fallback is the Mac's LAN IP, which is in the server certificate. The
  setup page then recommends a DHCP reservation, because a changed IP is a new address with no
  cached app or last copy.)*
- **Tablet setup:** the menu-bar app shows a QR code pointing at
  `http://sawdust-atlas.local:<setup-port>/setup`. That plain-HTTP page serves **only** setup
  instructions and the `.mobileconfig` profile containing the root certificate. Every other path
  redirects to HTTPS. The page walks through installing the profile and switching on full trust
  (Settings › General › About › Certificate Trust Settings), then links to the HTTPS address.

### Pairing and LAN exposure (DATA-009 position)

No accounts. Projects are private to devices the Mac owner pairs:

- The setup QR carries a short-lived pairing code. A device that presents it receives a long-lived
  device token in an HTTP-only, Secure, SameSite=Strict cookie, and the device appears in the
  menu-bar app's device list with a name and a Remove action.
- An unpaired device that reaches the HTTPS address sees a "Pair this device" screen. There you can
  type the short code the menu-bar app shows, so pairing never depends on scanning. This matters
  because an iPad home-screen web app may keep its cookies apart from Safari's. If so, pairing has
  to happen inside the home-screen app itself, and the setup page tells you to add it to the home
  screen first, then pair. *(Unverified: storage separation. It's in the spike.)*
- Every `/api/*` request, reads included, needs a valid device token.
- Writes also require that the `Origin` and `Host` headers match the host's own addresses, so a web
  page open on the tablet can't post to the Mac.
- The server listens on LAN interfaces only while LAN sharing is on (a menu-bar toggle, on by
  default after the first tablet is paired). Loopback is always on for the Mac window.

### Share links in hosted mode (designer's call)

`appBaseUrl()` uses `window.location.origin`, which would be `http://127.0.0.1:<port>` in the Mac
window. In hosted mode, links use the host's LAN HTTPS address as reported by `/api/host`, so a
link or QR made on the Mac opens on any paired device. Anyone else uses the file, which is already
the AI-001 fallback. Until LAN sharing exists (phase 3), the share dialog offers the file only.

### What stays per device

| Key | Ruling |
| --- | --- |
| Workspace data (`sawdust-atlas:v1`) | Hosted mode: on the Mac. The device keeps only the read-only last copy. Local mode: unchanged. |
| Geometry calculator sketch | Per device (a scratchpad) |
| Onboarding flag | Per device |
| Pre-import snapshot / Undo import | Hosted mode: held on the Mac next to the workspace, so Undo import works from the device that didn't do the import. Local mode: unchanged. |
| Corrupt-recovery copy | Hosted mode: server side. An unreadable `workspace.json` is moved to `recovery/` and the app **refuses to start the store**, offering to restore the newest `history/` revision. It never starts empty without saying so. |

### Moving existing projects in

New addresses mean new browser storage, so nothing carries over by itself. On first launch with an
empty store, the Mac window offers "Bring in your projects": export a backup from the old app
(`http://localhost:8080`, the existing Export backup button) and import it here (the existing Import,
which replaces the workspace and keeps Undo import). Tablets need no migration, because their
projects come from the Mac. A tablet that had its own projects under the old Docker address can
export them there and import them on the Mac. The docs say so plainly.

## Phases (each one PR to `develop`, merged before the next starts)

0. **Device spike (throwaway, before phase 3 is planned):** on a real iPad and a real Android
   tablet or phone, prove that a
   name-constrained root installed by profile is trusted, that the service worker registers at the
   `.local` HTTPS address, that wake lock works, that the proxy Bonjour name resolves, and the leaf
   certificate lifetime and IP SANs each accepts, and whether the iPad home-screen app shares
   cookies with Safari. Results go into this doc. Phase 3's details may
   change.
1. **Workspace store and client seam (no Electron):** the store module (atomic writes, revisions,
   history, recovery), the HTTP API with event stream, the client persistence seam with local and
   hosted modes, the clash rule, read-only offline mode, the service worker `/api/` bypass, and
   version-skew handling. Testable with Vitest plus a Node-run server and Playwright against it.
   Local mode must behave exactly as today, with the existing e2e suite unchanged.
2. **Mac shell, loopback only:** an Electron app in this repo (pnpm workspace, `apps/desktop`-style,
   shape left to the builder), patterned on dollyVision's `apps/desktop`, with signing, notarization,
   the release workflow and a public update feed. Universal build (arm64 + x64), launch at login,
   and menu-bar residency. It serves the Mac window over loopback only. No LAN
   yet, so no network exposure without pairing. That's already enough to replace Docker for
   Mac-only use.
3. **HTTPS, tablet setup and pairing:** the certificate authority, Bonjour name, setup page and QR,
   pairing tokens, device list, LAN toggle, Origin/Host checks, the iOS and Android trust flows,
   and the idle-sleep block while a paired device is connected.
4. **Docs and plan:** an install guide for the Mac app, a rewrite of `use-on-a-tablet.md` for Mac
   users, the migration steps, and PRODUCT_PLAN status updates (DATA-004/005/006/007/009, UX-005).

## Constraints

- Domain conventions are unchanged: mm at full precision, `normalizeData` as the single validation
  funnel, and migrations as new named steps only.
- Local mode (Docker, web build, `pnpm dev`) must keep today's behaviour and tests.
- Coverage gates apply to the new store module if it lives under the gated paths. The builder decides
  where it lives; pure logic belongs in the gated layer.
- The service worker still registers in production builds only.
- Electron e2e: tests that depend on OS window focus run alone, not beside parallel app instances
  (L-0196).

## Left to the builder

- Port numbers, history retention numbers, the exact repo layout for the desktop package and how
  the root `package.json` becomes a workspace.
- The certificate library (for example `@peculiar/x509` or `node-forge`) and the Bonjour approach
  (a library or `dns-sd`).
- Menu-bar UI details beyond: status, open window, tablet setup (QR), devices, LAN toggle, quit.
- The banner and notice copy, within the wording above.
- Whether `/api/health` and `/api/host` are one endpoint.

## Release

- The desktop app releases on `v*` tags of commits on `main`, as dollyVision does (designer's call).
  Docker keeps publishing on every push to `main`.
- Downloads and updates are public: a signed, notarized universal DMG plus a public electron-updater
  feed (GitHub Releases or a public R2 bucket, builder's call).
- **Fixed before the first release, never changed after:** the bundle ID and the Apple Developer
  team that signs the app. The root certificate key lives in the Keychain under the app's signing
  identity. Changing that identity later can cut the app off from its own root, which would force
  every device to install and trust a new one. The user confirms both when the phase 2 plan is
  written.

## Unverified (proved or disproved by the phase 0 spike)

- An iPad home-screen web app shares cookies and storage with Safari (decides where pairing
  happens).
- Chrome on Android trusts a user-installed root for service workers, and resolves `.local` names.

- iPadOS trusts a name-constrained, profile-installed root and registers a service worker under it.
- iPadOS resolves a Bonjour name the app registers for itself.
- Safari accepts the chosen server-certificate lifetime and IP-address SANs.
- Wake lock and `navigator.storage.persist()` behave at that origin as they do on a public HTTPS site.
