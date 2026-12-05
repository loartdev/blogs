---
title: "Baking a Motion Database: From Mocap Clips to a Zero-Copy Binary"
date: ""
excerpt: "How raw mocap clips become a flat, searchable motion database: sampling, contacts, tags, exclusions and a zero-copy binary format."
category: "Game Dev"
tags: ["Unity", "Animation", "Motion Matching", "Mocap", "Tools"]
featured: false
bannerImage: "https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/04-banner.png"
---

*Part 4 of the Motion Matching series · intermediate · ~12 min read*

> **Draft notes**
> - The offline half nobody blogs about. Lots of small, concrete lessons.
> - Replace the synthetic floor-levelling chart with a dump of real per-clip toe heights (add a debug export to the baker).
> - The binary-layout sizes are computed for an example database; swap in the real frame and joint counts.

---

Motion matching tutorials usually start with a database that already exists. Mine doesn't. Nothing about clips is computed at runtime: an editor-only **baker** turns a list of animation clips into one binary file, and the game reads that file in place without copying it.

This post walks through the bake, step by step, including four things I got wrong first.

![The bake pipeline](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/04-bake-pipeline.png align="center")

## The input

A `MotionDatabase` asset is a list of clips, each with:

- a **Loop** flag, for true loops only, never long mocap takes;
- **tag ranges** in seconds (Idle, Walk, Run, GetUpFaceUp, …), painted on a timeline in a custom window;
- **Exclude** ranges, for bits of the take that should never be used (the actor tripping, the clapper, a T-pose).

Plus a **reference avatar**, the character the clips are sampled on, and the bake settings: sample rate (30 Hz) and the three trajectory horizons (10, 20 and 30 frames, i.e. 0.33, 0.67 and 1 s).

![The Motion Database window](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/04-database-window.png align="center")

> 🖼️ **SCREENSHOT TODO:** the Motion Database window on a clip with an Exclude range. Annotate the tag lanes, the Exclude range, and the read-only "contacts" and "valid" lanes.

### Lesson 1: import settings will bite you

Root motion must be *in* the clip, but only the right parts of it:

- Root Transform **Rotation** and **Position (XZ)**: *not* baked into the pose. That's the root motion we integrate.
- Root Transform **Position (Y)**: *baked* into the pose.

Get Y wrong and the root bobs with the body. The runtime then holds the root on the ground, so the bob ends up in the feet, and one clip floats or sinks a few centimetres. The window now warns about each wrong clip.

![Import settings](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/04-import-settings.png align="center")

## Step 1–2: validate and sample

Validation is boring and essential: the reference is mapped, the joints still exist, there are exactly three horizons, at most 29 tags, at least one clip.

Sampling happens on a **hidden clone** of the reference. Frames are spread evenly over each clip:

```text
last      = round(length · rate)
frameTime = length / last
```

so every clip has a whole number of frames and its own, very slightly different, frame time. At each frame the root is reset to the origin, `clip.SampleAnimation` poses the clone, and I record:

- root position and **yaw, unwrapped** so it never jumps by 360° (otherwise every 180° crossing looks like a full spin to the velocity code);
- hips local position, plus world positions of hips, feet and toes;
- every joint's local rotation.

## Step 3: level the floor (lesson 2)

Mocap sessions don't agree on where the floor is. One clip's planted toes sat a centimetre below another's. That's invisible in a clip viewer and very visible in game, where one walk sinks and another floats.

The baker finds each clip's floor as the **10th percentile of toe height** above the root, over frames where the toe is slow, i.e. planted. Then it moves the hips and feet up or down so that floor sits at the reference character's measured `ToeHeight`. A second floor is found for the heels, used by the contact test.

![Floor levelling per clip](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/04-floor-levelling.png align="center")

> 📊 **DATA TODO:** replace the synthetic dots with real slow-toe heights per clip from a bake (a debug CSV export from the baker).

Why the 10th percentile and not the minimum? The minimum is one noisy frame. The 10th percentile is "where the foot usually is when it's planted".

## Step 4: Exclude must cut, not mark (lesson 3)

My first version marked excluded frames as "unsearchable". That's not enough. The search can legally jump to a frame *just before* the bad range, and then normal playback runs straight into it.

![Exclude must split clips](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/04-exclude-split.png align="center")

So Exclude **splits** the clip. Each remaining run of at least two frames becomes its own non-looping piece, remembering its source clip and offset so tags still line up with source time. A piece's end behaves exactly like a clip's end: playback stops there and forces a search.

The same idea defines which frames are searchable at all. A frame is **valid** only if its whole one-second horizon fits inside its piece, or the clip loops. Otherwise its "future" features would be made up.

