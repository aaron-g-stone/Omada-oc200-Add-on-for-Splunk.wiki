# Troubleshooting

## Where to look

All of this add-on's logging goes to `index=_internal`:

- Input activity: `index=_internal source=*ta_omada_oc200*<input_name>*`
- Field picker activity: `index=_internal source=*ta_omada_oc200*fields_picker_<service>*`

Turn the log level up to `DEBUG` under **Configuration → Logging** for more detail,
including a one-time sample of each input's flattened record shape
(`sample flattened ... record keys/types`).

## Account won't save

Saving an account makes a live `listSites` call. If it fails, the save is rejected with
a specific message:

- *"Could not authenticate to the Omada controller"* — check Client ID/Secret and the
  Omada ID. The single most common mistake is entering the application's **display
  name** instead of the hex **Omada ID** (eye icon on Platform Integration page).
- *"Could not reach the Omada controller at ..."* — check the Controller URL (including
  port), network path, and the "Verify TLS certificate" checkbox if using a self-signed
  cert.
- *Authorization Code mode specifically* — requires either a one-time authorization code
  (first save) or an existing refresh token (later edits). If you're re-entering
  credentials, you need a fresh authorization code — a previously-used one is rejected.

## An input returns zero events/metrics, with no errors

This means the API call succeeded but returned nothing — not a bug in itself. Check:

- **Site filter.** Confirm the input's Site ID filter (if set) actually matches a site
  the account can see, or leave it blank.
- **`internet` input specifically** — see below.
- **Metrics inputs (`device_stats`/`client_stats`)** — enable `DEBUG` logging and check
  for a `WARNING` like *"fetched N record(s) ... but extracted 0 numeric fields"*, along
  with the sample record's field/type list, to see whether the expected numeric fields
  are actually present under different names on your firmware.

## `internet` input returns nothing

WAN/internet-uplink data is **gateway-specific**. If the site's internet gateway isn't
an Omada-managed device (e.g. a third-party router, with the OC200 only managing APs/
switches), this input correctly has nothing to report. This is expected behavior, not a
bug — the log will show *"empty/null response for site=... (endpoint reachable, no data
returned)"*.

## Fields picker doesn't populate

1. Confirm an **Account** is selected on the input form first — the picker has nothing
   to show until then.
2. Check the field-picker's own log
   (`index=_internal source=*ta_omada_oc200*fields_picker_<service>*`) for a warning —
   most commonly an auth or connectivity failure through the selected account.
3. If the dropdown shows a **"Not Found"**-style error rather than staying empty, that's
   a routing-level problem rather than a data problem — see the
   [Changelog](Changelog) (0.2.1–0.2.5) for the specific fixes that resolved this during
   development, in case a customization has reintroduced a similar issue.

## Daily API call quota

The local Open API appears to enforce an undocumented **daily** (not just per-second)
call-rate limit, even though it's a LAN-only endpoint. Running all five inputs across
every site at a short interval can exhaust it. Watch for repeated `429`/quota-looking
errors in the log (`this is often the Omada *daily* quota, not a burst limit`) and raise
the affected input's interval if you see them.

## AppInspect shows 2 `future_failure`s

This is expected and deliberate. AppInspect's forward-looking check wants
`python.required = 3.13` on every REST handler/modular input stanza; this add-on sets it
to `3.9` to match its stated Splunk 9.x/10.x compatibility target. Setting it to `3.13`
would make Splunk refuse to run these handlers on Splunk 9.x/10.x's Python 3.9 runtime —
a real functional break in exchange for silencing a future-facing warning that doesn't
affect current certification (0 errors, 0 failures either way).

## Still stuck?

Check the [Changelog](Changelog) — most non-obvious issues encountered during
development (and their root causes) are documented there in detail, in case the same
class of problem has resurfaced.
