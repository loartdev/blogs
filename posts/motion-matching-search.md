---
title: "Searching Thousands of Frames in 380 µs: Cost, Baseline and a Burst Linear Scan"
date: ""
excerpt: "Searching thousands of frames every few frames: the cost function, the baseline rule, and a Burst linear scan with early-out in 380 microseconds."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Performance", "Burst"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/05-banner.png"
---

*Part 5 of the Motion Matching series · advanced · ~14 min read*

> **Draft notes**
> - The core algorithm. Pseudocode-heavy; make sure the code blocks render well on the blog platform.
> - Three charts are illustrative and should be replaced with logged data: baseline timeline, early-out histogram, candidates. All three need small debug counters in `MotionSearchJob`.
> - The cost numbers are measured (editor, December 2026). Re-measure in a player build before publishing.

---

Parts 2 and 4 built the database: 27 normalized numbers per frame. This post is about the runtime question: given a query, which frame should play next? The answer involves one cost function, one rule that makes the whole thing stable, and a deliberately boring algorithm.

## The cost

For every frame `i`:

```text
cost(i) =  Penalty(i)                       repeat penalty: played recently?
         + Preference(i)                    tag preference: lacks the favoured tag?
         + Σ over d of  w[d] · (F[i,d] − Q[d])²
```

`F` is the baked features, `Q` the query, `w` the weights. Lower is better. The two extra terms keep crowds from looking cloned and steer the search toward tagged motion. They're post 7's topic; for now, just think of the weighted squared distance.

## The baseline: continuing is the default

Here's the most important idea in this post. Before scanning anything, the search measures the **current frame**, the one already playing:

```text
baseline = Preference(current)
         + Σ over trajectory dims d (0..11) of  w[d] · (F[current,d] − Q[d])²
```

Only the trajectory part counts. That isn't an approximation. Recall from post 2 that the query's present half is *copied* from the current frame's baked features, so the current frame's pose cost is exactly zero. The baseline is the true, full cost of **simply carrying on**.

And the rule:

> **A frame must cost less than the baseline to cause a jump.**

![Baseline vs best candidate over time](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/05-baseline-timeline.png align="center")

> 📊 **DATA TODO:** log `baseline` and `bestCost` per search for ~8 s of play including three turns. Replace this illustrative chart.

Without it, motion matching picks "the best frame" every 0.1 s, and the best frame changes by tiny amounts all the time, so the character jitters between near-identical options. With it, the character switches only when another frame is *genuinely* better than what's already playing. Most searches end with "keep going".

Two details:

- The **repeat penalty never applies to the baseline**, because a penalty alone must never cause a switch.
- The **tag preference does apply to it**, on purpose. If the current motion lacks the favoured tag, carrying on pays too, which actively pulls the search over to tagged motion.

## The search algorithm

It's a linear scan. No KD-tree, no BVH, no clustering. One Burst-compiled job:

```text
baseline = cost of carrying on (above)
kept     = up to 4 candidates (frame, cost), at least Separation apart

for each frame i:
    skip if not searchable (not valid, gated and not opened, outside the strict tag mask)
    bound = baseline                           while fewer than 4 kept
          = min(baseline, worst kept cost)     once 4 are kept
    cost  = Penalty(i) + Preference(i)
    for each dimension d:
        cost += w[d] · (F[i,d] − Q[d])²
        if cost ≥ bound: stop early            ← most frames die here
    skip if cost ≥ bound, or the frame would strand a held foot
    keep (i, cost)
```

### Early-out

The inner loop stops as soon as the running cost passes the bound. Because the **trajectory dimensions come first** in the vector, a frame going the wrong way is rejected after a handful of floats. Only plausible candidates pay for all 27.

![Dimensions evaluated before rejection](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/05-early-out.png align="center")

> 📊 **DATA TODO:** add a counter for "dimension index at break" in a debug build and histogram it over a few hundred searches.

### Separation: four *different* options

If you keep the four cheapest frames, you'll usually get four neighbours, frames 211, 212, 213 and 214 of the same clip. That's one option, not four. So candidates are kept at least **0.33 s apart** (10 frames at 30 Hz). Anything closer than that is "the same moment".

![Keeping four separated candidates](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/05-candidates.png align="center")

The held-foot guard ("would strand a held foot") is post 12's topic: frames that would teleport a locked foot are skipped.

### The decision

```text
best = lowest-cost candidate
if nothing beat the baseline:                        → carry on
if best is within Separation of the current frame:   → carry on (that's just "keep playing")
otherwise:
    eligible = candidates within Variety of best's cost
    pick one at random (per-character seed)          → jump
```

The random pick among near-ties is what keeps twelve NPCs from walking in lockstep. Post 7 again.

## Threading: one frame of latency, for free

The query is built at the end of `LateUpdate`, after IK, and the job is scheduled on a worker. It runs while Unity renders and does everything else. At the start of the next `LateUpdate`, the main thread completes it and jumps if needed.

![The search job overlaps the rest of the frame](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/05-threading.png align="center")

That costs one frame of latency, about 11 ms at 90 fps. With a search interval of 100 ms it's invisible.

Some searches can't wait. Handing the body back from a Timeline or a ragdoll needs an answer *now*, so those run synchronously with `.Run()`.

### When searches happen

```text
every Search Interval (0.1 s)
or at once when forced:   clip or piece ended, a held range ended, tags changed, input assigned, teleport
or at once when sharp:    the input reports a sharp change (path turned > 30°, started or stopped)
never while holding:      a recorded fall or a get-up range
paused while idling:      the idle component rests the search on idle frames (post 8)
```

## What it costs

![Measured costs](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/05-costs.png align="center")

- **Search:** about **380 µs** per search on a worker thread, for a database of several thousand frames.
- **Standing frame:** about **48 µs** on the main thread per character (pose, root motion, IK).
- **Twelve characters** (my PC VR target): about **0.7 ms** standing, **1.1 ms** while reaching.

![Profiler module](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/05-profiler.png align="center")

> 🖼️ **SCREENSHOT TODO:** Unity Profiler with the AniMa module and the `AniMa.Search Job` marker on the worker.

### Why no acceleration structure?

My first version had a BVH over the features. I dropped it in the rewrite because:

1. With early-out, the linear scan is already mostly rejecting frames after a few floats.
2. It's trivially correct, and my edit-mode tests compare it against a brute-force version, including variety, penalties and preferences.
3. Extra terms that don't live in feature space (repeat penalty, tag preference, the held-foot guard) make tree pruning harder to get right.

If databases grow a lot, the next step is what Daniel Holden's demo does: **axis-aligned bounding boxes over small groups of consecutive frames** (say 16 and 64). Compute the minimum possible cost of the box, and skip the whole group if even that exceeds the bound. It's a cheap, cache-friendly extension of the same early-out idea.

## Takeaways

- Write the cost so the current frame's cost is exact: copy the present half of the query from it.
- **Jump only when something beats carrying on.** This is the stability rule.
- Order dimensions so early-out rejects quickly, and keep candidates separated.
- Run the search on a worker and use the answer next frame.
- A linear scan is fine longer than you'd think. Measure first.

---

## References

- Simon Clavet, *Motion Matching and The Road to Next-Gen Animation*, GDC 2016: search cost and search frequency.
- Daniel Holden et al., *Learned Motion Matching*, SIGGRAPH 2020: the classic search formulation.
- Daniel Holden, Motion-Matching demo, https://github.com/orangeduck/Motion-Matching: AABB-accelerated search over frame groups.
- Unity: C# Job System, Burst compiler, `JobHandle.ScheduleBatchedJobs`.
