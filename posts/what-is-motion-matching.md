---
title: "What Is Motion Matching? (And Why I Deleted My State Machine)"
date: ""
excerpt: "Motion matching in plain words: a database of mocap frames, a question asked every few frames, and why I replaced my animation state machine with it."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Game Dev Basics"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/01-banner.png"
---

*Part 1 of the Motion Matching series · beginner-friendly · ~10 min read*

> **Draft notes**
> - Audience: gamedevs who know what an Animator Controller is but have never built motion matching.
> - Goal: the reader leaves with one sentence ("search every recorded frame for the one that best continues the body and goes where I want") and the future/present intuition used in every later post.
> - Media to make: hero video, turn walkthrough (see the checklist at the end).

![Hero: a character walking the Motion Test level with trajectory gizmos](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/01-hero-motion-test.png align="center")

> 🎬 **MEDIA TODO, hero loop (8–12 s).** One character walking, turning, running and stopping in the Motion Test level. Cyan line = what I ask for, red line = where the playing clip would go. No UI.

---

Every character I animate has no Animator Controller. There's no state machine, no blend tree and no transition graph. All the motion capture sits in a database, and about ten times a second the character asks it one question:

> Of all the frames I own, which one, if I started playing it now, would best continue what the body is doing **and** go where I'm being asked to go?

It plays from that frame. When the answer changes, it switches to a new frame without a visible pop. That's motion matching. This series covers how I built it, what broke along the way, and what I'd tell anyone building their own.

This first post has no code and no maths. It's the mental model the rest of the series builds on.

## The problem with graphs

Here's how character animation is usually built. You author a **state machine**: Idle, Walk, Run, Turn Left 90, Turn Right 90, Start, Stop. You draw transitions between them, with conditions ("speed > 0.1"), blend times, exit times and maybe a blend tree inside each state.

![A hand-built state machine next to a motion matching database](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/01-state-machine-vs-database.png align="center")

That works until you want *more*:

- A 45° turn needs a new state, plus transitions in and out of it.
- Stopping on the left foot vs the right foot means two stop states, plus logic to pick between them.
- Starting from a run, from a walk or from a turn means more transitions.

The graph grows roughly with the *square* of the number of motions, because every new motion needs to know how to get to and from the others. And the result is only as good as the graph. Every transition the animator didn't think of is a transition the character can't make.

## The idea: throw the graph away

Motion matching starts from a different place. You record a lot of motion capture: long takes of an actor walking around, turning, starting, stopping, changing speed. You don't cut it into neat states. You put **all of it** into one database and chop it into frames (30 per second in my case).

Each frame gets a short description of a few numbers, called its **features**. In plain words:

- Where are the feet, relative to the body?
- How fast are the feet and hips moving?
- If this frame keeps playing, where will the character be, and which way will it face, in a third of a second, two thirds and one second?

At runtime, the character describes **what it wants** in exactly the same terms:

- *My feet are where they are now, moving like they're moving now.*
- *I want to be over there, facing that way, in one second.*

Then it searches the database for the frame whose description is closest, and plays from there.

![The motion matching loop](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/01-the-loop.png align="center")

## Two halves: responsive and continuous

That description has two halves, and almost everything about tuning motion matching comes down to balancing them:

| Half | Describes | Makes the character… |
|---|---|---|
| **Future** (trajectory) | where the root will be and face over the next second | **responsive**: it pulls the search toward motion that goes where I want |
| **Present** (pose) | feet positions and velocities, hips velocity | **continuous**: a frame with the feet in a different place or step phase would need a big correction, so it costs more |

Turn the future up and the character reacts instantly but switches clips constantly. Turn the present up and it flows beautifully but takes a while to commit to a turn. Post 2 goes deep on these numbers.

## The surprising part: usually nothing happens

You might expect a character asking "what's the best frame?" ten times a second to jump around all the time. It mostly doesn't.

If what I'm asking for hasn't changed, the best frame to play next is usually **just the next frame of what's already playing**. The clip is already going where I want, and its feet are by definition exactly where mine are. So the most common answer to the question is "keep going".

My implementation makes this explicit. A candidate frame has to be cheaper than *the cost of simply carrying on* to cause a jump. Post 5 shows why that one rule is the heart of stability.

