# LabForge plugin for Titer

Connect Titer to your lab's on-prem LabForge server, from inside Titer.
This is the scientist-facing surface of LabForge: the web console stays
the PI/admin surface, the Node Agent stays the compute driver, and this
plugin is the scientist's home for runs.

**Release candidate 0.1.25.** Import an approved CSV directly into a
confirmed Titer project. Keep a separate CSV copy if you want one. A linked import needs the server's CSV
digest and a Titer build with release references. Older combinations
still import a table and show **Source unknown**. The plugin uses Titer
plugin API 3.0 and LabForge API v1.

## Work beside the current table

On a compatible Titer build, choose **LabForge** beside **Linked Sheets** to open the workspace panel. With several enabled panels, use **Extensions**. The marketplace dialog still works. Closing the panel or switching project tabs ends its local session. Resolve any pending import first on a shared computer.

To submit a raw 96-well table, select the table, choose the published sandwich ELISA method and select **Use selected Titer table**. Confirm the table name and dimensions in Titer. A compatible table contains exactly one row per well A1 through H12 and just two fields, **well** and **value**. A blank Titer title column is allowed. Exclusions, summary data, calculated fields, groups, duplicate wells, empty readings and additional fields block capture. Titer keeps unrelated sheets and file paths local.

1. Check the account, lab, origin, method version and readings. Titer shares the selected values with the panel on confirmation. **Preview plate** sends the two-column CSV to the server. The plugin checks the returned file digest and all 96 readings.
2. **Submit run** sends the same CSV with the preview fingerprint, experiment name and a source note containing the local revision and hashes. The source note describes the client capture. It cannot authenticate a Titer project or approve local edits. An edit before submission requires recapture.
3. If the response is lost, choose **Retry upload**. The same key identifies the same submission within the signed-in server account. A deliberate new run has its own key. After a restart check **My work** before submitting again.
4. For assigned work, choose **Open review in browser** and verify the site in Titer. Sign in to LabForge there. The server checks the active reviewer and current assignment. If the host lacks this feature or access is denied, use the copyable link. No token goes into the link.

## Test the workspace in a browser

Testing follows the LabForge standard in `docs/testing.md` (smallest disproving test first, environment labels, report format). This check is `simulated-browser`; the lost-reply check below is `in-process-server`. Neither qualifies the installed desktop.

