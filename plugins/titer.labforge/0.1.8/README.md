# LabForge plugin for Titer

Connect Titer to your lab's on-prem LabForge server, from inside Titer.
This is the scientist-facing surface of LabForge: the web console stays
the PI/admin surface, the Node Agent stays the compute driver, and this
plugin is the scientist's home for runs.

**Release candidate 0.1.8.** When a submission opens a run already shown
in My runs or returns a different experiment name, the plugin identifies
the existing run. Check its name and ID before importing a prior result.
The picker shows the latest published
version of each method across all pages. A newer draft stays hidden.
Run the workflow with a Rust LabForge
server that has the approved-table endpoint. The plugin uses Titer
plugin API 3.0 and LabForge API v1. Direct import requires a Titer host
with project actions wired into the plugin dispatcher. Pairing remains
in memory for the session.

## What the plugin does

1. **Pair** — confirm the configured server shown in the panel, then
   enter the pairing code and corresponding LabForge user ID from your
   lab admin. Admins issue codes in the web console under Admin → Users
   → "Issue pairing code". Each code can be used once and expires after
   15 minutes. The plugin exchanges the code and user ID for a token
   scoped to your roles on that server.
2. **Submit a run** — pick a published assay template, name the
   experiment, pick the plate-reader file (CSV, XLSX, TXT, or a Prism
   file: .prism/.pzfx), one click. Files over 500 MB are refused
   before they are read. The file uploads to LabForge; you get the Run
   back immediately and its status is watched live.
3. **Track status live** — the Run shows a plain-language state line
   (`Uploaded → QC passed → Planned → Executing → In review`), polled
   on a 5s → 10s → 20s → 30s backoff, your own runs only, stopping at
   terminal states (results ready / on hold / failed). The run list
   and selected detail show the same status. A held run
   names the reason and who acts next; a Prism (`.prism`/`.pzfx`)
   upload shows distinctly as "Handed to Titer for import…".
4. **Results** — choose **Import approved table into Titer** when the
   run is packaged. Choose where to save the CSV. Titer creates a new
   table in the open project, named for the LabForge run and package
   version. If the import fails after saving, the panel shows the CSV
   path for manual import. Download the full evidence ZIP from the
   LabForge web console.

What it never does: it never touches FCS or flow data (that is
Titer-side — FlowJo module + import path), never runs analyses in
your project, creates a new table on import, never modifies existing analyses, never reads other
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

`plugin.json` declares id `titer.labforge`, version `0.1.8`,
apiVersion `"3.0"`, author `LabForge`, licence Proprietary, entry
`index.js`, minAppVersion `"2.0.9"` (Titer 2.0.7 introduced the
scoped plugin fetch and table import commands; Titer 2.0.9 added
the multipart encoding needed for run submission).
**LabForge API version pinned: v1** (`labforgeApiVersion: "1"` in
the manifest). The plugin speaks LabForge API v1 only; a LabForge
server on API v2 must keep serving v1, or this plugin ships a new
major version. **networkHosts** allows `https://labforge.smitpatel.net` and
`https://labforge-staging.smitpatel.net`. Select the intended server
when pairing. Each session uses one server.

