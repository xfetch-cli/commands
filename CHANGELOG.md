# Changelog

## Unreleased

- Catalog entries for `github` and `confighunter` now declare
  `"runtime": "wasm"` with `"guest_runtime": "core"`, matching the WebAssembly
  command artifacts and the plugins/effects/extensions catalogs.

## 2026-12-03

- Command addons now use the shared command request parser, so they answer
  `describe` admin requests with name, version, description and usage.
- Bumped both command versions by one patch.
- Expanded `.gitignore` and documented the dev-branch PR workflow.

## 0.2.1

- `confighunter` now prints live ASCII progress while installing and supports
  `--no-progress` for scripted use.

## 0.2.0

- Added the `confighunter` command addon, which installs complete presets from
  [`xfetch-cli/configs`](https://github.com/xfetch-cli/configs) with SHA-256
  verification, base64 image decoding and backups.

## 0.1.1

- Migrated `xfetch-guest-api` to 0.3.1.
- SDK dependencies now resolve from crates.io; the temporary git branch is no
  longer required.

## 0.1.0

- Initial catalog with the `github` command addon, including a prebuilt
  `dist/github.wasm` artifact.
