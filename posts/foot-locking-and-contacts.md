---
title: "Feet That Stay Put: Contacts, Foot Lock and the Held-Foot Guard"
date: ""
excerpt: "Baked foot contacts, foot locking with two-bone IK, and the held-foot guard that keeps the search from picking frames the feet can't follow."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "IK"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/12-banner.png"
---

*Part 12 of the Motion Matching series · advanced · ~12 min read*

> **Draft notes**
> - Where the search and the IK meet. The held-foot guard is the novel bit; the foot lock is a well-known technique with fixes.
> - The contact chart runs the real filtering algorithm on **synthetic** toe data. Replace the input with a real toe trace from a bake.

---

Foot sliding is the first thing anyone notices in procedural animation, and the hardest to get rid of completely. In my system three things work together to keep planted feet planted:

1. **Baked contacts:** the database knows, per frame, which feet are on the ground.
2. **The foot lock:** the IK pins a planted foot to the world while the animation thinks it's down.
3. **The held-foot guard:** the *search* refuses to jump to frames that would tear a locked foot away.

The third is the interesting one, because it's where the search and the IK have to cooperate without feeding back into each other (post 9).

![Foot states during a walk](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/12-foot-state-gif.png align="center")

> 🎬 **MEDIA TODO (GIF):** foot-state gizmo during a walk: red = in the air, yellow = contact flag, green = locked, with a line from the anchor to the animated toe.

## 1. Baking contacts the lock can trust

At bake time (post 4), a foot is in contact when its toe is **slow** (below 0.15 m/s) **and** its toe or heel is within **1.5 cm** of the clip's levelled floor. You need both. A foot paused in the air at the top of a step is slow but not planted. A heel strike is planted even though the toe is still moving.

Raw, that signal is noisy, so it goes through two passes:

![Three passes to a contact](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/12-contact-filtering.png align="center")

1. **Median filter over 13 frames** (radius 6). It removes single-frame flickers, where one noisy frame of speed would otherwise unlock and relock a foot.
2. **Plant tolerance.** A contact holds only while the toe stays within **3 cm** of where it planted. A toe that drifts further drops the flag and plants again once it settles for 6 frames.

The second pass matters more than it looks. Actors shuffle. A slow shuffle is "slow and low" the whole time, so without plant tolerance it reads as one long contact, and the runtime lock would hold the foot while the animation slid it. With plant tolerance it reads as *lift, move, plant*. **The baked contact must never include sliding**, because the lock will hold whatever the contact says.

These contacts also drive footstep audio: a sound plays when a foot's baked contact turns on. Steps match the animation, not the IK.

## 2. The foot lock

The runtime lock started from the one in José Luis Pontón's package, with fixes from testing. The foot's **contact point** isn't the toe directly. It's inertialized toward a target (the same offset decay as the pose, 0.1 s half-life):

```text
unlocked:  target = toe (moving with it)
locked:    target = anchor (fixed in the world)
```

**Lock** when all of these hold:

- the baked contact flag is on;
- the contact point moves slower than the contact threshold;
- it has settled (offset under 1 cm);
- at least 0.1 s has passed since the last search jump (a foot still mid-blend isn't trusted).

**Unlock** when any of these hold:

- the contact flag goes off;
- the animated toe drifts more than 0.2 m from the anchor;
- the leg **missed** its anchor last frame (couldn't reach it);
- the lock is turned off by settings or code.

Both transitions start an inertialization, so the foot glides into and out of the lock instead of snapping.

### Details that took a while

- **Held yaw.** A locked foot keeps its heading while the animation turns it by less than 15° (that's blend and mocap noise). Past that it follows, never more than 15° behind. A lag that grew with the turn's speed threw the knee far sideways, hence the cap.
- **Missed.** `missed = locked and distance(ankle, goal) > 3% of the leg`. A leg that can't reach its anchor lets go next frame. The margin is well above the 1 cm a release must settle within before it can lock again, so it can't flicker.
- **Knee hold.** While standing with a foot locked, the knee keeps its direction within 10°, so an idle change can't swing the leg about its planted foot.

![Ground and legs](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/12-ground.png align="center")

## 3. The held-foot guard

Here's the problem the lock alone can't solve. The search (post 5) jumps to a new frame. If that frame has a foot **on the ground**, the jump puts the foot on the ground **somewhere**, immediately. If that somewhere is far from where the foot really is:

- a **locked** foot is stranded. The lock holds it, the animation wants it elsewhere, and the leg stretches or the body crouches to compensate;
- a **lifted** foot is planted far away and slides there during the blend.

The first time I saw it, a straight rear leg turned the gap into a sudden **crouch**. The search had made a perfectly reasonable choice by its own features; the IK just couldn't live with it.

![The held-foot guard](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/12-held-foot-guard.png align="center")

The fix lives in the search, not the IK:

- Before scheduling, the animator tells the job **where each foot really is**, as normalized root-space x and z.
- The job **skips any frame whose contact foot is further than 6 cm** (`Max Locked Foot Jump`) from it.
- Frames with that foot **in the air** are fine: the animation will land it somewhere natural.
- **Forced searches skip the guard**, because they *must* go somewhere (a clip ended, a sequence finished).

> 🎬 **MEDIA TODO:** guard off (0 cm) vs on (6 cm), a stop-and-turn input that triggers jumps while a foot is locked.

![Guard off vs on](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/12-guard-off-on.png align="center")

### Isn't that a feedback loop?

Post 9's rule is "nothing the IK does reaches the next search". This looks like it breaks the rule, but there's a difference. The guard doesn't change the **cost** or the **query**; it only **excludes** frames. The search still ranks frames by the baked animation. It just isn't allowed to pick ones the body physically can't get to. A feedback loop changes what the search *wants*; the guard only removes options it *can't have*. The first kind spirals, the second doesn't.

## Takeaways

- Bake contacts as "slow and low", then median-filter and enforce plant tolerance, so a contact never includes a slide.
- Lock with inertialized contact points, and unlock on drift or a missed reach.
- Cap held yaw. Let legs that can't reach let go.
- Put the "don't strand a foot" rule **in the search**, as an exclusion, not as a cost.

---

## References

- José Luis Pontón, MotionMatching for Unity, https://github.com/JLPM22/MotionMatching: `UpdateFootLock`.
- Daniel Holden, Motion-Matching demo, https://github.com/orangeduck/Motion-Matching: contact-based foot locking with inertialization.
- Daniel Holden, *Simple Two Joint IK*, https://theorangeduck.com/page/simple-two-joint: the leg solve.