Permissions declared (all four are used; nothing undeclared is ever
called — the plugin's own suite checks this):

| Permission | Plain language (what Titer shows at install) | What the plugin uses it for |
|---|---|---|
| `network` | Access the network (off unless you approve it) | Talking to the paired LabForge server only, through the Titer fetch command. Host-scoped since Titer 2.0.7: `networkHosts` narrows it to two approved origins, and the host denies any other origin fail-closed. |
| `read-table` | Read the open table | Showing which project/results will land in (open table name + columns). Read-only; a failure here is guidance ("no table open"), never a blocker. |
| `save-file` | Save files and export results through Titer | Saving the approved CSV to the path you choose. |
| `import-data` | Import data into the open project | Creating a new Titer table from the approved CSV. |

Not declared, never used: `run-analysis`, `write-analysis`. The
plugin never runs or creates analyses in your project.

## Dependencies on Titer

### R1 — Host-scoped network fetch and multipart uploads

Titer restricts the plugin to the origins declared in `networkHosts`.
Titer 2.0.9 and later encode the plugin's multipart file submission.
The web console also supports run submission and tracking.

### R2 — Import into the open project

The plugin's `titer.saveFile` saves the approved CSV to a user-selected
path and `titer.importData` creates a new table. The table name carries
the run ID and package version. Evidence ZIPs, figures, and methods
remain available from **Results** in the web console.

### R3 — Plugin secure storage (keychain-backed)

**Landed in Titer 2.0.7 (host side).** The catalogue now has
`titer.secureGet` / `titer.secureSet` / `titer.secureDelete`
(integration diff 2, `src/plugins/capabilities.ts`, permission
`secure-storage`), served by a keychain-backed host handler
(`src/plugins/secure-storage.ts`, service
`net.smitpatel.helix.plugin-storage`, entries bound to the plugin
id) and registered as Tauri commands in `src-tauri/src/main.rs`
(integration diff 4: `cloud::plugin_secure_get/set/delete`).

**The plugin does not request secure storage.** This plugin's manifest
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
again". Persistent sign-in also needs durable, revocable server sessions.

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
(published only), and `GET /results-packages/{id}/approved-table`.
The approved-table endpoint returns `{ run_id, package_id, version,
data_base64 }` for the current released package. It applies package-read
permissions, verifies the CSV hash and records the retrieval in the audit
log. The web console retrieves the full evidence ZIP using
`GET /results-packages/{id}/download`.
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

## Host contract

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
  contentType, dataBase64 }] } }`, which the host encodes as
  multipart form data on Titer 2.0.9 and later.
- `titer.saveFile({ filename, dataBase64, contentType })` resolves
  with `{ path }`.
- `titer.readColumns()` with no arguments reads the open table's
  columns (the panel uses it read-only to name the target project);
  it resolves with `{ tableName, name, columns }` where `columns`
  is `Array<{ id, name }>`.
- `titer.importData({ path, name? })` imports a data file into the
  open project and resolves with `{ project_id, table_id, name,
  table_type, rows, data_columns, notes }`.
- `titer.secureGet / secureSet / secureDelete` read, save and forget
  a keychain-backed value bound to this plugin id (host diffs 2 and
  4; see R3).

## Failure behaviour (the rule, everywhere)

Every failure shows the server's plain-language message plus the
next step — never a silent spinner, never a bare error code. The
mappings live in `explainFailure()` in `index.js`:

- server unreachable → "Check you are on the lab network (or VPN)
  and the server address is right."
- 401 → access revoked/expired → new pairing code from your admin.
- 403 → your role does not allow that → ask your admin.
- 404 on pairing → server predates pairing.
- 413 → file over the 500 MB limit.
- 5xx → server problem → try again in a few minutes.
- QC hold / import failure → the server's (or Titer's) message
  verbatim, plus "re-upload, or export as CSV and upload that".

If the host shapes differ, only `callBridgeFetch()` (the single
network call site), `downloadResults()` and `refreshOpenProject()`
in `index.js` need to change — the rest of the plugin is untouched.

## What is NOT in this plugin

- No ingest dialects and no FCS ingest — LabForge ingest stays
  plate-reader (ELISA). FlowJo tables and FCS files are Titer-side.
- No LabForge server code, Node Agent code, or Titer code is
  bundled, linked, vendored or imported. The bundle is the plugin's
  own UI + a LabForge HTTP API client only (enforced by the licence
  scan, `scripts/license-scan.sh`).
- No web console, no durability, no admin functions. Review and
  sign-off happen in the web console.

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

On Titer 2.0.23, the manifest validator should accept the official
`titer.labforge` ID, both declared HTTPS origins, and all four permissions.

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
node --check plugin/index.js
node --test scripts/test-plugin-*.cjs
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
