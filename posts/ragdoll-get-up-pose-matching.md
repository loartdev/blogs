---
title: "Getting Up From a Ragdoll With Pose Matching"
date: ""
excerpt: "Blending from a ragdoll back into animation: choosing a get-up by pose matching and handing control back without a pop."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Physics", "Ragdoll"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/13-banner.png"
---

*Part 13 of the Motion Matching series · advanced · ~10 min read*

> **Draft notes**
> - Motion matching's sibling technique. Lead with the compilation video.
> - The cost breakdown chart is illustrative; log the three terms for the top candidates of a real get-up search.

---

Motion matching answers "which frame best **continues** what the body is doing?". It assumes something baked is playing and the body looks like it.

A ragdoll breaks both assumptions. Physics has thrown the body on the floor in a pose nobody recorded, nothing is playing, and "where do you want to go next?" has no useful answer. The question becomes simpler and harder at once:

> Which frame in the database **looks most like this body, right now?**

That's **pose matching**. This post is how I use it to get characters up off the floor, starting mid-clip when that fits better than frame 0.

![Fall and get-up compilation](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/13-getup-reel.png align="center")

> 🎬 **MEDIA TODO:** 6–8 falls from different hits, each followed by its matched get-up. Small overlay with the matched range, frame and cost.

## Motion matching vs pose matching

| | Motion matching | Pose matching (get-up) |
|---|---|---|
| Compares | 27 features: feet, hips velocity, future trajectory | 9 key points of the whole body + gravity + stillness |
| Space | root space (yaw only) | the **hips' own** space |
| Pose comes from | the baked current frame | the body as physics left it |
| Candidates | all playable frames | only frames in get-up ranges |
| Runs | every 0.1 s, async | once, synchronously |

## Building a skeleton once

The database stores **local rotations**, not positions. To compare whole-body shapes, every candidate frame has to be rebuilt into positions with forward kinematics, and on **this character's** bones, because a different rig has different lengths. So once per character, the pose matcher prepares:

- for each animated joint, its nearest animated ancestor and the fixed step from that ancestor to it. The step goes through any bones in between that the database doesn't animate, taken at rest;
- the **nine key points**: head, both hands, both elbows, both knees, both feet.

## Comparing every candidate

The candidates are every frame inside ranges tagged `GetUpFaceUp` and `GetUpFaceDown`. Both sets are searched, so the body's actual orientation decides, not a "which side is it on" heuristic. For each frame, a Burst job:

1. runs FK from the hips, **in the hips' own space**, so where the body lies and which way it faces don't matter;
2. reads the nine key points, and the direction of gravity in hips space (on its back, front or side);
3. adds up the cost.

![What the get-up search compares](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/13-keypoints.png align="center")

```text
cost = HipsHeight² · |down(frame) − down(body)|²            orientation to gravity, scaled to metres²
     + Σ over key points k of |p_k(frame) − p_k(body)|²      body shape, metres²
     + 0.05 · Σ_k |p_k(next) − p_k(frame)|² / Δt²            how much the frame moves
```

Three terms, all in metres²:

- **Orientation.** Scaling by hips height² puts "lying on the wrong side" in the same units as the body shape.
- **Shape.** Where the hands, elbows, knees, feet and head are relative to the hips.
- **Stillness.** The body is lying still, so starting from a frame where the actor is already rolling over would jerk. This term prefers **calm** frames. It's only computed for frames still in the running (early-out, like post 5).

![Cost breakdown per candidate](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/13-getup-cost.png align="center")

> 📊 **DATA TODO:** log the three terms for the top 5 candidates of a real get-up.

## What's deliberately left out: rotation about gravity

A body lying with its head north and a frame with its head east are the **same pose, turned**. Including heading in the cost would just mean needing get-ups recorded in every direction. So it's removed and fixed afterwards: `Ragdoll.Facing` turns the root about the vertical so the clip's spine direction (hips toward head, seen from above) points the way the body's does.

## Playing it

![The get-up, end to end](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/13-getup-flow.png align="center")

The ragdoll calls `Resume(frame, halfLife, facing, holdUntil)`:

- the pose on screen becomes the displayed state, and the root is moved onto the ground under the body;
- the root is turned about the hips by `facing`, so the clip lines up with the body;
- playback starts **at the matched frame**, and inertialization (post 6) covers the remaining difference;
- **no search until `holdUntil`**, the end of the matched range: the get-up plays out whatever the input asks;
- when the range ends, the root is placed back under the body (the clip's root may have turned less than the body did) and normal motion matching resumes.

So a get-up often starts **mid-clip**, when the body already lies like a later frame of a recording. That looks far better than always starting at the first frame of a random get-up, which usually means the body visibly snaps into the actor's starting pose first.

## The known limit: no mirroring

A body lying in the **mirror image** of every recorded get-up matches less well. Mirroring the database (or just the get-up ranges) at bake time would double the candidates. It's on the list.

![Mirror failure case](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/13-getup-mirror-fail.png align="center")

## Pose matching elsewhere

The same idea, in smaller doses, shows up twice more in my system:

- **Leaving a Timeline** (post 14): no baked frame is playing, so the motion matching query's present half is **measured live** from recorded feet and hips. It's the only place the live pose ever enters a regular search.
- **Choosing a fidget** (post 8): compare each fidget's first-frame foot positions with the current stance, so a fidget never starts with a foot jump.

## Takeaways

- When nothing is playing, match the **whole body shape**, not motion features.
- Compare in the hips' own space; remove heading and fix it afterwards.
- Add a stillness term so a still body starts from a calm frame.
- Start mid-clip, hold the range, then hand back to motion matching.

---

## References

- Unreal Engine documentation: Physical Animation and ragdoll get-ups (for comparison).
- Daniel Holden, Taku Komura, Jun Saito, *Phase-Functioned Neural Networks for Character Control*, SIGGRAPH 2017: the learned alternative for whole-body control.
- NaturalMotion's Euphoria talks: get-up from arbitrary poses. *(Find a specific talk or drop this one.)*