When the request *does* change (the path bends, I speed up, I stop), carrying on suddenly becomes expensive because the clip goes the wrong way. Some other frame from somewhere in the database matches better, and the character switches to it.

![What actually plays over 20 seconds](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/01-clip-timeline.png align="center")

That's the magic: **whatever transitions the actor performed during capture become available automatically.** If the actor did a 135° pivot on their left foot, that pivot can be used. Nobody drew an arrow to it.

## A turn, step by step

Here's what happens in my system when a walking character's path bends 60° to the left:

1. The navigation layer notices that the path direction half a metre ahead has changed by more than 30°, and asks for a search **now** instead of waiting for the next tick.
2. The request's future half now points left. The present half is still the current walking frame.
3. Carrying on now has a large cost, because the current clip goes straight.
4. The search finds frames from left-turning walks whose foot phase matches ours: same foot planted, similar velocities. It keeps the best few distinct options and picks one.
5. Next frame, the character jumps there. The pose difference is hidden by **inertialization**, a technique that fades out the difference in about 0.1 s without blending two animations (post 6).
6. As the turn proceeds, the turning clip's own future keeps matching the path, so carrying on is cheap again and the character plays the turn out.

![The 60° turn walkthrough](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/01-turn-walkthrough.png align="center")

> 🎬 **MEDIA TODO, turn walkthrough.** A short video plus four stills: before the bend, the search frame, mid-blend, playing out the turn. The panel's clip name and search cost should be visible in each still.

## What it costs you

Motion matching isn't free. The bill moves from authoring to these:

- **Data.** Quality comes from the recordings. If no one recorded a short backward step, the character can't do one. In practice, "what should we record next?" becomes a real workflow (post 11 shows the tool I use to answer it).
- **A search.** Every few frames the character compares itself against thousands of frames. In my setup that costs about 380 µs per search on a worker thread (post 5).
- **New kinds of bugs.** Jitter between near-identical frames, characters walking in lockstep, idles that twitch. Each of these gets its own post.

In return, you get locomotion that stays natural as you add data, without the graph growing with it.

## Where this came from

I didn't invent any of this. Motion matching was popularised by Simon Clavet's GDC 2016 talk on *For Honor*, building on work by Michael Büttner and others. Since then it has shipped in many big games, and Unreal now ships it as a built-in plugin. My system started from an open-source Unity package by José Luis Pontón and has drifted a long way from it since. Post 9 is about what I learned in the process.

## The series

1. **What is motion matching** ← you are here
2. 27 numbers: designing the feature vector
3. Springs with a half-life: the only smoothing tool you need
4. Baking a motion database
5. The search: cost, baseline and a Burst linear scan
6. Inertialization, and the bug that twisted knees backwards
7. Why does everyone walk in sync? Variety, repeat penalties and tags
8. Standing still is the hardest animation
9. Feedback loops: what my first version taught me
10. Feeding the beast: from NavMeshAgent to trajectory
11. Landing on a coin: precise arrival without sliding
12. Feet that stay put
13. Getting up from a ragdoll with pose matching
14. One way back: handing the body to Timeline
15. Writing a Full Body IK solver
16. Debugging motion matching

---

## References

- Simon Clavet, *Motion Matching and The Road to Next-Gen Animation*, GDC 2016 (GDC Vault).
- Kristjan Zadziuk, motion matching talk, GDC 2016 (GDC Vault). *(Verify the exact title.)*
- Michael Büttner and Simon Clavet, motion matching talk at nucl.ai 2015. *(Verify.)*
- Lucas Kovar, Michael Gleicher, Frédéric Pighin, *Motion Graphs*, SIGGRAPH 2002, the "graph" approach motion matching replaces.
- Daniel Holden et al., *Learned Motion Matching*, SIGGRAPH 2020. Section 3 is the clearest written description of classic motion matching.
- José Luis Pontón, MotionMatching for Unity: https://github.com/JLPM22/MotionMatching
- Daniel Holden, Motion-Matching demo: https://github.com/orangeduck/Motion-Matching
- Unreal Engine documentation, *Motion Matching* (Pose Search plugin), and the *Game Animation Sample* project.
