---
title: "Landing on a Coin: Precise Arrival Without Foot Sliding"
date: ""
excerpt: "Getting a motion-matched character to stop exactly on a mark, facing the right way, without sliding its feet."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "AI", "Navigation"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/11-banner.png"
---

*Part 11 of the Motion Matching series · advanced · ~10 min read*

> **Draft notes**
> - Problem → two failed obvious answers → the two-phase answer → the data-coverage angle.
> - The phase chart is computed from a simplified model of AlignTo (`_tools/figs_b.py`), not a capture. Replace it with logged error/speed if possible.

---

Motion matching is great at "go roughly over there". Some gameplay needs "be **exactly** here, facing **exactly** that way": sitting on a bench, a scripted sequence that interacts with a prop, a guard returning to their post. My target is **5 mm and 0.5°**, because a sequence played relative to the character's position shows every millimetre of error.

Root motion is authoritative in my system (post 10), so the character goes where its clips take it, and no clip ends *exactly* on your target. This post is about closing that last gap without anyone noticing.

![Precise arrival](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/11-precise-arrival.png align="center")

## The two obvious answers, and why they fail

**Snap.** Teleport the last few centimetres at the end. That's a visible pop, every time.

**Spring.** Smoothly pull the root onto the target. The root moves, but the feet are **locked** by IK (post 12), so a root moving under locked feet is the textbook definition of foot sliding.

> 🎬 **MEDIA TODO:** the same arrival three ways (snap / spring / AlignTo), feet close-up, remaining error in mm overlaid.

![Arrival comparison](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/11-arrival-compare.png align="center")

## The answer: correct while the clip is moving anyway

A foot can't visibly slide while it's *in the air*. And while a character is stepping, the root is moving anyway. A centimetre of correction hidden inside a 3 cm step is invisible. So `AlignTo` works in two phases.

### Phase 1: warp the clip's own root motion

Each frame, a `LookAhead` integrates the playing clip's root velocities over the next second: where the root will end up if nothing changes (`ahead`), and how far it will still travel and turn.

Then it spreads the remaining error over the movement left:

```text
share = moved this frame / (moved this frame + travel left)
shift = (target − (position + ahead)) · share        capped at MaxWarp · moved this frame
yaw  += (targetYaw − (yaw + aheadYaw)) · max(share, turned / (turned + turning left))
```

The cap is the key. With `Max Warp` = 0.5, a character that moves 3 cm this frame can be bent by at most 1.5 cm. **The correction rides on the steps.** If the clip isn't moving, nothing is corrected, so the feet never slide.

### Phase 2: spring the rest

Once the clip will travel under 5 cm and turn under 5° in its look-ahead, there's nothing left to hide a correction in. The remaining error is landed by critically damped springs on x, z and yaw (0.3 s half-life). They **start at the warp's velocity**, so there's no step between the phases. It lands within 5 mm and 0.5°, or snaps after eight half-lives as a safety net.

![AlignTo phases (simulated)](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/11-align-phases.png align="center")

In this simulated stop that would end 14 cm short, phase 1 removes most of the error while the clip decelerates, never correcting faster than half the clip's own speed. Phase 2 lands the last centimetre or so.

NavMesh constraining pauses during phase 2, so a point slightly off the NavMesh, right next to a prop, is still reachable.

### Guard rails

Without `force`, `AlignTo` refuses targets more than 0.5 m or 45° away. It's a polish tool, not a teleporter. If the character is further away, navigation should get it closer first.

## Turning in place: the same trick for yaw

`FaceToward(direction)` bends the playing clip's own **turning**: at most `Max Warp` of this frame's clip turn, by the share of the error left at the look-ahead's end. If the clip doesn't turn, nothing turns. The body only rotates as the animation steps round.

## Braking: arriving with little left to fix

All of this works best when the leftover is small. The navigation side helps by braking at exactly the spring's stopping distance (post 10):

```text
brake distance = speed · halfLife / ln 2
```

so the search picks a stop that already ends close to the target.

## When it still slides: you're missing data

If a precise arrival still slides, the usual cause isn't the code. **The database lacks the motion**: a short step sideways, a turn-in-place of 45°, a stop from a slow walk. No warp can turn "nothing recorded" into a clean step.

I built a **Motion Coverage** window to answer "what should we record?". It shows what the baked data can do between standing poses (steps by direction and distance, turns in place, stops from walking), with red cells where there's nothing. A **Query Probe** tab runs the real search on arrival-like requests and shows how far each one lands from where it was asked to go.

![Motion Coverage window](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/11-coverage-window.png align="center")

> 🖼️ **SCREENSHOT TODO:** a database with a visible gap (e.g. no short backward steps) so the red cells tell the story.

⚠️ PERSONALIZE: one sentence on what the window told you to record.

## Takeaways

- Hide corrections inside motion that's already happening, capped at a fraction of it.
- Switch to a spring only for the leftover, starting at the warp's velocity.
- Brake at the right distance so the leftover is small.
- If it still slides, record the missing step. Build a tool that tells you which step.

---

## References

- Unreal Engine, *Motion Warping* plugin and the Animation Warping (Stride / Orientation Warping) nodes: the same family of ideas.
- Michal Mach and Maksym Zhuravlov, *Motion Matching in The Last of Us Part II*, GDC 2021: precise stops and data coverage. *(Verify.)*
