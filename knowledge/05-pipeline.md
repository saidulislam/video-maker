# End-to-End Production Pipeline

The official Higgsfield short-film pipeline, plus the sequencing rules that keep cost and drift down.

---

## Six Stages

```
1. Script & shot breakdown
2. Soul ID training       (all recurring characters — BEFORE any shot)
3. Popcorn storyboarding  (cheap composition resolution)
4. Cinema Studio shots    (the expensive step)
5. Seed Audio 1.0         (per scene)
6. Supercomputer assembly
```

---

### 1. Script & Shot Breakdown
Break the short into scenes, then scenes into individual shots.
**Reference density: a two-minute short runs 15–25 shots.**

Storyboard panel counts by format:
| Format | Panels |
|--------|--------|
| Commercial | 20–40 |
| Short film (5 min) | 60–120 |
| Feature | 400–600 |

At 8 frames per Popcorn generation, a 120-panel short = ~15 Popcorn generations (~$4).

### 2. Soul ID Training
20+ refs per character, varied angle/lighting. ~$1.25 each. **Do this first, always.**

### 3. Popcorn Storyboarding
- Upload trained character reference + location reference
- Generate as a **4 / 6 / 8 frame sequence** — not shot-by-shot
- **Modes:** Auto (straightforward coverage) · Manual (specific beat placement)
- **Frame count guidance:** 4 for 2–3 beats · 6 for clear beginning-middle-end · 8 for action/complex blocking
- **Aspect ratios:** 3:4, 2:3, 3:2, 1:1, 9:16 — keep consistent across the project
- Up to 4 image references
- **Rule:** storyboard a scene *fully* in Popcorn before moving to Cinema Studio

Prompt structure for storyboards — five elements:
**Subject** (specific: `"middle-aged detective in a rumpled suit, tired, suspicious"`) ·
**Setting** (sensory detail) · **Style** (state `"cinematic photorealistic style"` **first**) ·
**Action** (a narrative arc across frames, not frozen moments) · **Atmosphere** (light, mood).

### 4. Cinema Studio Shot Generation
- Feed the Popcorn frame + Soul ID identity
- Set all eight parameters (`03-cinema-studio.md`)
- **Lock genre, lighting, and lens once per scene rather than per shot**
- **Generate the hardest shot in the scene first**

### 5. Seed Audio 1.0
- Generate **per scene**, not for the whole short at once
- Match the audio register to the Cinema Studio genre setting
- ~$0.30 per 30s

### 6. Supercomputer Assembly
Holds the shot list and assembly order in memory; runs remaining generations in parallel via
**Parallel Chats (1 / 3 / 10 depending on plan)**.

---

## Generic All-in-One Chain (any platform)

1. Define brief — format, character type, publishing platform
2. Set up character consistency
3. Write prompt: subject/action → setting/lighting → camera → mood
4. Select model by use case
5. **Generate at 720p to validate**
6. Review the full clip — **pay special attention to frames 3–7** (where artifacts first appear)
7. Scale to final resolution
8. Add audio (native or post)
9. Assemble — **4–8 clips for a 30–60 second video**
10. Export per platform

> *"Every handoff between tools is a point where quality drops, consistency breaks, and time gets
> wasted."* Prefer one platform end-to-end where quality allows.

---

## First-Generation Strategy

> **Start with image-to-video, not text-to-video.** Upload a sharp, front-facing, well-lit reference
> image.

A reference image is a free anchor — it removes an entire class of undetermined variables and cuts
iterations. Text-to-video leaves composition, identity, lighting, and framing all to the model at once.

## Review Heuristics — where failures hide

- **Watch the entire clip before approving.** *"Most quality problems appear at the 5 to 8 second mark"*
  — degradation accumulates, so the opening looking good means nothing.
- **Frames 3–7** are where artifacts first surface in a generation.
- **Re-check faces after any resolution upgrade** — 1080p reveals what 720p hides.

---

## Iteration Loop

```
Generate → Review → Identify the ONE failing variable → Change only that → Regenerate → Log
```

For Cinema Studio/Seedance work, feed the failure back to Claude and request an exact fix (timing,
object placement, performance) rather than rewriting the whole prompt — rewriting reintroduces
solved problems.

---

## Sequencing Rules That Save Money

1. **Hardest shot first** — kill unsalvageable sequences before funding them.
2. **Cheap medium first** — resolve composition in Popcorn ($0.25) not video ($1–$7.50).
3. **720p first** — but re-check faces after upgrading; 1080p reveals artifacts 720p hides.
4. **One variable per iteration** — multi-variable changes make failure undiagnosable.
5. **Lock settings per scene** — re-deciding per shot causes drift and rework.
6. **Short clips chained** — cheaper per attempt and avoids the >30s drift cliff.
