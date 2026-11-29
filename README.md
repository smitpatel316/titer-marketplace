# titer-marketplace

The public plugin index for [Titer](https://github.com/smitpatel316/Titer) — the free, open-source alternative to GraphPad Prism. The Titer app fetches `index.json` from this repo (its default index URL) and lists these plugins in-app for one-click install.

## Policy

- **Plugins are free only.** No paid plugins, no marketplace cut, no license allowlist. A listing records its license verbatim; it is never judged.
- **Review is automated gates + flagging.** Listings pass automated checks (manifest validation, safety scorecard) and can be flagged; there is no manual pay-to-list gate.
- **Verified publisher is identity metadata, granted by maintainers.** A listing may carry `publisherVerified: true` only when maintainers have confirmed the publisher's identity and control of the release source; contributors cannot award it to themselves. The badge never affects safety-gate verdicts, scorecard points, consent, or flagging — a flagged verified listing still shows its flagged status and reason.
- **One index file.** `index.json` (format version 1) lists every plugin: id, name, current version, author, license, download URL + SHA-256, README, version history, and the maintainer-set verified-publisher flag. Unknown keys are ignored by the app for forward compatibility.

## Layout

```
index.json                          # the index the app reads
plugins/<plugin-id>/<version>/      # one directory per released version
  <plugin-id>-<version>.zip         # the installable plugin (plugin.json at the root)
  README.md                         # plugin README (current version)
```

The example plugin, `example.hello-analysis`, is the smallest possible plugin (one analysis: the mean of the first column). Its zips are byte-deterministic builds from the Titer repo's `src/marketplace/fixtures/`; the SHA-256 values in `index.json` are the real hashes of those zips.

## Submitting a plugin

Submissions are by pull request: add your plugin's versioned directory under `plugins/` and an entry in `index.json` (with the real SHA-256 of your zip). Automated gates validate the manifest, the index shape, and the safety scorecard. Details of the submission checklist are being written up alongside the 2.0 launch; until then, open a PR following the `example.hello-analysis` layout and it will be reviewed.
