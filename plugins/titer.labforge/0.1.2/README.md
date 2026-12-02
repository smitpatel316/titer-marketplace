# LabForge plugin for Titer

Connect Titer to your lab's on-prem LabForge server, from inside Titer.
This is the scientist-facing surface of LabForge (UX plan §8): the web
console stays the PI/admin surface, the Node Agent stays the compute
driver, and this plugin is the scientist's home for runs.

**Status: 0.1.1, working on Titer 2.0.7+.** The plugin is written
against the published Titer plugin API (API 3.0) and the LabForge API
v1. The three Titer-side capabilities it needs (R1–R3 below) have
landed in Titer 2.0.7 (shipped Nov 28, 2026): the plugin installs
from the marketplace, and pairing, run listing, live status tracking
and results download work. **Titer 2.0.7 or later is required** — on
earlier 2.x the marketplace install is refused (see below), and the
degraded behaviour described under R1–R3 is the pre-2.0.7 story.
Two follow-ups remain in plugin 0.1.1: it does not yet call the new
`titer.importData` or secure-storage commands (results still come
back via download-to-disk; the pairing token still lives in memory
for the session), and file upload needs the host to encode the
plugin's multipart body, which the shipped host fetch does not do
yet (see R1). Nothing here works around the Titer plugin API.
Server-side pairing (`POST /auth/pair`) exists on LabForge main —
the 0.1.1 fix aligns the plugin with its real contract
(`{ code, user_id }`, unpair via `POST /auth/unpair`).

## What the plugin does

1. **Pair** — first time only, about 2 minutes, admin-guided. Enter
   the lab's LabForge server address (`https://labforge.smitpatel.net`
   — the only origin the plugin is allowed to talk to, per
   `networkHosts` in plugin.json), the one-time pairing code your lab
   admin issued in the web console (Admin → Users → "Issue pairing
   code"), and your LabForge user ID — the code is bound to one user,
   so the server requires the user ID it was issued for (the admin
   reads it off the issue response). The code is single-use and lasts
   15 minutes. The plugin exchanges code + user ID for a per-user
   token scoped to your roles.
2. **Submit a run** — pick a published assay template, name the
   experiment, pick the plate-reader file (CSV, XLSX, TXT, or a Prism
   file: .prism/.pzfx), one click. Files over 500 MB are refused
   before they are read.
   The file uploads to LabForge (`POST /uploads`); you get the Run
   back immediately and its status is watched live.
3. **Track status live** — the Run shows a plain-language state line
   (`Uploaded → QC passed → Planned → Executing → In review`), polled
   on a 5s → 10s → 20s → 30s backoff, your own runs only, stopping at
   terminal states (results ready / on hold / failed). A held run
   names the reason and who acts next; a Prism (`.prism`/`.pzfx`)
   upload shows distinctly as "Handed to Titer for import…".
4. **Results** — once a run is approved and packaged, download the
   results package (figures PNG/SVG, stats CSV, methods note) to disk
   and open it in Titer with one click ("Open in Titer"), or through
   Titer's normal File → Import. Download-to-disk is the path in
   0.1.1; direct import into the open project (R2) is the next
   plugin release, now that the host command exists.

What it never does: it never touches FCS or flow data (that is
Titer-side — FlowJo module + import path), never runs analyses in
your project, never modifies existing analyses, never reads other
projects, never spawns a process or opens a socket, and never talks
to anything except the one LabForge server you paired with, over
HTTPS, through the Titer plugin API.

## Files

| File | What it is |
|---|---|
| `plugin.json` | The Titer manifest: id, name, version, plugin API version, author, licence, declared permissions, entry point. |
| `index.js` | The whole plugin: panel UI + LabForge HTTP API client. Plain JS, no dependencies, no imports. Only the closed `titer.*` command catalogue is used (see below). |
| `README.md` | This file. |

## Manifest and permissions, in plain language

`plugin.json` declares:

- **id** `titer.labforge` — the `titer.` namespace, for the official
  LabForge plugin. **Resolved in Titer 2.0.7:** the published
  validator (`src/plugins/manifest.ts`) now carries an
  `OFFICIAL_PLUGIN_IDS` exception listing `titer.labforge`
  (integration diff 1), so this id validates and the plugin installs
  from the marketplace on 2.0.7+. On earlier 2.x the validator still
  rejects every `titer.` id as "reserved for first-party plugins",
  so the plugin cannot install there. LabForge is a first-party /
  official plugin by design (UX plan §8.1); the id is kept as
  `titer.labforge` deliberately — it is the name the marketplace
  listing uses. (The verified-publisher slot exists in the scorecard
  (`src/plugins/scorecard.ts`, 15 points for `publisherVerified`),
  but the marketplace listing schema carries no such field and
  nothing in Titer sets it — the exception, not the marker, is what
  landed.)

- **Install-path blocker — resolved in Titer 2.0.7 (was found on
  re-check, Nov 25, 2026):** Titer's loader
  (`src/plugins/loader.ts`, `parsePluginPackage`) used to reject any
  plugin whose `plugin.json` lists no analysis under `analyses` —
  and the marketplace install path (`src/marketplace/store.ts`) goes
  through the loader. This plugin is a UI panel, not an analysis, so
  it carries no `analyses`. The loader now treats an absent
  `analyses` as `[]` (integration diff 3, loader B5): a UI-only
  plugin installs as long as it names an entry file, which this one
  does (`entry: index.js`). On earlier 2.x the old loader rule still
  refuses it.
- **version** `0.1.1`, **apiVersion** `"3.0"` (Titer plugin API 3.0),
  **author** `LabForge`, **license** `Proprietary — LabForge
  commercial licence` (recorded verbatim by the marketplace; Titer
  never judges licences), **entry** `index.js`,
  **minAppVersion** `"2.0.0"` — the first Titer app version shipping
  plugin API 3.0 (the 2.0 base `d29cb6c` contains `src/plugins/`).
  The effective floor is 2.0.7: the host capabilities this plugin
  needs (R1–R3) shipped there, and on earlier 2.x the marketplace
  install is refused on the id and loader rules anyway. The floor
  stays `"2.0.0"` (the plugin API floor); the 2.0.7 requirement is
  stated here rather than by raising it.
  (0.1.0 shipped `"3.0.0"` here, conflating the plugin API major
  with the app version; Titer's `pluginIncompatibility` compares it
  against the app version, so `"3.0.0"` marked the plugin
  incompatible on every shipped Titer, including 2.0.0. Fixed in
  0.1.1.)
- **LabForge API version pinned: v1** (`labforgeApiVersion: "1"` in
  the manifest — an extra key the Titer validator ignores). The
  plugin speaks LabForge API v1 only (`/api/v1/...`). A LabForge
  server on API v2 must keep serving v1, or this plugin ships a new
  major version. The plugin never silently speaks a changed API.
- **networkHosts** `["https://labforge.smitpatel.net"]` — the only
  server origin the plugin's host-scoped fetch may talk to (Titer
  plugin API 3.0 `networkHosts`, validated as an origin). The plugin
  never fetches any other origin.

