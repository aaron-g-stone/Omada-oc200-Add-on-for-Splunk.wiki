# Inputs Reference

*Inputs → Create New Input*, then choose one of the five input types below. You can
create multiple inputs of the same type (e.g. against different accounts or different
site filters), each with its own name, schedule, and field selection.

Every input shares the same field order: **Name → Account → Index → Interval → Fields →
Site ID filter (optional)**.

---

## Devices

Polls the controller's device list and writes one event per managed device (APs,
switches, gateway) per poll. Sourcetype: `omada:device`.

| Field | Type | Default | Required | Notes |
|---|---|---|---|---|
| Name | text | — | Yes | Unique input name. |
| Account | dropdown | — | Yes | Which saved [Account](Configuration#account) to use. |
| Index | index picker | — | Yes | A regular events index. |
| Interval | number (seconds) | `60` | Yes | See [call-quota note](Troubleshooting#daily-api-call-quota) before lowering this. |
| Fields | live multiselect | *(none → all)* | No | See [Live Field Discovery](Live-Field-Discovery). `mac`/`name`/`type`/`status`/`site_id` are always kept. |
| Site ID filter | text | *(all sites)* | No | Comma-separated Omada site IDs. Blank = every site visible to the account. |

## Device Stats

Polls the same device list as **Devices**, but writes numeric health fields (CPU/memory/
traffic/uptime — whatever the firmware actually returns) as **metrics** rather than
events. Sourcetype: `omada:device_stats:metrics`. See [Data Model](Data-Model) for the
metric naming convention.

| Field | Type | Default | Required | Notes |
|---|---|---|---|---|
| Name | text | — | Yes | Unique input name. |
| Account | dropdown | — | Yes | Which saved account to use. |
| Index | index picker | — | Yes | **Must be a metrics index.** |
| Interval | number (seconds) | `60` | Yes | |
| Fields | live multiselect | *(none → all)* | No | Non-numeric fields in the picker have no effect on metrics (only numeric fields become measures) but are still offered, since the same picker also gates what's available. `mac`/`name`/`site_id` are always kept as dimensions. |
| Site ID filter | text | *(all sites)* | No | |

## Clients

Polls the controller's connected-client list and writes one event per client per poll.
Sourcetype: `omada:client`. Field renames applied: see
[Data Model § Field renames](Data-Model#field-renames).

| Field | Type | Default | Required | Notes |
|---|---|---|---|---|
| Name | text | — | Yes | Unique input name. |
| Account | dropdown | — | Yes | Which saved account to use. |
| Index | index picker | — | Yes | A regular events index. |
| Interval | number (seconds) | `60` | Yes | |
| Fields | live multiselect | *(none → all)* | No | `mac`/`name`/`ip`/`site_id` are always kept. |
| Site ID filter | text | *(all sites)* | No | |

Event time is taken from the client record's own activity timestamp when present
(`last_seen`/`last_activity`/`active_time`), falling back to poll time otherwise.

## Client Stats

Polls the same client list as **Clients**, but writes traffic/activity fields as
**metrics**, dimensioned by IP (as well as site/mac/name) so you can split or filter by
client. Sourcetype: `omada:client_stats:metrics`.

| Field | Type | Default | Required | Notes |
|---|---|---|---|---|
| Name | text | — | Yes | Unique input name. |
| Account | dropdown | — | Yes | Which saved account to use. |
| Index | index picker | — | Yes | **Must be a metrics index.** |
| Interval | number (seconds) | `60` | Yes | |
| Fields | live multiselect | *(none → all)* | No | `mac`/`name`/`ip`/`site_id` are always kept as dimensions. |
| Site ID filter | text | *(all sites)* | No | |

The `active` field (a boolean in the API) is explicitly converted to `1`/`0` so it's
usable as a metric.

## Internet

Polls the controller's WAN/internet status for each site and writes one event per WAN
port per poll. Sourcetype: `omada:internet`.

| Field | Type | Default | Required | Notes |
|---|---|---|---|---|
| Name | text | — | Yes | Unique input name. |
| Account | dropdown | — | Yes | Which saved account to use. |
| Index | index picker | — | Yes | A regular events index. |
| Interval | number (seconds) | `60` | Yes | |
| Fields | live multiselect | *(none → all)* | No | `site_id` is always kept. |
| Site ID filter | text | *(all sites)* | No | |

If a site has no Omada-managed gateway device, this input legitimately returns nothing
for that site — see [Troubleshooting](Troubleshooting#internet-input-returns-nothing).

---

## Next steps

- **[Live Field Discovery](Live-Field-Discovery)** — how the Fields picker works.
- **[Data Model](Data-Model)** — sourcetypes, field naming, metric namespacing.
- **[Troubleshooting](Troubleshooting)** — if an input isn't returning what you expect.
