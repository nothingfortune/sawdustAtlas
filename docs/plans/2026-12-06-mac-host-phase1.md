# Mac Host Phase 1: Workspace Store and Client Seam — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Projects can live in one revisioned workspace file served by a small local Node host. Every
browser that opens the host reads and autosaves that file, stays in step through live refresh, never
silently loses an edit, and falls back to its last copy, read-only, when the host is down. The
Docker, web and `pnpm dev` builds keep today's localStorage behaviour unchanged.

**Architecture:** A Node host (`host/`) owns the store (atomic JSON writes, revisions, history,
recovery) and serves the built SPA plus a JSON API and a server-sent event stream on loopback. The
client gains one persistence seam with two implementations: local (today) and hosted. The hosted
side is driven by a pure sync state machine (`src/host/syncMachine.ts`), so the rules for clashes,
coalescing and read-only mode are unit-tested without a browser. No Electron in this phase.

**Tech Stack:** TypeScript (strict, `tsconfig.base.json`), React 19, Node 24 `node:http`/`node:fs`,
Vitest, Playwright. New dev dependency: `tsx` (runs the host from source until phase 2 bundles it).

**Spec:** [docs/specs/2026-12-06-mac-host-app-design.md](../specs/2026-12-06-mac-host-app-design.md),
phase 1. Read the spec's "How it works" section before starting any task.

## Global Constraints

- PR targets `develop`. One PR for the whole phase.
- Local mode (Docker, `pnpm dev`, plain web build, `pnpm test:e2e`, `pnpm test:e2e:prod`) behaves exactly as today. The existing e2e specs must pass **unmodified**.
- `normalizeData` stays the single validation funnel. The host runs every incoming document through `importData` (which wraps `normalizeData`) and never casts parsed JSON to a type (L-0165).
- The host listens on `127.0.0.1` only. LAN, HTTPS and pairing are phase 3.
- The store folder is never served. Static files come only from the static dir passed at start-up (L-0216).
- Saves are automatic. No save button and no blocking prompt on a clash.
- Write retention: keep the last 50 revisions, plus the newest revision of each of the last 30 days.
- Request body cap: 32 MiB. Anything larger gets a 413 response.
- Coverage thresholds (lines 90 / functions 85 / branches 75 / statements 88) also apply to `src/host/**` and `host/**`, excluding `host/cli.ts` and `src/host/hostedPersistence.ts` (browser adapters, covered by the hosted e2e).
- Comments: at most one line, stating why (house comment rules). Rationale goes in this plan or the spec.
- Copy, verbatim from the spec:
  - Unreachable banner: `SawdustAtlas isn't running on {hostName}. Open it on the Mac to keep editing. You're viewing your last copy.`
  - Clash notice: `This change clashed with a newer edit from {deviceLabel}. The newer version was kept; yours is saved as a recovery copy.`
  - Restore button: `Replace what's on the Mac with this device's version`
  - Too-new store: `This workspace was saved by a newer SawdustAtlas. Update the app to keep editing.`

## Review Focus

1. **Reload loop on build skew.** The host's build id doesn't match the bundle it serves (a dev build, or a hand-copied `dist`), so every reload still mismatches. Expected: reload at most once per host build id, then show read-only "update required". Owned by Task 2 (`reloads at most once per host build id`) and Task 7 (e2e).
2. **Two PUTs racing at the host.** The Mac window and a tablet save at the same instant, against the same base revision. Expected: exactly one is accepted and the other clashes. Never two writes with the same new revision, and never a lost write. Owned by Task 3 (`serializes concurrent saves`).
3. **Path traversal in recovery ids and static paths.** Examples: `GET /../store/workspace.json`, and restore id `../../etc/passwd`. Expected: 404/400, nothing outside the static dir is served, and nothing outside `recovery/` is read. Owned by Task 3 (`rejects recovery ids that are not plain names`) and Task 4 (`never serves outside the static dir`).
4. **A cross-site page on the same Mac posting to the loopback port** (CSRF / DNS rebinding). Expected: a non-GET with a foreign `Origin`, or a `Host` that isn't `127.0.0.1:<port>` / `localhost:<port>`, gets 403. Owned by Task 4 (`refuses writes from a foreign origin or host`).
5. **Echo saves.** A device receives a remote replacement, React's autosave effect fires for that new `data` object, and the device PUTs it straight back, bumping the revision and waking every other device in a loop. Expected: data delivered by the host is never saved back. Owned by Task 2 (`does not save data the host just delivered`).

---

## File Structure