Permissions declared (all four are used; nothing undeclared is ever
called — the plugin's own suite checks this):

| Permission | Plain language (what Titer shows at install) | What the plugin uses it for |
|---|---|---|
| `network` | Access the network (off unless you approve it) | Talking to the paired LabForge server only, through the Titer fetch command. Host-scoped since Titer 2.0.7 (see R1): the manifest's `networkHosts` narrows it to the single paired origin, and the host denies any other origin fail-closed. |
| `read-table` | Read the open table | Showing which project/results will land in (open table name + columns). Read-only; a failure here is guidance ("no table open"), never a blocker. |
| `save-file` | Save files and export results through Titer | Downloading the results package to disk. |
| `open-link` | Open links in your browser | "Open in Titer" — handing the downloaded results file to Titer's normal import. |

Not declared, never used: `run-analysis`, `write-analysis`. The
plugin never runs or creates analyses in your project.

## Dependencies on Titer (R1–R3) — landed in 2.0.7

These were Titer-side feature requests from the Lane 1 verdict
(`docs/PLUGIN_SDK_VERDICT.md`). All three landed in Titer 2.0.7
(integration diffs 1–5, merged as `bbfdbb80`, shipped Nov 28,
2026). The plugin does not work around any of them. Each section
below states what landed, what plugin 0.1.1 does with it, and —
labelled as such — the pre-2.0.7 behaviour, for anyone still on an
earlier Titer.

### R1 — Host-scoped network fetch + wire the webview into the app

**Landed in Titer 2.0.7.** Host-scoped fetch exists
(`src/plugins/host-fetch.ts`, integration diff 1): `titer.fetch` is
served by a host handler that only fetches origins declared in the
plugin manifest's `networkHosts` (validated as origins in
`src/plugins/manifest.ts`), and the host router is wired into the
app (integration diff 5: `src/plugins/plugin-host.ts` builds the
router with the app's real seams, `src/plugins/plugin-host-view.tsx`
mounts it in a plugin-panel dialog when the plugin is enabled).
`createPluginHostRouter` has its app caller now, and plugin JS
executes in the shipped app's Isolation webview frame. Pairing,
run listing, status polling and results download all go through
this fetch and work on 2.0.7+.

