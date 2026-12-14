# Agora — personal AI-built modification ("Agora RS Mod")

Personal, unofficial modification of **Agora** — https://github.com/newo-ether/Agora

## What this is

- **A personal modification created with the help of AI.** The repository owner defines the features, AI assistants write the code, and the owner reviews and accepts the result. It is not a product, not a fork with a community, and not an official Agora release.
- **Not affiliated with or endorsed by** the Agora project. The Agora name, logo and screenshots belong to their authors.
- **License:** GNU GPL v3.0 (see the upstream `LICENSE`). Corresponding source is shipped with every release.
- **Upstream commit:** `911da39204ec1656cf90fc12f6a2ccd071dcef8c`
- **Changes:** `recursive-subagents.patch` and `fixes/*.patch`, applied on top of the pinned upstream commit by the build workflow.
- **Application ID:** `com.newoether.agora.rs.mod` — installs alongside the official Agora app and alongside the earlier "Agora RS" build.
- **Label:** "Agora RS Mod" — renamed so the build cannot be mistaken for an official release.
- Signed with a debug key — not for store distribution.

## Features added by the maintainer

### 1. Recursive subagents (implemented)

Subagents can delegate further, with a configurable nesting depth (`recursive-subagents.patch` + fixes).

- Max nesting depth setting for subagent delegation.
- Nested (level 2, 3, ...) subagents are shown in the capsule row and can be opened; previously only direct children were visible (`fixes/002-nested-capsules.patch`, issue #1).

### 2. Model-driven context compression (implemented, build 12)

Agora already compacts context with a separate model call (manual or automatic). The modification gives the model itself control over its context through tools:

- `context_status` — how many tokens the context currently holds, the model's context limit, used percentage, number of messages, and whether a context summary already exists.
- `compress_context(summary)` — the model writes its own handoff summary (goals, decisions, facts, paths, identifiers, open tasks). It does not change history yet.
- `clear_context(summary?)` — replaces the conversation history with the model's summary; work continues in a fresh run from that summary.

Compaction stays non-destructive: the old messages remain in the database; only the provider-visible context starts from the summary boundary. Works in chats, Tasks/Loops and subagents.

### 3. Context-limit warning (implemented, build 14)

The app itself warns the model before the context window fills up, so the AI does not have to remember to call `context_status`:

- Settings → Context → **Context Warning**: toggle **Warn AI about context limit**, threshold **50–100%** of the selected model window (default 80%), editable **Warning Prompt** (with placeholders `{percent}`, `{used_tokens}`, `{limit_tokens}`, `{remaining_tokens}`, `{threshold_percent}`) and editable **Compression Prompt**.
- Once the estimated context reaches the threshold, every provider request while above it gets an API-only notice (not persisted in the database): rendered warning + compression instructions. The AI is told to finish urgent tasks, save results, then write the handoff summary with `compress_context` and apply it with `clear_context`.
- The warning disappears automatically after compaction; disabled during compact and Low Context generations.

## Build

`.github/workflows/build-apk.yml` clones upstream at the pinned commit, applies the patches, builds `assembleFdroidRelease` and publishes the APK plus a source archive to Releases.

## Source

Complete corresponding source = the upstream tarball at the pinned commit + the patches in this repository. Every release ships `source.tar.gz` containing both.

See `FEATURES.md` for the Russian description.
