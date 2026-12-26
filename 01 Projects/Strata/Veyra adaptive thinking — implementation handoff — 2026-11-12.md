---
tags: []
created: 2026-11-12
publish: true
machine: bigrig
title: "Veyra adaptive thinking: implementation handoff"
---
# Veyra adaptive thinking: implementation handoff

## Goal

Keep everyday conversation responsive and let Veyra generate original, awareness-informed thoughts. Enable reasoning when a turn needs research, teaching, or difficult analysis. Do not replace responses with a phrase bank or insert a separate embedding model as the response generator.

## Where the change belongs

The Veyra app on the Mac knows the conversation and task context, so select the mode there per request. The existing handoff describes the app as pinning `reasoning_effort: "none"`; verify its current branch before changing it. The Mac's Veyra repository was not available in the local workspace or through the configured SSH hosts during this investigation, so adaptive routing has not been deployed.

Read-only inspection of the running Switchboard container found that its chat handler accepts the request as a dictionary and its proxy copies the complete body before adding streaming usage options. There is no thinking-field policy in the inspected gateway source. This supports passthrough of the fields but does not replace an end-to-end live test through the actual Mac client.

## Per-turn controls

For direct conversational response, send both consistent controls:

```json
{"reasoning_effort":"none","chat_template_kwargs":{"enable_thinking":false}}
```

For reasoning, send e.g.:

```json
{"reasoning_effort":"low","chat_template_kwargs":{"enable_thinking":true}}
```

Select the appropriate supported effort when a task warrants more than low. Low is an instruction rather than a hard reasoning-token limit. An explicit user request for more or less thought should override an automatic choice. Avoid contradictory values: the Strata frontend allows the nested enable flag to override the top-level setting.

## Selection and latency

- Default ordinary social turns and short awareness-driven observations to direct response. Use request context and existing application task signals to identify research, teaching, planning, and analysis; do not assume a fixed keyword list reliably captures intent.
- Preserve a way for the user or task workflow to explicitly select a mode. Measure ambiguous turns and routing mistakes before adding a separate classifier or extra model call, which can itself add latency.
- Keep the persona and prior message content stable and append-only when possible. The existing cache benefits from exact prefix reuse. Changing effort may alter the generated template prefix; measure its actual cache impact rather than assuming it is free.
- Do not claim a thinking mode performs research by itself: use Veyra's available research tools when external sources are needed, and distinguish tool use from reasoning.
- Log the chosen mode, selection reason, first visible token time, and completion outcome without exposing hidden reasoning. Compare actual conversational, teaching, and research turns, including mode changes and background-job queueing.

## Validation before rollout

1. Confirm the current Mac branch, request construction, and explicit user controls. Check whether the old pinned-off setting still applies.
2. Send otherwise identical requests through the real client and Switchboard in each mode; verify the controls reaching Strata and that visible output is handled correctly, including streaming and cancellation.
3. Test context-sensitive routing and explicit overrides on conversation, awareness observations, teaching, research, and hard analysis; verify no fixed canned answer replaces generation.
4. Measure first visible output on cached and fresh histories, including switching modes, and check that old message content remains stable. Keep a straightforward rollback.

Benchmark context: /home/aim/Documents/Obsidian/01 Projects/Strata/Gyro versus Flash — benchmark and Veyra — 2026-11-12.md