**Known gap (follow-up, not yet fixed): file upload.** The plugin
sends a run's file as `body: { multipart: { fields, files: [...] } }`
through `titer.fetch`, but the shipped host fetch handler does not
encode a multipart body — it JSON-stringifies any non-string body
(`src/plugins/host-fetch.ts`, `validateHostFetchArgs`). The LabForge
server's `POST /uploads` requires a real multipart form
(`ParseMultipartForm`), so an upload from plugin 0.1.1 on Titer
2.0.7 is refused with a 400 ("That upload couldn't be read"). JSON
GET/POST calls (pair, list, status, retry) and the base64 results
download are unaffected. Until the host encodes the plugin's
multipart shape (or the plugin changes how it uploads), submit a
run from the web console instead — pairing, tracking and results
in the plugin still work.

**Pre-2.0.7 story:** only a broad, unscoped `titer.fetch` existed
(permission `network`), with no host scoping, and
`createPluginHostRouter` had no app caller — a granted `titer.fetch`
failed closed with "No host handler". Plugin JS did not execute in
the shipped Titer app yet (the M5 webview was tested library code,
not wired product). Every network call failed closed. Pairing,
submitting, listing runs and status checks all showed: "Titer cannot
reach your lab server yet — the plugin network update has not landed
in Titer. Connect your lab server once the Titer update lands." The
panel, the pairing form and the run list still rendered; nothing
pretended to be connected.

### R2 — Import-into-open-project command

**Landed in Titer 2.0.7 (host side).** The closed command catalogue
now has `titer.importData` (integration diff 2,
`src/plugins/capabilities.ts`, permission `import-data`), served by
a host handler (`src/plugins/host-import.ts`) that takes
`{ path, name? }` and dispatches the app's `import-data-file` seam
for CSV/TSV/TXT/DAT/PRN/XLSX into the open project. There is still
no figure-import seam for PNG/SVG.

**Plugin 0.1.1 does not call it yet.** This plugin's manifest does
not declare the `import-data` permission and `index.js` never calls
`titer.importData`, so on 2.0.7 results still come back the 0.1.1
way: download-to-disk (the results package zip, via the `save-file`
command) plus one-click "Open in Titer" (via `open-link`), which
hands the saved file to Titer's normal import. The panel always
shows the saved path and the manual steps (Titer → File → Import →
pick the file) beside the button, so the results are never stuck
behind a dead button. Direct import into the open project — ideally
as editable figures, per Mansi's requirement — is the next plugin
release, now that the host command exists; the download fallback
stays as the offline path.

**Pre-2.0.7 story:** the closed command catalogue had no import
command. The nearest commands (`createAnalysis`, `saveFile`,
`exportResults`) did not import tables or figures. Titer had an
internal import seam (`import-data-file` for CSV/TSV/XLSX,
`import-prism` for Prism files) but it was not exposed to plugins,
and there was no figure-import seam for PNG/SVG at all.

### R3 — Plugin secure storage (keychain-backed)

**Landed in Titer 2.0.7 (host side).** The catalogue now has
`titer.secureGet` / `titer.secureSet` / `titer.secureDelete`
(integration diff 2, `src/plugins/capabilities.ts`, permission
`secure-storage`), served by a keychain-backed host handler
(`src/plugins/secure-storage.ts`, service
`net.smitpatel.helix.plugin-storage`, entries bound to the plugin
id) and registered as Tauri commands in `src-tauri/src/main.rs`
(integration diff 4: `cloud::plugin_secure_get/set/delete`).

**Plugin 0.1.1 does not call them yet.** This plugin's manifest
does not declare the `secure-storage` permission and `index.js`
never calls the secure commands, so on 2.0.7 the pairing token
still lives **only in memory, for this Titer session**. It is never
written to disk, to a project file, to the console, or to any log.
Closing Titer forgets the token — pairing again next session is
expected until the plugin adopts secure storage. Unpairing deletes
the token from memory immediately and asks the server to revoke it;
the local delete always runs even if the revoke call fails. A
revoked token fails with "Your access was revoked or your session
expired — ask your lab admin to issue a new pairing code, then pair
again", not a generic error. Persisting the token in the keychain
is the next plugin release, now that the host commands exist.