| File | Responsibility |
| --- | --- |
| `src/host/protocol.ts` (create) | API shapes shared by client and host, and runtime parsers for each |
| `src/host/syncMachine.ts` (create) | Pure client sync reducer: revisions, in-flight/coalescing, clash, read-only, skew |
| `src/host/device.ts` (create) | This device's id and label |
| `src/host/boot.ts` (create) | Decides local or hosted mode at start-up, loads the initial workspace |
| `src/host/hostedPersistence.ts` (create) | Browser adapter: fetch, EventSource, visibility, last copy; drives the machine |
| `src/persistence.ts` (create) | `WorkspacePersistence` interface and `localPersistence()` |
| `src/components/HostBanner.tsx` (create) | Read-only, update-required and store-problem banners, and the clash notice |
| `src/buildInfo.ts` (modify) | Add `buildId()` |
| `src/main.tsx`, `src/App.tsx` (modify) | Boot before render; use the seam; read-only guard; replacement handling |
| `src/components/share/ShareDialog.tsx` (modify) | Link base URL passed in; file-only when it's `null` |
| `public/sw.js` (modify) | Never handle `/api/` |
| `vite.config.ts` (modify) | Emit `dist/build-info.json`; coverage include |
| `host/atomicWrite.ts` (create) | Temp file, fsync, rename, fsync dir |
| `host/historyRetention.ts` (create) | Pure: which history revisions to keep |
| `host/store.ts` (create) | The workspace store |
| `host/events.ts` (create) | SSE hub |
| `host/api.ts` (create) | `node:http` handler: API, static files, guards |
| `host/cli.ts` (create) | Dev runner: `pnpm host:dev --port --store --static` |
| `tsconfig.host.json` (create), `tsconfig.json`, `tsconfig.test.json`, `eslint.config.js`, `package.json` (modify) | Wiring |
| `playwright.host.config.ts`, `e2e/host/*.spec.ts`, `e2e/host/hostFixture.ts` (create) | Hosted e2e |
| `.github/workflows/ci.yml` (modify) | Run hosted e2e in the E2E job |

---

### Task 1: Protocol, build id, and `build-info.json`

**Files:**
- Create: `src/host/protocol.ts`, `tests/hostProtocol.test.ts`
- Modify: `src/buildInfo.ts`, `vite.config.ts`, `tsconfig.test.json` (add `src/host`, `src/buildInfo.ts`), `tests/buildInfo.test.ts` (create)

**Interfaces:**
- Produces (`src/host/protocol.ts`):
  ```ts
  export const HOST_APP = 'sawdust-atlas-host'
  export const HOST_PROTOCOL = 1
  export type StoreStatus = 'ok' | 'read-only-too-new' | 'unavailable'
  export interface DeviceRef { id: string; label: string }
  export interface HostInfo { app: typeof HOST_APP; protocol: number; buildId: string; schemaVersion: number; hostName: string; shareBaseUrl: string | null; store: StoreStatus }
  export interface WorkspaceEnvelope { revision: number; schemaVersion: number; savedAt: string; savedBy: DeviceRef | null; data: AtlasData; preImport: AtlasData | null }
  export interface SaveRequest { baseRevision: number; buildId: string; device: DeviceRef; data: unknown }
  export type SaveResponse =
    | { ok: true; revision: number }
    | { ok: false; reason: 'clash'; revision: number; recoveryId: string; savedBy: DeviceRef | null }
    | { ok: false; reason: 'reload'; buildId: string }
    | { ok: false; reason: 'read-only'; store: StoreStatus }
  export interface RevisionEvent { revision: number; savedBy: DeviceRef | null }
  export function parseHostInfo(raw: unknown): HostInfo | null
  export function parseWorkspaceEnvelope(raw: unknown): WorkspaceEnvelope | null   // data/preImport through normalizeData
  export function parseSaveResponse(raw: unknown): SaveResponse | null
  export function parseRevisionEvent(raw: unknown): RevisionEvent | null
  export function parseSaveRequest(raw: unknown): SaveRequest | null              // used by the host
  ```
- Produces (`src/buildInfo.ts`): `export function buildId(info: BuildInfo): string` returns `` `${info.buildNumber}-${info.sha}` ``.

- [ ] **Step 1: Write failing tests** in `tests/hostProtocol.test.ts`:
  - `parseHostInfo accepts a well-formed host` — a full object returns equal.
  - `parseHostInfo rejects HTML, other apps and wrong types` — `'<!doctype html>'`, `{...valid, app: 'other'}`, `{...valid, protocol: '1'}`, `{...valid, store: 'weird'}` → `null`.
  - `parseWorkspaceEnvelope normalizes data` — an envelope whose `data` lacks `woods` returns `data.woods.length > 0` and `data.schemaVersion === CURRENT_SCHEMA_VERSION`.
  - `parseWorkspaceEnvelope rejects a negative or fractional revision` → `null`.
  - `parseSaveRequest rejects a device label over 64 chars, a missing buildId, or a non-integer baseRevision` → `null`.
  - `parseSaveResponse round-trips each variant`.
  And in `tests/buildInfo.test.ts`: `buildId joins build number and sha` — `buildId({ buildNumber: '412', sha: 'abc123+', ... })` → `'412-abc123+'`.
