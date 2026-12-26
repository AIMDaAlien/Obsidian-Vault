---
tags: [local-ai, veyra, build-story]
created: 2026-11-03
publish: true
project: Veyra Companion
series: Building Veyra
---

# 02 - Her Brain and Memory

Part of [[00 - Building Veyra]]. Previous: [[01 - Where She Started]]. Next: [[03 - Her Voice and Hearing]].

This is the part of Veyra that thinks and remembers. It changed more than anything else in three months. She started with two small brains on my Mac and ended up with one strong brain on my own home server. And for most of that time she barely remembered a thing, which I only found out late.

## Two brains on the Mac

In August she had two lanes. A "lane" is just one model with one job. A small, fast model handled the quick replies. A 27B model handled the deep stuff and research. (27B means 27 billion parameters, which is a rough measure of model size.) Memory search ran on a separate piece called embeddings, which turn text into numbers so she can search her memories by meaning.

Screen awareness was its own small call too. A little vision model looked at a downscaled frame and turned it into a few lines of text. The big model only ever saw that text, never the image.

The fast lane didn't sit still. I tried a 3B vision model in it, and by early September I'd swapped back to the original.

Research was a bounded loop, not one call. She'd clean up the question, search, keep a ledger of what she found, check for gaps and go again if needed, with hard limits on rounds and sources. Only a minimal search query ever left the Mac. Memories, transcripts and screen frames never did.

## Behaviour beats leaderboards

In September I benchmarked three compact models: my fast vision lane and two text-only challengers. I didn't use a leaderboard. I used two suites of my own:

- 10 real tasks, graded by rules, with no model judging another model.
- 12 behaviour probes. Is she honest about what she can see and what she remembers? Does she take a correction? Can she just keep quiet company?

The result was a little awkward. The fast vision model scored 6/10. A stronger text-only model scored 8/10 but was about three times slower, and it couldn't see the screen at all. The third scored 4/10. So nothing got promoted. A smarter model that can't see wasn't worth losing her eyes.

The September design also made English the language for everything shown and stored. Japanese was only ever a private spoken version of a short English reply. That held until late October, when the new brain made English the main language, with some Japanese mixed in. More on that in [[03 - Her Voice and Hearing]].

## The stack went stale

Between mid-August and late October there are no commits. Everything from that stretch, including the model swaps and the September benchmark, only exists in my notes. In late October I came back and audited the whole stack, and it was stale. I'd also decided that Veyra would become the presence inside Ironmind, my menu-bar app, rather than a separate thing. So the brain got chosen again from scratch.

## One brain on my home server

On the night of 10-26 I decided to move to a home-server brain. The overnight tests that night and the next day settled how it would work. She'd get one large vision-capable model running on my own home server. It replaced both local chat models.

She reaches it through a gateway, which is a small doorway that speaks the same language many AI tools use. Her app talks to the gateway and the gateway talks to the model. The spec for this milestone, the brain and the chat window, was approved and built on 10-27.

This is how the pieces connect. Screen frames only travel the home route. The away route needs a key and is text only.

```mermaid
flowchart LR
  subgraph Mac
    App[Veyra app]
    Emb[Embeddings]
    Frame[Screen frame, never saved]
  end
  App --> GW[Gateway on my home network]
  Frame -->|home only| GW
  GW --> Brain[Large vision model on my home server]
  App -.->|away route, with a key, text only| GW
```

A few rules came with it:

- **Nothing hosted.** It's my hardware. No cloud model sees any of this.
- **Embeddings stay on the Mac.** It's faster and the data stays home.
- **No backup brain.** If the server can't be reached, she says so calmly. A local fallback would be much weaker, and I'd rather have honest silence than a worse version of her.
- **Away from home she's text only.** There's a secured route when I'm out, but it passes through a third party, so screen frames never go that way. They only go over my home network. How she looks at the screen is in [[04 - Her Eyes and the Coach]].
- **One door in the code.** A single piece of code is the only thing allowed to talk to the gateway. It checks the home route first, retries a few times and has hard timeouts. Failure is predictable instead of a long silent wait.

## Turning thinking off

The model can think before it answers. Overnight tests showed that was a problem. With thinking on, her first line took 6.6 to 18 seconds. Long answers sometimes used up their tokens thinking and wrote nothing. (A token is a word-sized chunk of text.) With thinking off, her first sentence arrives in about 2.7 seconds. So it's off in every mode.

The reply format got the same treatment. I first asked for a strict data format called JSON, and it parsed cleanly 10 times out of 12, because a stray quote mark in her reply broke it. A plain format where each line starts with `::` parsed 12 out of 12. Boring wins.

I also learned the prompt has a real price. Her standing instructions alone cost about 2.4 seconds before her first word. So when I raised the budget for memory and history, it was on purpose, knowing it would cost a bit of time. A screen frame costs about 1.4 seconds on top of that, so frames and budget trade off against each other. She now logs her real reply timing, so I can see it instead of guessing.

A spoken reply takes about three seconds right now. A person would expect under two. She's not there yet.

Two more lessons from that week:

- **Guards live in code.** Telling the model a rule in the prompt wasn't enough. It still slipped. So the rules are also checked by ordinary code, not by the AI.
- **Research starts from context.** She decides if something needs looking up and asks one short question if it's unclear. The research helper gets today's date and prefers new sources.

The milestone merged in late October. On 10-29 I found a bug on my server where a reply could land in the wrong request. I had it fixed so requests go through one at a time.

## She didn't remember anything

This is the honest bit. Until the end of October she had almost no long-term memory. Not because the design was missing. The memory table was simply empty, because nothing had ever been saved. When I rebuilt the brain I deliberately added no new memories. She only read the existing ones, and there weren't any. On top of that, memories and chat history shared one small budget, so only about two memories ever fit.

The fix was a second version of memory, built and live on 10-30. She can now save a fact in the moment, and a nightly pass reads the day and picks out what's worth keeping. The cap on active memories went from 25 to 200. Memories, history and a rolling summary of the day each got their own budget, so old turns get summarised instead of just falling off the end. I also backfilled the 76 messages she'd already stored.

The guards sit in code again. Each memory is short, she can only save a few per reply, and sensitive categories are blocked before anything is saved. The nightly pass only runs over my home network, in the background, and never delays a reply.

And I can see everything. The Mind panel is a screen where I can see everything she remembers, with where each memory came from. I can delete any of them, and deleting removes the search data too.

The same day she got a "talk" mode. Chat stays short, but when a real answer is needed she can use a few more lines. Before that every answer came out short, even when it shouldn't have.

## What I'd tell myself

Check that memory is actually being written, not just designed.

Next: [[03 - Her Voice and Hearing]]. Back to [[00 - Building Veyra]].

## Sources

Written from my own project notes: my September 2026 benchmark notes, my late-October research and design notes, and my build notes from the same weeks.


## Update, 9 November 2026

**Memory saving.** She no longer saves memories in the middle of a conversation. About three minutes after a chat goes quiet, the new turns go to the home server, which picks out what's worth keeping. Only then are the memories written, all at once or not at all. If the server is offline, the chat waits in a queue and is saved later, with no duplicates. Passwords, keys and anything from the camera are never saved, even if I type them into the edit box.

**Forgetting.** When I say "forget that", she drops the memory and won't save it again, but our chat stays. I chose that on 9 November. A separate "Forget this line" on a bubble still removes the line itself.

**Hardware experiment.** The brain still runs on the V100 in the home server. I've added an RTX 3060 (12 GB) as a helper, and I'm testing whether it makes a real difference. Results to follow.
