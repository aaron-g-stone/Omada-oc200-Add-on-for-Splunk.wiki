# Building From Source

## Requirements

- Python 3.9+ (build environment; the shipped package targets 3.9+ at runtime)
- [`splunk-add-on-ucc-framework`](https://splunk.github.io/addonfactory-ucc-generator/)
- `splunk-appinspect`, for validation

```bash
pip install splunk-add-on-ucc-framework splunk-appinspect
```

## Build

```bash
ucc-gen build \
  --source ta_omada_oc200/package \
  --config ta_omada_oc200/globalConfig.json \
  --ta-version <X.Y.Z>
```

This generates the full app into `output/ta_omada_oc200/`, including the account/input
CRUD REST handlers, the five field-discovery endpoints (via `options.restHandlers` in
`globalConfig.json`), and runs `additional_packaging.py`'s `cleanup_output_files` hook
afterward.

## Strip non-portable binaries

Dependency installation can pull in compiled wheels (notably `charset_normalizer`) that
won't load on a different architecture/Python version than the build host. Strip them
and verify:

```bash
rm -rf output/ta_omada_oc200/lib/charset_normalizer* output/ta_omada_oc200/lib/*__mypyc*.so
python3 verify_portability.py output/ta_omada_oc200 --target-python 3.9 --fix
```

(`verify_portability.py` is part of the internal build tooling used for this project;
adapt or omit if you don't have it — the key requirement is no compiled `.so`/binary
files under `lib/`, and all pinned dependencies resolving on pure-Python wheels for
Python 3.9+.)

## Package

```bash
ucc-gen package --path output/ta_omada_oc200
```

Produces `ta_omada_oc200-<X.Y.Z>.tar.gz` in the current directory.

## Validate

```bash
splunk-appinspect inspect ta_omada_oc200-<X.Y.Z>.tar.gz --mode precert --included-tags cloud
```

Expected result: **0 errors, 0 failures**, 2 accepted `future_failure`s (see
[Troubleshooting](Troubleshooting#appinspect-shows-2-future_failures)), and a handful of
informational warnings from bundled/vendored libraries (not this add-on's own code).

## Dependencies

`package/lib/requirements.txt` is pinned to pure-Python wheels so the build is portable
across architectures:

```
splunktaucclib
solnlib==7.0.0
splunk-sdk
requests==2.32.3
chardet==5.2.0
requests[socks]
```

`solnlib==7.0.0` specifically avoids the `grpcio`/`opentelemetry` compiled dependencies
introduced in `solnlib` 8.x. `chardet` is vendored as a pure-Python fallback so
`charset_normalizer`'s compiled wheel can be safely stripped post-build.
