---
tags: [local-ai, veyra, build-story]
created: 2026-11-03
publish: true
project: Veyra Companion
series: Building Veyra
---

# 04 - Her Eyes and the Coach

Part of [[00 - Building Veyra]]. Previous: [[03 - Her Voice and Hearing]]. Next: [[05 - Her Body]].

Period: late October 2026.

## Two apps become one

Veyra is the local AI companion I'm building on my Mac. Everything she knows stays on the machine. Alongside her I had a second project, Ironmind, a private menu-bar app for daily habits. The first version had lots of features and most went unused. The one that worked was the one that came to me on its own. Everything I had to go and open myself died.

So I rebuilt it around that one idea. Things come to you. No streaks. The new version went live, and I made a rule that Veyra work would wait until it had passed real use. It passed in late October.

That same day I decided not to build a second brain for Ironmind. Veyra already had one. She'd become the presence inside it instead. My old rule that Ironmind never uses AI was lifted so she could read its log, which is just the record of what I marked done, skipped or snoozed. The hard limits stayed. The data stays local and nothing is shared with anyone. What she remembers is stored on the Mac, and I can read and delete it.

I split the work into pieces so each could ship alone. The day rail came first, a strip of fixed daily items in the menu bar, with no network code at all. Then came the bigger part, Veyra herself. She started with replies and a look at my screen, then a place to show things, then voice, then speaking up on her own, and finally she joins Ironmind's menu. That last part was a small call I liked. She gets no menu bar icon of her own. One surface, not two.

## She offers, I confirm

The first rule I set for the coach side was about who decides what happened. She can offer a card. I tap Done, Skip or a number. She never marks anything done herself, even if she saw me do it. That keeps the log honest, and it keeps me as the one who says what happened.

## Eyes, but not a camera

If she was going to bring things up on her own, she needed to know what I was doing. But I didn't want a camera that stares all day. That costs power, and it's more than she needs.

So she sees in layers, cheapest first. The Mac's own facts come first, then change detection, then a small local vision model, then a short text note for her brain.

The first layer is free. The Mac already knows which app is in front and what the window is called. The second layer just notices which parts of the screen changed, and that cost almost nothing in testing. Only when the screen settles does a small vision model on the Mac take a look. Then her brain reads a short text note, not the picture.

Two findings shaped this. No model I tried got app names right on real frames, so the app name and window title always come from the Mac, never from a model. And taking repeated screenshots costs more than you'd think, so the design avoids that too.

Picking the watcher model went back and forth. I rated real frames from my own screen myself. A small open vision model, run locally, tied for best and answered in under a second, about twice as fast as my first choice. A tiny model with 450 million parameters was fast but couldn't follow the output format at all.

One rule there is absolute. No hosted model ever sees a real frame of my screen. Not even for testing. I'm the only judge of those.

## What actually shipped for her eyes

The always-on watcher is still a design. What's built is simpler. When she's using the full brain, a frame of my screen goes along with my message. It's scaled down, her own windows are cut out, and it's never saved. That adds well under two seconds before her first word. In the fallback mode no frames go at all and she works text-only. This widened the original plan, which was to look only when asked.

Then I noticed she only ever saw my laptop screen. A few days later that changed. The frame now comes from whichever display the mouse is on.

Her gaze follows simple rules. It defaults to me. It goes to the cursor when I'm near her or typing to her, and to her speech bubble when she talks. Webcam eye contact is an idea I like, with local models only and only a text line reaching her brain, but it needs its own spec first.

## A display surface

I also designed a place for her to show things, not just say them. It's a locked-down mini browser that can't reach the internet. She builds pages in the same simple line format she already uses for replies, not JSON. In a test of her replies, that line format parsed 12 of 12 against 10 of 12 for JSON. The quoted-string formats are what broke her JSON, so I kept the line format for pages too. Pages stream in, so the first block shows up in seconds instead of waiting for the whole thing.

She can show one step at a time, revealed as I tap. She can also point at a block with a dashed beam. I looked at three existing formats for AI-built interfaces and passed on all of them. This one is designed, not built, and it's its own project now.

## From card engine to coach

The big shift came a couple of days later. I'd been picturing Ironmind's cards sitting inside Veyra. Instead, the chat window goes away and she talks in speech bubbles. What she notices shows up in a separate thought bubble. The cards become things she raises herself.

The story beat that mattered was a failure. In a live check she invented things that never happened. So now any claim she makes about my history has to point at real log entries, or it gets cut. Under that sits a small set of fact-checking tools, and her judgment decides what to bring up while the tools check her. Any change she makes to my schedule or settings is announced and can be undone. Nothing moves silently.

She also has quiet rules. She stays silent during my do-not-disturb mode, fullscreen video, screen sharing and while the mic is in use. If I dismiss her twice, she backs off. I first capped her at five unprompted lines an hour, then removed the cap. I wanted her to feel more natural than a fixed number allows. The quiet rules stayed.

One small fix from that week. She once misread something I typed and then "corrected" me on it. Now what I type is never rewritten.

## Where this stands

Being honest about it, more of this is designed than built.

- **Built:** a screen frame with each message, following the mouse's display, and the coach engine, which is merged and tested.
- **Not built:** the always-on watcher, the display surface, and her speaking up on her own. The engine exists, but the app doesn't use it yet.
- **An idea, not built:** webcam presence, local only, needing its own spec.

Her gaze in 3D does follow those rules now, and that's part of [[05 - Her Body]]. Her brain is in [[02 - Her Brain and Memory]].

**What's next:** wiring the coach engine into the app so she can actually speak up, with the quiet rules in charge.

Back to [[00 - Building Veyra]]. Next: [[05 - Her Body]].
