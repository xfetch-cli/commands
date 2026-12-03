# Changelog

## 2026-12-03 — 0.1.2

- Migrated to `xfetch-command-api` 0.3.2 and answers admin `describe`
  requests.

## 0.1.1

- Added live ASCII progress bars through the host log and `--no-progress`.
- The final summary now includes an ASCII completion bar.

## 0.1.0

- Initial `confighunter` command.
- Installs presets from `xfetch-cli/configs/configshunter`, verifies SHA-256
  digests, decodes base64 image assets and backs up replaced files.
- Prints preset requirements and the preset README after installation.
