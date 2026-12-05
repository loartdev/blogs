---
title: "Why Does Everyone Walk in Sync? Variety, Repeat Penalties and Tags"
date: ""
excerpt: "Why crowds of motion-matched characters walk in lockstep, and how candidates, repeat penalties and tags make them stop."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "AI", "Crowds"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/07-banner.png"
---

*Part 7 of the Motion Matching series · intermediate · ~10 min read*

> **Draft notes**
> - Hook: the crowd video. Everything else explains it.
> - The crowd heatmap and variety band are illustrative. Log `(time, clip, frame)` per NPC for 30 s to make the heatmap real.
> - The repeat-penalty curve is computed from the formula.

---

The first time I put twelve NPCs on the same route, they marched. Same walk start, same arm swing, same turn, in lockstep, like a music video. Each one was doing exactly what motion matching asks: find the best frame. The trouble was that they all got the same answer.

![Twelve NPCs before and after](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/07-crowd-video.png align="center")

> 🎬 **MEDIA TODO:** split screen, 12 NPCs on one loop. Left: Variety 0 and Repeat Penalty 0. Right: defaults.

## Why it happens

The search is **deterministic and memoryless**. Same question, same answer:

- Every walk starts on the same frame, because one start is *slightly* cheaper than the others.
- Characters given the same input move in sync.
- A single character on a long straight path loops one segment of one clip forever.

![Clip choices of 12 NPCs over 30 s](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/07-crowd-sync.png align="center")

> 📊 **DATA TODO:** replace with a real log, one row per NPC, colour per clip.

Two mechanisms fix this. The subtle part is that neither is allowed to make the character *switch more often*.

## 1. Repeat penalty: a short memory

Each character remembers the segment playing now plus the last 8 it played (start frame, end frame, when it stopped). Frames inside them cost extra, fading with age:

```text
penalty(segment) = RepeatPenalty · saturate(1 − age / RepeatMemory)     (default 1, fading over 8 s)
```

![The repeat penalty fades](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/07-repeat-penalty.png align="center")

Two details make it behave:

- **The segment playing now is penalized only *behind* the current frame** (by the search separation, 0.33 s). Carrying on stays free; jumping back to the start of the same walk does not.
- **The penalty never applies to the baseline**, the cost of carrying on (post 5). A penalty alone can't cause a switch. It only changes where a switch goes.

## 2. Variety: a random pick among near-ties

When the search *is* going to jump, it doesn't always take the single best candidate. It picks at random among the kept candidates within `Variety` (default 0.5) of the best.

![Variety picks among near-ties](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/07-variety-band.png align="center")

The rule I care most about:

> **Variety decides only where a jump goes, never whether one happens.**

If nothing beats carrying on, there's no roll of the dice. A "carry on" is never randomized into a jump, because that would raise the switch rate and bring back the jitter post 5 worked so hard to remove.

### Per-character randomness, done carefully

Each character has its own random stream, seeded per character. Small consecutive seeds produce correlated first draws: seeded naively, characters 0, 1, 2 and 3 all picked the first candidate. ⚠️ VERIFY that this is how you found it. The seed is now **hashed** before use. It's a tiny detail with a visible result.

### Tuning against real numbers

Both knobs are in cost units, and cost units mean nothing without a scale. The navigation inspector shows `LastSearchCost` live. I tune Variety and Repeat Penalty as fractions of a typical cost on that database, not by guessing.

## Tags: steering the search

Variety spreads choices out. Tags *steer* them. Tags are named ranges painted on clips and baked into bits on every frame (post 4). The runtime uses them in four different ways:

![Four tag mechanisms](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/07-tag-mechanisms.png align="center")

| Use | Mechanism | Example |
|---|---|---|
| **Strict filter** | Only frames with one of these tags are searched | an injured walk set |
| **Preference** | Frames without the tag cost more, never forbidden | navigation favouring Idle, Walk or Run |
| **Gated** | Never searched or played into unless explicitly opened | sneaking, falls, deaths, fidgets |
| **Ranges** | Code looks up a range and plays it directly | recorded falls, get-ups, idle fidgets |

### Why locomotion uses preference, not a filter

The obvious design is "while walking, only search Walk frames". It fails, because **starts, stops and turns are usually untagged** in mocap. They're the transitions between the bits a human would label. A strict Idle filter while stopping leaves nothing to stop *with*: the search has no frames that get from walking to standing.

So the navigation layer sets a **preference**: frames without the favoured tag cost `PreferCost` more. Untagged transitions are still available when they're clearly the best option.

### The preference charges the baseline too

This is deliberate, and it's the opposite of the repeat penalty. If the current motion *lacks* the favoured tag, carrying on pays the preference cost as well. That actively pulls the search over to tagged motion. Without it, a character standing on a long untagged transition clip never leaves it, because carrying on is always free.

### Gated tags are for things that must never happen by accident

A fall animation is a great match for "moving fast and suddenly stopping", and you never want the search to pick it on its own. Gated tags are blocked from the search *and* from being played into, unless code opens them with `SetTags`. Falls, deaths and idle fidgets are all gated. Gating is read at runtime, so toggling it doesn't need a re-bake.

## Takeaways

- Deterministic search gives deterministic crowds.
- Add a fading repeat penalty that never touches the baseline.
- Randomize **where** a jump goes, never **whether**. Hash your seeds.
- Prefer tags for locomotion, filter only for special sets, and gate anything dangerous.

---

## References

- Simon Clavet, GDC 2016, on tags and gameplay constraints in *For Honor*.
- Unreal Engine, *Pose Search* databases and Chooser tables: a different way of scoping the search, worth comparing.
- Kristjan Zadziuk, GDC 2016 motion matching talk, on data coverage and repetition. *(Verify.)*