Use the [Titer workspace candidate](https://github.com/smitpatel316/Titer/blob/e7a6b6c471f9d8c6e54e1de7b934b10da67e87d4/docs/workspace-extensions.md) with its dependencies and Playwright Chromium installed. From that Titer checkout, start the web app and keep it running across iterations.

```sh
npm run web -- --host 127.0.0.1 --port 4169 --strictPort
```

From the LabForge checkout, pass the path to the same Titer checkout.

```sh
node scripts/e2e/companion-smoke.cjs /path/to/Titer
```

Run both themes before handing off panel changes: repeat with `LABFORGE_PANEL_THEME=light` (default dark), or loop `for theme in dark light; do LABFORGE_PANEL_THEME="$theme" node scripts/e2e/companion-smoke.cjs /path/to/Titer; done`. Set `LABFORGE_PANEL_PORT` if 4169 is taken by another checkout — verify the process and checkout behind an occupied port before reusing it. The check compares button sizing with Titer, verifies the primary action on hover and checks for horizontal overflow. It runs the real plugin code under a temporary example ID in Titer's browser host. It selects a synthetic table, confirms capture, checks the 96 readings and compares the bytes sent for preview and submission. The script prints a screenshot directory. Stop the web app after the check. Native commands and LabForge responses are simulated. A signed installation, desktop permissions, server processing and approval need separate qualification.

### Exercise the server and retry a lost response

With the same Titer web app running, start this opt-in check from the LabForge checkout. Set an absolute Titer checkout path.

```sh
cd rust-backend
TITER_E2E_CHECKOUT=/path/to/Titer cargo test --locked -p labforge-server --test runs titer_companion_retries_the_same_snapshot -- --ignored --nocapture
```

Chromium sends the actual multipart requests from Titer to LabForge's in-process test server over a private pipe. After the first upload succeeds, the test substitutes an error for the reply and clicks **Retry upload**. It requires identical submission keys, one stored run, a matching source digest and a visible **Plan ready** status. The test uses a synthetic identity and temporary data. It exercises preview, submission and retrieval. It does not pair a real account, run a worker or approve results.

## What the plugin does

1. **Pair** — confirm the configured server shown in the panel, then
   enter the pairing code and corresponding LabForge user ID from your
   lab admin. Admins issue codes in the web console under Admin → Users
   → "Issue pairing code". Each code can be used once and expires after
   15 minutes. The plugin exchanges the code and user ID for a token
   scoped to your roles on that server. **Shared computer** is the
   default for a new pairing. It keeps sign-in and pending import
   confirmations in memory only. With a private OS account you can
   choose **Personal computer** and optionally **Remember me on this
   computer**.
2. **Submit a run** — choose the assay template and enter an experiment
   name. **Published version** always shows the exact method version
   that will be used; when more than one version is published, choose
   it there. The newest is selected initially. Draft and deprecated
   versions stay hidden. Choose a CSV, XLSX, TXT, .prism or .pzfx file.
   Files over 500 MB are refused before reading. Select **Preview plate**
   when offered, then **Submit run**.
3. **Track status live** — the Run shows a plain-language state line
   (`Uploaded → QC passed → Planned → Executing → In review`), polled
   on a 5s → 10s → 20s → 30s backoff, your own runs only, stopping at
   terminal states (results ready / on hold / failed). The run list
   and selected detail show the same status. A held run
   names the reason and who acts next; a Prism (`.prism`/`.pzfx`)
   upload shows distinctly as "Handed to Titer for import…".
4. **Results** — choose **Import approved table into Titer** when the
   run is packaged. Check the project and suggested table name in
   Titer, then choose **Import**. Select **Also save a CSV copy** before
   importing if you want a file as well. Older hosts or releases without
   a source reference prompt for the CSV location first. Check for
   **Original release linked** and save the project as a Titer `.hlx` file.
   The full evidence ZIP is available from the LabForge web console.
   After Titer creates the table, the plugin confirms the completed
   import back to LabForge (package and operation identity only — no
   project, table, path or values), so the lab's usage report counts
   confirmed imports instead of downloads. If that confirmation cannot
   be recorded, the panel shows **Imported · confirmation pending**
   with **Retry confirmation**, which re-sends only the
   acknowledgement under the same operation identity — it never
   downloads or imports again, so it cannot create a duplicate table.
   The panel header shows the plugin version for support.

The plugin creates a new table for each import and leaves existing
analyses alone. It talks only to the selected LabForge server over
HTTPS through Titer. Use the web console for [FCS batch review](../docs/fcs-batches.md).

## Resume work from the web console

Open **My work** in the paired plugin. The initial list contains your
submissions, including runs started in a browser. Choose **Show older**
for the next page. Choose a run to load its current status and, once
released, import its approved table into your open project.

- **Waiting on me** shows plans you can confirm and held or failed
  submissions you have permission to retry. **Waiting on others** includes
  processing, review and work that needs someone else's permissions.
- **Ready to import** shows packaged runs. **Imported in the last 30 days**
  shows your own confirmed imports of those submissions, newest first.
  Repeat copies of one package appear once here. A receipt records creation
  in Titer, independent of whether you saved that project.
- **Saved CSV batches** opens [private browser receipts](../docs/upload-batches.md).
  Open an accepted row directly. For an unfinished row choose its original
  CSV and select **Resume upload**. Titer checks the filename and contents
  before sending the original key and method version. If the connection
  drops, use **Refresh** to check progress.
- **Reviews I can decide** is a separate reviewer queue. Copy the displayed
  link into your browser. After sign-in, LabForge opens the exact review
  only if it is still current and you can act on it. The link contains a
  review ID. All evidence and decisions stay in the web console.

Older servers can still show all your runs. A filter that needs a newer
server displays an upgrade message.

## Recover an interrupted import

Sign in to the same server, lab and account on the original workstation.
Look under **Pending imports**. Confirmations for tables Titer already
created are retried automatically, once, when the panel reopens and you
sign in — the receipt endpoint is idempotent, so this never creates
another table or double-counts. If the automatic retry cannot reach
LabForge, the row stays listed for a manual retry.

- **Retry confirmation** sends the receipt for a table Titer already
  created. This works even if the project is closed. Save the project
  separately to keep the table.
- **Check project** looks for one table with the original operation ID
  and release in the open project. If there is no unique match, open
  the original project and check again. This action never imports a CSV.
- **Dismiss** followed by **Forget confirmation** removes the local
  retry record. Check the project first to avoid making a second copy.
  Dismissing leaves the project and any server receipt unchanged.

On a personal computer with secure storage, the plugin keeps pending
operation IDs, package IDs, timestamps, plugin version, import mode and
link status in a separate keychain entry per server, lab and user. An unresolved direct import also
retains the run ID, version and CSV digest. This metadata survives closing
the panel and signing out, even with session-only authentication, and
restored confirmations for created tables retry automatically on the next
sign-in by that account. The plugin clears successful retries
and drops records older than 30 days on the next access by that account.
This entry contains no sign-in token, file path, project name or table data.
In shared mode or without secure storage, the queue is memory-only and
clears on sign-out or panel close, so retry before signing out or
closing the panel. Older hosts can retry a known creation but cannot
verify an unknown outcome across restarts.

## Trace a table back to a release

Open the table in Titer and open LabForge. Choose **Refresh** if you
switched tables or edited values while the panel was open.

- **Original release** shows the paired server, lab, run, package,
  version and SHA-256 of the released CSV. Renaming a table or changing
  its position preserves the reference. The project contains these
  identifiers, so share it only with authorized recipients. The reference
  excludes credentials, local file paths and reviewer notes.
- **Local changes** means the current table data differs from the initial
  import. Titer compares the table type, columns, cells, exclusions and
  structure locally. A rename or formatting change alone leaves the data
  unchanged.
- **Check release** asks the paired server for the original package
  record by ID. When the lab, run, package, version and CSV checksum
  match, expand **Methods and review** to read the recorded decisions.
  No table values are uploaded. Access to the package is checked again
  each time. A successful lookup does not approve local edits or certify
  a hand-edited project file.
- **Released figures** appears on servers that list PNG previews. Select
  a figure and choose **View figure**. **Actual size** lets you scroll
  inside the image. **Fit to panel** restores the compact view. The
  preview comes from the same original package as the methods note,
  even if the lab has since released a revision. The panel verifies
  the image checksum and rechecks the open project and table before
  displaying it. Viewing a figure never changes the project or records
  an import. Use the original package for other formats or larger images.
- **Make a copy** opens a title and caption editor below a verified
  preview when Titer supports saving files. **Save SVG copy** checks
  the active table and project again before opening the file dialog.
  The SVG embeds the original PNG as a single image. Its added text
  stays editable in a vector editor. The footer labels the local copy.
  Metadata includes the server, lab, run, package, version and CSV and
  figure checksums. Review these details before sharing. Anyone can
  edit the metadata, so use the release in LabForge for verification.
  Saving leaves the project, release and import history unchanged.
- **Source unknown** means no usable link is available. A matching
  table name is insufficient. To obtain a link, import a new table from
  the released run on a compatible build. Manual CSV imports remain
  unlinked. Keep the existing table if you want to preserve local edits.

## Check for an approved revision

Choose **Check release** on a linked table. The original checksum, your
local edits and the presence of an approved revision are independent.
A successful check shows its time. LabForge follows explicit release
links within your lab. A rerun with the same name or a higher version
number alone cannot replace a release.

1. For **New approved release available**, read the reason and method
   version. Expand **Release history** to see the intervening packages.
2. **Compare** shows counts for the original and latest approved analysis
   and previews up to 20 changed numeric outputs. Duplicate identities
   are incomparable. Added or removed outputs have no matching value on
   the other release. The comparison excludes local edits and makes no
   judgment about scientific significance.
3. **Import as new table** checks the selected revision again after
   confirmation. Keep the same project open. If the release or table
   changes, refresh and check again. A saved CSV may remain if import
   stops. Existing figures and analyses stay attached to their original data.

**No newer approved release found** covers only released packages.
**Review release history** means LabForge cannot identify one safe path.
Inspect the run history in the console. **Unable to check** can mean
missing permission, an older server or a connection problem. The original
reference remains available.

## Check the file

For the 96-well sandwich ELISA method, the panel checks CSV files that fit
the 5 MiB preflight limit, including method fields. **Preview plate** sends
the file to the paired server for checks without starting a run. Expand
**View readings** to inspect recorded values and assignments. An empty
reading is distinct from zero. Blocking findings prevent submission.
Warnings stay visible for review.

Changing the file, template or version clears the preview. LabForge checks
the fingerprint on upload. If checks fail to load, retry the preview.
Other formats and methods go through normal server intake. A server
response indicating the export has no plate preview allows normal intake.

## Retry or start another analysis

- **Submit run** keeps LabForge's default matching behavior. Uploading the
  same file bytes for the same published method version in the lab can
  reopen an existing run. Check its ID and name.
- **Create a new run** requests a separate analysis even for matching
  bytes. The panel generates one random submission key for this attempt.
  The checkbox resets after a confirmed submission.
- If the response is lost, **Retry upload** keeps the original selection
  and submission mode. A deliberate rerun reuses its key. Ordinary
  submissions use the existing file and version matching rule.
  **Edit submission** releases the attempt and resets the new-run option.
  Check **My work** before requesting another analysis.
- These selections and keys last only while the panel stays open.
  After closing Titer, signing out or losing access, check the server's
  run history before requesting a fresh run. A retry of a held or failed
  analysis is a separate action on the run itself.

## Files

| File | What it is |
|---|---|
| `plugin.json` | The Titer manifest: id, name, version, plugin API version, author, licence, declared permissions, entry point. |
| `index.js` | The whole plugin: panel UI + LabForge HTTP API client. Plain JS, no dependencies, no imports. Only the closed `titer.*` command catalogue is used (see below). |
| `publisher-key.json` | The pinned first-party publisher public key this plugin is signed with (see Signing). |
| `README.md` | This file. |

## Signing (first-party)

This is a first-party plugin: release builds are signed with the
`titer` publisher key and Titer verifies the signature
(`publisherAttestation` in `plugin.json`) on install, enable, and
launch. Unsigned or tampered builds fail loud. Signing runs on the
publisher's Mac — the private key never enters this repo. Procedure,
key custody, and rotation: [`docs/plugin-signing.md`](../docs/plugin-signing.md).
Verify a package anywhere with
`node scripts/plugin-signing.cjs verify --dir <plugin-dir>`.

## Manifest and permissions, in plain language

`plugin.json` declares id `titer.labforge`, version `0.1.25`,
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

The plugin requests six permissions.

| Permission | Plain language (what Titer shows at install) | What the plugin uses it for |
|---|---|---|
| `network` | Access the network (off unless you approve it) | Talking to the paired LabForge server only, through the Titer fetch command. Host-scoped since Titer 2.0.7: `networkHosts` narrows it to two approved origins, and the host denies any other origin fail-closed. |
| `secure-storage` | Remember a sign-in | Store an optional sign-in and personal pending import confirmations in separate keychain entries. |
| `open-link` | Open a link in the browser | Request a confirmed link to an assigned LabForge review. |
| `read-table` | Read the open table | Show the current table and release. Capture only a confirmed table for preview and submission. |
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

On a host with `titer.importCsv`, a linked release of up to 8 MiB can be
imported in memory. The command requires the existing **import-data**
permission. The destination expires after two minutes or when the
project changes. Cancel either prompt to stop. If the host cannot
confirm an import, inspect the project for the new table before trying
again. Approval and import do not save the project.

Without direct import support, `titer.saveFile` saves the approved CSV
to a user-selected path and `titer.importData` creates a new table.
A failed direct import never automatically repeats through the file path.
For larger tables, use the evidence ZIP from **Results** in the web console.

### R3 — Workstations and account changes

Check the server, lab and user under **Connected**. Open **Account details**
to see roles and expiry.
**Check access** asks the server to verify the current session. The open
panel also checks every minute and when it becomes visible. If a check
fails offline, the panel hides lab work and pauses polling. Reconnect and
select **Retry access**. A role change or pause clears unsent form entries.
A revoked session requires a new pairing.

Use **Switch account** to sign out and pair another user on the same
server. It clears the panel and attempts the same removal and revocation
as **Unpair**. Check any warnings before handing over the computer.
Save and close the previous Titer project yourself. Switching accounts
does not close projects, remove downloaded files or cancel submitted runs.
If this OS account already remembers a personal pairing, switch accounts
before using it as a shared workstation.

#### Admin setup and device enrollment

In **Admin → Nodes & pairing**, issue a pairing code. On an approved
HTTPS server the console also shows **Titer setup**. Share those details
with the intended user and give them the one-time code separately.
The setup text contains the server address, lab, user ID and expiration.
Treat it as account information. It grants no access by itself.

In the plugin, open **Use admin setup**, paste the setup text and select
**Review setup**. Verify the server, lab and user with your administrator.
Enter the code separately and select **Pair with LabForge**. To change
the server or user, choose **Use manual setup**. This clears the entered code.
The server checks the expected lab before issuing access. A failed exchange
can consume the code. Use manual pairing with older servers.

After pairing, open **Account details → Manage device**. Enter a name
or choose an existing device for your account in this lab. **Link session**
links this sign-in only. It does not enable remembered access.

Open **Account details → My sessions** to review other active sign-ins
for this account and lab. Match the reference, device name and local
start time with **Dashboard → My sessions** in LabForge. **End session**
targets one sign-in. **Sign out device** targets the listed group on
another linked device. Review the list and select **Confirm sign-out**.
The current sign-in stays active. Local files and upstream SSO sessions
are unaffected. If the list changed or the response was lost, open
**My sessions** again before retrying. The plugin never retries for you.

If the site requires fresh authentication, get a new
pairing code before switching accounts. Older servers continue to support
ordinary pairing without device enrollment.

#### Managed shared workstations

Release engineering can prepare a site-specific candidate after IT approves
the exact HTTPS origin and lab ID. Run from the LabForge repository root
with unsigned sources. Substitute your approved values for this example.

```sh
python3 scripts/e2e/plugin_bundle.py managed.zip \
  --managed-origin https://research.example.org:8443 --lab-id research-1
unzip managed.zip -d managed
```

Both options are required together. Use a lowercase DNS hostname without
paths, credentials, wildcards or a trailing slash. Omit port 443. Use a lab
ID starting with a letter or digit and containing only ASCII letters,
digits, underscores, dots and hyphens, up to 128 characters. Never supply
a pairing code, token or user ID to the builder.

1. Review the generated files. The manifest and panel must show the approved
   destination. Check that only this origin appears in `networkHosts` and
   that the manifest omits `secure-storage`.
2. The ZIP is **unsigned**. Follow the [publisher procedure](../docs/plugin-signing.md)
   on the extracted directory using `--dir managed`. Verify the signed
   directory, package its three files at the ZIP root and pin the final ZIP
   checksum. Keep the build private. The managed and public variants share
   the same plugin ID. Use an isolated Titer profile and control updates
   so a public build cannot replace the approved variant.
3. Test the signed build with the target Titer version, site TLS and a
   LabForge server supporting `expected_lab_id`. Confirm the permissions
   during installation. Check the lab and origin, enter the separately
   issued code and user ID and choose **Confirm lab and pair**.
4. Complete pending imports and choose **Unpair** before leaving. Verify
   that reopening requires a fresh code. The managed build leaves existing
   keychain entries untouched. Before changing a personal workstation to
   shared use, sign out of the personal build and revoke old sessions.

Omitting both build options produces the standard plugin described below.
A managed bundle fixes the destination for that build. Device policy,
trusted distribution and preventing replacement remain IT responsibilities.

#### Saved sign-ins

Titer provides plugin-scoped keychain storage through `secureGet`,
`secureSet` and `secureDelete`. The plugin checks for a saved sign-in
when the panel opens. Only an explicit opt-in saves a pairing. One
entry per OS account holds the token, server origin, lab and user IDs,
expiry and record format version. The pairing code, roles, selected
files and submission keys stay out of that entry.

- **Reopen Titer.** The plugin checks the saved origin and expiry,
  then asks that same server to confirm the current user, lab and roles
  before it loads runs. An expired or revoked token, invalid record or
  changed identity requires a fresh pairing. The current server keeps
  sessions in memory, so a server restart or restore also requires a new
  code. Remembering a sign-in never extends the server's expiry.
- **Offline.** Choose **Try again** after reconnecting. **Forget on this
  device** removes the local entry. Ask your administrator to revoke the
  server session if you cannot reach LabForge.
- **Keychain unavailable.** Unlock it and retry, or pair for this
  session only. A previously unreadable entry remains unchanged.
  If saving fails, you can continue in the open panel. The plugin
  never falls back to a plain file, project data or web storage.
- **Unpair.** The panel stops polling, drops the active sign-in and
  attempts both keychain removal and server revocation. If removal
  fails, unlock the keychain and select **Retry removal**. If the
  server did not confirm revocation, ask an administrator to revoke
  access. If both failed, the saved sign-in may still work on relaunch.

## Server API

The plugin uses these LabForge API v1 routes under `/api/v1`.

| Route | Purpose |
|---|---|
| `POST /auth/pair` | Exchange a one-time code and matching user ID for a token and expiry. |
| `GET /auth/session` | Verify the saved token and retrieve the current user ID, lab ID and roles. |
| `POST /auth/unpair` | Revoke the current token. |
| `GET /templates` | Page through all methods and keep published versions. |
| `POST /uploads/preflight` | Check the file with `template_id` and `template_version`. |
| `POST /uploads` | Submit the file, method ID and version, experiment name, notes and any preview fingerprint. Explicit new runs send a 32-digit hexadecimal `Idempotency-Key`. The response identifies the run to follow. |
| `GET /runs?uploader=…&work=…` | Personal summaries, paginated after filtering by `all`, `mine`, `others`, `ready` or `imported`. |
| `GET /upload-batches`, `GET /upload-batches/{id}` | Find a private batch and verify its individual attempts. |
| `GET /review-queue?mine=true&summary=true` | List current, eligible review destinations without evidence. |
| `GET /runs/{id}` | Read the current state and QC findings. |
| `POST /runs/{id}/retry` | Retry a held or failed run. |
| `GET /results-packages/{id}/approved-table` | Retrieve the current approved CSV with its recorded SHA-256. |
| `POST /results-packages/{id}/confirmed-import` | Confirm a completed import with one operation ID per import intent. Idempotent: a retried acknowledgement returns the existing receipt and never double-counts; reusing the ID for a different package is a conflict. Older servers answer 404 and the import still stands. |
| `GET /results-packages/{id}/table-source` | Read the original package identity, CSV digest, methods note and optional figure metadata, including historical releases. |
| `GET /results-packages/{id}/figures/{digest}` | Retrieve one manifest-listed PNG by SHA-256 with the release identity. Previews are limited to 3 MiB and 16,777,216 pixels. Neither lookup counts as a package download. |
| `GET /results-packages/{id}/revisions` | Read the authorized release chain and its status. Add `?compare={latest-package-id}` to compare approved numeric outputs. A stale choice returns 409. |

Revision reads require both run and package read access. They return
`source`, `status` (one of `current`, `available`, `ambiguous`) and
`revisions` in release order. Only a unique chain includes successors.
The optional `comparison` contains `counts` and `changes`. These reads
do not count as downloads.

The approved-table endpoint returns `{ lab_id, run_id, package_id, version,
csv_sha256, data_base64 }` for the current released package. It applies package-read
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

## Host contract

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
- `titer.readColumns()` reads the active table. The originating plugin
  receives an optional `releaseSource` with a local `modified` flag.
- `titer.importCsv({ action, ... })` is optional. `target` returns an
  opaque `operationId` and `maxBytes` before download. Keep the same
  operation ID for `confirm` with `name` and `releaseSource`, followed by
  `commit` with `dataBase64` only after explicit confirmation. Titer
  checks the approved digest and destination, then creates one linked
  table. `status` can recover a lost reply for the current panel operation
  without another write. Only a matching `imported` result with a table
  ID and release reference confirms success. `stopped` and `unresolved`
  never count as completed. Closing the panel clears this temporary state.
  When the target advertises `recoverable: true`, Titer stores its operation
  UUID on the linked table. A later `status` with the operation ID and
  original `releaseSource` checks the active project, including after
  reopening a saved project. An ambiguous match remains unresolved.
- `titer.importData({ path, name?, releaseSource? })` creates a new table
  in the open project. For linked CSVs the plugin passes `origin`,
  `labId`, `runId`, `packageId`, `version` and `csvSha256`. The host
  checks the exact bytes before parsing, adds its own plugin ID and
  computes a separate digest of the imported table. The response must
  include the matching `release_source` and `table_id` before the panel
  claims a link.
- `titer.secureGet({ key })` returns `{ value }` or `{ value: null }`.
  `titer.secureSet({ key, value })` returns `{ stored: true }`.
  `titer.secureDelete({ key })` returns `{ deleted }`. The plugin reads
  the entry again to confirm removal.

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

Keychain errors use local guidance so an exception cannot display
a saved secret.

## What is NOT in this plugin

- File parsing stays on the server. Use the web console for FCS batches.
- No LabForge server code, Node Agent code, or Titer code is
  bundled, linked, vendored or imported. The bundle is the plugin's
  own UI + a LabForge HTTP API client only (enforced by the licence
  scan, `scripts/license-scan.sh`).
- Review, sign-off and administration happen in the web console.

## Validation

### Manifest

Validate `plugin.json` against the published Titer manifest schema
(`src/plugins/manifest.ts`, `validatePluginManifest` — required
fields, `apiVersion "3.0"`, permission names within the host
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

The manifest validator should accept the official `titer.labforge` ID,
both declared HTTPS origins and all six permissions.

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
