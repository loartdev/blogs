---
title: "Standing Still Is the Hardest Animation"
date: ""
excerpt: "Standing still is the hardest thing for motion matching. How a dedicated idle mode, a held-foot guard and rest rules stop the fidgeting."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/08-banner.png"
---

*Part 8 of the Motion Matching series · intermediate · ~8 min read*

> **Draft notes**
> - Short and satisfying. Before/after GIF up top does most of the work.
> - Both charts are simulated or synthetic: record a real idle timeline (search/idle-change/fidget events) and a root-drift trace.

---

Motion matching is at its best when a character is moving: walks flow into turns into runs. Standing is where it looks worst by default. Every 0.1 s the search may find a slightly better idle frame, jump there, and the character **twitches**.

![Idle twitch vs idle rest](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/08-idle-twitch.png align="center")

> 🎬 **MEDIA TODO (GIF, 6 s loop):** left with the idle component off (twitching), right with it on (calm, one change, one fidget).

This post covers the three fixes: a rest mode for the search, suppressing root drift, and fidgets that never interrupt.

## Why standing twitches

Idle mocap is an actor standing around: tiny weight shifts, a breath, adjusting their stance. Many of those frames match "stand here, facing there" almost equally well, and their costs move up and down as the actor sways. The baseline rule (post 5) helps, but a near-tie flips often enough that you see a pop every second or two. Inertialization (post 6) hides the pop, but a body that keeps blending between slightly different idles still reads as nervous.

## Fix 1: let the search rest

An optional `MotionIdle` component changes the rules while the character stands:

- **Resting:** while the input asks to stand and the current frame carries the **Idle** tag, scheduled searches are **skipped**. The idle clip just plays on. Any request to move, any forced search and any sharp change still searches at once, so responsiveness isn't lost.
- **Changing:** after a random 0.6 to 2 s, and **only when both feet are down**, one search runs. A change mid-step would strand the lifted foot. The search may find nothing better, which is fine.
- **Slower blends:** a jump between idle frames blends over a **0.5 s** half-life instead of the usual 0.1 s, so a change reads as a weight shift, not a correction.

![A simulated minute of standing](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/08-idle-timeline.png align="center")

> 📊 **DATA TODO:** record the real event timeline (resting on/off, idle-change searches, fidgets, IK busy) for 60 s.

## Fix 2: stop the root from drifting

Idle clips drift. The actor shifts their weight and the root wanders a few centimetres. On its own that's fine: it's real motion. But my IK **locks** planted feet in place (post 12). With both feet locked and the root wandering, the drift becomes visible **sliding**.

So when the input asks to stand (its trajectory ends within 5 cm and 10° of the current facing) and both feet are locked, **root motion fades to zero over about 0.15 s**.

![Idle root drift vs locked feet](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/08-idle-suppression.png align="center")

> 📊 **DATA TODO:** capture real root displacement with suppression on and off.

**Fidgets opt out.** A fidget that takes a step *should* move the root.

## Fix 3: fidgets that behave

After a random 15 to 30 s of standing, a **fidget** replaces the next idle change: a stretch, looking around, shifting feet. Fidgets are ranges tagged **IdleFidget**, and the tag is **gated** (post 7) so the search never picks one by itself.

Choosing one is a tiny pose match. Compare the foot positions of each fidget's **first frame** with the current frame's, scale by a random factor between 1 and 2, skip the fidget played last, and take the closest. So a fidget never starts with a foot jump, and you don't see the same one twice in a row.

### No fidgets while gesturing

While the IK is looking at, pointing at or reaching for something, no fidget starts, and none for **3 s after** (`Calm After IK`). A fidget would pull the body out from under the gesture: the character stretches while pointing at you.

![No fidgets during a gesture](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/08-fidget-during-gesture.png align="center")

## Takeaways

- Standing is the default state of most NPCs. Treat it as a special mode.
- Stop searching while resting; change idles only with both feet down, and blend slowly.
- Kill root drift when both feet are locked.
- Gate fidgets, pick them by stance, and keep them away from gestures.

---

## References

- Simon Clavet, GDC 2016, on idle handling in *For Honor*.
- Michal Mach and Maksym Zhuravlov, *Motion Matching in The Last of Us Part II*, GDC 2021, on stopping, idles and data. *(Verify the speakers and title.)*
