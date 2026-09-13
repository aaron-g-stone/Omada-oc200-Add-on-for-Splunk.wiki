# Installation

## 1. Create an Open API application on the controller

On the OC200 controller: **Settings → Platform Integration → Open API** → create a new
application.

Choose the mode that matches how you want to authenticate — see
[Configuration § Authentication modes](Configuration#authentication-modes) for the
difference:

- **Client** (client_credentials) — a headless, app-to-app application. Simplest option
  for most setups.
- **Authorization Code** — delegated to a specific Omada operator account.

Grant the application read access to the site(s) you want to monitor, then record:

- **Omada ID** (`omadacId`) — shown via the eye icon on the Platform Integration page.
  This is a long hex string (e.g. `a8e7022620da2cabab31fc8b636ad69a`) — **not** the
  application's display name. This is the single most common setup mistake; double-check
  you have the hex ID, not the name you gave the application.
- **Client ID** and **Client Secret** — the secret is shown only once at creation time.
- If using Authorization Code mode: the application's **Redirect URI**, and a one-time
  **authorization code** (obtained by visiting the controller's authorization URL in a
  browser, logging in as the operator, and approving access).

You'll also need the controller's local management URL, e.g. `https://192.168.0.6:8043`.

## 2. Create Splunk indexes

- A regular **events** index for the `devices`, `clients`, and `internet` inputs.
- A **metrics** index for the `device_stats` and `client_stats` inputs
  (**Settings → Indexes → New Index → Index Data Type: Metrics**). A single metrics
  index can be shared by both inputs, or you can use separate ones.

## 3. Install the package

Via the UI: **Apps → Manage Apps → Install app from file**, upload
`ta_omada_oc200-<version>.tar.gz`, restart Splunk if prompted.

Via the CLI:

```bash
splunk install app ta_omada_oc200-<version>.tar.gz
```

## 4. Add an account

Go to **Configuration → Account → Add**. See
[Configuration](Configuration) for what each field means and how the two authentication
modes differ. Saving the account makes a live test call to the controller — a bad URL,
Omada ID, or credential is rejected immediately with a specific error message rather
than failing silently later.

## 5. Create your first input

Go to **Inputs → Create New Input**, pick one of the five input types, and configure it.
See [Inputs Reference](Inputs-Reference) for the full field-by-field breakdown, and
[Live Field Discovery](Live-Field-Discovery) if you want to trim which fields get
ingested rather than take everything.

## Upgrading

Reinstalling a newer version of the `.tar.gz` over an existing install is generally
safe — existing accounts and inputs are preserved. If a specific release note in the
[Changelog](Changelog) says otherwise (e.g. a field rename that affects a saved "Fields"
selection), it will call that out explicitly.
