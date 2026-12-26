---
tags: [strata, benchmarks, veyra, local-ai]
date: 2026-11-12
machine: bigrig
publish: true
title: "Gyro versus Flash: what changed for Veyra?"
---

# Gyro versus Flash: what changed for Veyra?

> [!abstract] The short version
> We tried a new local AI model, **Gyro**, against the Flash model already running on this computer. Gyro showed promise on a couple of difficult coding assignments when allowed to think, but it did not show a dependable speed or quality improvement overall. For a conversational companion, the current Flash model remains the safer choice. Gyro has been removed; the test records remain.

## What was tested?

Imagine asking two assistants to work with a very long conversation open in front of them: answer a question, inspect an image, operate a simple interface, or write and repair a program. We checked whether they got the work right and how long they took to begin responding and finish.

**Thinking off** means the model responds directly. **Low thinking** lets it privately reason first, which may help on harder work but delays the first visible words. Low is a request for brief reasoning, not a guaranteed limit.

The existing Flash deployment ran on the V100. Gyro used the V100 plus the RTX 3060 as an expert cache. This is a comparison of complete setups, so it cannot say whether a difference came from the model, compression, or hardware arrangement alone.

## The picture at a glance

| What matters | What happened | What it means |
|---|---|---|
| Everyday conversation | Flash off 8/8; Gyro off 7/8 on small checks | No evidence here to switch Veyra to Gyro. |
| Hard coding with low thinking | Gyro passed both runs of the ledger and both runs of the rollup; Flash passed 0/2 and 1/2 | Interesting, but just two tasks with two runs each. |
| Long-context dependency checks, thinking off | Flash 16/18; Gyro 6/18 | Gyro was less reliable on this particular test. |
| Long-context dependency checks, low thinking | Both 18/18 | Both handled this particular test when thinking. |
| Pictures | 18–22 of 22 checks across settings | Mixed results; not enough to name a winner. |
| Simple interface workflow | Gyro low passed; the other three settings missed at least one exact check | One synthetic workflow is not a general computer-use evaluation. |

The dependency checks consist of related fresh prompts and follow-ups, so the 18 phases are not 18 independent challenges. Some coding runs produced a passing workspace but hit a turn or output limit before a final answer. The task details and stop reasons matter.

## Waiting for the first visible words

For the 180,000-token dependency test, the median across three related cases was:

```text
Fresh conversation history                 Immediate cached follow-up

Flash, thinking off   157.1 s             Flash, thinking off     1.2 s
Gyro, thinking off    161.8 s             Gyro, thinking off      1.0 s

Flash, low thinking   167.0 s             Flash, low thinking     9.9 s
Gyro, low thinking    174.0 s             Gyro, low thinking     10.3 s
```

This illustrates why keeping a conversation's prior context reusable can matter much more than a small model-speed difference. Hidden reasoning also delays the words the user sees. These are synthetic measurements, not live Veyra traffic; three related cases cannot prove a general speed advantage. Improvements under 5% were considered noise.

## A practical direction for Veyra

```mermaid
flowchart LR
    A[Incoming message] --> B{What does this turn need?}
    B -->|Conversation and reactions| C[Direct response: thinking off]
    B -->|Research, teaching, or difficult reasoning| D[Consider low thinking]
    C --> E[Original response informed by awareness]
    D --> E
```

This is the intended behavior to investigate and implement where the request path permits it, **not a claim that adaptive thinking is already deployed**. The aim is for Veyra to form her own context-aware thoughts rather than select from a bank of prewritten phrases. The tradeoff is that deciding a turn needs thinking should be accurate and cheap enough not to erase the conversational latency benefit.

## Hardware and limits

- Gyro used roughly 31.3 GiB of V100 memory and 7.9 GiB on the RTX 3060. The second card could cache experts for generation, but the tested Gyro pack could not use peer prefill.
- The system experienced swap activity during the campaign and reached about 5.1 GiB available RAM. The monitoring was system-wide, so this cannot be assigned to a particular model. It does not prove that a larger quant would run safely without swap or thrashing.
- Several low-thinking attempts hit the response token limit, including some with a larger diagnostic budget. An older 180k agent task hit the context limit in all configurations. The newer coding harness trims older tool results and, near the limit, older commands.
- The full comparison was sequential, with small samples. Better evidence would use more independent tasks, repeated and preferably interleaved runs, and actual Veyra traffic.

## Records

- [Full assessment](/home/aim/bench/gyro-comparison/thinking-bench/FINAL-ASSESSMENT.md)
- [Individual results, durations, and stop reasons](/home/aim/bench/gyro-comparison/thinking-bench/RESULTS.md)
- [Veyra latency research](/home/aim/bench/gyro-comparison/thinking-bench/VEYRA-LATENCY-RESEARCH.md)
- [Earlier hard benchmark](/home/aim/bench/gyro-comparison/HARD-BENCHMARK-REPORT.md)
