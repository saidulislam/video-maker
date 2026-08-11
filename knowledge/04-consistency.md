# Consistency — Characters, Locations, Props

The single hardest problem in AI video, and the difference between "clip" and "film."

**Root cause:** *"AI video models generate each frame independently with no memory of what came
before."* Text descriptions get reinterpreted every generation. Reference images anchor; trained
identities constrain.

> *"A trained identity object is a hard constraint the model cannot reinterpret."*

---

## Character Identity

### Soul ID (the primary tool)
- **20+ reference photos**, varied angles, lighting, and expressions
- Cost ~**$1.25 per character**, trained **once**
- Persists across **Kling 3.0, Veo 3.1, Seedance 2.0, WAN 2.6** without re-uploading
- **Rule:** *"Train every recurring character's Soul ID before generating a single shot, not partway through."*

### Why plain reference images drift
A reference anchors to *"a specific image in a specific lighting condition at a specific angle. When
the scene changes, the anchor weakens."* Trained identity beats reference matching.

### Character sheets (for Seedance-style multi-ref work)
- Generate with Soul Cinema (raw pass) → refine with GPT Image 2
- **3-view layout:** front full-body, back full-body, frontal close-up
- Background: *"Neutral medium-grey seamless backdrop — a clear mid-grey, never white"*
- Lock facial features, scars, accessories across all views
- ⚠️ **Critical edit: erase the face from the full-body shots.** *"A character sheet with multiple
  faces confuses Seedance — it doesn't know which face to lock onto, and your hero slowly drifts scene
  by scene."* Keep exactly one face, in the close-up.

---

## Location Consistency

Harder than character consistency: a face has *"one thing to hold onto: identity"*, while a location
requires dozens of simultaneous variables fixed across multiple angles.

- Capture **one clean establishing image** showing full room, key landmarks, and light direction
- **Feed the location reference alongside the character reference in every single generation**
- ❌ Never rely on text like `"a cozy kitchen with morning light"` — window position shifts, cabinet
  colors change shot to shot
- Request **3/4 angle** references to give depth for camera movement
- For props seen from multiple angles, use split-screen sheets (e.g. a ship rendered front-3/4 and
  rear-3/4 on one reference)

---

## ⚠️ Soul ID vs. Character References — a critical distinction

> **Soul ID maintains identity across *separate generations*. Character reference images only work
> *within a single clip*.**

This is the single most important consistency fact. If a character appears in more than one
generation, references alone will drift — you need a trained Soul ID. References are for holding a
face steady inside one clip, not across a sequence.

---

## Reference Input Limits

| Target | Max references |
|--------|---------------|
| Seedance 2.0 | 9 images + 3 video clips + 3 audio files |
| Popcorn | 4 images |
| Kling 3.0 | multi-reference, up to 6 connected scenes in one pass |

### Seedance `@tag` taxonomy — each tag does a specific job
| Tag | Controls |
|-----|----------|
| `@character` | Face geometry, skin tone, visual style |
| `@style` | Lighting, color palette, visual mood |
| `@motion` | Camera behavior and motion pattern |
| `@audio` | Rhythm sync, lip sync (8+ languages), ambient sound |
| `@video1` | Source clip to extend/continue from |

**Prop sheets:** for objects that must stay identical across many shots, generate an **orthographic
multi-view prop sheet** and reference it in every scene (e.g. a watch design held constant across 8
scenes).

---

## Element Naming (`@tags`)

Names must match **exactly** between your prompt and the Higgsfield Elements panel — auto-matching
depends on identical strings.

```
@eduardo          — main pirate character
@loc_cabin        — captain's cabin
@main_ship_sheet  — hero's ship
```

### Lock strength wording
```
100% matches the reference; identity, face and wardrobe locked.
Studio sheet background and layout NOT inherited.
```

### Positive locks (state prohibitions affirmatively)
```
POSITIVE LOCKS:
The drawing on @map_prop stays identical in every frame.
The lantern stays lit in every cut.
The door stays closed until CUT 4.
SAME leviathan eye and body, SAME cephalopod, SAME ocean across all cuts.
```
Format: `Never [condition]; [subject] always [requirement]`

---

### Cast vs Soul ID
- **Soul ID** — real people (trained from 20+ photos)
- **Cast** — fictional characters

---

## Carry-Forward Technique

After each successful generation, **save the strongest output frame and reuse it as a reference for
the next generation**, alongside the original references. This compounds consistency instead of
letting it decay.

For chained clips: the **last frame of clip N becomes the first frame of clip N+1**. Multiple short
clips joined at matching frames outperform one long generation.

---

## Drift Budget

| Clip length | Risk |
|-------------|------|
| ≤10s | Safe |
| 10–30s | Degradation begins |
| >30s | *"Identity and lighting consistency degrade past 30 seconds"* — do not attempt |

---

## Faces & Hands Specifically

| Problem | Cause | Fix |
|---------|-------|-----|
| Glassy / uncanny face | Model optimized for landscape/abstract, not humans | Use Kling 3.0 |
| Face fine at 720p, wrong at 1080p | Higher resolution reveals artifacts | Always re-validate faces after upgrading resolution |
| Fused / extra fingers | Contact points unspecified | Name every hand position and finger count |
| Identity drift mid-sequence | No persistent anchor | Soul ID + carry-forward frames |

---

## Consistency Pre-Flight

- [ ] Soul ID trained for every recurring character (before any shot)
- [ ] Location establishing reference captured
- [ ] Character sheet has exactly **one** face
- [ ] `@tag` names match the Elements panel exactly
- [ ] Location reference attached to **every** generation, not just the first
- [ ] Positive locks written for props/state that must not change
- [ ] Cinema Studio genre/lighting/lens locked for the whole scene
- [ ] Clips ≤10s, chained on matching frames
