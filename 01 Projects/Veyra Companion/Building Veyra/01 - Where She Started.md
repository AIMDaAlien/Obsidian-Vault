---
tags: [local-ai, veyra, build-story]
created: 2026-11-03
publish: true
project: Veyra Companion
series: Building Veyra
---

# 01 - Where She Started

Part of [[00 - Building Veyra]]. This one covers 10 August to 25 October 2026, the 2D era.

The first Veyra took one evening. She had a face made of pictures, a small local brain, and a habit of disappearing from her own screen.

## One evening in August

I made the first commit at 19:40 on 10 August. By 20:10 she was following my cursor. Before midnight she had a memory that lived in a local database, a research agent, and a little panel where I could see what she was keeping track of. The research agent searched through a search engine I host on my own machine. It was rough, but it ran, and it had 25 tests on day one.

One rule came from that first night and never changed. Everything stays local. The models ran on my own hardware, the memory sat on my own disk, and nothing went to a cloud API. Her saved summaries expire after 24 hours, and her research is capped at a few rounds and a handful of sources, so she stays small and bounded.

## A face made of pictures

Her face was 85 images: 67 portraits and 18 chibis (small, cartoonish figures). I generated all of them with an AI image tool. None of it is hand-painted.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - 2D Portrait Hand.png|560]]
*One of the 67 portraits I generated for her first face. Plain code picked which one to show.*

The part I'm still happy with isn't the art. It's who picked the picture. I didn't let the AI language model choose an image file. The model only reported four things: her mood, how strong it was, what she was doing, and how sure it was. A small piece of plain Swift code (the language Mac apps are written in) then picked the face. If something happened in an app, that beat whatever mood the model reported.

Why? The same events should always give the same face. A model picking files would be a coin toss, and you can't test a coin toss.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - 2D Portrait Forest.png|560]]
*Every state had its own generated portrait. This one is for thinking.*

The portraits covered ordinary talk. The chibis covered action, idle time and big physical reactions. I kept them as two separate pools instead of one mixed pile, so a normal chat never jumped to a cartoon. When her mood flipped to its opposite, she passed through a neutral face first, so she didn't snap from one extreme to the other.

Two smaller calls from that night. The originals are never edited, because the app uses copies that a script rebuilds. And clicks only count on her visible pixels, not on the empty box around the picture.

## The second day

On 11 August she became a proper app that starts at login.

Then the layout. She lived on a small panel next to my main screen. The app finds that panel by name and remembers it, so the layout survives unplugging. Before writing any native code, I mocked up about half a dozen directions in HTML, because that's cheap and native code isn't. I narrowed them to a paper and ink look, then compared a few variants of it before locking Margin Companion: her portrait on the left, the conversation on the right. The weakest direction was one called Signal Board.

## The day she vanished

That same evening her portrait vanished from the little screen. The chat side was fine. Her side was just empty.

I tried six fixes, and none of them worked:

1. Forcing a redraw.
2. Putting the image straight on the view's layer.
3. Rebuilding the image in a different format.
4. Drawing her into the parent view instead.
5. Making the whole window opaque.
6. Removing the background fill.

The odd part was that the app's own internal render of the window still showed her, but the real screen didn't. So the picture was there. It got lost somewhere between my window and the screen.

The cause was mixing two kinds of surface in one window. Her side was see-through (transparent), so the picture could float with no box around it. The chat side was solid. Somewhere in how macOS put that mixed window on screen, the see-through half lost her.

The fix was to stop mixing them. I split the one window into two, side by side:

```
+----------------------+---------------------------+
|  portrait window     |  chat window              |
|  see-through         |  solid                    |
+----------------------+---------------------------+
                  one small panel
```

Each window only had one job, and she came back. I checked it on the real panel, not just in a test.

## Eyes instead of OCR

Also on 11 August, I changed how she saw my screen. The first version read text off the screen with OCR (reading text off an image). It was noisy, and it kept storing the same junk over and over. I tried a small OCR model too, and it made up numbers that weren't there.

So I swapped it for a small local vision model (an AI that looks at an image and describes it) that describes the screen instead of transcribing it. It gets a shrunk copy of the frame, small enough to be a few dozen KB. That copy lives in memory only and is never saved. By that evening it was only sent when I asked about my screen.

Screen awareness was also opt-in from the start. Launching the app only checks permission. Nothing is captured until I deliberately turn it on, and her own windows are left out of what she sees.

She could also start a conversation herself, with rules. She only checked in after I'd stayed in the same work context for a couple of minutes, and at most six times a day. I wanted a companion, not a nag.

## The quiet stretch

After 12 August the commits stop, and they don't start again until 25 October. The work didn't stop, though. The models and voices from that stretch are covered in [[02 - Her Brain and Memory]] and [[03 - Her Voice and Hearing]].

There are no commits for that gap. The work sat uncommitted and landed in one checkpoint on 25 October. My notes are the day-to-day record.

## Putting the portraits away

On 25 October I moved the portraits into an archive folder, kept in case they come back, as I switched to a 3D body. I didn't delete them. The same day I decided she would merge with Ironmind, another app of mine, which [[04 - Her Eyes and the Coach]] covers.

That same checkpoint dropped a script that auditioned voices through a cloud service. It fit the one rule from the first night. I'd also planned a much bigger set of chibi expressions with a locked character template, but it was never fully painted.

Looking back, those portraits set a bar the 3D model still hasn't reached. More on that in [[05 - Her Body]] and [[06 - Her Look]].

## What I'd tell myself

When something breaks at the edge between two systems, stop patching one side and split the problem. Six fixes went to the wrong place before the obvious one.

## Sources

- My own project notes from the time, August to September 2026
- Repository history, dates only, 2026-08-10 to 2026-08-12 and the 2026-10-25 checkpoint

---

Back to [[00 - Building Veyra]]. Next: [[02 - Her Brain and Memory]].