- [ ] **Step 2:** `pnpm test tests/hostProtocol.test.ts tests/buildInfo.test.ts` → FAIL (module not found).
- [ ] **Step 3: Implement** the parsers by hand with `isRecord`/`stringValue` from `src/normalize/coerce.ts`. No schema library.
- [ ] **Step 4: Emit `dist/build-info.json`.** In the `swVersionStampPlugin` `closeBundle`, write `JSON.stringify({ buildId: \`${buildInfo.buildNumber}-${buildInfo.sha}\` })` to `dist/build-info.json`. Pass `buildInfo` into the plugin. Verify: `pnpm build && cat dist/build-info.json` prints `{"buildId":"<n>-<sha>"}`, matching `buildId(__BUILD_INFO__)`.
- [ ] **Step 5:** `pnpm test tests/hostProtocol.test.ts tests/buildInfo.test.ts && pnpm typecheck` → PASS.
- [ ] **Step 6: Commit** `feat(host): API protocol, build id, and build-info.json`.

### Task 2: Client sync machine

**Files:**
- Create: `src/host/syncMachine.ts`, `tests/hostSyncMachine.test.ts`

**Interfaces:**
- Consumes: Task 1 types.
- Produces:
  ```ts
  export type SyncMode = 'live' | 'unreachable' | 'update-required' | 'store-read-only' | 'store-unavailable'
  export interface SyncState {
    mode: SyncMode
    revision: number                 // last revision this device holds
    inFlight: AtlasData | null       // body of the PUT awaiting a reply
    pending: AtlasData | null        // newest edit not yet sent (coalesced)
    delivered: AtlasData | null      // last object handed to the app by the host; never saved back
    reloadedFor: string | null       // host build id we already reloaded for
    clientBuildId: string
  }
  export type SyncEvent =
    | { type: 'edit'; data: AtlasData }
    | { type: 'saveSettled'; response: SaveResponse }
    | { type: 'saveFailed' }                                   // network error
    | { type: 'remoteRevision'; event: RevisionEvent }
    | { type: 'fetched'; envelope: WorkspaceEnvelope }
    | { type: 'hostSeen'; host: HostInfo }
    | { type: 'connectionLost' }
  export type SyncCommand =
    | { type: 'put'; data: AtlasData; baseRevision: number }
    | { type: 'fetchWorkspace' }
    | { type: 'deliver'; data: AtlasData; reason: 'remote' | 'clash'; recoveryId?: string; savedBy?: DeviceRef | null }
    | { type: 'reloadPage'; hostBuildId: string }
    | { type: 'writeLastCopy'; revision: number; data: AtlasData }
  export function initialSyncState(envelope: WorkspaceEnvelope | null, mode: SyncMode, clientBuildId: string, reloadedFor: string | null): SyncState
  export function step(state: SyncState, event: SyncEvent): { state: SyncState; commands: SyncCommand[] }
  export const isReadOnly: (mode: SyncMode) => boolean   // every mode but 'live'
  ```

Rules the tests pin (one test each, named as given):

- [ ] **Step 1: Write failing tests:**
  - `sends an edit at once when nothing is in flight` — `edit(d1)` → `put(d1, baseRevision: 5)`, `inFlight = d1`.
  - `coalesces edits while a save is in flight` — `edit(d1), edit(d2), edit(d3)` → one `put`, `pending = d3`. Then `saveSettled ok revision 6` → `put(d3, baseRevision: 6)`.
  - `does not save data the host just delivered` — after a `deliver` of `dX`, `edit(dX)` (same object) emits no command.
  - `ignores remote revisions it already holds` — at revision 6, `remoteRevision 6` → no commands.
  - `fetches on a newer remote revision when idle` — `remoteRevision 7` with nothing in flight or pending → `fetchWorkspace`. A later `fetched` envelope at r7 → `deliver(reason 'remote')` and `writeLastCopy`.
  - `defers a remote revision while its own save is in flight` — no `fetchWorkspace` until the save settles. If it then clashes, the clash path runs.
  - `on clash delivers the newer version and reports the recovery id` — `saveSettled { clash, revision 9, recoveryId 'r1' }` with nothing pending → `fetchWorkspace`. The following `fetched` → `deliver(reason 'clash', recoveryId 'r1')`.
  - `on clash with a newer pending edit, sends that edit to recovery too` — with `pending = d3`, the clash first emits `put(d3, baseRevision: <the stale base>)`. The host clashes again and files d3 as a second recovery copy (no new endpoint needed). The `deliver` that follows carries that latest `recoveryId`, so the device's newest work is what Restore brings back.
  - `holds the in-flight edit when the network fails and resends on return` — `saveFailed` → mode `unreachable`, `pending = inFlight data`. Then `hostSeen` (same build) → mode `live` and `put(pending, baseRevision: held revision)`.
  - `refuses edits while read-only` — in `unreachable`, `edit(d)` → no command, state unchanged.
  - `reloads once when the host build differs` — `hostSeen { buildId: 'B' }` with client `'A'`, `reloadedFor null` → `reloadPage('B')`.
  - `reloads at most once per host build id` — same event with `reloadedFor 'B'` → mode `update-required`, no `reloadPage`.
  - `a reload response routes to the same skew rule` — `saveSettled { reload, buildId 'B' }`: the in-flight data is kept as `pending` (it reaches recovery when the app restores, via clash). Then the skew rule applies.
  - `maps store status to read-only modes` — `hostSeen { store: 'read-only-too-new' }` → `store-read-only`. `'unavailable'` → `store-unavailable`.
