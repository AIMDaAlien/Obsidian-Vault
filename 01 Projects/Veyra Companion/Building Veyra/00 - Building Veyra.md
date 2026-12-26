---
tags: [local-ai, veyra, build-story]
created: 2026-11-03
publish: true
project: Veyra Companion
series: Building Veyra
---

# Building Veyra

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Light On.png|560]]
*Veyra today. A 3D model I made in VRoid Studio, a free tool for making anime-style 3D characters. It's drawn natively on macOS.*

## What she is

Veyra is a companion that lives on my Mac, next to whatever I'm working on. She talks with me, remembers things and can look at my screen when I ask. She's written in Swift, Apple's own programming language, and she's local first. Her brain is a large model running on a small computer at home. Screen frames go there over my home network only and are never saved. Her memory, her text embeddings and a small screen-watching model all stay on the Mac. No cloud model ever gets her data.

She's also meant to fold into Ironmind, my daily-routine app for the Mac. That way one companion can sit beside both my work and my day.

She started in August 2026 as a set of generated 2D portraits with a small local brain. Over three months she got a stronger brain, real memory, ears, a voice I've chosen but not switched on, eyes on the screen, and finally a 3D body I modelled myself. This series walks through each piece and the decisions behind it, including the ones that didn't work.

She has a defined personality, but that part is mine to keep, so it isn't here. The engineering is.

## Rules that never changed

- No hosted model ever sees my data.
- Screen frames are never saved.
- I can read and delete every memory she keeps.

## How it went

- **August:** I made a first working version in one evening. A local vision model soon replaced plain text reading (OCR) of the screen.
- **Early September:** I benchmarked models and voices. After that the work lived only in my notes.
- **25 October:** Ironmind's live test passed, so Veyra work was unblocked, and I lifted its old no-AI rule so she could read its log. An audit found her stack stale, so I re-chose the brain and archived the 2D portraits. I also decided she'd merge with Ironmind.
- **26 to 28 October:** I picked one stronger brain at home. It runs with thinking switched off, because first words came in about 2.7 seconds instead of 6 to 18. There's no backup brain, so if the server is down she says so. Her voice changed three times in three days before a blind listening test settled it.
- **29 to 30 October:** The brain and memory work was merged. I decided speech bubbles will replace the chat window, and that Ironmind becomes a coach inside her. The 2D head-turn rigs, the hidden skeletons meant to move a flat picture, looked like a jellyfish, so I scrapped them.
- **31 October to 3 November:** I modelled her in VRoid Studio, got a native 3D prototype working, and spent two days on light, framing and edges.

The plan from here runs in order. The first stage, replies and looking at the screen when asked, is built and merged locally, with a live check still pending. What remains is an interactive display surface as its own project, then her voice, then control of the Mac, and last she folds into Ironmind for good.

## Where she is now

The brain and memory work. She's still silent, and her voice comes in a later stage. The 3D work lives on a separate branch, a side copy of the code, and it isn't merged or pushed yet. Speech bubbles are still a prototype. The always-on screen watcher and the display surface are designed, not built. Webcam presence is an idea, not built. On 3 November I also raised her idle budget from a few percent of one CPU core to a full core and a quarter of the GPU, so she can look and move better.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - 2D vs 3D.png|560]]
*2D (generated) on the left, 3D (modelled by me) on the right.*

On 3 November I put her old portraits next to the 3D model, and the 3D reads far less expressive. A side-by-side check found why. Her faces are too timid, because the code that softens each expression was turning it down to about a quarter to a half. Her body says nothing, and in the portraits the hands carry most of the feeling. There's no blush. She sat in the full-body shot most of the day.

Her idle is nearly a statue. She needs much more natural motion. That's what the next two pieces of work, expression and idle life, are for.

Most of the work happened in the last two weeks.

## The series

- [[01 - Where She Started]]: one evening, 85 generated images, and a window that kept making her vanish.
- [[02 - Her Brain and Memory]]: from two local models to one strong one at home, and memory that finally works.
- [[03 - Her Voice and Hearing]]: two recognizers merged by time, three voice changes in three days, and why she's still silent.
- [[04 - Her Eyes and the Coach]]: seeing in layers and turning a daily-routine app into a coach.
- [[05 - Her Body]]: rubbery 2D rigs thrown out, a real skeleton, and idle life on random timers.
- [[06 - Her Look]]: one day of fixing light, edges and framing.

An older write-up is still here as history. [[00 - Project Overview|The September overview]] is a snapshot of how she looked then, and some of it has changed.

## Where this comes from

- My Veyra notes from August and September 2026
- The design notes for the second version of Ironmind
- A research pass on her stack in late October
- Specs for her brain, memory, coach, 3D body and look
- Repo history, read on 3 November 2026


## Update, 9 November 2026

A lot landed in the six days after the last entry. About 300 commits went into the main line of the code, all local and nothing pushed.

- **6 November:** the 3D work was merged into the main line. Gestures were retuned and passed review.
- **6 to 8 November:** I wrote specs for expression, touch, awareness, speech bubbles, the display surface (canvas), Japanese tidbits, memory saving, voice, idle activities and the move into Ironmind. Most of them have been built since.
- **7 November:** speech bubbles replaced the chat window. The first part of the canvas, a sandboxed page she can write on, works on the desktop.
- **8 November:** Japanese tidbits and word cards. 21 generated 3D props for her idle activities. Window fixes so clicks pass through everywhere except where she's drawn.
- **8 November, late:** she had stopped drawing at the display's full refresh rate. A profile found three things holding up the main thread: a once-a-second scan for notification banners, a ten-times-a-second check of what's on screen, and a frame-rate cap left over from an older power budget. All three are gone, and a frame log now shows a steady 120 frames a second on a 120 Hz display.
- **9 November:** memory saving merged. She now saves memories quietly, a few minutes after a conversation goes quiet, on the home server.

### The home server

I've added an RTX 3060 (12 GB) next to the V100 (32 GB) in the home server, as a helper. It's an experiment: I'm testing whether it improves much. Results will be added here when I have them.

### Still open

- Her awareness of what's around her is built but not working yet. The first numbers show the face reader finds very few faces in a dark room, so it needs a proper test in normal light.
- The canvas's first 20-page test waits until the brain on the home server is free.
- Hair physics (strands that fall with gravity and don't pass through her body) comes later.
- For the idle activities, I'll act each one out on video and the home server will turn that into motion for her.

The series: [[05 - Her Body]] and [[02 - Her Brain and Memory]] have their own dated updates.
