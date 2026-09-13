# FAQ

**Does this work with the Omada cloud-based controller (not a hardware/software
controller)?**

Not currently confirmed. This add-on was built and tested against a **local OC200
hardware controller**. TP-Link's own documentation notes the Open API is supported on
Omada Software/Hardware Controllers since v5.12, but historically not on the
cloud-based controller (CBC) — this may have changed since, but hasn't been verified
against this add-on.

**Why do I need a metrics index for some inputs but not others?**

`device_stats` and `client_stats` write numeric health/traffic data as Splunk metrics
(efficient for large volumes of time-series numbers, and enables the Metrics Workspace).
`devices`, `clients`, and `internet` write full records as regular events, since that
data is mostly inventory/status/state rather than pure measurements.

**Can I use both authentication modes across different accounts?**

Yes — each account independently chooses Client Credentials or Authorization Code.
Different inputs can point at different accounts.

**Does the "Fields" selection affect the identifying fields (mac, name, etc.)?**

No — those are always included in what's ingested regardless of what's checked in the
picker. See [Live Field Discovery § Fields that are always kept](Live-Field-Discovery#fields-that-are-always-kept).

**Why is `internet` empty for one of my sites but not another?**

WAN/internet status is gateway-specific. A site only returns data here if its internet
gateway is an Omada-managed device. See
[Troubleshooting](Troubleshooting#internet-input-returns-nothing).

**Can I rename other fields besides `traffic_down`/`traffic_up`?**

Not through configuration — the rename is currently hardcoded in `omada_common.py`
(`CLIENT_FIELD_RENAMES`). Extending it to other fields or other inputs would be a small
code change; see [Architecture](Architecture).

**Is this add-on Splunk Cloud compatible?**

AppInspect validation passes with `--included-tags cloud` (0 errors, 0 failures) — see
[Building From Source § Validate](Building-From-Source#validate). The 2 accepted
`future_failure`s don't block current certification.

**How often should I poll?**

Start with the 60-second default and watch the logs for quota-looking `429` errors
(see [Troubleshooting § Daily API call quota](Troubleshooting#daily-api-call-quota));
raise the interval if you see them. There's no single right answer — it depends on how
many sites/devices/clients you have and what this specific controller's undocumented
daily limit turns out to be.
