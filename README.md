# commander-releases

Public **artifact-only** feed for Commander automatic updates.

This repository stores signed Electrobun updater payloads published by the private
[`ruizrica/commander-v2`](https://github.com/ruizrica/commander-v2) release workflow:

- `stable-macos-arm64-update.json`
- `stable-macos-arm64-Commander.app.tar.zst`
- optional `stable-macos-arm64-*.patch` files

It does **not** contain Commander source, private release notes, credentials, or DMG installers.
Anonymous HTTPS downloads from GitHub Releases are intentional.

Feed base URL:

`https://github.com/ruizrica/commander-releases/releases/latest/download`
