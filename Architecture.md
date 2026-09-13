# Architecture

## Project layout

```
ta_omada_oc200/
├── globalConfig.json
├── additional_packaging.py
└── package/
    ├── bin/
    │   ├── omada_client.py
    │   ├── omada_common.py
    │   ├── devices_helper.py
    │   ├── device_stats_helper.py
    │   ├── clients_helper.py
    │   ├── client_stats_helper.py
    │   ├── internet_helper.py
    │   ├── ta_omada_oc200_rh_account.py
    │   └── ta_omada_oc200_rh_fields_<devices|device_stats|clients|client_stats|internet>.py
    └── default/
        └── props.conf
```

## `globalConfig.json`

The [UCC framework](https://splunk.github.io/addonfactory-ucc-generator/) config
driving code generation: the Configuration page (Account/Proxy/Logging tabs), the five
input services, and — via the top-level `options.restHandlers` key — registration of
the five custom field-discovery REST endpoints (see
[Live Field Discovery](Live-Field-Discovery)). Using `options.restHandlers` rather than
hand-writing `restmap.conf`/`web.conf` stanzas means `ucc-gen build` generates the
correct entries itself, using its own tested code.

## `omada_client.py`

The shared API client:

- **Auth.** Supports both `client_credentials` and `authorization_code` grant types.
  Handles the non-standard `Authorization: AccessToken=<token>` header Omada requires
  (not the standard `Bearer <token>`). Automatically re-authenticates on 401 or near
  token expiry; for `authorization_code` mode, calls an `on_refresh_token` callback
  whenever a new refresh token is issued, so the caller can persist it (refresh tokens
  rotate on each use).
- **Requests.** Retries on transient network errors and HTTP 429 (rate limit) with
  exponential backoff, distinguishing "quota-looking" errors in logs.
- **Pagination.** `get_paginated()` handles both response shapes seen across Omada
  endpoints — the standard `{"totalRows": N, "data": [...]}` wrapper, and a bare list
  some firmware builds return regardless of pagination params.
- **`flatten()`.** Recursively flattens nested JSON into snake_case, underscore-joined
  keys, handling nested lists-of-objects by flattening each element with an index
  suffix rather than dropping them.

## `omada_common.py`

- Account/proxy config reading via `solnlib.conf_manager`.
- `build_client()` — constructs an `OmadaClient` for a given account, wiring proxy
  settings and the refresh-token persistence callback.
- `fetch_sample_record()` — the shared logic behind the field-discovery endpoints:
  authenticate, fetch one sample record for a given service, flatten it, apply client
  field renames where relevant.
- `build_metrics_line()` — builds the JSON metric event (`metric_name:<x>` convention)
  from a flattened record.
- `filter_selected_fields()` — applies a saved "Fields" selection, always keeping the
  input's required/identifying fields regardless of selection.
- `apply_renames()` / `CLIENT_FIELD_RENAMES` — the `traffic_down`/`traffic_up` →
  `RxBps`/`TxBps` rename, shared between the Clients and Client Stats inputs and their
  field pickers.

## Input helpers

Each `*_helper.py` is a standard UCC modular input (`validate_input`/`stream_events`),
following the same shape: build a client from the input's configured account, resolve
which sites to poll (all sites, or a configured filter), fetch records per site, flatten
+ rename + filter as appropriate, and write events or metrics.

## `ta_omada_oc200_rh_account.py`

A custom account REST handler (overriding UCC's generated one, matched by filename)
that makes a live `listSites` call on save/edit — so a bad URL or credential is rejected
immediately. For `authorization_code` mode, this is also where the one-time
authorization code is actually exchanged for tokens, with the resulting refresh token
written back into the saved account and the code cleared.

## `ta_omada_oc200_rh_fields_<service>.py`

Five thin, per-input field-discovery REST handlers — raw `splunk.admin.MConfigHandler`
subclasses (not UCC's `splunktaucclib` CRUD framework, since these aren't modeling a
config entity, just serving a dynamic lookup). See
[Live Field Discovery](Live-Field-Discovery) for the full mechanism.

## `additional_packaging.py`

A post-build hook `ucc-gen build` calls automatically. Currently just adds
`python.required = 3.9` to generated `inputs.conf`/`restmap.conf` stanzas (this version
of `ucc-gen` doesn't emit it, which AppInspect flags as a forward-looking
`future_failure` otherwise).
