---
title: "Writing a Full Body IK Solver: FABRIK, Swing-Twist Limits and Unreal's Vocabulary"
date: ""
excerpt: "Swing-twist joint limits, two-bone IK and a FABRIK-based Full Body IK solver modelled on Unreal's IK Rig, with a best-pose rule."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "IK", "Math"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/15-banner.png"
---

*Part 15 of the Motion Matching series · advanced · ~16 min read*

> **Draft notes**
> - Long. Consider splitting into a mini-series: (a) swing-twist limits, (b) two-bone IK, (c) the FBIK solver.
> - FABRIK, soft-limit and two-bone figures are computed/drawn from the actual formulas.

---

Motion matching gives you a body that moves like the mocap. The world then asks for things the mocap never did: look at *that* person, point at *that* door, put your hand on *that* cup. That's IK's job, and in my system it runs after the pose is written, on top of it, without ever feeding back into the search (post 9).

This post covers the three layers of my IK, bottom up: joint limits, two-bone limb IK, and a Full Body IK solver modelled on Unreal's design.

![Reach and point in game](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/15-reach-point-video.png align="center")

> 🎬 **MEDIA TODO:** an NPC points at a moving object, then reaches for a cup on a table.

## The rules

- **IK only adds to the mocap.** Every joint limit is widened to include the animated angle. A recorded pose already past a limit is never pulled in; the IK just can't push further.
- **IK never feeds back** into the search.
- **One asset serves many characters.** IK stages keep no per-character state.

## Layer 1: joint limits that mean something

To limit a knee you need angles that mean something anatomically: *how far is it bent*, *how far is the forearm twisted*. Euler angles fail here (order dependence, gimbal lock), so each rotation is split into **swing** and **twist**:

```text
delta  = rotation relative to rest, in the joint's anatomical frame (Y along the bone)
twist  = normalize(0, delta.y, 0, delta.w)        the part about the bone
swing  = delta · twist⁻¹                          the rest: an axis in the X-Z plane
bend   = swing angle-axis .x,  side = .z,  twist = 2·atan2(twist.y, twist.w)
```

Every limit is three numbers: bend, side and twist ranges. Swing is clamped to an **elliptic cone** per quarter; the nearest point on an ellipse uses Eberly's method in the trigonometry-free iterative form popularised by 0xfaded.

![Joint limits](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/15-joint-limits.png align="center")

### Read the angles nearest last frame's

A twist of 200° is the same rotation as −160°. Which reading you take decides which limit the joint gets clamped to. Take the wrong one and a joint pressed past its limit **jumps to the other side**. So the clamp reads the angles **nearest the joint's previous angles**, and a joint pushed past a limit stays on that side.

### Soft limits

A hard clamp has a kink, and solvers jitter on kinks. So, optionally, the limit is approached on a tanh curve:

```text
w    = min(softness, (max − min) / 2)
high = max − w
x > high:  high + w · tanh((x − high) / w)
```

![Soft limits](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/15-soft-limit.png align="center")

Slope 1 where the ease starts, so there's no kink, and the limit is approached but never passed. One catch: applying it twice eases further in, so a solver applies it **once per bone per solve**, at the end.

## Layer 2: two-bone IK

Legs and arms are two-bone chains, and two-bone chains have a closed-form solution: the law of cosines.

![Two-bone IK](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/15-two-bone.png align="center")

Bend the middle joint until the root-to-end distance equals the target distance, then rotate the whole limb so the end lands on the target. That's Daniel Holden's *Simple Two Joint IK*, plus four things games need:

- **Bend direction from the limits.** A straight limb has no bend plane. The knee's limits say which way it can bend, so that's the default plane.
- **Soft reach.** Near full stretch the solve becomes hypersensitive: a millimetre of target movement swings the knee through many degrees. So the last 3% of the limb's reach eases in exponentially. A stretch the animation *already has* is always solved exactly, though. Without that, legs the animation holds nearly straight (idles) were pulled slightly bent and the knees jittered.
- **Clamp → re-aim → clamp.** Clamp the middle joint to its limits, re-aim the upper bone so the end gets as close as possible, clamp the upper bone.
- **Turn about its own axis.** Hints (knee or elbow direction) and held feet rotate the whole limb about the root-to-end line, which keeps the end in place.

## Layer 3: Full Body IK

