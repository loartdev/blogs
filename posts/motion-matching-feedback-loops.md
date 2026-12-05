---
title: "Feedback Loops: What My First Motion Matching System Taught Me"
date: ""
excerpt: "The post-mortem of my first motion matching system: how output feeding back into the next search created loops, and the one-way data flow that fixed it."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Architecture", "Post-mortem"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/09-banner.png"
---

*Part 9 of the Motion Matching series · design / post-mortem · ~12 min read*

> **Draft notes**
> - Flagship post. Less maths, more judgment. Each section = one bug + the rule that closed it.
> - If any old v1 captures exist, a 30–45 s bug reel would be gold. Otherwise the diagrams carry it.
> - Tone: honest, not self-flagellating. These are common traps.

---

My first motion matching system worked. Characters walked, turned and stopped. Then, over a few months, it grew through rounds of patches into a system where fixing one thing broke another. I eventually rebuilt it from scratch. The rebuild kept the old system's *lessons* as structure rather than as patches.

This post is those lessons. Each one is a rule in the current system, and each rule exists because the first version hit the bug it prevents, sometimes more than once.

![v1 bug reel](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/09-v1-bugs-reel.png align="center")

## Lesson 1: don't let the output feed the input

**v1:** to build the search query, v1 **measured the pose on screen**: where the feet actually were, how fast they actually moved. That sounds like the most correct thing you could do.

But the pose on screen isn't the animation. It's the animation **plus the IK**: a foot locked to the ground, a pelvis dropped on a slope, a hand reaching for a cup. So:

1. The IK locks a foot slightly away from where the clip had it.
2. The next search sees that foot position and picks frames that suit it.
3. Those frames make the IK work differently, which changes the measured pose again…

![The v1 loop vs the v2 one-way flow](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/09-loop-v1-v2.png align="center")

The symptoms were maddening: corrupted matches, velocity mismatches between baked and live data, characters that slowly "settled" into weird poses.

**v2 rule: the query's pose comes from the baked current frame.** The present half of the query is *copied* from the database features of the frame being played. That's exactly what the animation is doing, in exactly the units the database uses. Nothing the IK does reaches the next search. **Data flows one way.**

![One frame, in order](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/09-frame.png align="center")

Bonus: the cost of carrying on becomes exact (post 5), which is what makes the baseline rule possible.

There's exactly one exception: taking the body back from a Timeline or a ragdoll, where no baked frame is playing. There, and only there, the pose is measured live (post 14).

## Lesson 2: history features cause deadlocks

**v1** compared the **past** trajectory as well as the future, which is a common recommendation. It produced two separate deadlocks:

![Two ways history features fail](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/09-history-deadlock.png align="center")

- **Near clip starts, the history was missing**, so it cost nothing. Frames near the start of clips won searches they shouldn't have, and the character kept jumping to clip starts.
- **Right after a switch, the history cost exploded.** The character's past belonged to the *old* clip, so every candidate looked terrible for a moment, and the search got stuck or made bad choices until the history caught up. ⚠️ VERIFY: check that this matches what you saw.

**v2 rule: no history term.** Instead, a frame is only searchable if its whole one-second **future** fits inside its clip, or the clip loops (post 4). The present half (feet positions *and velocities*) already carries the short-term continuity history was meant to provide.

## Lesson 3: one owner for the root

**v1** tried to keep the character's root (driven by root motion) and the NavMeshAgent's position (driven by pathfinding) in agreement, by blending one toward the other. Twice. Both attempts produced a tug of war: feet sliding when the agent pulled, the agent cutting corners when the root pulled.

**v2 rule: root motion is authoritative.** The character goes where the clip takes it. The navigation layer only **constrains** the result onto the NavMesh and writes the agent's position back. *The agent follows the character, never the other way round.* Post 10 is about how the navigation side makes that work.

## Lesson 4: don't spring a rotating vector

**v1** smoothed the **velocity vector** of the predicted trajectory with a spring. On straight lines, perfect. On a staircase that turns, the spring smoothed the *direction* as well as the speed, so the prediction cut inside the turn, into the wall. The search found nothing that went there, and the character froze on the stairs. ⚠️ VERIFY: the docs only say "springing a rotating velocity vector caused the stair-climbing deadlock"; the cut-inside-the-turn mechanism is my reconstruction.

**v2 rule: positions re-anchored, only speed springed.** The predicted trajectory starts at the character every time it's asked. Only the scalar *speed* is smoothed. The heading follows the path immediately.

## Lesson 5: start every blend from what's on screen

**v1** sometimes measured a new inertialization offset from the *target* of a transition still in progress, not from what was displayed. Overlapping transitions double-counted their offsets, and every so often a skeleton launched across the room.

**v2 rule: inertialization always starts from what is displayed** (post 6). There's one source of truth: the stored displayed pose and velocity.

## Lesson 6: make the order explicit

**v1** had components relying on Unity's `LateUpdate` ordering between them, which is effectively undefined. Bugs appeared and disappeared depending on which component was added first. ⚠️ VERIFY: the docs state the v2 rule, not the v1 story; replace with what actually happened.

**v2 rule:** everything AniMa does in a frame happens inside **one** `LateUpdate`, in a fixed, documented order: complete the search, advance, constrain, ground, pose, write bones, IK, schedule the next search. The only exceptions (the ragdoll and the twist-bone pass) run after it with an explicit execution order.

## Lesson 7: keep the public API boring

Other developers on the project drive characters with `NavMeshAgent`: `SetDestination`, `speed`, `isStopped`, `Warp`. v1 slowly replaced pieces of that with its own API. ⚠️ VERIFY: reconstructed, not from the docs. **v2 rule:** the NavMeshAgent *is* the public API. The navigation layer reads it, and never quietly takes it over.

## The meta-lesson: fix the cause, never hide a snap

Almost every v1 patch was a **blend**. A foot snaps? Blend the foot. A leg pops after a jump? Add a smoothing pass on the leg glue. Each blend hid one symptom, and the cause came back somewhere else, now harder to see because it was smoothed.

In v2 that's a rule too: **a snap is fixed where it comes from.** Extra blends that hide one are rejected in review, even when they "work". The troubleshooting docs list each symptom with its *mechanism* for that reason, and the design rules list which fixes have already been tried and rejected.

| Rule | The bug it closes |
|---|---|
| Query pose from the baked frame | IK feedback loop, corrupted matches |
| No history features | clip-start and post-switch deadlocks |
| Root motion authoritative | agent/root tug of war, foot sliding |
| Spring speed, not velocity | stair-climbing deadlock |
| Inertialize from what's displayed | launched skeletons |
| One explicit update order | order-dependent heisenbugs |
| NavMeshAgent is the API | other teams' code breaking silently |
| Fix the cause, never hide a snap | all of the above, coming back |

## Takeaways

If you're building one of these, the single most useful question to ask of every data path is: **can the output of this frame change the input of the next search?** If yes, you've probably built a loop, and it will find you eventually.

---

## References

- Daniel Holden et al., *Learned Motion Matching*, SIGGRAPH 2020: a feature set without history.
- Simon Clavet, GDC 2016: the original framing, including trajectory history.
- Unity Manual, *Coupling Animation and Navigation*: the pattern lesson 3 ends up at.
