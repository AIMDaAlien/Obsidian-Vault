---
tags: [local-ai, veyra, build-story]
created: 2026-11-03
publish: true
project: Veyra Companion
series: Building Veyra
---

# 05 - Her Body

Part of [[00 - Building Veyra]]. Previous: [[04 - Her Eyes and the Coach]]. Next: [[06 - Her Look]].

Late October to early November 2026. This is the week Veyra stopped being flat pictures and got a real skeleton.

## Flat art that tried to turn its head

Her first face was a set of generated 2D portraits, one per state. You can see them in [[01 - Where She Started]]. They looked good standing still. The trouble started when I wanted her to move.

A portrait can't turn its head. So I tried to fake it by warping the art. I drew turn poses and bent the flat image between them. Across three rounds of rigs (a rig is the setup that moves the art), the last one tried several ways of bending the flat picture to fake depth. I even went back to an earlier round to try lowering the depth myself.

On 10-30 I looked at round three and threw all of it out. The expressions were fine. The problem was that her face and neck had no depth, so every turn bent her head like rubber. They looked "more like jellyfish than having bones". On paper one of the warps scored best. My eye said no, and I went with my eye.

No picture of the rejected rigs survived. They were deleted.

## Modelling her myself

If her head needs to turn like a solid thing, she needs a skeleton.

On 10-31 I modelled her in VRoid Studio and exported a VRM file. VRM is an open format for 3D characters. Mine has:

- 54 bones in a human layout
- 57 face sliders, the dials that shape her expressions
- 29 spring chains, bones that swing loosely for secondary motion on hair and accessories
- about 55,700 triangles (the small flat pieces a 3D model is built from), 21 MB in total
- all 14 of the standard VRM preset expressions

Now a head turn is a rotation through real bones, and the face stays rigid. No more rubber.

## Native first, and a pin

To draw her in a Mac app, I tried a native Swift app first, using a small open-source VRM library called VRMKit on top of Apple's 3D engine, RealityKit. I also skipped a days-old VRMKit fork with no stars, because I couldn't trust it.

I built a quick throwaway test, and it worked the same day. She showed up on a see-through window, her head turned through the neck bones and looked solid, and her hair reacted to movement. She loaded in about 2.3 seconds.

There was one catch. The latest tagged release of the library showed no face sliders at all with her toon materials (the flat, cartoon-style shading) on the newest macOS. The newer code on its main branch drew the sliders itself and everything worked. So I pinned the project to that newer code instead of the release. Going with RealityKit also meant the app's minimum macOS version moved up to 15.

That same day I deleted the old 2D rig work. I kept the portraits and chibis. If the model ever fails to load, she falls back to a still, so she's never just missing.

## A plan, built in one night

On 11-02 I wrote a design spec and a task plan, and the work got built that same night, on a separate branch. It covers twelve activities, each with a pose.

**Two camera distances.** At idle she's a small full figure off to the side, like company in the room rather than a wall. When she's active the camera eases in to a closer upper-body shot, which leaves room for her speech bubbles.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Full Body.png|360]]
*The small full-figure shot she uses at idle.*

**Idle life on random timers.** She breathes slowly, blinks every few seconds, and shifts her weight and glances around now and then. Every timer is random within a range, so there's no loop you can spot. I didn't use hand-made animation clips.

**Gaze.** By default she looks at me. If the cursor comes close or I'm typing, she follows the cursor. While she's speaking she looks at her bubble. Moving only the eyes was too subtle, so her head carries most of the turn.

**A mouth driver.** Her real voice isn't wired to the mouth yet, see [[03 - Her Voice and Hearing]] for where that stands. For now the mouth runs from the timing of her text, guessing vowel shapes from the words. Real audio plugs into the same driver later.

**Moods as data.** Each mood is a recipe over the face sliders, with smaller layers on top for shades and quick reactions. Moods blend into each other instead of snapping. I started with 25 moods and the list can keep growing. I review faces on sheets of several at a time and give notes in words. I never touch the slider numbers myself.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Expression Strength.png|560]]
*The same expression shown at normal and at a deliberately exaggerated strength. Each mood is a dial, not a switch.*

Poses work the same way. Each thing the app does, like talking, thinking or celebrating, has a body pose to go with it.

![[01 Projects/Veyra Companion/Building Veyra/Assets/Building Veyra - Pose Library.png|560]]
*A few poses from her library. Each thing the app does has a body to go with it.*

## The budget I got wrong

I set a budget before I measured anything. At idle she was meant to stay under 4% of one CPU core, which is the share of a single processor core she's allowed to use. The first real measurement was 15 to 26%. That's four to six times over.

So I dropped how often she updates, and she only updates the parts you'd notice. After a couple of minutes of stillness she slows down again and goes quiet when nothing's happening. On 11-02 that brought her to about 16% idle and 13.5% when still.

Hiding her was its own surprise. Hiding the window the normal way still burned 11 to 16% CPU, because I couldn't count on the system to stop drawing a covered view. So now hiding her really removes her, and hidden costs nothing.

The 4% line was never going to happen. On 11-03 I changed the budget to under one full core. I'd rather spend a core than have her look stiff. Swapping the renderer that day cut the still figure a lot, and [[06 - Her Look]] has that story.

## What I parked

While watching the first live run I raised the idle movement, because she was too still. I also asked for research into why she felt stiff. It found three things. The spring chains on her ears kept wobbling after every head turn, the one on her tail swung stiffly, and her expressions snapped on too fast. I didn't fix those mid-task. They went into a spec of their own.

She still looked a bit flat under the lights, which is where [[06 - Her Look]] picks up. Lighting had two candidate looks, a studio one and a softer one, and I left that as a setting for the moment.

**What I'd tell myself:** stop warping flat art and build the skeleton first. Three rounds of rigs taught me what I wanted, but a real body was always going to win.

## Sources

- VRoid Studio and the VRM format (public)
- VRMKit, an open-source Swift VRM library (public)
- My own build notes

Back to [[00 - Building Veyra]]. Previous: [[04 - Her Eyes and the Coach]]. Next: [[06 - Her Look]].


## Update, 9 November 2026

- **Merged:** the 3D body went into the main line on 6 November, with retuned gestures.
- **Touch:** clicking her opens the message box, and a second click is a poke. Stroking her is a pat, and pressing and holding before dragging moves her. Her window is now sized to her, and clicks fall through everywhere she isn't drawn.
- **Props for her idle activities:** 21 props (books, cups, an apple with bite states, a kettle and more). Each is generated as an image on the Mac, then turned into a 3D model. For each prop I picked whichever of two image-to-3D tools stayed closest to its reference image.
- **Motion:** hand-scripted poses for holding props looked stiff. So I'll act each activity out on video, extract the motion on the home server and retarget it to her in Blender, with the prop in her hand and her eyes on it.
- **Speed:** she's back to drawing at the display's full refresh, 120 frames a second here, at all times. She never drops to a lower rate any more. When she's settled she only calms down; she doesn't slow down.
- **Next:** hair physics, where strands fall with gravity and stop at her body.
