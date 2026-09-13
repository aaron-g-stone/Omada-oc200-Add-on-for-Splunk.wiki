# Live Field Discovery

Every input's **Fields** picker is populated by a real, live call to your controller —
not a hardcoded list baked into the add-on.

## Why this exists

Omada's Open API isn't fully/consistently documented, and the exact set of fields a
given endpoint returns can vary by firmware version and hardware model. A hardcoded
field list risks silently missing fields that exist, or offering fields that don't. A
live picker sidesteps that entirely: it always reflects what your controller actually
returns, right now.

## How it works

1. You select an **Account** on the input form.
2. Opening the Fields dropdown triggers a call to a REST endpoint this add-on registers
   for that specific input (e.g. `ta_omada_oc200_fields_devices` for the Devices input).
3. That endpoint (running inside Splunk, server-side) authenticates through the selected
   account, fetches **one sample record** from the relevant Omada API endpoint, and
   flattens it using the exact same `flatten()` logic the modular input itself uses when
   writing events/metrics.
4. The resulting field names are returned to the dropdown as options.

Because **discovery and ingestion share the same flattening (and, for client data,
renaming) code**, a field name shown in the picker is guaranteed to match the field name
that will actually appear on an event or metric — there's no separate code path where
the two could drift apart.

## What gets sampled, per input

| Input | Sample source |
|---|---|
| Devices / Device Stats | One managed device from the first site the account can see |
| Clients / Client Stats | One connected client from the first site the account can see |
| Internet | The internet/WAN status record for the first site the account can see |

Only the **first** site is sampled (not every site) — this is purely for discovering the
field *shape*, which doesn't vary by site, while keeping the picker fast and avoiding an
extra API call per site.

## Behavior when discovery can't run

- **No account selected yet** — the dropdown is empty. Nothing is broken; there's
  nothing to discover yet.
- **The controller is unreachable, or a call fails** — the dropdown returns empty and a
  warning is logged server-side (`index=_internal source=*ta_omada_oc200*fields_picker*`).
  The input itself is unaffected — you can still save it.
- **The endpoint genuinely returns no data** (e.g. `internet` on a site with no
  Omada-managed gateway) — the picker will be empty for that input/account combination,
  same as above.

## Fields that are always kept

Regardless of what's checked in the picker, a small set of identifying fields is always
included in what's actually ingested, so records stay correlatable even if you
deselect everything:

| Input | Always-kept fields |
|---|---|
| Devices | `mac`, `name`, `type`, `status`, `site_id` |
| Device Stats | `mac`, `name`, `site_id` |
| Clients | `mac`, `name`, `ip`, `site_id` |
| Client Stats | `mac`, `name`, `ip`, `site_id` |
| Internet | `site_id` |

This is enforced in the collector code, not the picker UI — the UCC framework's
multi-select widget doesn't support pre-checking specific boxes based on live-fetched
data, so the picker itself won't visually show these as checked, but they're included in
the ingested data regardless.

## Implementation notes

For anyone extending this add-on: the field-discovery endpoints are registered through
UCC's native `options.restHandlers` mechanism in `globalConfig.json`, which lets
`ucc-gen build` generate the correct `restmap.conf`/`web.conf` entries itself. Each
input has its own dedicated endpoint (rather than one shared endpoint taking a "which
input" parameter) so that only the `account` dependency value needs to reach the
backend — see [Architecture](Architecture) for the full picture.
