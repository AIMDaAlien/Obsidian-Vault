---
tags: [local-ai]
created: 2026-08-11
updated: 2026-09-02
publish: true
project: Veyra Companion
status: Installed build; Qwen3.5-4B screen-aware fast lane, Qwen3.8-27B research lane, English-canonical text, and private Japanese Irodori speech
platform: macOS
---

This is a September 2026 snapshot, kept as history. For the full story, read [[01 Projects/Veyra Companion/Building Veyra/00 - Building Veyra|the Building Veyra series]].

# Veyra Companion

## Purpose

Veyra Companion is Aim's private, local macOS companion. Veyra combines a persistent conversational mind, deterministic expressions, screen and cursor awareness, local research, and a dedicated-display interface.

She is not designed as a chatbot or engagement product. The goal is a long-term companion with a defined personality who is practically useful without pretending to be human.

## Current Status — 2026-09-02

Veyra's visible conversation and memory are English-only. Short eligible English replies may be translated privately into Japanese for speech; the Japanese text is not shown, stored, searched, or added to research. Irodori v4.1 with the retained `JA-B` identity is the selected Japanese voice. The warmed installed English-to-Japanese-to-audio chain measured 1.852 seconds; voice choice was made by listening for emotional fit, not by a synthetic quality score.

The current fast lane is `mlx-community/Qwen3.5-4B-MLX-4bit`, because it is the candidate in this group that preserves screen awareness. The larger `qwen3.8-27b-4bit` remains the deliberate research lane. Recent text-only challengers are not replacements: Nanbeige 4.2 is the stronger compact reasoning result but has no visual input and needs a special runtime; Spark-X2.5-4B is cleaner in short English turns but weaker on the practical field suite.

See [[08 - Current Progress and Acceptance]] for the current evidence ledger, [[07 - Voice and Companion Model Benchmarks]] for the benchmark method and decisions, and [[04 - Models, Research, and Privacy]] for the operating rules. The historical snapshots below predate the 2026-09-01 routing and speech changes; they are retained as history, not current operating guidance.

## Historical Status Snapshot — Superseded

**Margin Companion A is installed. Fast replies and visual awareness now run through bundled LFM2.5-VL-3B; deep, creative, and research work run through external Qwen3.8-27B. Qwen3.5-4B and Bonsai are removed from the runtime, and Fish S2 Pro speech remains brief/proactive and external-output-only.**

Implemented:

- Typed mood, activity, and app-event expression selection across 85 approved assets.
- Dedicated-display detection by display name with persisted UUID fallback.
- Dedicated and portable display layouts, composer text sizing, and transparent-pixel hit testing.
- Fast brief/normal conversation through a bundled LFM2.5-VL-3B MLX worker; deep, creative, and research conversation through external Qwen3.8-27B; embeddings through LM Studio. All three run on the Mac's loopback interface.
- Automatic brief, normal, deep, creative, and research response modes.
- Casual replies are brevity-constrained: brief is one or two sentences at most 30 words, normal is two to four sentences at most 80 words; deep, creative, and research keep their longer ceilings.
- SQLite conversation, memory, commitment, activity, and embedding storage.
- Editable Mind panel.
- Cursor, touch, idle-affect, foreground-app, visual screen context, and external development-event awareness.
- Bounded qualitative research through local SearXNG then my home server.
- Quiet-hour and daily-limit initiative policy.
- Native `Veyra Companion.app` bundle with bundled assets, login startup, and a consistent install location.
- Persistent composer restoration from SQLite, transient touch status, single-family sprite transitions, and observation-driven expression feedback with cooldowns.
- Permission-safe screen awareness: launch preflight only, plus a deliberate enable action in Mind Settings.
- Visual context replaces OCR: when a frame is available, LFM2.5-VL-3B produces a concise factual screen description into `awarenessContext`; frames are never stored and are not sent to Qwen3.8.
- Bundled Fish S2 Pro TTS with `EN-H`/`JA-B`/`AR-O`, whole mixed-language lines, external-output-only playback, and a hard MacBook-speaker block. The cached 8-bit Fish S2 Pro was benchmarked on an isolated port and not promoted: warm was 4.05s versus the 3.5s gate.
- Mind uses the Field Notes palette, human-readable rows, useful empty states, current visual-context/privacy status, and hides stale OCR/error dumps when capture is disabled.
- Approved Field Notes Margin Companion in native AppKit: 593/687 dedicated-display split, 64/620/116 composer regions, large chronological turn rows, paper/ink styling, and New Topic/Mind-only permanent header controls.
- The dedicated layout now uses separate borderless windows for the transparent 593×800 portrait stage and opaque 687×800 composer. Aim physically confirmed Veyra is visible again with the desktop background showing through.
- SQLite topics with one-active-topic enforcement, historical-message migration, active-topic inference isolation, exact transcript restoration, and cancelled partial-output preservation.
- Return sends, Shift-Return inserts a newline, `Command-N` creates a topic, and text sizing lives in Mind while retaining `Command-Plus`/`Command-Minus`.
- Research writes a standalone Markdown report in a local research folder on the Mac and returns a clickable local file pointer in chat. Before research starts, Veyra shows a non-blocking warning: “Close heavy apps before research.”

