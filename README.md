# Agora MT — personal AI-built modification of Agora

Personal, unofficial modification of **Agora** — https://github.com/newo-ether/Agora

## Download

**Latest build: [build 54](https://github.com/Moroktong/Mod/releases/tag/build-54)** (2026-12-24)

- **APK:** [agora-mt-54.apk](https://github.com/Moroktong/Mod/releases/download/build-54/agora-mt-54.apk) — 70 026 736 bytes, sha256 `d0d5897820d678d9b475fae1f45215f4cb5ba83e7193987de04f04b131060e6e`
- **Corresponding source:** [source.tar.gz](https://github.com/Moroktong/Mod/releases/download/build-54/source.tar.gz) — 32 070 409 bytes, sha256 `41b4e61b0cd0551a67a25272047d5963b51f35215eed3f28d1afdef41fdfc8ea`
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

## What is added on top of Agora

Everything below is missing from upstream Agora. Every feature is on by default and has a switch or a setting in the UI.

| Area | What it adds |
| --- | --- |
| **Subagents** | Recursive delegation, an editable creation instruction, child restrictions, hierarchy templates built from cells with their own model, tools and limits, and a manual stop that stays silent towards the parent. |
| **Cold memory** | The model keeps notes about a task in named cells of its own chat and reads them back after compaction; per-chat and per-cell setup. |
| **Context control** | `context_status` / `compress_context` / `clear_context` tools and an app-side warning before the context window fills up. |
| **Token economy** | Trimming of big tool payloads in history, shell-output compactors, prompt hints in the system prompt, a price tag on every tool, per-tool switches. |
| **Models** | Per-model limits, and **model pools**: one model in every list that fails over across providers, balances parallel requests, keeps a health table and tests members before use. |
| **Interface** | Numeric inputs instead of preset sliders for every context limit, new settings groups, English and Russian texts throughout. |

### 1. Subagents

#### 1.1 Recursive subagents

Subagents can delegate further, with a configurable nesting depth (`recursive-subagents.patch` + fixes).

- Max nesting depth setting for subagent delegation.
- Nested (level 2, 3, ...) subagents are shown in the capsule row and can be opened; previously only direct children were visible (`fixes/002-nested-capsules.patch`, issue #1).

#### 1.2 Subagent creation instruction and child restrictions

- **Settings → Subagents → Subagent creation instruction** — editable text appended to the `agent_spawn` tool description. The built-in text tells the AI to save the child model's context: disable the tool groups the task does not need, start from baseline model settings, use a system prompt only when it helps. A blank value falls back to the built-in text.
- `agent_spawn` accepts optional narrowing for the new child: `disabled_tool_groups`, `disabled_tools`, `context_window`, `temperature`, `thinking_effort`, `thinking_budget_tokens`, `low_context_mode`, `system_prompt_id`, `context_warning_threshold_percent`. Access can only shrink: disabled groups and tools are inherited and allowlists intersect. Unknown tool group ids and unknown system prompt ids fail the call.

#### 1.3 Subagent hierarchy templates

A hierarchy template is a named tree of **cells** with dotted ids (`0`, `1`, `1.1`, `1.2.1`, ...): `1` is a slot for a child of the root conversation, `1.1` is a slot for a child of a subagent sitting in `1`, and so on. One subagent per cell; an occupied cell cannot be reused; deleting a subagent frees its cell.

- **Settings → Subagents → Hierarchy templates** — create a template and add top-level cells and child cells. A cell can set: title, cell instruction (prepended to the subagent's first task), call instruction for the parent, fixed model, **locked** (the parent cannot override any of the cell's settings), tool groups, per-tool checkboxes, "Allow new tools", context window, temperature, thinking effort, thinking budget, Low Context Mode, system prompt, context warning threshold, cold memory, tool-output overrides.
- **Per-tool tools and "Allow new tools".** Every built-in tool has its own checkbox in the cell. With "Allow new tools" on (default) the cell lists the tools disabled for it. With it off the cell is a strict allowlist: only the tools checked in the cell stay available, and everything the cell does not list — including tools added in later builds — is switched off.
- **Import / export.** Export saves the template as a `.json` file through the system save dialog (the text can also be copied). Import reads a `.json` file picked in the system file picker or pasted JSON (one template or an array); existing templates are kept, id conflicts get new ids.
- **Duplicate** copies a cell together with its whole branch of child cells under the next free id and inserts the copy right after the original.
- **Using a template:** in a root chat open the composer menu (⋯) → **Advanced settings** → **Subagent hierarchy** → choose a template (subagent tools must be enabled). The model then sees the available cells in the `agent_spawn` description (`cell_id`, `title`, `locked`, `occupied`, `model_id`, `config`, `call_instruction`) and passes `cell_id`; omitting it picks the first free cell. Only the root chat can fill top-level cells, and a subagent in cell `1` may fill only cells `1.x`. Locked cells keep their own configuration; the parent's narrowing arguments do not apply to them.

#### 1.4 A subagent runs with its own tools

- A child created from a hierarchy cell takes its tool set from the cell's own settings, an ad-hoc child keeps inheriting the composer toggles of its parent, and `agent_spawn` arguments only narrow the result further. Previously a tool group switched off in the parent chat also stripped that group from a cell that had it enabled (build 47).
- A child now receives its own hierarchy template and cell list, so the `agent_spawn` description shows the cells it may fill rather than the parent's.

#### 1.5 Stopping a subagent by hand

- Stopping a running subagent manually from the UI reports nothing to the parent: no "stopped" result is queued and nothing is delivered to the parent's context (build 53). A subagent that fails, or whose process was recovered after an app restart, still reports its failure as before; a parent that stops it with `agent_stop` still receives the `stopped` result.

### 2. Cold memory

#### 2.1 Chat cold memory

The model can keep detailed notes about a task outside the context window, in **memory cells** of its own chat, and read them back after the context is compressed:

- Tools `cold_memory_list`, `cold_memory_read`, `cold_memory_write` and `cold_memory_delete`. A cell has a short name and a body; its index (name, size, short preview) is frozen into the prompt template together with the system prompt, so the model keeps seeing its notes against one steady prompt during a run and after compaction.
- **Settings → Context → Chat cold memory**: switch **Cold memory** (on by default), **Memory cells** (1–40, default 12), **Cell size** (200–8000 tokens, default 2000) and the editable cold memory instruction. When every cell is taken, the model is told to merge related cells before writing a new one.
- Each cell has its own conversation: no other chat or subagent can read or write these cells.
- Composer menu (⋯) → **Chat cold memory** lists this chat's cells with their size and lets the owner open or delete one.

#### 2.2 Cold memory per chat and per hierarchy cell

- **Per-chat overrides.** The composer menu screen **Chat cold memory** now sets the chat's own switch, **Memory cells**, **Cell size** and instruction prompt on top of the global values; anything left unset follows Settings → Context, a blank prompt falls back to the global instruction, and **Reset to the global settings** clears every override. The frozen cell index, the `cold_memory_*` tools and the context projection all use the chat's effective values.
- **Per-cell hierarchy setup.** A subagent hierarchy cell gained the same four fields: cold memory *inherit / on / off*, cells limit, cell size and a cell-specific instruction. They are applied as the child's own cold memory store (keyed by the child's conversation), so a subagent's cold memory can be prepared up front in the template, including for subagents that are spawned many levels deep.
- The `agent_spawn` cell summary reports these settings (`cold_memory: on|off`, `cold_memory_max_cells`, `cold_memory_max_tokens_per_cell`, `cold_memory_prompt is set`) so the model can see a child's memory budget when it plans the delegation.
- A subagent's cold memory is decided by the child's own settled settings (its chat overrides or its hierarchy cell) instead of being forced to intersect with the parent's switch.

### 3. Context control

#### 3.1 Model-driven context compression

Agora already compacts context with a separate model call (manual or automatic). The modification gives the model itself control over its context through tools:

- `context_status` — how many tokens the context currently holds, the model's context limit, used percentage, number of messages, and whether a context summary already exists.
- `compress_context(summary)` — the model writes its own handoff summary (goals, decisions, facts, paths, identifiers, open tasks). It does not change history yet.
- `clear_context(summary?)` — replaces the conversation history with the model's summary; work continues in a fresh run from that summary.

Compaction stays non-destructive: the old messages remain in the database; only the provider-visible context starts from the summary boundary. Works in chats, Tasks/Loops and subagents. The numbers these tools report, the warning below and the compaction threshold all count the assistant reasoning that is replayed in history (build 46).

#### 3.2 Context-limit warning

The app itself warns the model before the context window fills up, so the AI does not have to remember to call `context_status`:

- Settings → Context → **Context Warning**: toggle **Warn AI about context limit**, threshold **50–100%** of the selected model window (default 80%), editable **Warning Prompt** (with placeholders `{percent}`, `{used_tokens}`, `{limit_tokens}`, `{remaining_tokens}`, `{threshold_percent}`) and editable **Compression Prompt**.
- Once the estimated context reaches the threshold, every provider request while above it gets an API-only notice (not persisted in the database): rendered warning + compression instructions. The AI is told to finish urgent tasks, save results, then write the handoff summary with `compress_context` and apply it with `clear_context`.
- The warning disappears automatically after compaction; disabled during compact and Low Context generations.
- The threshold can be overridden per model (**Settings → Models** → limits dialog) and per subagent hierarchy cell.

### 4. Tool payloads and token economy

#### 4.1 Trimming of big tool payloads in history

- When a conversation grows, old tool calls stay in every provider request: a 200 KB `file_write` argument or a 2 MB `shell_exec` log is re-sent again and again. The app now shortens that copy while the request is being assembled — the chat, exports and search keep the complete text, the database is untouched.
- **What is shortened:** a tool-call argument string longer than 8 KB is replaced by a short placeholder naming the field and its size; a tool result longer than 8 KB keeps its **first 2 000** and **last 4 000** characters with a placeholder in between, so the start of the output and the tail of a build log both survive.
- **Never touched:** the newest tool round (what the model just read or wrote) and every `cold_memory_read` / `cold_memory_list` result, so memory notes are never truncated. Old rows without a tool call id keep their arguments untouched (their wire id is derived from the argument text).
- **Appending writes:** for `file_write` / `cold_memory_write` with `append=true` the placeholder keeps the **last 1 000 characters** of the chunk, so the model can continue from the exact character where it stopped.
- The switch is **per model**, per chat and per hierarchy cell: **Settings → Context → Tool output** holds the global value (**Trim big tool calls in history**, on by default), the composer sheet **Chat cold memory** has a **Tool output in this chat** section, and a hierarchy cell has its own two fields. Priority: chat → hierarchy cell → model → global. Turning it off sends the complete payloads.
- The token estimate, the context-usage indicator and the compactor see the same trimmed copy, so the budget numbers match what is really sent.

#### 4.2 Shell-output compactors and prompt hints

- **Tool output (Settings → Context).** Groups **Tool output** and **Prompt hints in the system prompt**: the switch **Trim big tool calls in history**, the `file_write` size limit in KB (0 — the app-wide 1 MB limit), switches for the **stacktrace compactor** and the **test/lint output compactor**, the **stack trace frame limit** (5–200), and five prompt-hint switches.
- **Old shell-output compactors.** For `shell_exec` / `shell_job_get` / `shell_job_wait` results from older rounds (the newest round is never touched) stack traces are compacted: framework frames, repeated frames and frames above the limit become short markers such as `… N framework frames omitted`, `… N more frames omitted` and `frame (×N)`; passed tests in a test report collapse to `… N passed tests omitted`. Compaction is idempotent and applies only when the text becomes shorter.
- **Prompt hints.** With the switches on, the system prompt gets short notes on using the tools well: `git diff` instead of re-reading a file, reading a range instead of the whole file, an edit patch instead of a rewrite, `context_status` for the budget, head/tail for shell output.

#### 4.3 `file_grep` options

- **`file_grep`** gained `limit` (default 500, 1..500), `files_only` (return only matching file paths) and `include_ignored` (do not skip `.gitignore` files). `.gitignore` is honored by default; when a backend cannot read ignore rules, the result says so.

#### 4.4 Tool token costs and per-tool switches

- The chat tool list (the dialog with the switches for the tools sent to the model) has a switch for every **individual tool**, not only per group. Switched-off tools are not sent to the model; subagents inherit those settings, and `agent_spawn.disabled_tools` narrows them further.
- Every tool description ends with `Token cost: ~N tokens of context per request.`, priced with the conversation's own cost model, so the model can weigh tool weight when it decides which tools to disable for a subagent.
- The `agent_spawn` description ends with the list of **every tool this session actually offers the model**: tool name, `~N tokens` of context per request and a one-sentence usage brief, tagged with the group id in brackets (`- [terminal] shell_exec (~145 tokens): ...`). Tools hidden from the session by its groups, feature switches, per-tool switches or allowlist are not listed, so the AI sees exactly its own tools.
- With that list the model can turn single tools off with `disabled_tools` or whole groups with `disabled_tool_groups`. A child inherits the parent's tools by default, and narrowing can only turn tools off — nothing can be enabled. Context-tool access is inherited by intersection too, so a child never gains a tool class its parent lacks.

#### 4.5 Large writes and shell payloads

- `file_write` takes `append=true`: the content is added to the end of an existing file instead of replacing it, a missing file is created, and the result reports `"appended": true`. A model whose single response is smaller than the file writes the first part, then appends the rest in order; an append that would push the whole file past the write limit is refused.
- `shell_exec` accepts commands up to 256 KB UTF-8 (was 64 KB) and retains up to 2 MB of output per call.
- One `file_write` call still writes at most 1 MB in total.

### 5. Models and limits

#### 5.1 Per-model limits

- **Settings → Models → Add / Edit Custom Model** has optional numeric fields: **Max response tokens** and **Max file_write size, KB** (plus the pool switch below). Blank or 0 keeps the app defaults, so already added models behave as before.
- Models fetched from the provider list get the same limits through the limits button (sliders icon) on the model row, which opens the **Model limits** dialog; the same dialog has the **Context warning threshold** override (50–100%, unset by default) and the per-model **Trim big tool calls in history** switch.
- The response limit is a ceiling: the request budget (a chat override or the global default) is clamped to it, and when nothing else sets a budget, the model's own number is used. The WebUI chat composer shows the same clamped default.
- The write limit caps one `file_write` payload for that model (the app-wide 1 MB limit is never exceeded) and is named in the `file_write` description the model receives, so it can plan the split.
- Limits travel with the settings export/import (`modelLimits` entry) and are cleared together with the settings reset.
- Renaming a custom model keeps its limits; deleting the model drops them.

#### 5.2 Model pools

A **model pool** is one model that appears in every model list (chat, Tasks/Loops, subagents, WebUI) and owns an ordered list of ordinary models, switching to the next one when the current member fails.

- **Setup.** **Settings → Models** → add or edit a custom model → switch **Model pool**. Give the pool a **Pool name**; add members with **Add model** and their **Model tag** (`Provider:model`); reorder them with the up/down arrows. The last member is marked **reserve**: it takes traffic only after every model before it failed. A pool works with any providers and keys the app already has.
- **How requests are spread.** Requests fill the members in list order, each up to its own parallel-request limit, and spread across them once every limit is reached. A member without a limit takes one request at a time; the limit is set per member in **Model rules** (empty = 1).
- **Failover.** A member error that belongs to that member (an API/provider error or a timeout, including its own retries) makes the pool restart the answer cleanly on the next member; nothing of the failed attempt reaches the chat. A network error stops the pool instead of switching, so an offline device is not reported as a broken model.
- **Health table.** Every attempt and every background probe records the member's state. A failed member is skipped for a while (5 minutes) and then tested again on its own; while the pool runs on its reserve, the failed members are re-tested every minute, and the first one that answers takes the load back.
- **Preflight test.** Before a real request goes to a member whose state is unknown, whose last success is older than a minute, or that is known dead, the pool sends one tiny test request (16 tokens, 15-second deadline) and skips the member immediately if it refuses — so a dead model costs no user-visible timeout. Members already known dead are skipped without a test, except the last remaining candidate.
- **Member status.** Composer menu (⋯) → **Pool models** shows the members of the selected pool: a dot per member — blue with the number of running requests, green for a member that answers, red for one that does not, grey for one not checked yet. The **Test** button in the pool editor probes the members immediately.
- **Per-member rules.** **Model rules** on a member override the chat, hierarchy cell and app settings for that member: context window (4096–1048576), max output tokens, parallel requests, context warning threshold (50–100%) and automatic compaction (inherit / on / off with its own threshold). Empty fields follow the chat.
- **OpenCode Go through a pool.** A pool that contains OpenCode Go members works: the pool sends the `x-opencode-session` header the gateway requires, with the chat's conversation id when there is one and a stable per-model id for tests and for requests that have no conversation (build 54).

### 6. Interface and settings

- **Numeric inputs everywhere.** Every context limit is typed as a number instead of picked from presets: context window (4096–1048576 tokens, 7 digits) in **Settings → Context**, in the chat **Advanced settings** and in a hierarchy cell; compaction threshold, warning threshold, cold-memory cells (1–40) and cell size (200–8000 tokens), tool-output numbers. An empty field inherits the value from above.
- **Settings → Context** is grouped into **Context Warning**, **Chat cold memory**, **Tool output** and **Prompt hints in the system prompt**, so every new feature has one visible place with a switch.
- **Settings export / import** carries the per-model limits — the context-warning threshold travels inside them — and a settings reset clears them together with the rest. The tool-output switches, prompt hints, model pools and cold-memory settings are stored in their own app settings.
- **WebUI** (the phone-hosted web client) exposes the same numeric context-window and max-output fields in the chat's advanced parameters.
- **Languages:** every new screen and string exists in English and Russian.

## Build

`.github/workflows/build-apk.yml` clones upstream at the pinned commit, applies `recursive-subagents.patch.b64`, all plain `fixes/*.patch` files and every `fixes/buildNN.b64.tar.gz.part*` bundle, builds `assembleFdroidRelease` and publishes the APK plus a source archive to Releases.

## Source

Complete corresponding source = the upstream tarball at the pinned commit + the patches in this repository. Every release ships `source.tar.gz` containing both.

See `FEATURES.md` for the Russian description.

## Goal of this modification

**Short version:** the original is limited in the set of tools for coding work; the goal was an app that functionally matches the leading agent-client environments — more automation, less resources spent, better quality of the work done.

**Expanded:**

- **Parity with agentic coding clients.** Agora is already an excellent agent client — a shell, file tools, subagents, web search, providers, not a chat client with extras. This modification does not replace that base; it closes the remaining gap in the tool set for coding work. The model gets everything an agent is judged by — a shell on a real device or over SSH, file reading, searching and writing, web search and page fetching, cold memory, context control, and subagents that can delegate further — and every one of those tools is priced in tokens, so the AI plans its own work instead of being driven step by step by a human. The point is to reach, on a phone and with the user's own keys, what full desktop agent clients provide.
- **More automation.** The AI controls its own context (`context_status`, `compress_context`, `clear_context`) and is warned before the window fills up; it delegates through hierarchy templates with prepared cells, tools and limits; recurring work runs as saved Tasks and Loops; a model pool switches to a working provider on its own, tests members before a request goes out, returns to the priority members when they answer again, and spreads parallel requests by per-member limits. Every place where a human used to babysit a long session — compaction, retries, model failover, splitting a big file into writes — is now handled by the app.
- **Economy of resources.** Every token spent is a token paid for and waited for: old tool payloads are trimmed in history, shell output is compacted, prompt hints keep the model from wastefully re-reading, every tool carries its token cost, tools can be switched off one by one, per-model, per-chat, per-hierarchy-cell and per-pool-member limits keep the request inside the window it is meant for, and model pools spend cheap members on ordinary requests and keep the reserve for the day the others fail.
- **Quality of the work done.** Long jobs must not lose their place: cold memory keeps detailed notes outside the context window, the summary written by the model replaces history non-destructively, subagent settings follow the child instead of the parent, a dead provider no longer eats a user-visible timeout, and the answer is restarted cleanly on the next member instead of arriving broken.

## Thanks

- **To Agora and its developer** — https://github.com/newo-ether/Agora — for the app this repository is built on: its architecture, provider layer, interface, design decisions and the discipline of its codebase. Everything that works well in the base belongs to its author; this modification only builds on top of it.
- **To the authors of the open-source libraries** the app is built with (Kotlin, Jetpack Compose, Room, DataStore, kotlinx.serialization, OkHttp, and the rest) — for the work that makes a personal modification like this possible.
- **To the GNU GPL v3.0** — for keeping the source of both the original and this modification open, so that the changes described above can be read, checked and carried further.
