# Data Model

## Sourcetypes

| Sourcetype | Input | Type | Notes |
|---|---|---|---|
| `omada:device` | Devices | Events | JSON, `KV_MODE = json` |
| `omada:device_stats:metrics` | Device Stats | Metrics | Index-time JSON extraction (`INDEXED_EXTRACTIONS = json`) |
| `omada:client` | Clients | Events | JSON, `KV_MODE = json` |
| `omada:client_stats:metrics` | Client Stats | Metrics | Index-time JSON extraction |
| `omada:internet` | Internet | Events | JSON, `KV_MODE = json` |

## Field naming

Raw Omada API field names (typically camelCase, e.g. `cpuUtil`) are converted to
snake_case (`cpu_util`) by a shared `flatten()` function, which also:

- Joins nested object keys with underscores (e.g. `{"traffic": {"down": 123}}` →
  `traffic_down`).
- Joins scalar list values into a comma-separated string.
- Flattens lists of objects element-by-element with an index suffix (e.g.
  `wan_port_statistics_0_download`) rather than dropping them, so nested array data
  (like per-WAN-port stats) isn't silently lost.

### Field renames

On both the **Clients** (events) and **Client Stats** (metrics) inputs — and reflected
in both inputs' [live field pickers](Live-Field-Discovery) — two fields are renamed
after flattening, to more conventional network-monitoring names:

| Raw field name | Renamed to |
|---|---|
| `traffic_down` | `RxBps` |
| `traffic_up` | `TxBps` |

## Metrics format

Metrics inputs (`device_stats`, `client_stats`) write Splunk's native
`metric_name:<name>` JSON convention directly into a metrics index:

```json
{"metric_name:Omada.Devices.cpu_util": 42.0, "site_id": "...", "mac": "...", "name": "..."}
```

This requires `INDEXED_EXTRACTIONS = json` on the sourcetype (already configured) and no
further per-add-on schema setup — Splunk's metrics pipeline recognizes the
`metric_name:<x>` key convention natively once it's parsed as JSON at index time. Values
are always emitted as JSON floats.

### Why not plain event fields converted at index time?

An earlier iteration used the `METRIC-SCHEMA-TRANSFORMS`/`METRIC-SCHEMA-MEASURES`
mechanism (converting ordinary event fields to metrics via a props.conf/transforms.conf
schema). That mechanism is for converting *event* data destined for a metrics index — it
doesn't apply to a modular input writing directly into a metrics-type index, which is
what these inputs do. See the [Changelog](Changelog) (0.1.3–0.1.4) for how this was
diagnosed.

## Metric namespacing

Metric names are namespaced so Splunk's Metrics Workspace displays them as a browsable
tree (dot-separated segments):

- **Device Stats** → `Omada.Devices.<field>` — e.g. `Omada.Devices.cpu_util`,
  `Omada.Devices.mem_util`. Dimensions: `site_id`, `mac`, `name`, `type`, `model`.
- **Client Stats** → `Omada.Clients.<field>` — e.g. `Omada.Clients.RxBps`,
  `Omada.Clients.TxBps`, `Omada.Clients.active`. Dimensions: `site_id`, `mac`, `name`,
  **`ip`** (so client metrics can be split or filtered by IP address).

In the Metrics Workspace, this browses as **Omada → Devices → cpu_util** and
**Omada → Clients → RxBps**, etc.

### Which fields become metrics

A flattened field becomes a metric measure if it's numeric (including numeric strings —
some Omada fields serialize numbers as strings) **and** its name doesn't end in an
identifier-like suffix (`_id`, `_mac`, `_port`, `_type`, `_status`, `_time`, `_ms`,
`_ver`) — those are kept as dimensions/context instead, even if numeric-looking, since
treating a port number or status code as a measurement wouldn't be meaningful. Booleans
are excluded by default, with one explicit exception: **Client Stats**' `active` field
is deliberately converted to `1`/`0` so client connection state is usable as a metric.

## Known fields (client data)

Confirmed present on live client records (community/firmware-dependent field lists for
devices/internet are not fully enumerated here — use the
[live field picker](Live-Field-Discovery) to see exactly what your controller returns):

| Field | Description |
|---|---|
| `mac` | Client MAC address |
| `name` | Client hostname/name |
| `ip` | Client IP address |
| `RxBps` | Download rate (renamed from `traffic_down`) |
| `TxBps` | Upload rate (renamed from `traffic_up`) |
| `active` | Whether the client is currently connected (metrics: `1`/`0`) |
| `site_id` | Omada site ID, added by this add-on (not a raw API field) |