## Step 5: only store joints that move

Joints whose rotation never changes across the whole database (compared with the first frame) aren't stored. The hips are always first. That keeps the file small and tells the runtime exactly which bones it owns. Everything else (fingers, if no clip animates them, and twist bones) keeps its own pose.

## Step 6: motion and features

Per frame, the baker computes:

- **Root velocity:** the root's movement to the next frame, rotated into root space, per second, plus the yaw rate. Playback integrates these (post 6).
- **Hips:** local position, and velocity by central difference.
- **Joints:** local rotation, plus angular velocity by central difference, in the **parent frame**, shortest path. (Which frame you measure in matters a lot; post 6.)
- **Pose features:** feet positions and velocities, hips velocity, all in root space.
- **Trajectory features:** integrate the root deltas forward from this frame, rotating each by the yaw accumulated so far. Keep x and z, plus the facing as `(sin yaw, cos yaw)`.

## Step 7: contacts

A foot is in contact when its toe is **slow** (below 0.15 m/s) **and** its toe or heel is within 1.5 cm of the clip's floor. Both conditions matter: a foot paused mid-air isn't planted, but a heel strike is. Then two clean-up passes, which post 12 covers in detail: a 13-frame median filter, and a "plant tolerance" that ends a contact if the toe creeps more than 3 cm.

## Step 8: tags into flags

Every frame gets one 32-bit word:

![The frame flags word](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/04-flags-word.png align="center")

At runtime, "is this frame playable?" is a single AND against a mask of blocked tags.

## Step 9: normalize

Mean and standard deviation over valid frames, with the standard deviation **shared within each feature group** (post 2 explains why). Features are stored already normalized.

## Step 10: write one file

Little-endian, every array padded to 16 bytes, with a version number in the header:

| Block | Type | Count |
|---|---|---|
| Header | `int[8]`: magic `AMDB`, version, frames, joints, clips, feature size | 1 |
| Clips | `ClipRange` (start, count, frameTime, loop, source, offset) | clips |
| Rotations | `quaternion` | frames × joints |
| Angular velocities | `float3` | frames × joints |
| Hips positions, velocities | `float3` | frames each |
| Root velocities | `float4` (xyz, w = yaw rate) | frames |
| Flags | `uint` | frames |
| Features | `float` (normalized) | frames × 27 |
| Mean, Std | `float` | 27 each |

![Where the bytes go](https://res.cloudinary.com/loartdev/image/upload/f_auto,q_auto/loartdev-media/blog/motion-matching/04-binary-layout.png align="center")

The feature vectors everybody talks about are the *cheap* part. The pose data (rotations and angular velocities) is over 90% of the file.

### Zero copy (lesson 4)

In Unity, `TextAsset.GetData<byte>()` gives you the asset's bytes in native memory, and `NativeArray.Reinterpret` turns slices of it into typed arrays:

```csharp
var bytes = asset.GetData<byte>();
var rotations = bytes.GetSubArray(rotOffset, rotBytes).Reinterpret<quaternion>(1);
```

Nothing is copied or allocated, nothing needs disposing, and **every character using the database reads the same memory**. A database costs exactly its file size, once, whether one character uses it or fifty. Per character, the only memory is the playhead, the inertialization state and the search buffers.

Two small details make this safe:

- **16-byte padding** keeps every block aligned for Burst.
- **A version number.** Any change to what the bake writes bumps it, and old files read as invalid, with an error message telling you to re-bake.

### Stale-bake detection

The asset also stores a **source hash** of every input: the clips, the settings and the reference avatar. The window compares it and says "this bake is stale" when someone edits a clip without re-baking. ⚠️ VERIFY/personalize: one sentence on a time the stale-bake warning saved you.

## Takeaways

- Validate import settings, and warn per clip.
- Level each clip's floor from planted-toe statistics.
- Exclude ranges must split clips.
- Only searchable frames whose whole future fits are valid.
- Bake everything; read it zero-copy; version it; hash the inputs.

Next: what the runtime does with all this, the search.

---

## References

- Unity: `TextAsset.GetData`, `NativeArray<T>.Reinterpret`, `NativeArray<T>.GetSubArray`.
- Unity Manual: Animation import settings, root motion ("Root Transform Rotation / Position").
- Daniel Holden, Motion-Matching demo: https://github.com/orangeduck/Motion-Matching (its database format is a good minimal comparison).
- Ubisoft La Forge, LAFAN1 dataset: https://github.com/ubisoft/ubisoft-laforge-animation-dataset, free mocap for readers who want to bake their own.
