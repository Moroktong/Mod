# Agora — personal AI-built modification ("Agora RS Mod")

Personal, unofficial modification of **Agora** — https://github.com/newo-ether/Agora

## Download

**Latest build: [build 19](https://github.com/Moroktong/Mod/releases/tag/build-19)** (2026-12-15)

- **APK:** [agora-rs-mod-19.apk](https://github.com/Moroktong/Mod/releases/download/build-19/agora-rs-mod-19.apk) — 69 893 288 bytes, sha256 `3596f0214a2514074c2162dc4b565409aa5bcb79471713d1bd3c7e10eba2de83`
- **Corresponding source:** [source.tar.gz](https://github.com/Moroktong/Mod/releases/download/build-19/source.tar.gz)
- **All releases:** https://github.com/Moroktong/Mod/releases

Every release is cumulative: it already contains all changes from the earlier builds.

## What this is

- **A personal modification created with the help of AI.** The repository owner defines the features, AI assistants write the code, and the owner reviews and accepts the result. It is not a product, not a fork with a community, and not an official Agora release.
- **Not affiliated with or endorsed by** the Agora project. The Agora name, logo and screenshots belong to their authors.
- **License:** GNU GPL v3.0 (see the upstream `LICENSE`). Corresponding source is shipped with every release.
- **Upstream commit:** `911da39204ec1656cf90fc12f6a2ccd071dcef8c`
- **Changes:** `recursive-subagents.patch.b64` and the patch bundles in `fixes/` (plain `*.patch` files plus `buildNN.b64.tar.gz.part*` bundles), applied on top of the pinned upstream commit by the build workflow.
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

### 4. Subagent creation instruction and child restrictions (implemented, build 15)

- **Settings → Subagents → Subagent creation instruction** — editable text appended to the `agent_spawn` tool description. The built-in text tells the AI to save the child model's context: disable the tool groups the task does not need, start from baseline model settings, use a system prompt only when it helps. A blank value falls back to the built-in text.
- `agent_spawn` accepts optional narrowing for the new child: `disabled_tool_groups`, `disabled_tools`, `context_window`, `temperature`, `thinking_effort`, `thinking_budget_tokens`, `low_context_mode`, `system_prompt_id`, `context_warning_threshold_percent`. Access can only shrink: disabled groups and tools are inherited and allowlists intersect. Unknown tool group ids and unknown system prompt ids fail the call.

### 5. Subagent hierarchy (implemented, builds 16 and 18)

A hierarchy template is a named tree of **cells** with dotted ids (`0`, `1`, `1.1`, `1.2.1`, ...): `1` is a slot for a child of the root conversation, `1.1` is a slot for a child of a subagent sitting in `1`, and so on. One subagent per cell; an occupied cell cannot be reused; deleting a subagent frees its cell.

- **Settings → Subagents → Hierarchy templates** — create a template and add top-level cells and child cells. A cell can set: title, cell instruction (prepended to the subagent's first task), call instruction for the parent, fixed model, **locked** (the parent cannot override any of the cell's settings), tool groups, per-tool checkboxes, "Allow new tools", context window, temperature, thinking effort, thinking budget, Low Context Mode, system prompt, context warning threshold.
- **Per-tool tools and "Allow new tools".** Every built-in tool has its own checkbox in the cell. With "Allow new tools" on (default) the cell lists the tools disabled for it. With it off the cell is a strict allowlist: only the tools checked in the cell stay available, and everything the cell does not list — including tools added in later builds — is switched off.
- **Import / export.** Export saves the template as a `.json` file through the system save dialog (the text can also be copied). Import reads a `.json` file picked in the system file picker or pasted JSON (one template or an array); existing templates are kept, id conflicts get new ids.
- **Duplicate** copies a cell together with its whole branch of child cells under the next free id and inserts the copy right after the original.
- **Using a template:** in a root chat open the composer menu (⋯) → **Advanced settings** → **Subagent hierarchy** → choose a template (subagent tools must be enabled). The model then sees the available cells in the `agent_spawn` description (`cell_id`, `title`, `locked`, `occupied`, `model_id`, `config`, `call_instruction`) and passes `cell_id`; omitting it picks the first free cell. Only the root chat can fill top-level cells, and a subagent in cell `1` may fill only cells `1.x`. Locked cells keep their own configuration; the parent's narrowing arguments do not apply to them.

### 6. Per-tool switches and tool token costs (implemented, build 17)

- The chat tool list (the dialog with the switches for the tools sent to the model) now has a switch for every **individual tool**, not only per group. Switched-off tools are not sent to the model; subagents inherit those settings, and `agent_spawn.disabled_tools` narrows them further.
- Every tool description ends with `Token cost: ~N tokens of context per request.`, priced with the conversation's own cost model, so the model can weigh tool weight when it decides which tools to disable for a subagent.

### 7. Per-tool catalog with token costs in `agent_spawn` (implemented, build 19)

- The `agent_spawn` description now ends with the list of **every tool this session actually offers the model** instead of the static list of all group ids: tool name, `~N tokens` of context per request and a one-sentence usage brief, tagged with the group id in brackets (`- [terminal] shell_exec (~145 tokens): ...`). Tools hidden from the session by its groups, feature switches, per-tool switches or allowlist are not listed, so the AI sees exactly its own tools.
- With that list the model can turn single tools off with `disabled_tools` or whole groups with `disabled_tool_groups`. A child inherits the parent's tools by default, and narrowing can only turn tools off — nothing can be enabled.
- Context-tool access is inherited by intersection too, so a child never gains a tool class its parent lacks.
- The built-in subagent creation instruction points to that list instead of enumerating all tool groups; the reported cost of `agent_spawn` itself is measured with the catalog included.

## Build

`.github/workflows/build-apk.yml` clones upstream at the pinned commit, applies `recursive-subagents.patch.b64`, all plain `fixes/*.patch` files and every `fixes/buildNN.b64.tar.gz.part*` bundle, builds `assembleFdroidRelease` and publishes the APK plus a source archive to Releases.

## Source

Complete corresponding source = the upstream tarball at the pinned commit + the patches in this repository. Every release ships `source.tar.gz` containing both.

See `FEATURES.md` for the Russian description.
