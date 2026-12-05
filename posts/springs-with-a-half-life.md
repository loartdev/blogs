---
title: "Springs With a Half-Life: The Only Smoothing Tool You Need"
date: ""
excerpt: "Critically damped springs parameterized by half-life: frame-rate independent smoothing for cameras, UI and animation, with the maths and the gotchas."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Math", "Gameplay Programming"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/03-banner.png"
---

*Part 3 of the Motion Matching series · standalone (no animation knowledge needed) · ~10 min read*

> **Draft notes**
> - This is the "shareable" post: useful to any gamedev. Lead with the lerp problem; motion matching is only the payoff at the end.
> - All charts here are **computed** from the formulas in the post (`_tools/figs_a.py`), not illustrative.
> - Optional: an interactive embed (spring playground).

---

Pick any value in my character system that moves smoothly: a foot settling onto uneven ground, the pelvis dropping on a slope, a blend weight, the walking speed, the offset that hides an animation switch. They all use **the same tool**: a critically damped spring, described by one number, its **half-life** in seconds.

This post explains why, and gives you the six lines of code.

## The lerp everyone writes

```csharp
x = Mathf.Lerp(x, goal, 0.1f);   // every frame
```

It's in half the Unity projects ever made. It has three problems.

**1. It depends on frame rate.** "Move 10% of the way per frame" moves further per *second* at 144 fps than at 30 fps:

![Lerp vs spring at three frame rates](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/03-framerate.png align="center")

On the left, the same lerp at 30, 60 and 144 fps gives three different behaviours. On the right, the spring gives one line.

**2. It has no velocity.** When the goal jumps, a lerp starts moving at full speed in one frame. Worse, when the goal reverses, the velocity *flips* in one frame. That's a visible kink in motion:

![Goal jump: lerp vs spring, position and velocity](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/03-goal-jump.png align="center")

The spring carries its velocity as state, so a change of goal *bends* the motion instead of snapping its derivative.

**3. It's impossible to tune.** What does `0.1` mean? Nothing, in seconds.

## The critically damped spring

A spring keeps two numbers per value, position `x` and velocity `v`, and pulls `x` toward the goal. **Critically damped** means it gets there as fast as possible *without overshooting* (when it starts at rest).

The useful way to parameterize it, taken straight from Daniel Holden's excellent *Spring-It-On*, is the **half-life**: the time it takes to cover half of the remaining distance.

```text
y = 2 · ln 2 / halfLife
```

And here's one step of it. This is the **exact** solution of the spring equation over `dt`, not a numerical integration step, so a large `dt` is still correct:

```csharp
static void Damper(ref float x, ref float v, float goal, float halfLife, float dt)
{
    float y  = 2f * 0.69314718f / halfLife;
    float j0 = x - goal;
    float j1 = v + j0 * y;
    float e  = FastNegExp(y * dt);
    x = e * (j0 + j1 * dt) + goal;
    v = e * (v - j1 * y * dt);
}
```

That's it. Frame-rate independent, with velocity, tuned in seconds.

![Springs with different half-lives](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/03-half-lives.png align="center")

### `FastNegExp`

`exp` is called a lot, so I use Holden's rational approximation:

```csharp
static float FastNegExp(float x) => 1f / (1f + x + 0.48f*x*x + 0.235f*x*x*x);
```

![FastNegExp error](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/03-fastnegexp.png align="center")

For the step sizes a spring actually sees (`y·dt` well under 1 at game frame rates), the error is far below anything visible.

### Decay: a spring toward zero

Set `goal = 0` and you get `Decay`. That's what **inertialization** uses: an offset that fades to nothing (post 6).

## Rotations

A rotation can't be subtracted like a float. The trick: convert the rotation to a **scaled angle-axis** vector (axis × angle, a plain 3D vector), spring *that* like a position, and convert back.

```text
j0 = ToScaledAngleAxis(q)        // = 2 · log(q)
j1 = v + j0 · y
q' = FromScaledAngleAxis(e · (j0 + j1 · dt))
v' = e · (v − j1 · y · dt)
```

One subtlety cost me a bug. For a *decaying offset*, use the **raw** quaternion log, which can go past 180°. The offset is a continuous state that can wind past half a turn during a fast transition. If you "take the shortest path" every frame, it suddenly jumps to the other side. One-shot differences between neighbouring frames, like baked angular velocities, *should* take the shortest path.

## Three formulas you get for free

Because the spring is solved exactly, you can answer questions about it in closed form. I use all three.

### 1. Maximum overshoot from an initial velocity

A spring that starts at zero offset but *with velocity* `v` swings out before coming back. The peak is:

```text
maxSwing = v / (e · y)          (e = 2.718…)
```

Flip it around and you can **cap** the velocity so the swing never exceeds a limit:

```text
maxVelocity = maxOvershoot · e · y
```

![Overshoot with and without the cap](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/03-overshoot.png align="center")

That's not a hypothetical. With a 0.4 s half-life, an uncapped 12 rad/s leg-swing mismatch swings the offset about **73°**, past a knee's range. I cap carried velocity so a blend never overshoots by more than 10° for joints and 5 cm for the hips.

### 2. Lag behind a moving goal

A spring chasing a goal moving at a steady rate `r` trails it by a constant amount:

```text
lag = 2 · r / y
```

My pelvis spring adds this lag *in advance* on ramps and stairs (feed-forward), so the hips don't trail behind the climb.

### 3. Distance to stop

A speed `s` springed down to zero covers this much ground before stopping:

```text
distance = s · halfLife / ln 2
```

My navigation layer uses this as the **brake distance** for precise arrivals: it knows exactly when to start slowing down.

## Where I use springs

| What | Typical half-life |
|---|---|
| Inertialization offsets (pose, hips) | 0.1 s |
| Root height onto the ground | 0.08 s |
| Foot ground heights and surface normals | 0.08 s (rising ground 0.03 s) |
| Foot contact position (foot lock) | 0.1 s |
| Pelvis stance and drop recovery | 0.15 s |
| Slope lean | 0.3 s |
| Precise-arrival landing | 0.3 s |
| Look aim (eyes / head / torso) | 0.05 / 0.15 / 0.3 s |
| IK blend weights | 0.25–0.3 s |
| Navigation speed | 0.3 s |
| Avoidance veer | 0.3 s |

Same code, a dozen jobs. Every value is in seconds, so when an animator says "the head turns too fast" I can say "it's 0.15 s, want 0.25?" instead of "try 0.07 instead of 0.1".

## Takeaways

- Replace `Lerp(x, goal, k)` with a damper parameterized by half-life.
- Solve it exactly, so it's frame-rate independent for free.
- Rotations go through scaled angle-axis.
- The closed forms give you overshoot caps, feed-forward and stopping distances.

![Interactive spring playground](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/03-interactive-spring.png align="center")

> 🧪 **EMBED TODO:** a small canvas widget. Drag the goal; lerp-30fps, lerp-144fps and the spring follow. Half-life slider. If the blog platform has no embeds, use a GIF of it.

---

## References

- Daniel Holden, *Spring-It-On: The Game Developer's Spring-Roll-Call*, https://theorangeduck.com/page/spring-roll-call. Everything here is in there, in more depth.
- Daniel Holden, *Exponential Map, Angle Axis, and Angular Velocity*, theorangeduck.com.
- Ryan Juckett, *Damped Springs*, a classic derivation of exact spring integration. *(Verify the URL.)*
- José Luis Pontón's MotionMatching package: my `Spring.cs` started as a port of its helpers.