- [ ] **Step 2:** `pnpm test tests/hostSyncMachine.test.ts` → FAIL.
- [ ] **Step 3: Implement** `step` as a pure switch. No timers, no I/O.
- [ ] **Step 4:** run → PASS. `pnpm test:coverage` → `src/host/**` meets the thresholds. In this step, add `'src/host/**'` to `coverage.include` and `'src/host/hostedPersistence.ts'` to `coverage.exclude` in `vite.config.ts`.
- [ ] **Step 5: Commit** `feat(host): client sync state machine`.

> Note for the skew `pending` case: a device that must reload with an unsent edit loses that edit
> unless it is saved. Before `reloadPage`, the adapter (Task 6) PUTs nothing. It writes the pending
> data to the last copy with a `pendingUnsent: true` flag, and after the reload the boot sends it
> once through the normal save. A build mismatch on that send can't happen, because the page now
> runs the host's build. The clash rule covers a stale base.

### Task 3: Host store

**Files:**
- Create: `host/atomicWrite.ts`, `host/historyRetention.ts`, `host/store.ts`, `tsconfig.host.json`, `tests/hostHistoryRetention.test.ts`, `tests/hostStore.test.ts`
- Modify: `tsconfig.json` (reference `tsconfig.host.json`), `tsconfig.test.json` (include `host`), `eslint.config.js` (a `host/**/*.ts` block with `globals.node`), `vite.config.ts` (coverage include `'host/**'`, exclude `'host/cli.ts'`)

`tsconfig.host.json`: extends base, `composite: true`, `lib: ["ES2022", "DOM"]` (`storage.ts` names `localStorage` inside functions), `types: ["node"]`, include `["host", "src/host", "src/storage.ts", "src/data.ts", "src/id.ts", "src/types.ts", "src/buildInfo.ts", "src/domain", "src/normalize"]`. If `tsc -b` reports TS6307 for another file, add exactly that file.

**Interfaces:**
- Produces:
  ```ts
  // host/atomicWrite.ts
  export async function writeFileAtomic(path: string, contents: string): Promise<void>
  // host/historyRetention.ts
  export interface HistoryEntry { revision: number; savedAt: string }
  export function revisionsToKeep(entries: readonly HistoryEntry[], now: Date, keepLast = 50, keepDays = 30): Set<number>
  // host/store.ts
  export interface StoredWorkspace { revision: number; schemaVersion: number; savedAt: string; savedBy: DeviceRef | null; data: AtlasData }
  export type SaveOutcome =
    | { kind: 'accepted'; revision: number }
    | { kind: 'clash'; revision: number; recoveryId: string; savedBy: DeviceRef | null }
    | { kind: 'read-only'; store: StoreStatus }
  export interface WorkspaceStore {
    status(): StoreStatus
    current(): StoredWorkspace          // throws if status() === 'unavailable'
    save(input: { baseRevision: number; data: AtlasData; device: DeviceRef }): Promise<SaveOutcome>
    restoreRecovery(input: { id: string; baseRevision: number; device: DeviceRef }): Promise<SaveOutcome | { kind: 'not-found' }>
    restoreLatestHistory(): Promise<boolean>
    preImport(): AtlasData | null
    setPreImport(data: AtlasData | null): Promise<void>
    onRevision(listener: (event: RevisionEvent) => void): () => void
  }
  export async function openStore(dir: string, now: () => Date = () => new Date()): Promise<WorkspaceStore>
  ```

Layout under `dir`: `workspace.json` (`StoredWorkspace`), `pre-import.json`, `history/<revision zero-padded to 8>.json`, `recovery/<id>.json` where the id matches `/^[0-9TZ-]+-[a-z0-9-]{1,64}-(clash|corrupt)$/` (timestamp, device id, kind).

- [ ] **Step 1: Write failing tests** in `tests/hostHistoryRetention.test.ts`:
  - `keeps the last 50 revisions`: with 80 entries over one day, keeps 31–80.
  - `keeps the newest revision of each of the last 30 days`: with one entry per day for 40 days plus 60 today, keeps days −29…−1 (one each), plus today's last 50.
  - `drops days older than 30 that are outside the last 50`.
