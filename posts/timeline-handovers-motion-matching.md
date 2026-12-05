---
title: "One Way Back: Handing the Body to Timeline (and Taking It Back)"
date: ""
excerpt: "Handing a motion-matched body to Timeline and taking it back: one path back, the order that matters, and the buried-feet bug."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Timeline"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/14-banner.png"
---

*Part 14 of the Motion Matching series · intermediate · ~10 min read*

> **Draft notes**
> - Short post with one strong rule ("exactly one path back") and one great bug (buried feet).
> - The buried-feet chart is illustrative (a single step down after the first sequence). If you have numbers from when it happened, use them.

---

Motion matching drives my characters most of the time, but not always. A scripted moment in a Timeline, a ragdoll, an exact landing on a waypoint: each needs AniMa to give up control of the body and later take it back, without a pop.

There are many ways to get this wrong. The rule I ended up with is blunt:

> **There is exactly one path back into motion matching. Don't write a second one.**

![Sequence enter and exit](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/14-sequence-enter-exit.png align="center")

> 🎬 **MEDIA TODO:** an NPC walks up to a sequence waypoint, plays a reparented sequence with a prop, walks off. Second take at 0.5× with inertialization off (B) to show what the blend hides.

## Entering a sequence

`PlaySequence(director, blendHalfLife)`:

1. Complete the pending search and **drop** it.
2. Copy the bones **on screen**, IK and pelvis offset included, into the displayed state. The blend must start from exactly what is visible (post 6's rule).
3. Remember the displayed hips **in world space**.
4. Bind the director's *unbound* Animator tracks to this character (props and other actors keep their own bindings), enable the Animator with root motion on, play, and evaluate at once.

While it plays, the Animator writes the bones each frame. AniMa reads them back as an **external target** and runs the *same* pose job on it, inertializing from the entry pose with the sequence's half-life. One blending path for search switches and sequences alike.

![A sequence, lane by lane](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/14-sequence-lanes.png align="center")

One subtle bit: on the first frame, the hips are re-expressed from the remembered **world** pose. The Timeline may have moved the root (a reparented sequence snaps it to a waypoint), and the blend must start from where the body *is*, not from its old local pose under a moved root.

The IK is off during sequences. The Timeline plays as authored.

## Leaving: TakeOver

When the director finishes, the Animator is unbound and disabled, and `TakeOver(-1)` runs. The ragdoll's `Resume` (post 13) calls the very same function.

![TakeOver steps](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/14-takeover-steps.png align="center")

Step 4 is the one place in the whole system where the **live** pose enters a motion matching search. No baked frame is playing, so the query's present half is built from the feet and hips positions recorded during the sequence, with their velocities. The search runs synchronously with no current frame to beat, so it must pick something.

Order matters. An earlier version ran the live search *before* moving the root under the displayed hips. The query then described a body standing well away from its own root, and the best match was… a lying or falling frame. Now the root is placed first (step 3) and the search second (step 4).

## The buried-feet bug

This is my favourite bug in the whole project, because the symptom pointed somewhere completely wrong.

**Symptom:** after a character played a sequence, its feet were buried in the floor (⚠️ VERIFY: how deep?). Only on some characters. Only after a sequence. Re-entering motion matching didn't fix it.

![The buried-feet bug](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/14-buried-feet.png align="center")

The obvious suspects were grounding, the IK and the sole height. All innocent. ⚠️ VERIFY: reconstructed, replace with what you actually checked first.

**Cause:** a humanoid Animator writes bone **positions** from its Avatar's skeleton, not just rotations. Motion matching writes positions only on the hips. So after a sequence, every leg bone kept the *Animator's* idea of its local position, which for a character whose proportions differed from its Avatar meant slightly shorter legs. Nothing in motion matching ever wrote them back.

**Fix:** step 2 of TakeOver restores every animated bone's **local position** to what it was at `Awake`, and resets the bones motion matching doesn't drive to their rest pose.

The general lesson I wrote in the docs:

> When a symptom depends on the character and appears only after a sequence, suspect **state another system wrote** that motion matching never rewrites.

## Other ways in and out

- **Suspend / Resume** (ragdoll): another system drives the bones. The root never moves (physics bodies hang off it). With `keepAnimating`, the clip keeps playing without being written, so the ragdoll can blend out of it.
- **PlayRange** (recorded falls, get-ups, fidgets): jump to a frame and **hold**, with no search until the range ends; then put the root back under the body and force a search.
- **Teleport**: move the root, reset the leg IK, force a search.

Every one of them ends in either TakeOver or a forced search. None invents its own way back.

![Waypoint preview ghosts](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/14-waypoint-ghosts.png align="center")

## Takeaways

- Start every handover blend from what's on screen, and remember the hips in world space.
- Reuse the same inertialization path for external poses.
- Have **one** way back, with an explicit, documented order.
- Anything that enables the Animator must restore what the Animator writes.

---

## References

- Unity Manual: Timeline, `PlayableDirector`, binding tracks at runtime; Humanoid avatars and what they write.
- David Bollo, *Inertialization*, GDC 2018: blending from arbitrary sources.
