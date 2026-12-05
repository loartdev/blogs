---
title: "27 Numbers: Designing a Motion Matching Feature Vector"
date: ""
excerpt: "The 27 numbers that describe a moment of motion: trajectory, feet and hips, root space, and why normalization decides what the search cares about."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Math"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/02-banner.png"
---

*Part 2 of the Motion Matching series · intermediate · ~12 min read*

> **Draft notes**
> - Audience: readers of part 1 who want the actual numbers.
> - Key takeaways: root space, future vs present, **normalize per group, not per dimension**, weights per group.
> - Measure before publishing: the real per-group std values from a bake, to replace the illustrative share chart.

---

In part 1 I said every frame in the database gets "a short description of a few numbers". This post is about those numbers: which ones I chose, which space they live in, and the one normalization detail that quietly decides whether your distances mean anything.

## The layout

Every baked frame has **27 floats**:

![The 27-number feature vector](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/02-feature-vector.png align="center")

```text
index  0..5    trajectory positions   x,z at +0.33 s, +0.67 s, +1.0 s
index  6..11   trajectory directions  x,z at the same horizons
index 12..14   left foot position     root space
index 15..17   right foot position
index 18..20   left foot velocity
index 21..23   right foot velocity
index 24..26   hips velocity
```

| Dimensions | Feature | Half | Answers |
|---|---|---|---|
| 0–5 | Trajectory positions | **Future** | Where will the root be if this frame plays on? |
| 6–11 | Trajectory directions | **Future** | Which way will it face? |
| 12–17 | Foot positions | **Present** | Where are the feet relative to the root? |
| 18–23 | Foot velocities | **Present** | Which phase of the step are we in? |
| 24–26 | Hips velocity | **Present** | How is the body moving? |

If that looks familiar, it should: it's essentially the layout from Daniel Holden's *Learned Motion Matching* paper and his open-source demo. I didn't try to be clever here. These features are well tested, and the interesting decisions are in how they're scaled and weighted.

### Why these and not more?

Every dimension you add costs search time on every frame, and every dimension you add is one more thing the search tries to match *instead of* something else. The present half is deliberately minimal:

- **Foot positions** catch "which foot is forward".
- **Foot velocities** catch "which foot is about to lift", i.e. the step phase. Without them, a frame with the left foot planted and one with it about to swing look identical.
- **Hips velocity** catches the body's overall momentum, including vertical bob and lateral sway.

What's *not* there matters as much:

- **No history.** My first version also compared the *past* trajectory. It produced two separate deadlocks. Post 9 tells that story.
- **No hands, no head.** Upper-body detail comes from the clip itself and from IK on top (post 15). If you need it, it's the first thing I'd add, behind its own weight.

## Root space, yaw only

All features are in **root space**: relative to the character's position on the ground and its facing. Only yaw is removed, because characters don't pitch or roll their root:

```text
toLocal = RotateY(−yaw)
local   = toLocal · (worldPoint − rootPosition)
```

That's what makes a "walk forward" frame match whether the character faces north or west. The trajectory direction is stored as `(sin yaw, cos yaw)` rather than an angle, so there's no wrap-around at ±180°.

### Retargeting falls out of it

My database is baked on one reference character, but it drives characters of different heights. Rotations transfer naturally because each rig keeps its own bone lengths. Distances don't. So the query is divided by a `RootScale` derived from hips height:

```text
PoseScale = character HipsHeight / reference HipsHeight
RootScale = PoseScale · transform.lossyScale.y
```

A short character asked for 1.4 m/s searches for a *relatively* faster clip in reference units, which is then scaled back down. Side effect: tall characters walk slightly faster than short ones at the same clip. I accept that.

## The problem: metres vs metres per second vs unit vectors

The search adds up squared differences over 27 numbers. But those numbers have different units and very different ranges:

- Trajectory positions one second out span **metres**.
- Foot positions vary by **centimetres**.
- Velocities are in **m/s**, and directions are unit vectors.

Add them up raw and the biggest-ranging kind wins. The search would effectively match trajectory positions and ignore the feet entirely.

![Share of the cost per group, raw vs normalized](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/02-normalization-share.png align="center")

