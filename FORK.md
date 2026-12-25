# Xray-core with legacy REALITY X25519 support

This fork tracks upstream [`XTLS/Xray-core`](https://github.com/XTLS/Xray-core)
and keeps REALITY servers compatible with ClientHello messages that do not
contain `X25519MLKEM768`.

## Changes

- `go.mod` replaces `github.com/xtls/reality` with
  [`danpetrv/REALITY`](https://github.com/danpetrv/REALITY) branch
  `legacy-x25519`, which restores the key share selection from before
  [`8cdf7bf9c7f0`](https://github.com/XTLS/REALITY/commit/8cdf7bf9c7f09cb9814bf08c3eb877f68b85fba8).
- `testing/scenarios/vless_test.go` includes legacy `ios`, `edge` and `qq`
  fingerprints in `TestVlessRealityFingerprints`.
- `.github/workflows/reality-legacy-release.yml` checks for new upstream
  Xray-core releases every 6 hours, merges the release tag into the
  `reality-legacy` branch, rebuilds with the latest `legacy-x25519` REALITY
  fork, and publishes a release tagged `<upstream-tag>-legacy`.

## Releases

Each release contains:

- `xray-linux-amd64` and `xray-linux-arm64` — raw Linux binaries;
- `Xray-linux-64.zip` and `Xray-linux-arm64-v8a.zip` (+ `.dgst`) —
  upstream-compatible archives with geodata;
- `sha256sums.txt` — SHA-256 checksums.

## Using with Remnawave Node

Option 1: set `CUSTOM_CORE_URL` to the raw binary URL for the node
architecture, for example:

```text
https://github.com/danpetrv/Xray-core/releases/download/<tag>-legacy/xray-linux-amd64
```

Option 2: configure the panel `core` section with the raw binary URL and the
matching `sha256` from `sha256sums.txt`; Remnawave Node verifies the checksum
and switches the core symlink.
