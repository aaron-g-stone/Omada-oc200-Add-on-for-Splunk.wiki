# Configuration

*Configuration* has three tabs: **Account**, **Proxy**, and **Logging**.

## Account

*Configuration → Account → Add*

| Field | Required | Description |
|---|---|---|
| Name | Yes | A unique name for this account. Letters/digits/underscore, must start with a letter. |
| Controller URL | Yes | Base URL of the controller, including port, no trailing slash — e.g. `https://192.168.0.6:8043`. |
| Omada ID (`omadacId`) | Yes | The hex Omada ID from Settings → Platform Integration → Open API (eye icon) — **not** the application's display name. |
| Authentication Mode | Yes | `Client Credentials` or `Authorization Code` — see below. |
| Client ID | Yes | From the Open API application. |
| Client Secret | Yes | From the Open API application (shown once at creation). |
| Authorization Code | Authorization Code mode only | One-time code from the controller's authorization URL. Used once on save, then cleared. |
| Redirect URI | Authorization Code mode only | Must exactly match the redirect URI configured on the Open API application. |
| Refresh Token | Internal | Populated and kept current automatically. Leave blank; don't edit. |
| Verify TLS certificate | No (default checked) | Uncheck for a self-signed certificate — common on local OC200 deployments. |

Saving an account makes a live `listSites` call through it. If that fails, the save is
rejected with a specific error (bad credentials, unreachable host, wrong Omada ID)
instead of silently succeeding and failing hours later on the first input poll.

### Authentication modes

**Client Credentials** (default) — a headless, app-to-app application (Omada's "Client"
mode). Just Client ID + Client Secret; no further setup needed.

**Authorization Code** — delegated to a specific Omada operator account (Omada's
"Authorization Code" mode). Requires:

1. A one-time authorization code, obtained by visiting the controller's authorization
   URL in a browser, logging in as the operator this application is delegated to, and
   approving access.
2. The application's Redirect URI, matched exactly.

On save, the code is exchanged for an access token and a refresh token; the code is then
cleared (it's single-use and can't be reused on a later edit). The refresh token is
stored and rotated automatically on every renewal from then on — you shouldn't need to
re-enter a code again unless the refresh token itself is revoked on the controller.

## Proxy

*Configuration → Proxy*

Standard UCC proxy tab: enable/disable, proxy type (`http`/`socks4`/`socks5`), host,
port, optional username/password, and a DNS-resolution toggle (routes hostname lookups
through the proxy too — relevant for `socks5`). When enabled, every API call this add-on
makes — including authentication — goes through the configured proxy.

## Logging

*Configuration → Logging*

Standard UCC logging tab — sets the log level (`DEBUG`/`INFO`/`WARN`/`ERROR`) used by
all inputs and the field-discovery endpoints. Internal logs land in
`index=_internal source=*ta_omada_oc200*`. Turn this up to `DEBUG` when troubleshooting
a specific input — see [Troubleshooting](Troubleshooting).

## Next step

Continue to **[Inputs Reference](Inputs-Reference)** to create your first input.
