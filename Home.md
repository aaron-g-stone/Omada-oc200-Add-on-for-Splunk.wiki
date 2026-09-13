# Omada OC200 Add-on for Splunk

Welcome to the wiki for **`ta_omada_oc200`** — a Splunk Technical Add-on that collects
device inventory, health metrics, connected-client activity, and WAN/internet status
from a TP-Link Omada SDN Controller via the **Omada Open API**.

Built and tested against an **OC200 hardware controller** running firmware 6.2.x.

## What this add-on does

- Polls your Omada controller on a schedule and writes device, client, and WAN/internet
  data into Splunk — as events for inventory/activity data, and as metrics for numeric
  health/traffic data.
- Supports both of Omada's Open API authentication modes: headless **Client
  Credentials**, or **Authorization Code** delegated to a specific operator account.
- Lets you pick exactly which fields to ingest per input, from a list fetched live from
  your own controller rather than a hardcoded guess.
- Validates the connection when an account is saved, so a bad URL or credential is
  rejected immediately instead of failing silently on the first poll.

## The five inputs

| Input | Data | Type | Sourcetype |
|---|---|---|---|
| [Devices](Inputs-Reference#devices) | Managed device inventory & status | Events | `omada:device` |
| [Device Stats](Inputs-Reference#device-stats) | Per-device numeric health fields | Metrics | `omada:device_stats:metrics` |
| [Clients](Inputs-Reference#clients) | Connected client list & activity | Events | `omada:client` |
| [Client Stats](Inputs-Reference#client-stats) | Per-client traffic/activity metrics, by IP | Metrics | `omada:client_stats:metrics` |
| [Internet](Inputs-Reference#internet) | WAN/internet uplink status | Events | `omada:internet` |

See [Inputs Reference](Inputs-Reference) for the full field-by-field breakdown of each.

## Getting started

1. **[Installation](Installation)** — install the package and do the one-time controller
   setup (creating an Open API application).
2. **[Configuration](Configuration)** — add an account (pick an authentication mode),
   set up a proxy if you need one.
3. **[Inputs Reference](Inputs-Reference)** — create your first input.
4. **[Live Field Discovery](Live-Field-Discovery)** — how the "Fields" picker works, if
   you want to trim what gets ingested.

## Reference

- **[Data Model](Data-Model)** — sourcetypes, field naming conventions, metric
  namespacing, and known fields.
- **[Architecture](Architecture)** — how the add-on is put together internally.
- **[Troubleshooting](Troubleshooting)** — known limitations and what to check when
  something isn't working.
- **[Building From Source](Building-From-Source)** — build/validate/package commands.
- **[Changelog](Changelog)** — version history.
- **[FAQ](FAQ)**

## Quick facts

| | |
|---|---|
| Add-on name | `ta_omada_oc200` |
| Framework | [Splunk UCC](https://splunk.github.io/addonfactory-ucc-generator/) |
| Splunk compatibility | Enterprise & Cloud 9.x, 10.x |
| Python | 3.9+ |
| Tested against | Omada OC200 hardware controller, firmware 6.2.x |
| API used | Omada Open API (`/openapi/v1/...`) |