**Pre-2.0.7 story:** no `storage:secure` permission and no plugin
secure-storage command existed. OS-keychain storage existed in
Titer's Rust code only for cloud storage, not exposed to plugins.

## Server-side dependency: pairing (LabForge Phase A, step 5)

The plugin speaks LabForge API v1 endpoints that exist on LabForge
main today: `POST /uploads` (multipart: `template_id`,
`experiment_name`, `notes`, `file`; 500 MB limit; 202 with the
Upload, whose `run_id` is the Run to poll), `GET /runs` (filtered to
your own runs via `?uploader=`), `GET /runs/{id}`, `GET
/runs/{id}/qc-flags`, `POST /runs/{id}/retry`, `GET /templates`
(published only), `GET /results-packages/{id}/download` (zip).
Run states polled: `UPLOADED, IMPORTING, PLANNED, QUEUED, RUNNING,
QC, REVIEW, APPROVED, PACKAGED, HELD, FAILED`. Polling stops at
`PACKAGED` (results ready), `HELD` (needs a human — retry offered)
and `FAILED`. There is no `GET /runs/{id}/status` lightweight poll
endpoint; the plugin polls `GET /runs/{id}` and tolerates a status
endpoint if one appears later, but never requires it. Errors come
back as `{ message, error, code }`; the plugin shows `message`
verbatim plus a next step.

**Pairing (shipped — verified live Nov 25, 2026 against the
Pi instance at `de35455`):** `POST /auth/pair` exchanges a
single-use, 15-minute pairing code for a per-user token. It takes
`{ code, user_id }` — the code alone is a 400 (`"code and user_id
are required"`); an unknown code is a 401. Unpairing is `POST
/auth/unpair` (bearer token on the request). There is **no** `POST
/auth/revoke` endpoint — 0.1.0 called it; 0.1.1 calls `/auth/unpair`.
The plugin never falls back to the P0 static token. (The earlier
draft of this section said pairing did not exist on the server yet;
that was true when written — `POST /auth/pair` has since landed in
`control-plane/internal/httpapi/auth_handlers.go`, and the live Pi
answers it.)

## Host contract (implemented in Titer 2.0.7)

The published SDK pins command names and permissions, and the
shipped integration (diffs 1–5, Titer 2.0.7) now pins the argument
shapes too. The contract below is the implemented one, verified
against the integration code — it is no longer assumed:

- `titer.fetch({ url, method, headers, body, responseType })`
  resolves with `{ status, body }` (body parsed JSON when the server
  sent JSON). A non-2xx status is NOT an error: the result is
  returned as-is and the plugin turns it into its own failure with
  the server's message. Only a transport failure (DNS, refused,
  timeout) throws. Binary download: `responseType: "arraybuffer"`
  yields a base64 string body plus `bodyEncoding: "base64"`. The
  host caps responses at 25 MB and times out at 60 s; it never
  proxies CONNECT / TRACE, and it refuses the `Cookie` header (and
  other hop-by-hop headers) — `Authorization` with the plugin's own
  pairing token is allowed. File upload: the plugin sends
  `body: { multipart: { fields, files: [{ field, filename,
  contentType, dataBase64 }] } }` — **but the shipped host does not
  encode a multipart body** (it JSON-stringifies any non-string
  body), so uploads fail at the server today; see R1.
- `titer.saveFile({ filename, dataBase64, contentType })` resolves
  with `{ path }`.
- `titer.openLink({ url })` opens the URL (here, the saved file).
- `titer.readColumns()` with no arguments reads the open table's
  columns (the panel uses it read-only to name the target project);
  it resolves with `{ tableName, name, columns }` where `columns`
  is `Array<{ id, name }>`.
- `titer.importData({ path, name? })` imports a data file into the
  open project (host diff 2; the plugin does not call it in 0.1.1 —
  see R2). It resolves with `{ project_id, table_id, name,
  table_type, rows, data_columns, notes }`.
- `titer.secureGet / secureSet / secureDelete` read, save and forget
  a keychain-backed value bound to this plugin id (host diffs 2 and
  4; the plugin does not call them in 0.1.1 — see R3).

If the host shapes differ, only `callBridgeFetch()` (the single
network call site), `downloadResults()` and `refreshOpenProject()`
in `index.js` need to change — the rest of the plugin is untouched.

## Failure behaviour (the rule, everywhere)