- [ ] **Step 2: Write failing tests** in `tests/hostStore.test.ts`, each using a fresh `mkdtemp` dir:
  - `starts a missing store at revision 0 with starter data` (`current().revision === 0`, `data.boards.length > 0`), and writes nothing until the first save.
  - `accepts a save at the current revision and bumps it`. The file on disk parses to revision 1, and `history/00000001.json` exists.
  - `clashes on a stale base revision and keeps the rejected document in recovery` — the outcome is `clash` with a `recoveryId`. `recovery/<id>.json` holds the rejected data, `baseRevision`, `device` and `kind: 'clash'`. `workspace.json` is unchanged.
  - `serializes concurrent saves` — `Promise.all` of two `save`s at base 0 → exactly one `accepted` (revision 1) and one `clash`.
  - `notifies revision listeners after the file is written`.
  - `opens read-only when the file is from a newer schema` — seed `workspace.json` with `data.schemaVersion: LATEST_SCHEMA_VERSION + 1`. `status() === 'read-only-too-new'`, `save` → `read-only`, and the file bytes are unchanged afterwards.
  - `refuses to start an unreadable file and moves it to recovery` — seed `'{trunc'`. `status() === 'unavailable'`, `recovery/*-corrupt.json` holds the raw bytes, and `workspace.json` is gone.
  - `restores the latest history revision after corruption` — history r3 present, then corrupt → `restoreLatestHistory()` → `true`, `status() === 'ok'`, `current().revision === 3`.
  - `restoreRecovery saves the recovery copy as a new revision` (revision current + 1, data equals the recovery data).
  - `rejects recovery ids that are not plain names` — `'../workspace'`, `'a/b'`, `''` → `not-found`, and no file read outside `recovery/` (spy on `fs.readFile` or assert by planting a file at the traversal target).
  - `prunes history with revisionsToKeep after each save`.
  - `writeFileAtomic leaves the old file intact when the write fails` — make the temp path unwritable (a directory exists at the temp name) → the call rejects and the original content is unchanged.
- [ ] **Step 3:** `pnpm test tests/hostHistoryRetention.test.ts tests/hostStore.test.ts` → FAIL.
- [ ] **Step 4: Implement.** Serialize `save`, `restoreRecovery`, `restoreLatestHistory` and `setPreImport` through one promise-chain lock in the store. Read through `migrate(raw).tooNew` before `normalizeData`. Write order per save: history file, then `workspace.json`, then notify, then prune.
- [ ] **Step 5:** tests PASS. `pnpm typecheck && pnpm lint` clean.
- [ ] **Step 6: Commit** `feat(host): revisioned workspace store with history and recovery`.

### Task 4: Host HTTP API, events, and dev runner

**Files:**
- Create: `host/events.ts`, `host/api.ts`, `host/cli.ts`, `tests/hostApi.test.ts`
- Modify: `package.json` (devDependency `tsx`; scripts `"host:dev": "tsx host/cli.ts"`)

**Interfaces:**
- Consumes: Task 1 parsers, Task 3 `WorkspaceStore`.
- Produces:
  ```ts
  // host/events.ts
  export interface EventHub { connect(res: ServerResponse, hello: HostInfo): void; broadcast(name: 'revision' | 'host', payload: unknown): void; close(): void }
  export function createEventHub(heartbeatMs = 15_000): EventHub
  // host/api.ts
  export interface HostOptions { store: WorkspaceStore; staticDir: string; buildId: string; hostName: string; port: number; shareBaseUrl: string | null }
  export function createHostHandler(opts: HostOptions): { handle(req: IncomingMessage, res: ServerResponse): void; hostInfo(): HostInfo; close(): void }
  ```

Routes (all JSON responses `Cache-Control: no-store`):

| Method & path | Result |
| --- | --- |
| `GET /api/host` | `HostInfo` |
| `GET /api/workspace` | `WorkspaceEnvelope` (with `preImport`); `503 { reason: 'store-unavailable' }` when unavailable |
| `PUT /api/workspace` | body `SaveRequest` → `SaveResponse`: 200 ok; 409 clash; 409 reload when `buildId` ≠ host's; 423 read-only; 400 invalid (bad shape, or `importData` not ok) |
| `POST /api/recovery/:id/restore` | body `{ baseRevision, buildId, device }` → `SaveResponse`, or 404 |
| `PUT /api/pre-import`, `DELETE /api/pre-import` | 204 |
| `POST /api/store/restore-latest-history` | 200 `{ ok: boolean }` |
| `GET /api/events` | SSE: `host` on connect, `revision` on every write, `: ping` comments |
| `GET` anything else | static file from `staticDir`; unknown non-asset paths → `index.html`; `sw.js` and `index.html` `no-cache` |

Guards, applied before routing:
- `Host` must be `127.0.0.1:<port>` or `localhost:<port>`, otherwise 403.
- Non-GET requests need `Content-Type: application/json` (DELETE excepted), and an `Origin` that is absent or equal to `http://<Host>`. Otherwise 403.
- Bodies over 32 MiB → 413.

