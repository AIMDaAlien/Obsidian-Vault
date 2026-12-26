---
tags: [local-ai, veyra, build-story]
created: 2026-11-03
publish: true
project: Veyra Companion
series: Building Veyra
---

# 06 - Her Look

Part of [[00 - Building Veyra]]. Previous: [[05 - Her Body]].

By the morning of 3 November 2026 she moved. She breathed, blinked and looked around, and that's all in [[05 - Her Body]]. But she looked flat, and her edges shimmered. This note is about one day spent fixing how she looks, and what I found out at the end of it.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Light On.png|560]]
*After. Same model and pose, with the studio light now part of her shading.*

## Why she looked flat

I had a lighting setup for her. I'd even made a review sheet to compare presets, and it showed the same light on both halves.

It turned out her light never reached her. Her model uses toon shading, which is the flat, cel-shaded anime look. That shading only listens to light you hand it directly. Nothing in the app ever handed it over. So she was drawn under a fixed white light with no ambient light at all, whatever I picked.

The fix was to feed the studio preset straight into her shading. It costs nothing at runtime. One thing I tried along the way turned her orange. I'd converted the light colour into a different colour space first, which is just a different way of encoding colours. That went.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Light Off.png|560]]
*Before. Her light never reached her shading, so she looked flat.*

I kept a second, softer preset as a setting. Studio is the default.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Lighting Presets.png|560]]
*Two light presets, studio and soft. Studio is the default.*

## Why her edges shimmered

Anti-aliasing smooths jagged edges. The macOS view I was drawing her in has no switch for it, so her outlines and the tips of her hair crawled whenever she moved.

So I changed how she's drawn. RealityKit is Apple's 3D engine and Metal is its graphics layer. She now renders through RealityKit's own renderer into a Metal layer inside the same see-through window, with 4x multisampling turned on. A pixel count showed smooth edges with it and none without. As a bonus, this gave me control over the frame rate.

I also looked at ray tracing, because it's the obvious "make it look better" idea. It isn't available in RealityKit on macOS. Building my own ray tracer would take weeks, and toon shading throws away most of what it buys anyway. So I didn't pursue it.

## Picking by looking, not by list

I didn't choose from a list. I rendered each option for real, looked at them side by side and then chose. A few things came out of that:

- **Outlines scale with her,** the way the artist drew them.
- **Nothing goes behind her.** No glow, no vignette, no backdrop. She floats on the desktop.
- **The close shot moved in.** Its bottom edge was at 52% of her height, which left her face too small to read. It's at 62% now. I also tried 70%.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Close 52.png|240]] ![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Close 62.png|240]] ![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Close 70.png|240]]
*Three close shots. 52 was the old one, 70 was tried and rejected, 62 is what I picked.*

## Sitting in the room

Two small things help her look like she belongs somewhere.

The first is Portal, my ambient scene app. Her light can follow the colour palette of whatever scene is active. It reads that from Portal's own saved settings on the Mac, never from the screen. Nothing ever captures or samples my desktop to do this, and it never will.

Her brightness stays the preset's, so a night scene never makes her dark. There's a setting to turn the whole thing off.

The second is a soft contact shadow under her feet. Real shadows can't land on her, because her toon material doesn't take them. So the shadow is just a soft flat shape on the floor. It's cheap, and it's enough to make her look placed instead of pasted.

## The risky part went first

Swapping the renderer inside a see-through window was the change most likely to fail. If it failed, she'd get a box around her, or wrong colours. So I put a gate in front of it. A small test window had to pass with me sitting at the screen and looking: no box, smooth edges, same colour. The rest of the work waited on that.

I asked to be able to drag her around during the gate, so the test window got dragging too. The real app has never had it.

It passed. But while testing it I noticed that clicks beside her, in the empty space, weren't going through to the apps underneath. The shape that decides where a click lands counted a big chunk of the empty space around her as her. Now it checks the actual pixel under the pointer, so only she catches clicks. A later review also caught that her new shadow would have counted as her, and that got fixed too.

## When the measuring won

I'd planned one colour setting for the new renderer. When I measured her against the old view, that setting was visibly off. Display P3 matched almost exactly. So she's tagged Display P3 now, and my plan was wrong.

My display refreshes at a very high rate, and a large share of those frames were never actually drawn. So I capped her active frame rate between 60 and 120 refreshes per second. There's no point paying for frames nobody sees.

I also measured how much she costs when she's just standing there. A core is one of the processor's independent workers. In a debug build, her idle cost was at most about 16% of one core while visible, about 5% while still and nothing when hidden. That's well inside the budget I'd set. I'd raised that budget the same day, because I'd rather spend a core than have her look stiff. I haven't measured the close shot, speaking or reacting yet. Those run at the full display rate.

The whole pass was about twenty small changes in one afternoon, each reviewed twice.

## What's still loose

- This work isn't in the main app yet. I still need to run the real app with the new renderer first.
- The real app can't drag her yet. I also haven't decided how a drag and a simple click on her should tell each other apart.
- In the full-figure shot her shoes sit on the bottom edge, so half the contact shadow is out of frame. That problem was already there, and I didn't want to fix it blind.
- I okayed the colour at the gate under the old tag. Only the Display P3 change is unseen. If it looks wrong live, it's a one-line change to switch back.
- While she's hidden, about 33 MB of her graphics still stay in memory.

## What I found at the end of the day

With the look fixed, I put the 3D model next to the old 2D portraits from [[01 - Where She Started]]. She reads far less expressive in 3D. She also needs much more natural idle motion.

A side-by-side check showed why:

- **Her faces are too timid.** The live strength and the easing cut each expression down to about a quarter to a half of what it should be.
- **Her body says nothing.** In the portraits, the hands carried most of the feeling.
- **There's no blush yet.**
- **She sat in the full-body shot most of the day,** where a face is too small to read.
- **Her idle is nearly a statue.**

Good lighting didn't fix any of that, and it was never going to. That's what the next two pieces of work are for: an Expression spec, then an Idle life spec. After that come her voice ([[03 - Her Voice and Hearing]]) and the merge into the habit coach ([[04 - Her Eyes and the Coach]]).

**What I'd tell myself:** check that the light actually reaches the model before you build a review sheet to compare lights.

## Sources

Written from my own build notes.

---

Back to [[00 - Building Veyra]]. Previous: [[05 - Her Body]]. The series: [[01 - Where She Started]], [[02 - Her Brain and Memory]], [[03 - Her Voice and Hearing]], [[04 - Her Eyes and the Coach]], [[05 - Her Body]], [[06 - Her Look]].