> 📊 **DATA TODO:** replace the illustrative percentages with the real per-group variance share from one of my bakes (std² × dims per group, divided by the total).

So the baker **normalizes** every dimension, subtracting the mean and dividing by a standard deviation:

```text
normalized = (value − mean[d]) / std[d]
```

The runtime builds the query in the same normalized units, so the comparison is fair.

## The detail that matters: per group, not per dimension

The textbook version divides each dimension by **its own** standard deviation. Don't.

Consider a foot position. Side-to-side (x), a foot barely moves, maybe ±6 cm. Front-to-back (z) it swings ±25 cm. Normalize each axis by its own std and you've stretched x by about 4× relative to z. A 3 cm sideways difference now costs as much as a 12 cm forward one. Your "distance" is no longer a distance.

![Per-dimension vs per-group normalization](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/02-group-normalization.png align="center")

So the standard deviation is **shared within a group**: the average of the group's individual standard deviations. The groups are the six trajectory positions, the six directions, each foot's position, each foot's velocity, and the hips velocity. Within a group the geometry is intact: a centimetre is a centimetre in every axis.

```text
std[d] = mean of std over all dims in d's group
```

It's a one-line change in the baker, and it's the difference between "the search mostly works" and "the search matches what a human would call similar".

## Weights: the tuning knobs

After normalization every group starts on equal footing. Then **weights** decide what matters. My database has one weight per group, read live with no re-bake:

| Weight | Default | Turn it up for… |
|---|---|---|
| Trajectory position | 1 | tighter path following |
| Trajectory direction | 1 | facing matters more (strafing, turning on the spot) |
| Foot position | 1 | fewer foot pops on jumps |
| Foot velocity | 1 | better step-phase continuity |
| Hips velocity | 1 | smoother momentum changes |

Each character also has a **Responsiveness** multiplier on the trajectory weights. Same database, but one NPC can be snappy and another lazy.

The cost of a frame then looks like this:

```text
cost(i) = Σ over d of  w[group(d)] · (F[i,d] − Q[d])²
```

Here's what the trajectory weight does in practice. Take three candidates during a left-turn request: carrying on straight, a smooth turn on the same foot, and a sharp pivot. As the trajectory weight rises, the winner changes:

![Cost vs trajectory weight for three candidates](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/02-weight-crossover.png align="center")

- Low weight: carrying on wins. The character drifts wide and turns late.
- Middle: the smooth turn wins. This is where you want to live.
- High: the pivot wins. It's very responsive, but the feet now have to cover a big pose gap.

> 🎬 **MEDIA TODO:** three characters with Responsiveness 0.5 / 1 / 2 on the same zig-zag route.

![Responsiveness comparison](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/02-responsiveness-compare.png align="center")

![Weights inspector](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/02-weights-inspector.png align="center")

## The query is built the same way, with one twist

At runtime the character fills in the same 27 numbers for "what I want now":

- **Future half:** from the navigation layer's predicted trajectory at the three horizons, converted to root space, divided by `RootScale`, normalized.
- **Present half:** *copied from the baked features of the frame being played*, not measured from the bones on screen.

That second point sounds like a shortcut. It isn't. It's one of the most important design decisions in the system, and it has a whole post to itself (post 9). Short version: what's on screen includes IK adjustments, and feeding those back into the search creates a feedback loop.

## Takeaways

1. Use a small, proven feature set: future trajectory plus present feet and hips.
2. Put everything in root space with yaw removed. Store directions as vectors.
3. Normalize, and **share the standard deviation within each group**.
4. Expose weights per group, plus a per-character multiplier.

Next: the maths tool that shows up in almost every remaining post, the critically damped spring.

---

## References

- Daniel Holden, Oussama Kanoun, Maksym Perepichka, Tiberiu Popa, *Learned Motion Matching*, SIGGRAPH 2020. The feature layout and normalization discussion.
- Daniel Holden, Motion-Matching demo (C++): https://github.com/orangeduck/Motion-Matching. See how it builds and normalizes features.
- José Luis Pontón, MotionMatching for Unity: https://github.com/JLPM22/MotionMatching, and his master's thesis.
- Simon Clavet, GDC 2016, on trajectory features in *For Honor*.
