---
title: "Feeding the Beast: Turning a NavMeshAgent Into a Motion Matching Trajectory"
date: ""
excerpt: "Driving motion matching from a NavMeshAgent: root motion stays authoritative, the agent only plans, and a speed spring turns paths into trajectories."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "AI", "Navigation"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/10-banner.png"
---

*Part 10 of the Motion Matching series · intermediate · ~11 min read*

> **Draft notes**
> - The gameplay ↔ animation contract. Unity-specific, but the ideas transfer to any engine.
> - The speed chart is computed from the spring; the corner diagram is simulated. Replace it with a gizmo capture.

---

Motion matching needs a **future**: where should the character be, and which way should it face, in a third of a second, two thirds and one second? For a player, that comes from the stick. For my NPCs, it comes from Unity's `NavMeshAgent`, through a layer I call **NaVi**.

This post is about that contract and the four things that make it work: who owns the position, how the trajectory is predicted, how speed is limited, and when to search *right now*.

![The contract](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/10-contract.png align="center")

## Rule 1: the NavMeshAgent stays the public API

Everyone else on the project drives characters the way they would any Unity agent: `SetDestination`, `speed`, `isStopped`, `stoppingDistance`, `Warp`. NaVi doesn't replace that. It **reads** the agent.

The trick, which is Unity's own documented "coupling animation and navigation" pattern, is turning off the agent's control of the transform:

```csharp
agent.updatePosition = false;
agent.updateRotation = false;
```

Now the agent plans paths and holds state, but it doesn't move anything.

## Rule 2: root motion is authoritative

The character moves by its **clip's root motion**, never by the agent. After moving, NaVi does two things:

1. **Constrain:** project the new root position onto the NavMesh, so the character can't walk through walls even if a clip would.
2. **Write back** the agent's position, so its next path starts where the body really is.

*The agent follows the character.* My first version tried to reconcile the two in both directions, twice, and both times got a tug of war with sliding feet (post 9).

### Its own path, from the real body

Because the body and the agent can disagree slightly, NaVi computes **its own path** from the character's actual position, rather than trusting the agent's internal path. Otherwise the prediction starts from a point the body isn't at.

## Rule 3: predict positions fresh, spring only the speed

At every search, NaVi builds the trajectory:

- **Start at the character, every time.** Never carry the previous prediction forward.
- Walk along the path at the predicted speed for 0.33, 0.67 and 1 s.
- **Facing** follows the path direction (or a look/body-turn target when one is set).

![What NaVi hands to the search](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/10-corner.png align="center")

> 🎬 **MEDIA TODO:** an NPC walking a route with a 90° corner, Scene-view gizmos on: cyan desired trajectory, red playing-clip trajectory. Top-down, then a chase camera.

![Corner video](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/10-corner-video.png align="center")

Only **speed** is smoothed, with a critically damped spring (post 3) with a 0.3 s half-life. The heading isn't smoothed at all. My first version springed the whole **velocity vector**, and on a turning staircase the smoothed direction cut inside the turn and into the wall (⚠️ VERIFY, same as post 9). The search had nothing that went there, and the character froze (post 9).

## Rule 4: never ask for more than the data can play

Ask a motion matching system for 5 m/s when your fastest run is 3.6 m/s and you get two problems. The search keeps picking its fastest clip (fine), but the **prediction runs away from the body**. Each second the desired trajectory gets further ahead of where the character can actually be, the trajectory cost explodes, and turns get worse.

So each database knows its top speed:

```text
MaxSpeed = 99th percentile of horizontal root speed over playable frames
```

(the 99th percentile, so one stray spike or a fall doesn't count). NaVi caps its **predicted** speed at `MaxSpeed × RootScale`, and logs a warning if `agent.speed` asks for more. It leaves `agent.speed` itself alone, because that's someone else's value.

![Speed spring and cap](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/10-speed-spring.png align="center")

![NaVi inspector](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/10-navi-inspector.png align="center")

### Braking

The spring gives stopping distance for free (post 3):

```text
brake distance = speed · halfLife / ln 2
```

NaVi starts slowing exactly that far before a destination. That's half of how precise arrivals work. Post 11 is the other half.

## Rule 5: search *now* when the path turns sharply

The search runs every 0.1 s. For most changes that's fast enough. For a sharp corner, waiting up to 100 ms (plus one frame of latency) means the character visibly overshoots.

So NaVi reports a **sharp change** when:

- the path direction **0.5 m ahead** differs from the current one by more than **30°**, or
- the character starts or stops.

A sharp change forces a search on the next frame. It's cheap, because it only fires at real decision points.

## Locomotion tags

NaVi also tells the search *what kind* of motion it wants, through a tag **preference** (post 7): Idle when stopping, Walk below a threshold, Run above it. It's a preference, not a filter, because the starts, stops and turns between them are usually untagged in mocap.

## Takeaways

- Keep `NavMeshAgent` as the API; turn off its transform control.
- Root motion moves the character; navigation only constrains it and follows.
- Re-anchor the prediction each time; spring only scalar speed.
- Cap predicted speed at what the database can play.
- Force a search at sharp changes instead of shortening the interval.

---

## References

- Unity Manual, *Coupling Animation and Navigation* (`updatePosition`, `nextPosition`).
- Daniel Holden, *Code vs Data Driven Displacement*, theorangeduck.com. The best discussion of who should own the character's position. *(Verify the URL.)*
- Unreal Engine, *Game Animation Sample*: Character Movement driving motion matching, a different trade-off.
