# flightbox-fw

This repository holds only Flight Box firmware binaries and the update manifest.
The source code is private.

The Flight Box (MatrixPortal S3, one 64x32 panel) checks
`https://github.com/Frinckles/flightbox-fw/releases/latest/download/flightbox.json`
about 45 seconds after boot and then every 6 hours. If the manifest names a newer
version, it downloads that release's `one_panel.bin`, checks the size and sha256,
and only then switches over. It never downgrades, and it rolls back if the new
image does not come up healthy.

Each release is tagged `fw-<version>` and carries two assets:

- `one_panel.bin`: the public build (`pio run -e one_panel_public`), which contains no Wi-Fi credentials or API token. Those live in the board's saved settings (NVS).
- `flightbox.json`: `product`, `device`, `version`, `url`, `sha256`, `size`.
