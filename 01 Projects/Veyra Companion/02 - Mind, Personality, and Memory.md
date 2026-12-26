---
tags: []
created: 2026-08-11
updated: 2026-08-10
publish: true
project: Veyra Companion
---

# Mind, Personality, and Memory

## Personality

Veyra has a defined personality. She knows she is local software, and she doesn't invent observations, memories, scenery, or access.

Exact sample replies do not belong in the system prompt because tested models copied them.

## Durable Mind

Database: a local SQLite file on the Mac.

Stored indefinitely:

- User and Veyra conversation messages.
- User-approved or model-extracted semantic memories.
- Commitments and their completion status.

Stored for 24 hours:

- Foreground applications and window titles.
- Screen OCR summaries.
- External development events.
- Veyra initiative records used for rate limiting.

Never stored:

- Captured screen frames.
- Model prompt internals.
- Search-page bodies beyond the active research session.

## Retrieval and Consolidation

- Query embeddings use Nomic Embed Text v1.5 through local LM Studio.
- Retrieval combines embedding cosine similarity, lexical overlap, confidence, and pinned status.
- Each response receives at most six memories, three commitments, four recent activities, and twelve recent verbatim messages.
- Exact memories merge automatically.
- Highly overlapping memories are archived rather than deleted.
- When more than 25 active memories remain, low-confidence unpinned entries are archived first.
- Raw conversation remains the audit source even when semantic memories are consolidated.

## Affect and Interaction

Persistent conversational mood comes from model appraisal. Immediate reactions come from code.

- Clicks and a cursor gesture over her visible pixels trigger short, code-driven reactions.
- Those reactions decay over a few minutes and can't hold an expression for hours.
- Idle expressions vary with internal state and recent activity instead of a fixed four-image loop.
- Temporary reactions restore the previous expression; later idle behavior may naturally move elsewhere.
- Reaction feedback is transient header state, never permanent transcript history.
- Foreground-app and OCR changes can cause a quiet attentive or thoughtful expression, with cooldowns and no automatic narration.

## Initiative

- Maximum three unsolicited interventions per day.
- Minimum two hours apart.
- Quiet hours overnight.
- Current trigger: an open commitment after the interval gate.
- Delivery: expression plus composer transcript line, without notification or sound.