- [ ] **Step 1: Write failing tests** in `tests/hostApi.test.ts`. Start a real `http.createServer(handle)` on port 0 with a temp store and a temp static dir containing `index.html`, `sw.js`, `assets/a.js`, and use `fetch`:
  - `GET /api/host returns this host's info` — `parseHostInfo(body)` is not null, and `buildId` matches.
  - `saves, clashes, and refuses a different build` — PUT at base 0 → 200 r1. PUT at base 0 → 409 clash. PUT with `buildId: 'other'` → 409 reload.
  - `rejects a body that is not a workspace` — `{ data: { shops: 1 } }` → 400.
  - `refuses writes from a foreign origin or host` — `Origin: http://evil.test` → 403. `Host: evil.test:<port>` on a GET → 403. A PUT without a JSON content type → 403.
  - `returns 413 for an oversized body` — a 33 MiB body.
  - `never serves outside the static dir` — `GET /../package.json` and `GET /%2e%2e/package.json` → not that file's bytes (404 or the index fallback).
  - `falls back to index.html for app routes` — `GET /boards/x` → the index bytes.
  - `streams a revision event after a save` — open `/api/events` with `fetch` and read the stream. The first event is `host`, and after a PUT a `revision` event with the new revision arrives within 1 s.
  - `serves 503 for an unavailable store and recovers via restore-latest-history`.
- [ ] **Step 2:** run → FAIL.
- [ ] **Step 3: Implement** `events.ts` and `api.ts`. Resolve static paths with `path.resolve(staticDir, '.' + decodedPath)` and refuse any result outside `staticDir + sep`.
- [ ] **Step 4: Implement `host/cli.ts`** with flags `--port` (default 4180), `--store` (default `./.host-store`, gitignored), `--static` (default `dist`), and `--host-name` (default `os.hostname()`). The build id comes from `<static>/build-info.json`; env `SAWDUST_HOST_BUILD_ID` overrides it (for e2e skew tests only). It listens on `127.0.0.1`. `shareBaseUrl: null`. Add `.host-store/` to `.gitignore`.
- [ ] **Step 5: Verify by hand:** `pnpm build && pnpm host:dev`, then `curl -s localhost:4180/api/host` prints HostInfo JSON, and `curl -s -X PUT -H 'Content-Type: application/json' -H 'Origin: http://evil.test' localhost:4180/api/workspace -d '{}' -o /dev/null -w '%{http_code}'` prints `403`.
- [ ] **Step 6:** tests PASS. typecheck, lint and coverage clean.
- [ ] **Step 7: Commit** `feat(host): local HTTP API, event stream and dev runner`.

### Task 5: Persistence seam and boot, local mode only

No visible change. This task moves `App` onto the seam with local mode only and proves it with the
existing suites.

**Files:**
- Create: `src/persistence.ts`, `src/host/device.ts`, `src/host/boot.ts`, `tests/hostBoot.test.ts`, `tests/hostDevice.test.ts`
- Modify: `src/main.tsx`, `src/App.tsx`

**Interfaces:**
- Produces:
  ```ts
  // src/persistence.ts
  export type SaveStatus =
    | { kind: 'local-saved' } | { kind: 'local-failed' }
    | { kind: 'synced'; revision: number } | { kind: 'saving' }
    | { kind: 'read-only'; mode: Exclude<SyncMode, 'live'> }
  export type PersistenceEvent =
    | { type: 'status'; status: SaveStatus }
    | { type: 'replaced'; data: AtlasData; reason: 'remote' | 'clash'; recoveryId?: string; savedBy?: DeviceRef | null }
  export interface WorkspacePersistence {
    readonly mode: 'local' | 'hosted'
    readonly hostName: string | null
    readonly linkBaseUrl: string | null      // where share links point; null = file only
    save(data: AtlasData): void
    loadPreImport(): AtlasData | null
    savePreImport(data: AtlasData): void
    clearPreImport(): void
    restoreRecovery(id: string): void
    restoreLatestHistory(): void
    subscribe(listener: (event: PersistenceEvent) => void): () => void
    dispose(): void
  }
  export function localPersistence(): WorkspacePersistence   // wraps storage.ts; linkBaseUrl = appBaseUrl()
  // src/host/device.ts
  export function deviceRef(storage: Pick<Storage, 'getItem' | 'setItem'>, userAgent: string): DeviceRef
  // src/host/boot.ts
  export const HOSTED_ORIGIN_KEY = 'sawdust-atlas:hosted-origin'
  export const LAST_COPY_KEY = 'sawdust-atlas:host-last-copy'
  export interface BootDeps { fetchJson(path: string, timeoutMs: number): Promise<unknown>; storage: Pick<Storage, 'getItem' | 'setItem'> }
  export type Boot =
    | { mode: 'local'; data: AtlasData }
    | { mode: 'hosted'; host: HostInfo | null; envelope: WorkspaceEnvelope | null; lastCopy: { revision: number; data: AtlasData; pendingUnsent: boolean } | null; syncMode: SyncMode }
  export async function bootWorkspace(deps: BootDeps): Promise<Boot>
  ```
  The `App` prop becomes `{ boot: Boot; persistence: WorkspacePersistence }`.

