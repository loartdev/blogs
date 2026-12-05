---
title: "Inertialization, and the Bug That Twisted Knees Backwards"
date: ""
excerpt: "Inertialization instead of crossfades: decaying the offset to what was on screen, and the parent-frame bug that bent knees the wrong way."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Math"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/06-banner.png"
---

*Part 6 of the Motion Matching series · advanced · ~14 min read*

> **Draft notes**
> - Two halves: (1) inertialization explained from scratch; (2) the parent-frame vs local-frame bug and the overshoot cap.
> - The frame-bug and overshoot charts are **computed** from the actual maths (`_tools/figs_a.py`), not illustrative.
> - Be generous to the package this started from: the bug is subtle, and it's a common mistake.

---

The search (post 5) decides *where* to jump. This post is about making the jump invisible. That's harder than it sounds, and my first implementation of it had a bug that only showed up on long blends, as knees bending sideways.

## The problem

When the search jumps to a new frame, the new frame's pose differs from what's on screen. Cut straight to it and you see a pop.

The classic fix is a **crossfade**. Keep evaluating the old animation, evaluate the new one, and blend between them over a few tenths of a second. That has three problems:

- You evaluate **two poses** during every blend, then three if another switch happens mid-blend, then four…
- The result **floats**. Halfway through, neither animation's feet are planted, so the feet slide.
- The blend has its own momentum, which is neither animation's.

![Cut vs crossfade vs inertialization](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/06-cut-crossfade-inertialize.png align="center")

## Inertialization

David Bollo brought this to games in a GDC 2018 talk about *Gears of War*. The idea:

> At the moment of the switch, **only play the new animation.** Remember how far the screen pose is from it (the **offset**) and how fast that gap is changing. Add the offset on top of the new animation, and **decay it to zero** smoothly.

You evaluate one pose. The motion keeps its momentum, because the offset starts with the velocity difference. And a switch during a blend is nothing special: you measure a new offset from whatever is on screen.

![Inertialization](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/06-inertialization.png align="center")

### The maths

Per joint, at a transition:

```text
offset         = Abs(displayed · target⁻¹)                      rotation gap
offsetVelocity = clamp(displayedVelocity − targetVelocity, maxVelocity)
```

Then every frame, transition or not:

```text
Decay(offset, offsetVelocity, halfLife, dt)        critically damped spring toward identity
displayed         = offset · target
displayedVelocity = targetVelocity + offsetVelocity
```

`Decay` is the spring from post 3 with a goal of zero, run on the rotation's scaled angle-axis form. The hips position works the same with plain vectors (`offset = displayed − target`, `displayed = target + offset`).

`displayed` and its velocity are stored per joint, so the next transition always starts from **what is really on screen**, even mid-blend. My first version measured from the wrong state during overlapping transitions and counted the offset twice. That launched skeletons across the room. The rule now is simple: *inertialization always starts from what's displayed.*

Default half-life: **0.1 s**. Sequences, idle changes and get-ups pass their own.

> 🎬 **MEDIA TODO:** three copies of one character with the same recorded input: cut / crossfade / inertialization, 0.5× speed, freeze on a switch.

![Three-way comparison](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/06-three-way-compare.png align="center")

## The bug: which side do you multiply on?

Here's the subtle part. There are two ways to write the offset between a displayed rotation `D` and a target `T`:

```text
parent frame (left):   offset = D · T⁻¹    and   D = offset · T
local frame  (right):  offset = T⁻¹ · D    and   D = T · offset
```

**Both reproduce `D` exactly at the moment of the switch.** Any unit test that checks "the first frame of the blend equals the old pose" passes for both.

They differ as the offset **moves**. Inertialization carries the offset's *velocity*, which comes from angular velocities. My baked angular velocities are measured like this:

```text
AngularVelocity(from, to, dt) = ToScaledAngleAxis(Abs(to · from⁻¹)) / dt
```

