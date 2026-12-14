# Agora RS — unofficial build

Unofficial, modified build of **Agora** — https://github.com/newo-ether/Agora

- **Upstream commit:** `911da39204ec1656cf90fc12f6a2ccd071dcef8c`
- **License:** GNU GPL v3.0 (see the upstream `LICENSE`)
- **Changes:** `recursive-subagents.patch` (recursive subagents with a configurable nesting depth) and `fixes/*.patch`
- **Not affiliated with or endorsed by** the Agora project. The Agora name, logo and screenshots belong to their authors.
- **Application ID:** `com.newoether.agora.rs` — installs alongside the official app
- **Label:** “Agora RS” (renamed so the build cannot be mistaken for an official release)
- Signed with a debug key — not for store distribution.

## Build

`.github/workflows/build-apk.yml` clones upstream at the pinned commit, applies the patches, builds `assembleFdroidRelease` and publishes the APK plus a source archive to Releases.

## Source

Complete corresponding source = the upstream tarball at the pinned commit + the patches in this repository. Every release ships `source.tar.gz` containing both.