- [ ] **Step 1: Write failing tests** in `tests/hostBoot.test.ts`:
  - `uses local mode when /api/host answers with HTML` (the Docker/Vite SPA fallback) → `mode 'local'`, data from `loadData`.
  - `uses local mode when the probe fails and this origin was never a host`.
  - `uses hosted mode and remembers the origin when /api/host answers` — `HOSTED_ORIGIN_KEY` is set and `syncMode 'live'`.
  - `stays hosted and read-only when a remembered host is unreachable` → `mode 'hosted'`, `syncMode 'unreachable'`, `lastCopy` from `LAST_COPY_KEY`.
  - `remembered host unreachable with no last copy` → `lastCopy null` and `syncMode 'unreachable'` (the app shows starter data read-only).
  - `probe timeout is 3000 ms` — assert the timeout passed to `fetchJson`.
  - `maps an unavailable store to store-unavailable without fetching the workspace`.
  And in `tests/hostDevice.test.ts`: `deviceRef keeps a stable id` (the second call returns the same id), and `labels iPad, iPhone, Android, Mac` from four sample user agents (`'iPad'`, `'iPhone'`, `'Android device'`, `'Mac'`; anything else `'Browser'`).
- [ ] **Step 2:** run → FAIL.
- [ ] **Step 3: Implement** `device.ts`, `boot.ts` and `localPersistence()`. `localPersistence().save` calls `saveData` and emits `local-saved` or `local-failed`. Its pre-import methods wrap the existing storage functions.
- [ ] **Step 4: Refactor `main.tsx`** to `const boot = await bootWorkspace(browserDeps)`. It picks `localPersistence()` for local boots (hosted boots throw `not yet` in this task), then renders `<App boot={boot} persistence={persistence} />`. Service worker registration is unchanged.
- [ ] **Step 5: Refactor `App.tsx`** so initial data comes from `boot`. The autosave effect calls `persistence.save(data)`. `saveOk` is derived from the latest `SaveStatus` (`kind !== 'local-failed'`). Pre-import goes through `persistence`, and the save-state chip keeps today's exact text in local mode.
- [ ] **Step 6: Verify nothing changed:** `pnpm test && pnpm typecheck && pnpm lint && pnpm test:e2e && pnpm test:e2e:prod` all pass with **no edits to existing specs**.
- [ ] **Step 7: Commit** `refactor: persistence seam and boot with local mode`.

### Task 6: Hosted mode in the app, and the hosted e2e harness

**Files:**
- Create: `src/host/hostedPersistence.ts`, `src/components/HostBanner.tsx`, `playwright.host.config.ts`, `e2e/host/hostFixture.ts`, `e2e/host/hostedSync.spec.ts`
- Modify: `src/main.tsx`, `src/App.tsx`, `src/components/share/ShareDialog.tsx`, `public/sw.js`, `package.json` (`"test:e2e:host": "playwright test -c playwright.host.config.ts"`), `.github/workflows/ci.yml` (run `pnpm test:e2e:host` in the E2E job after `test:e2e:prod`)

**Interfaces:**
- Consumes: Tasks 1, 2, 4 and 5.
- Produces: `export function hostedPersistence(boot: Extract<Boot, { mode: 'hosted' }>, device: DeviceRef, clientBuildId: string): WorkspacePersistence`. It owns one `SyncState` and runs `step` for every event, executing the commands:
  - `put` → `fetch PUT`.
  - `fetchWorkspace` → `GET`.
  - `deliver` → emit `replaced`.
  - `reloadPage` → set `sessionStorage['sawdust-atlas:reloaded-for'] = hostBuildId`, save pending to the last copy with `pendingUnsent: true`, then `location.reload()`.
  - `writeLastCopy` → `LAST_COPY_KEY`.

  If `boot.lastCopy.pendingUnsent` is set, the adapter feeds it as one `edit` after start-up (the skew-reload hand-off, Task 2 note), then clears the flag. `EventSource('/api/events')` feeds `hostSeen`/`remoteRevision`. On error it probes `/api/host` (3 s); a failure gives `connectionLost`. On `visibilitychange` to visible it fetches `/api/workspace` and feeds `fetched` when the revision is newer. `linkBaseUrl` = `host.shareBaseUrl`.
- `e2e/host/hostFixture.ts`: `startHost(opts?: { buildId?: string; storeDir?: string }): Promise<{ url: string; storeDir: string; stop(): Promise<void>; restart(): Promise<void> }>`. It spawns `pnpm host:dev --port <free> --store <tmp>` against the `dist` that the config's `globalSetup` builds once (`pnpm build`).

- [ ] **Step 1: Write the failing e2e** `e2e/host/hostedSync.spec.ts`. Each test calls `startHost()`, opens two browser contexts (the "Mac" and the "tablet") at `url`, and skips the welcome like `dataSafety.spec.ts` does:
  - `an edit on one device appears on the other without a reload` — rename the starter board in A; B's gallery shows the new name within 3 s. Both chips read `Saved on <hostName>`.
  - `edits survive a host restart` — rename in A, `restart()`, reload A; the name persists.
  - `undo history is cleared when another device's change arrives` — edit in B, the change arrives in A, A's Undo button is disabled.
  - `a share dialog in hosted mode offers the file only` — open Share on a board; no link or QR is shown.