`to · from⁻¹` is the rotation that takes `from` to `to`, **applied on the left**. So the velocity is expressed in the **parent's** frame.

The package my system started from used the **local-frame** offset with **parent-frame** velocities. The carried velocity then spun about an axis that had been rotated by the joint's own rotation. For a joint near its rest pose you can't tell. For a **bent knee**, the axis is rotated by the bend, and the "carry on bending" velocity turns into "twist sideways".

![The knee-twist bug, computed](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/06-frame-bug.png align="center")

This chart is computed, not drawn. A joint bent 60°, with a 6 rad/s velocity mismatch about the parent's X axis, decayed with three half-lives. Each curve is the angle between the correct pose and the buggy pose. With a short 0.1 s blend the error peaks under 10° and is gone quickly. That's why the bug survived. With a 0.4 s blend, the kind I use for idle changes and sequences, the error passes **30°**, and that's a knee bending the wrong way.

> 🎬 **MEDIA TODO:** reproduce it. A temporary debug toggle swaps the multiplication order in `PoseJob`; side view of the legs during a long blend, 0.25× speed, then the fixed version.

![Knee twist bug video](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/06-knee-twist-bug.png align="center")

The fix is to apply the offset on the left everywhere: `displayed = offset · target`. It's a small change (the order of one multiplication), found after a lot of looking at legs. ⚠️ VERIFY: add how it was actually found.

**Lesson:** when you combine rotations with velocities, write down which frame *every* quantity is expressed in. The test that would have caught this checks the blend *mid-way*, not at the start.

## The overshoot cap

Inertialization's strength, keeping momentum, is also a risk. A spring that starts with velocity swings out before settling (post 3):

```text
maxSwing = v / (e · y)          y = 2 · ln 2 / halfLife
```

With a 0.4 s half-life, a 12 rad/s leg-swing mismatch (a running leg switched to a standing one) swings the offset about 73°. That's past the knee's range of motion, briefly, but visibly.

![Capping the carried velocity](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/06-overshoot.png align="center")

So I clamp the carried velocity so the swing can't exceed a limit:

```text
maxVelocity = maxOvershoot · e · y
```

with `maxOvershoot` = 10° for joints and 5 cm for the hips. The blend keeps its direction and the start of its momentum; only the implausible part is removed.

## Smaller details that mattered

- **Every animated joint is inertialized**, not a curated list. Leaving out "unimportant" joints is how fingers pop.
- **The target pose is interpolated** between baked frames with nlerp (after flipping to the same hemisphere). Neighbouring frames are a few degrees apart, where nlerp and slerp are indistinguishable.
- **The raw log** is used for the decaying offset (it can pass 180° during a fast transition). Baked one-shot differences use the shortest path.
- **Timeline uses the same path.** When a sequence plays, the Timeline's pose becomes the "target", and the exact same code blends into and out of it (post 14).
- **A debug switch** (the B key in my test level) turns inertialization off, so every switch cuts. It's the fastest way to see how much work the blend is hiding, and to make comparison videos.

## Takeaways

1. Don't crossfade. Inertialize: play only the new animation and decay an offset.
2. Measure every new offset from what's **displayed**.
3. Decide which frame your velocities live in, and apply offsets in **that** frame.
4. Cap the carried velocity with the closed-form overshoot.

---

## References

- David Bollo, *Inertialization: High-Performance Animation Transitions in Gears of War*, GDC 2018 (GDC Vault).
- Daniel Holden, *Spring-It-On*, https://theorangeduck.com/page/spring-roll-call, the inertialization section using springs.
- Daniel Holden, *Dead Blending*, theorangeduck.com. A newer alternative worth comparing against. *(Verify the title/URL.)*
- Daniel Holden, *Exponential Map, Angle Axis, and Angular Velocity*, theorangeduck.com.
- José Luis Pontón, MotionMatching for Unity, https://github.com/JLPM22/MotionMatching, the starting point for my inertialized pose.
