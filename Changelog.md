# Changelog

The full, detailed version history lives in
[`CHANGELOG.md`](https://github.com/REPO_OWNER/REPO_NAME/blob/main/CHANGELOG.md) at the
root of the repository (update this link once the repo is published) — it documents not
just *what* changed but *why*, including the root cause behind each non-obvious bug, so
it's worth checking if you hit something similar.

## Highlights by version

- **0.3.x** — `internet` input's correct API path found and hardcoded
  (`/sites/{siteId}/internet`); metric namespacing changed to `Omada.Devices.*` /
  `Omada.Clients.*` for a browsable Metrics Workspace tree; new `client_stats` metrics
  input dimensioned by IP; `traffic_down`/`traffic_up` renamed to `RxBps`/`TxBps` on all
  client data; `internet` switched from a metrics input to an events input.
- **0.2.x** — Account tab gained both Omada authentication modes (Client Credentials,
  Authorization Code with automatic refresh-token rotation); input field order and
  labels reorganized; added the live per-input "Fields" picker, ultimately implemented
  via UCC's native `options.restHandlers` mechanism after several earlier attempts at
  hand-registering the REST endpoints didn't route correctly.
- **0.1.x** — Initial releases. Fixed a pagination bug that made the Devices input
  return nothing while Clients worked; fixed nested-list data being dropped during
  flattening; found and fixed the correct metrics ingestion format (Splunk's native
  `metric_name:<x>` JSON convention, discovered from the exact wording of a live
  ingestion error rather than assumption).
- **0.1.0** — Initial build: Devices, Device Stats, Clients, and Internet inputs against
  the Omada Open API's `client_credentials` auth mode.

See [`CHANGELOG.md`](https://github.com/REPO_OWNER/REPO_NAME/blob/main/CHANGELOG.md)
for the complete, unabridged history.