Verified on 2026-08-15, fast-model replacement:

- LFM2.5-VL-3B is promoted from audition candidate to the bundled fast/vision lane, replacing Qwen3.5-4B.
- Conversation allowlisting is split by lane: fast accepts only `lfm2.5-vl-3b`; deliberate accepts only `qwen3.8-27b`; Heretic, Bonsai, Qwen3.5, and legacy Qwen remain blocked.
- Fast-lane context is raised from 16K to 32K.

Verified earlier on 2026-08-15:

Verified on 2026-08-15, small-lane swap:

- 44 Swift tests pass after the routing and shutdown changes.
- Release build, packaging, install, codesign, worker self-test, and selected-voice hashes pass.
- Installed app starts Qwen3.5-4B on its local worker; brief, normal, deep, and research `--core-check` paths all return real replies.
- Qwen3.5-4B visual QA correctly identified the active terminal window and command text without hallucinating missing content.
- Installed speech worker starts locally; `/v1/warm` returns `204` and `/v1/speech` returns 24 kHz mono PCM16.
- `--diagnose` reports my wireless earbuds as the eligible external output; built-in routes remain blocked.
- 8-bit Fish S2 Pro benchmark failed only the warm gate: `4.05s` versus `<= 3.5s`. Median generation speed was `0.982x` with no clipping, so the default remains the full Fish S2 Pro model.

Verified earlier on 2026-08-15:

- 44 Swift tests pass, including stage-cue removal, mixed-language handling, and external-output classification.
- Worker self-test, release build, package, codesign, bundled-worker hash, and selected-voice SHA-256 checks pass.
- The installed app starts the bundled worker locally; warm returns `204` and generated audio is 24 kHz mono PCM16 with no clipping.
- My wireless earbuds are the active external default, so speech is live; MacBook Pro Speakers and other built-in routes are rejected.

Verified on 2026-08-11:

- 32 Swift tests pass, including legacy database/defaults migration, topic isolation, exact resume, cancelled partials, Return/Shift-Return behavior, and Markdown research artifacts.
- Release build passes. Runtime diagnosis detects the dedicated display at 1280×800 with a 593×800 portrait stage and 687×800 composer.
- Two signed installs pass strict code-sign verification with the same designated requirement, tied to the app's bundle ID and a local signing certificate.
- The signed app is installed and running; its runtime diagnosis confirms the exact 1280×800, 593/687 dedicated layout.
- Aim physically confirmed the installed split-window build shows Veyra and the transparent desktop background on the dedicated display.
- System Settings and the running app confirm Screen Recording is enabled. The activity database records the visual-context stream starting with Veyra windows and the dedicated display excluded.
- The previous database migrated transactionally to the new local SQLite database with all 14 messages and one topic preserved; a closed backup remains under `Veyra Migration Backups`.
- The catalog and installed bundle contain 85 uniquely named Veyra assets: 67 portraits and 18 chibis.
- The old LaunchAgent is removed; the renamed LaunchAgent is installed and Veyra is running as the renamed executable.
- LM Studio retains only `veyra-fast`; the superseded fast and embedding aliases were unloaded.
- Bonsai correctly described the real composer screenshot at both 960 and 768 pixels. The Baidu Unlimited-OCR MLX conversion was rejected for live awareness after missing most UI text with its official prompt and hallucinating with a general extraction prompt.
- Five structural commits are pushed to a private GitHub repository.

Verified on 2026-08-10:

- 25 Swift tests pass.
- Release build passes.
- Warm local greeting completes end to end, including semantic appraisal and persistence.
- A three-round-cap research request completed through my home server's SearXNG and produced a local synthesis.
- The CLI event bridge writes to the shared Veyra mind database.

Still awaiting proof or approval:

- Audible brief/proactive speech through a real installed-app conversation, not just worker-level WAV proof.
- Manual review of the Mind panel, touch gesture feel, initiative wording, and streamed composer behavior.

## Hardware and Privacy

- Host: 14-inch MacBook Pro, M5 Pro, 48 GB unified memory.
- Fast model API: bundled local MLX worker (`LiquidAI/LFM2.5-VL-3B-MLX-4bit`).
- Deep/research model API: external local Rapid-MLX worker (`qwen3.8-27b-4bit`).
- Embedding model API: local LM Studio.
- Research search: local SearXNG, then SearXNG on my home server.
- Dedicated display: detected by its display name; AppKit frame: 1280×800.
- Raw screen frames remain in memory and are never stored by Veyra. The current frame is downsampled to at most 768 pixels on its longest edge and JPEG-compressed before local visual analysis.
- Activity summaries expire after 24 hours; legacy OCR rows remain only in the migrated database and are no longer produced or shown as live context.
- Conversation history remains until Aim edits or deletes it.
- Search queries and public page requests may leave the LAN; memories, screenshots, legacy OCR dumps, and unrelated private context are not added to search queries.

## Links

- [[01 - Architecture and Implementation Plan]]
- [[02 - Mind, Personality, and Memory]]
- [[03 - Assets, Expressions, and Display]]
- [[04 - Models, Research, and Privacy]]
- [[05 - Build and Verification Record]]
- [[06 - Troubleshooting and Findings Log]]
- [[README]]
