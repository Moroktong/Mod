# Agora MT — personal AI-built modification of Agora

Personal, unofficial modification of **Agora** — https://github.com/newo-ether/Agora

## Download

**Latest build: [build 44](https://github.com/Moroktong/Mod/releases/tag/build-44)** (2026-12-18)

- **APK:** [agora-mt-44.apk](https://github.com/Moroktong/Mod/releases/download/build-44/agora-mt-44.apk) — 69 983 108 bytes, sha256 `fc615af958f29e29425bbc12a42eadb8720fdb33c3ce778e3490b46381071f51`
- **Corresponding source:** [source.tar.gz](https://github.com/Moroktong/Mod/releases/download/build-44/source.tar.gz) — 32 016 850 bytes, sha256 `3cae4b80e7e540fff573140f66dbd0d89bd30ce8b311b61af90611048c00fa76`
- **All releases:** https://github.com/Moroktong/Mod/releases

Every release is cumulative: it already contains all changes from the earlier builds.

## What this is

- **A personal modification created with the help of AI.** The repository owner defines the features, AI assistants write the code, and the owner reviews and accepts the result. It is not a product, not a fork with a community, and not an official Agora release.
- **Not affiliated with or endorsed by** the Agora project. The Agora name, logo and screenshots belong to their authors.
- **License:** GNU GPL v3.0 (see the upstream `LICENSE`). Corresponding source is shipped with every release.
- **Upstream commit:** `911da39204ec1656cf90fc12f6a2ccd071dcef8c`
- **Changes:** `recursive-subagents.patch.b64` and the patch bundles in `fixes/` (plain `*.patch` files plus `buildNN.b64.tar.gz.part*` bundles), applied on top of the pinned upstream commit by the build workflow.
- **Application ID:** `com.newoether.agora.mt` — a separate app; since build 44 it is signed with the committed public debug keystore (`signing/debug.keystore.b64`), so builds 44+ install as updates over each other. Earlier builds of this mod with `com.newoether.agora.rs.mod` stay separate and are not updated; build 43 of `com.newoether.agora.mt` used a lost throwaway key and must be uninstalled once before installing build 44+.
- **Label:** "Agora MT" (formerly "Agora RS Mod") — renamed so the build cannot be mistaken for an official release; the APK file is named `agora-mt-NN.apk`.
- Signed with the committed debug key — not for store distribution; builds 44+ share it and update in place.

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

### 8. Chat cold memory (implemented, build 20)

The model can keep detailed notes about a task outside the context window, in **memory cells** of its own chat, and read them back after the context is compressed:

- Tools `cold_memory_list`, `cold_memory_read`, `cold_memory_write` and `cold_memory_delete`. A cell has a short name and a body; its index (name, size, short preview) is frozen into the prompt template together with the system prompt, so the model keeps seeing its notes against one steady prompt during a run and after compaction.
- **Settings → Context → Chat cold memory**: switch **Cold memory** (on by default), **Memory cells** (1–40, default 12), **Cell size** (200–8000 tokens, default 2000) and the editable cold memory instruction. When every cell is taken, the model is told to merge related cells before writing a new one.
- Each cell has its own conversation: no other chat or subagent can read or write these cells.
- Composer menu (⋯) → **Chat cold memory** lists this chat's cells with their size and lets the owner open or delete one.

### 9. Cold memory per chat and per hierarchy cell (implemented, build 21)

- **Per-chat overrides.** The composer menu screen **Chat cold memory** now sets the chat's own switch, **Memory cells**, **Cell size** and instruction prompt on top of the global values; anything left unset follows Settings → Context, a blank prompt falls back to the global instruction, and **Reset to the global settings** clears every override. The frozen cell index, the `cold_memory_*` tools and the context projection all use the chat's effective values.
- **Per-cell hierarchy setup.** A subagent hierarchy cell gained the same four fields: cold memory *inherit / on / off*, cells limit, cell size and a cell-specific instruction. They are applied as the child's own cold memory store (keyed by the child's conversation), so a subagent's cold memory can be prepared up front in the template, including for subagents that are spawned many levels deep.
- The `agent_spawn` cell summary reports these settings (`cold_memory: on|off`, `cold_memory_max_cells`, `cold_memory_max_tokens_per_cell`, `cold_memory_prompt is set`) so the model can see a child's memory budget when it plans the delegation.
- A subagent's cold memory is now decided by the child's own settled settings (its chat overrides or its hierarchy cell) instead of being forced to intersect with the parent's switch.

### 10. Multi-part file_write and larger shell payloads (implemented, build 23)

- `file_write` takes `append=true`: the content is added to the end of an existing file instead of replacing it, a missing file is created, and the result reports `"appended": true`. A model whose single response is smaller than the file writes the first part, then appends the rest in order; an append that would push the whole file past the write limit is refused.
- `shell_exec` accepts commands up to 256 KB UTF-8 (was 64 KB) and retains up to 2 MB of output per call.
- One `file_write` call still writes at most 1 MB in total.

### 11. Per-model limits (implemented, builds 24 and 25)

- **Settings → Models → Add / Edit Custom Model** has two optional numeric fields: **Max response tokens** and **Max file_write size, KB**, plus the history switch described in section 12. Blank or 0 keeps the app defaults, so already added models behave as before.
- Models fetched from the provider list get the same limits through the limits button (sliders icon) on the model row, which opens the **Model limits** dialog.
- The response limit is a ceiling: the request budget (a chat override or the global default) is clamped to it, and when nothing else sets a budget, the model's own number is used. The WebUI chat composer shows the same clamped default.
- The write limit caps one `file_write` payload for that model (the app-wide 1 MB limit is never exceeded) and is named in the `file_write` description the model receives, so it can plan the split.
- Limits travel with the settings export/import (`modelLimits` entry) and are cleared together with the settings reset.
- Renaming a custom model keeps its limits; deleting the model drops them.

### 12. Optional trimming of big tool payloads in history (implemented, build 25)

- When a conversation grows, old tool calls stay in every provider request: a 200 KB `file_write` argument or a 2 MB `shell_exec` log is re-sent again and again. The app now shortens that copy while the request is being assembled — the chat, exports and search keep the complete text, the database is untouched.
- **What is shortened:** a tool-call argument string longer than 8 KB is replaced by a short placeholder naming the field and its size; a tool result longer than 8 KB keeps its **first 2 000** and **last 4 000** characters with a placeholder in between, so the start of the output and the tail of a build log both survive.
- **Never touched:** the newest tool round (what the model just read or wrote) and every `cold_memory_read` / `cold_memory_list` result, so memory notes are never truncated. Old rows without a tool call id keep their arguments untouched (their wire id is derived from the argument text).
- **Appending writes:** for `file_write` / `cold_memory_write` with `append=true` the placeholder keeps the **last 1 000 characters** of the chunk, so the model can continue from the exact character where it stopped.
- The switch is **per model**: **Settings → Models** → the limits dialog has **Trim big tool payloads in history** (on by default). Turning it off sends the complete payloads to that model.
- The token estimate, the context-usage indicator and the compactor see the same trimmed copy, so the budget numbers match what is really sent.

### 13. Tool-output token economy and model prompt hints (implemented, build 43)

- **Tool output (Settings -> Context).** New groups **Tool output** and **Prompt hints in the system prompt**: the switch **Trim big tool calls in history** (moved from the per-model dialog, on by default), the `file_write` size limit in KB (0 — the app-wide 1 MB limit), switches for the **stacktrace compactor** and the **test/lint output compactor**, the **stack trace frame limit** (5-200), and five prompt-hint switches (git diff, file read range, edit patch, `context_status`, shell head/tail).
- **Old shell-output compactors.** For `shell_exec` / `shell_job_get` / `shell_job_wait` results from older rounds (the newest round is never touched) stack traces are compacted: framework frames, repeated frames and frames above the limit become short markers such as `… N framework frames omitted`, `… N more frames omitted` and `frame (×N)`; passed tests in a test report collapse to `… N passed tests omitted`. Compaction is idempotent and applies only when the text becomes shorter.
- **`file_grep`** gained `limit` (default 500, 1..500), `files_only` (return only matching file paths) and `include_ignored` (do not skip `.gitignore` files). `.gitignore` is honored by default; when a backend cannot read ignore rules, the result says so.
- **Per-chat and per-hierarchy-cell overrides.** The composer sheet **Chat cold memory** now has a **Tool output in this chat** section: payload trimming, file write limit, stacktrace and test-output compactors. A hierarchy cell has the same two fields for payload trimming and the file write limit. Priority: chat override -> hierarchy cell -> model limits -> global settings.
- **Model limits.** The per-model payload-trim and file-write fields are gone; instead there is a **Context warning threshold** slider 50-100% (a per-model override, unset by default). All context limits (warning threshold, compaction threshold, cold-memory cells 1-40, tokens per cell 200-8000) are now numeric inputs.
- All new features are on by default and have a switch or setting in the UI.
- Build 44 fixes a file-split mistake: the **Tool output** and **Prompt hints in the system prompt** groups were not shown on the Context settings page; they are visible now.

## Build

`.github/workflows/build-apk.yml` clones upstream at the pinned commit, applies `recursive-subagents.patch.b64`, all plain `fixes/*.patch` files and every `fixes/buildNN.b64.tar.gz.part*` bundle, builds `assembleFdroidRelease` and publishes the APK plus a source archive to Releases.

## Source

Complete corresponding source = the upstream tarball at the pinned commit + the patches in this repository. Every release ships `source.tar.gz` containing both.

See `FEATURES.md` for the Russian description.