Reaching for a cup is more than an arm. It's an arm, a collarbone and, if the cup is far enough, the spine. The Full Body IK solves **every open goal of the frame together** over the whole skeleton.

The **design** follows Unreal's IK Rig and Full Body IK: a stack of solver stages; goals with position and rotation alphas; per-bone rotation and position stiffness; preferred angles; excluded bones; root modes *Pin To Input*, *Pre Pull* and *Free*. The **solver** is my own, built on FABRIK.

### FABRIK in one paragraph

FABRIK (Aristidou & Lasenby, 2011) is beautifully simple. **Backward:** put the end on the target, then walk up the chain placing each joint at its bone length from its child. **Forward:** pin the root back, then walk down placing each joint at its bone length from its parent. Repeat. It converges remarkably fast:

![FABRIK iterations](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/15-fabrik.png align="center")

*(Computed: a plain 4-bone 2D chain. The error drops by roughly an order of magnitude per iteration.)*

### Why plain FABRIK isn't enough

Plain FABRIK moves **points**. A skeleton is **bones with rotations** and limits. Moving points and then deriving rotations loses twist, ignores limits and can't express stiffness. So my solver keeps FABRIK's backward pass and replaces the forward pass:

![Full Body IK](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/15-full-body-ik.png align="center")

**Backward: where should each joint be?**

1. Every position goal gives its bone a target. Several goals on one bone average **by strength**.
2. From the leaves up, each bone suggests a position for its parent at exactly its bone length (FABRIK). Arm bones suggested inside a **body capsule** are pushed out to its surface first, so elbows don't go through the belly.
3. At a **branch** (upper chest, hips), a child's pull is carried upward only by the goal's `PullChain`. A hand pulls the forearm, upper arm and collarbone freely, and the spine only as far as the goal allows.

**Forward: turn the bones**, parents first:

1. **Limbs** are solved as two-bone limbs (layer 2). Shortest-arc turns alone never twist the upper arm to put the elbow's hinge plane toward the target, so the limb fell short.
2. **Hands with a rotation goal** roll their forearm about its twist axis first, clamped as a *number* within the forearm's twist range. Clamping the rotated result instead wrapped past one end of the range to the other, and the forearm spun half a turn and snapped back.
3. **Shortest-arc turn** toward the children's suggestions.
4. **Stiffness:** `local = slerp(local, animatedLocal, RotationStiffness)`.
5. **Limits:** hard swing-twist clamp.
6. Positions follow from rotations by FK, so **bone lengths always hold** and every iteration starts from a legal pose.

### The best-pose rule

A constrained chain can overshoot and come back worse. Each pass is kept only if it brings the goals closer than the best so far:

> **The solve never ends on a worse pose than one it had.**

### Torso only when needed

The first pass stops every chain at the nearest branch: arms only. Later passes may pull past it as far as `PullChain` allows. Combined with the best-pose rule, **a goal the arms can reach alone never moves the torso**. The spine stays as animated unless it's genuinely needed.

### Cost

The solver's skeleton drops bones it would only carry (fingers, eyes, jaw, toes), leaving about 20 of 55 mapped bones. It runs as a Burst job, synchronously, and costs about **35 µs** per character while reaching (post 5).

![IK Test in the Joint Limits window](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/15-ik-test-video.png align="center")

> 🎬 **MEDIA TODO:** screen recording of the Joint Limits window's IK Test, dragging a hand target around.

## Takeaways

- Express limits as swing-twist anatomical angles; read them nearest the previous frame's.
- Soft limits remove kinks; apply them once.
- Two-bone IK plus bend direction, soft reach and clamp/re-aim covers legs and arms.
- For full body: FABRIK's backward pass, a forward pass that turns bones, stiffness, limits, and a best-pose rule.

---

## References

- Andreas Aristidou, Joan Lasenby, *FABRIK: A fast, iterative solver for the Inverse Kinematics problem*, Graphical Models, 2011.
- Unreal Engine documentation: *IK Rig* and the *Full Body IK* solver. The vocabulary used here.
- Daniel Holden, *Simple Two Joint IK*, https://theorangeduck.com/page/simple-two-joint.
- David Eberly, *Distance from a Point to an Ellipse, an Ellipsoid, or a Hyperellipsoid* (Geometric Tools).
- 0xfaded, trig-free iterative ellipse distance (blog post and demo). *(Find the link.)*