Every failure shows the server's plain-language message plus the
next step — never a silent spinner, never a bare error code. The
mappings live in `explainFailure()` in `index.js`:

- server unreachable → "Check you are on the lab network (or VPN)
  and the server address is right."
- 401 → access revoked/expired → new pairing code from your admin.
- 403 → your role does not allow that → ask your admin.
- 404 on pairing → server predates pairing (see above).
- 413 → file over the 500 MB limit.
- 5xx → server problem → try again in a few minutes.
- QC hold / import failure → the server's (or Titer's) message
  verbatim, plus "re-upload, or export as CSV and upload that".

## What is NOT in this plugin

- No ingest dialects and no FCS ingest — LabForge ingest stays
  plate-reader (ELISA). FlowJo tables and FCS files are Titer-side.
- No LabForge server code, Node Agent code, or Titer code is
  bundled, linked, vendored or imported. The bundle is the plugin's
  own UI + a LabForge HTTP API client only.
- No web console, no durability, no admin functions. Review and
  sign-off happen in the web console (or the plugin's review view,
  when the review queue API is wired — not in 0.1.0).

## Validation

### Manifest

Validate `plugin.json` against the published Titer manifest schema
(`src/plugins/manifest.ts`, `validatePluginManifest` — required
fields, `apiVersion "3.0"`, permission names within the eight-name
allowlist, id shape). With a Titer checkout:

```sh
# from the Titer repo root
npx tsc src/plugins/manifest.ts --outDir /tmp/titer-manifest-check \
  --module commonjs --target es2020
node -e "
const { validatePluginManifest } = require('/tmp/titer-manifest-check/manifest.js');
const fs = require('fs');
const m = JSON.parse(fs.readFileSync('plugin/plugin.json', 'utf8'));
console.log(JSON.stringify(validatePluginManifest(m), null, 2));
"
```

**Expected on Titer 2.0.7:** no errors — the manifest validates
clean. The `titer.` id passes via the `OFFICIAL_PLUGIN_IDS`
exception, all four permissions are within the eight-name allowlist
(`import-data` and `secure-storage` joined the original six in diff
1), `networkHosts`
passes origin validation, and `version` `0.1.1` parses. Do not
"fix" the id by renaming the plugin — the id is the marketplace
identity. (Recorded run, Nov 28, 2026, against the shipped
integration tip `268cd112`: the marketplace gates in
`~/workspace/titer-marketplace-labforge-prep/verify-package.mts`
report manifest VALID, loader parse clean (`analyses: []`,
warnings `[]`), `runPluginGates` passed with 0 errors — one
expected `fetch` warning at `index.js:223` — and the own suite
12/12. The earlier Nov 24 run's single error, the `titer.` id
reservation, is the error this release clears.)

### Marketplace gates (static scan + own suite)

Run the real gates headlessly from a Titer checkout
(`src/plugins/gates.ts`, entry `runPluginGates`): manifest gate,
static dangerous-pattern scan over `index.js`, own-suite gate (runs
the plugin's `verifyLabForgePlugin()`), license gate (recorded
verbatim). The scan flags bare network calls as errors unless
`network` is declared (warning if declared); this plugin's only
network call is the single `titer.fetch` call site in
`callBridgeFetch()` in `index.js`, so the scan reports at most that one warning.
The plugin's own suite (`verifyLabForgePlugin()` in `index.js`,
exposed as `labforgePlugin.verifyLabForgePlugin()`) is pure — no
network, no Titer calls — and checks: API version pinned to v1;
poll backoff 5s → 10s → 20s → 30s; polling stops only at PACKAGED /
HELD / FAILED; every run state and hold reason has a
plain-language line; every failure explains itself with a next step;
only closed-catalogue commands and allowlisted permissions are used;
clearing the session deletes the in-memory token; run listing is
scoped to the scientist's own runs.

### Smoke check (loads / parses)

```sh
node --check plugin/index.js   # syntax
node -e "
const fs = require('fs');
const vm = require('vm');
vm.runInThisContext(fs.readFileSync('plugin/index.js', 'utf8'), { filename: 'plugin/index.js' });
const v = globalThis.labforgePlugin.verifyLabForgePlugin();
console.log(v.checks.join('\n'));
if (!v.ok) process.exit(1);
"
```

The plugin file is a plain script (no imports/exports), so it loads
in Node for the suite and in the Titer Isolation webview frame
(`window.titer` bridge) alike. In Node there is no `window.titer`,
so only the pure checks run there — the network/client functions
reject with a plain-language message instead of crashing.
