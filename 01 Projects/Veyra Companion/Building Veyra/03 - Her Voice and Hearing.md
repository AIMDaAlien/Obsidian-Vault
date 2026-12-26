---
tags: [local-ai, veyra, build-story]
created: 2026-11-03
publish: true
project: Veyra Companion
series: Building Veyra
---

Part of [[00 - Building Veyra]]. Previous: [[02 - Her Brain and Memory]]. Next: [[04 - Her Eyes and the Coach]].

The top-level plan for her voice never changed. She hears me, she thinks, then she speaks, and the hearing and speaking all happen on my Mac. Everything under that plan changed a lot. Hearing got settled in a single day. The voice changed direction three times in four days: one voice for both languages, then Japanese only, then English-first. And today she's still silent.

A quick map of the names ahead. Breeze, Fish and Irodori are voice models, the ones that speak. Voxtral, Nemotron and Apple's own are recognizers, the ones that listen.

## The shape: hear, think, speak

```mermaid
flowchart LR
    A[Mic] --> B[English recognizer]
    A --> C[Japanese recognizer]
    B --> D[Merge by time]
    C --> D
    D --> E[Her brain]
    E --> F[Voice model]
    F --> G[Speakers only, not the built-in one]
```

In late October I did a big research pass on how to give her ears and a voice. There's a newer kind of model that goes straight from speech in to speech out. I passed on it. Those models can't use her brain or her memory, and the open ones only speak English. So she's a cascade, which just means a chain of steps. A recognizer turns my voice into text, her brain answers in text, and a voice model reads that text out.

That split has a nice side effect. The speech bubble, the screen and the voice all read the same cleaned-up text. What she shows and what she says can't drift apart.

Two rules date back to September and still stand. Her audio plays only on an external speaker or headset, so nobody else in the room hears her. And if the voice fails, it fails silent. There's no fallback to the built-in system voice. I'd rather have quiet than a cheap stand-in. A third rule came later, in late October. The hotkey that hides her mutes her too.

## Hearing: two recognizers beat one

She's built to understand English and Japanese, often mixed in one sentence. On the first day of the voice work I ran a bake-off, which is a head-to-head test. First on 96 machine-voiced clips (38 English, 16 Japanese, 42 mixed), then on recorded test speech.

Here's the error rate on the mixed clips. That's the share of words the recognizer got wrong, so lower is better:

| Setup | Mixed-language error rate |
|---|---|
| Nemotron streaming | 44.0% |
| Apple recognizer, Japanese only | 42.9% |
| Apple recognizer, English only | 31.6% |
| Voxtral Realtime | 19.9% |
| Both Apple recognizers, merged | 10.2% |
| Both Apple recognizers, merged and tuned | 6.7% |

The trick that worked was simple. I run Apple's English recognizer and its Japanese recognizer on the same live audio and merge their results by time. Each one is good at its own half.

Voxtral was the best single model on the machine voices. Then I tried it on recorded test speech and it fell apart. It dropped the Japanese half of most mixed lines and got about 1 of 9 fully right. The merged Apple pair got 6 of 9 fully right. Nemotron was out for good. It dropped the Japanese part on about a third of the mixed clips and sometimes wrote it in the wrong script.

The Apple pair has other things going for it. It runs on the device at about 50 times real time, so a minute of speech takes about a second. It needs no GPU (graphics chip) and has no model to download. Its final text lands about a tenth of a second after I stop talking.

I also tried priming the recognizer with a list of words to expect. It changed nothing I could measure, so I dropped it. Context lives in her brain instead. What she heard and what I meant stay separate.

Not everything is solved. The merge rule is tuned on a single speaker so far.

## The voice: three reversals in four days

**The September design.** Her first voice was picked by ear. Irodori v4.1 with a directed Japanese voice won a listening audition over Fish S2 Pro and some Qwen3-TTS voices. Everything shown and stored was in English. Her short reply got a private Japanese translation, and the Japanese voice spoke that. From the end of her reply to the first sound took about 1.85 seconds. I thought that was done. It wasn't.

**Reversal one: one voice for both languages.** I wanted that Japanese voice to speak English too. So I tried cloning it into English with two engines and rated every clip by ear. Sarashina got 13 bad clips out of 16. Fish was better but still not good. The voice changed mid-line, the accent was wrong and the acting went flat. I changed course and decided she'd have no English in her voice at all. She'd speak Japanese, and English would stay on screen.

**Reversal two: Japanese only, fast.** The same day I picked Irodori's fast build for live replies, because it gets the first sentence out in a fraction of a second. I'd tried stretching the slower build's audio on the Mac to speed it up, and it sounded tinny. So I took the fast build. That was a speed-for-quality trade, and I kept the slower build as the quality option.

That day I also settled how replies get voiced. Short lines are spoken and shown in a bubble. Long answers get a short spoken gist while the full answer or research opens elsewhere on screen. Japanese lines with Latin letters in them are shown but marked as not speakable.

**Reversal three: English-first.** The next day a design change made her English-first, with light Japanese. That reopened the English voice question one day after I'd closed it. The brain milestone shipped that week without a voice at all. It has an empty slot where the voice will go. The old translate-then-speak step is gone too, because she now writes her own Japanese lines.

So I ran a blind bake-off in three rounds. I listened without knowing which model made which clip. The winner was a voice I designed in Breeze TTS 2, then cloned and acted out with Fish Drama 3. It ran as a 3-bit build, a squeezed-down version that fits in less memory. It won 6 of 8 lines.

It also takes about 22 GB of memory while loaded. So it loads only when needed and drops back to the lighter Breeze voice when memory is tight. The same designed voice is meant to speak her Japanese lines too, replacing the September voice. That gets a side-by-side test when the voice ships, with Irodori as the fallback.

The losers got deleted. Converting the old Japanese voice into English lost every single line. It just didn't sound like her. Public model leaderboard scores didn't decide any of this either. They're a weak stand-in for acting, so listening did.

One honest slip from that day. The first research pass threw out some top models because their underlying starting model, the one they were built on, was older. I'd said I preferred newer models. I hadn't said older ones were banned. A correction went in the same day and those models were ranked again.

**Getting Japanese right.** Even models built for Japanese are weak at reading kanji correctly. So for any Japanese she writes or says, dictionaries decide the readings and models only give opinions. If she's unsure, a small mark shows it. Nothing gets silently rewritten.

## Where it stands

She's silent. The empty slot is there, and the voice is waiting for the next milestone. Her mouth already moves, though. Since this week it's driven by the timing of her text, and real audio will drive the same thing later. More on that in [[05 - Her Body]].

A couple of things are still open. The 0.29 second first chunk of audio and the 0.47 real-time factor came from the bake-off run. They're warm, single-line numbers, meaning the model was already loaded and speaking one line. What I haven't tested is sustained live use, with the voice running next to the other models while memory is tight. If it can't keep up, it'll pre-render her fixed lines instead.

And I've only measured the Mac's share of the gap between me stopping and her starting. That's under a second, against a research target of about 0.8 seconds for the whole loop. The full number, brain included, has to wait for the voice. [[02 - Her Brain and Memory]] has the brain's side of it.

**What I'd tell myself:** test on recorded speech first. Machine voices made the wrong model look like the winner.

## Sources

- Voice and Companion Model Benchmarks, public vault note, 2026-09-02 (the September design, now history)
- Based on my own research notes and test runs, 10-25 to 11-02.

Back to [[00 - Building Veyra]]. Previous: [[02 - Her Brain and Memory]]. Next: [[04 - Her Eyes and the Coach]].