- [ ] **Step 2:** `pnpm test:e2e:host` → FAIL.
- [ ] **Step 3: Implement `hostedPersistence.ts`**. Wire `main.tsx` to use it for hosted boots.
- [ ] **Step 4: Wire `App.tsx`.**
  - `commitData` returns without change while `isReadOnly`.
  - On `replaced`: set data and `dataRef`, reset history to `emptyHistory()`, and keep `activeShop`/`activeBoard` when those ids still exist (otherwise the first of each) via `restoreSelection`.
  - The chip shows `Saving…` / `Saved on {hostName}` / `Read-only`.
  - `<HostBanner>` sits below the topbar with the four copy strings from Global Constraints. The clash notice has the Restore button (`persistence.restoreRecovery(id)`), and the store-unavailable banner has `Restore the latest saved version` (`persistence.restoreLatestHistory()`).
  - `ShareDialog` takes `linkBaseUrl: string | null` and shows only the file option when it's `null`.
- [ ] **Step 5: Service worker:** in the `fetch` listener, `return` before `respondWith` when `path.startsWith('/api/')`.
- [ ] **Step 6:** `pnpm test:e2e:host` → PASS, then the full local suites again (`pnpm test:e2e && pnpm test:e2e:prod`) → PASS unmodified.
- [ ] **Step 7: Commit** `feat(host): hosted mode, live refresh, and hosted e2e`.

### Task 7: Read-only, clash, and skew end to end

**Files:**
- Create: `e2e/host/hostedSafety.spec.ts`
- Modify: only what the tests show is wrong.

- [ ] **Step 1: Write the e2e:**
  - `shows the last copy read-only when the host stops` — edit in A, `stop()`. A shows the unreachable banner text (with `{hostName}`) and still shows the edited name. Typing in the board name field doesn't change the stored value (after reload it's still read-only with the same name).
  - `a cold start while the host is down opens the last copy` — `stop()`, reload A. The page loads from the service worker cache, and the banner and last copy appear. This proves `/api/` wasn't served from the SW cache.
  - `an edit in flight when the host drops is sent when it returns` — `page.route('**/api/workspace', r => r.abort())` for one PUT, then `stop()`, unroute, `restart()`. The edit reaches the store (read `workspace.json` in `storeDir`).
  - `a stale device's save clashes, is kept, and can be restored` — block B's `/api/events` with `page.route` so B goes stale. Edit board X in A, then edit board X differently in B. B shows the clash notice naming A's device label and B's view shows A's version. `recovery/*-clash.json` exists. Clicking `Replace what's on the Mac with this device's version` → A shows B's version.
  - `a build mismatch reloads once, then goes read-only` — `startHost({ buildId: 'other' })`. The page reloads once (count `load` events = 2), then shows read-only "update required", with no third load in 5 s.
  - `a newer-schema store opens read-only` — seed `storeDir/workspace.json` with `schemaVersion` = latest + 1 before `startHost`. The too-new banner text is shown, and the file bytes are unchanged after an attempted edit.
- [ ] **Step 2:** `pnpm test:e2e:host` → fix until PASS. Every fix gets a unit test in the owning module (machine, store or api) first.
- [ ] **Step 3:** Full gate: `pnpm typecheck && pnpm lint && pnpm test:coverage && pnpm build && pnpm test:e2e && pnpm test:e2e:prod && pnpm test:e2e:host`.
- [ ] **Step 4: Commit** `test(host): read-only, clash and skew end to end`.

### Task 8: Docs and plan status

**Files:**
- Modify: `CLAUDE.md` (commands: `host:dev`, `test:e2e:host`. Architecture: one paragraph on `host/`, `src/host/` and the persistence seam. Coverage paths. CI E2E job), `docs/plans/PRODUCT_PLAN.md` (DATA-005 and DATA-006 → 🟡 Partial "local host store and sync; Mac app is phase 2". UX-005 → note the hosted states. Link the spec), `docs/specs/2026-12-06-mac-host-app-design.md` (status line: phase 1 implemented, PR link)

- [ ] **Step 1:** Make the edits. Each statement must be checkable against the code that landed.
- [ ] **Step 2:** `pnpm lint` (no markdown lint exists; just re-read the diff per L-0038).
- [ ] **Step 3: Commit** `docs: Mac host phase 1 status`.

---

## Out of scope for this phase (owned later)

- The Electron shell, the Mac window and the "Bring in your projects" first-run offer → phase 2.
- LAN listening, HTTPS, Bonjour, pairing tokens, device names, Origin checks for LAN addresses → phase 3.
- Install guide and tablet guide rewrite → phase 4.
