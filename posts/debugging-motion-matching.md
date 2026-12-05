---
title: "Debugging Motion Matching: Gizmos, Profilers and Stress Tests"
date: ""
excerpt: "The gizmos, editor windows, profiler modules and stress tests that made a motion matching system debuggable, and the habit behind them."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Tools", "Debugging"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/16-banner.png"
---

*Part 16 of the Motion Matching series · practical · ~9 min read*

> **Draft notes**
> - A palate cleanser to close the series: mostly screenshots and a workflow.
> - The stress curve is extrapolated from two measured points. Run the Crowd Stress Test and plot the CSV instead.

---

Fifteen posts in, a confession: most of the hard problems in this series weren't solved by clever maths. They were solved by **seeing** what the system was doing. Motion matching makes thousands of decisions a minute, each invisible. Without tools you're guessing.

This post is a tour of the tools I built, and the debugging habit they support.

## The Motion Test level

One menu item opens a test scene with the selected character and enters Play mode:

| Key | Action |
|---|---|
| WASD, Shift | move relative to the camera, run |
| Click the body | hit it there (ragdoll) |
| F / G / R / T | fall and stay down / fall and get up / get up / reset |
| **P / N** | **pause / step one frame** |
| **B** | **inertialization off (cuts)** |
| Z / Q / E | look / left hand / right hand at the collider under the mouse |
| F9 | record a supersampled MP4 at a fixed frame rate |

Two keys do most of the work. **P/N** freezes and steps the frame where something went wrong. **B** turns inertialization off so you see every switch as a cut, which instantly tells you whether a problem is in the *choice* or in the *blend*. And F9 made almost every video in this series.

A panel shows the playing clip and time, the search cost, speed, each foot's state, the pelvis offset and the last get-up.

## Gizmos

![Every gizmo at once](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/16-gizmos-annotated.png align="center")

> 🖼️ **SCREENSHOT TODO:** a paused frame mid-turn, one foot locked, a look target set, all gizmos on, with callouts.

![Reading the gizmos](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/16-gizmo-legend.png align="center")

The two I look at first:

- **Cyan vs red path.** Cyan is what the input asks for; red is where the playing clip would go. When they diverge and nothing switches, the search either has nothing better or is weighted wrong.
- **Foot state.** Red in the air, yellow on its contact flag, green locked. A foot sliding while green means the lock is wrong; a foot sliding while yellow means it never locked.

## Editor windows

- **Motion Database:** preview clips exactly as the bake samples them, paint tags and Exclude ranges, and see the baked contact and "searchable" lanes (post 4).
- **Motion Coverage:** what the data can do between standing poses, red cells where there's nothing, plus a Query Probe that runs the real search (post 11).
- **Joint Limits:** edit limits on a preview, pose joints, run the IK interactively, test the ragdoll (post 15).

## Profiler modules

Unity's Profiler gets two custom modules, **AniMa** and **NaVi**, which only cost anything while the profiler records:

- average time per part (frame, pose, search, search job, IK, Full Body IK, rays, twist, ragdoll);
- counts (characters, searches, **jumps**, locked feet, FBIK passes);
- memory (databases vs per-character buffers);
- a table of the slowest characters; click a row to select that character.

![Profiler modules](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/16-profiler-modules.png align="center")

The **jumps** counter is underrated. A tuning change that "feels smoother" but doubles the jump count is usually hiding a problem rather than fixing it.

## Stress tests

The **Crowd Stress Test** spawns characters walking lanes between waypoints in waves, with toggles per system (IK, avoidance, twist, ragdoll, idle, audio, renderers). It warms up, escalates the count, streams results to CSV, and reports the most characters that fit in a frame budget.

![How many characters fit?](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/16-stress-curve.png align="center")

> 📊 **DATA TODO:** replace this extrapolation with the real CSV. Characters vs main-thread ms, one line per toggle set.

![Stress test timelapse](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/16-stress-test-video.png align="center")

## Tests

Edit-mode tests cover the parts where "looks fine" isn't good enough:

- the search **against brute force**, including variety, penalty and preference;
- the baker: median filter, contacts, the horizon rule, Exclude pieces;
- inertialization, limb IK, joint constraints and swing-twist clamps, Full Body IK reach and point, ground and ramps, idle, pose matching.

Testing the search against a brute-force version is the one I'd recommend to anyone. Every optimization (early-out, separation, bounds) becomes a refactor with a safety net.

## The habit: fix causes, not symptoms

![Fix causes, not symptoms](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/16-debug-workflow.png align="center")

1. **Reproduce** in the test level, gizmos on, paused and stepped.
2. **Get numbers:** foot states, search cost, sole gap, IK error. A failing test is evidence too; find its mechanism before deciding whether the test or the code is wrong.
3. **Find the mechanism.** My troubleshooting page lists symptoms with the mechanism behind each, not with fixes.
4. **Check the design rules.** Many fixes have been tried before and rejected for a reason (post 9).
5. **Fix the cause.** Never add a blend to hide a snap.

## Series wrap-up

That's the system: a feature vector, a baked database, a search with a baseline, inertialization, variety and tags, idle rest, a one-way data flow, a navigation contract, precise arrival, foot locking with a search-side guard, pose matching for get-ups, one way back from Timeline, a Full Body IK, and the tools that made it debuggable.

If you build your own, the advice I'd give is the two rules at the centre of everything in this series: **jump only when something beats carrying on**, and **never let the output of a frame change the input of the next search.**

---

## References

- Unity Manual: Profiler module editor / custom profiler modules, `ProfilerMarker`, `ProfilerCounter`.
- Unity Test Framework (edit-mode tests).
