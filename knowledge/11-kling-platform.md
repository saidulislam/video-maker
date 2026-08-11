# Kling Platform — Models, Features, Pricing

Source: Kling's own official quickstart docs (kling.ai/quickstart), read 2026-08-08. **More current and
more authoritative than the Higgsfield material**, which describes Kling from the outside.

> ⚠️ **Kling credits ≠ Higgsfield credits.** Two separate currencies and billing systems. Never mix
> the numbers in `06-cost-economics.md` (Higgsfield) with the ones here (Kling direct).

---

## Model Lineage

```
VIDEO 2.6  →  VIDEO 3.0        (main line)
VIDEO O1   →  VIDEO 3.0 Omni   (multimodal line)
```

### VIDEO 3.0 (Feb 2026) — what's new vs 2.6
| Capability | 2.6 | 3.0 |
|-----------|-----|-----|
| Multi-Shot | ❌ | ✅ |
| Start Frame + Element Reference | ❌ | ✅ |
| Multi-Character Coreference (3+) | ❌ | ✅ |
| Multilingual (ZH/EN/JA/KO/ES) | ❌ | ✅ |
| Dialects & accents | ❌ | ✅ |
| 15s duration, flexible 3–15s | ❌ | ✅ |

### VIDEO 3.0 Omni — the multimodal one
Treats images, video, elements, and text **all as prompts**. Up to 7 images/elements (4 if a video is
also supplied). Video character elements with bound voice. Duration up to 15s (O1 was 10s).

### Native 4K (April 2026)
True 3840×2160 generated at source, up to 60fps, 3–15s. **The strategic point isn't sharpness — it's
consistency:** upscalers alter faces and costumes between shots, so characters drift. Native 4K
generates at full res from the ground up, so identity survives. Prefer native 4K over upscaling
whenever character consistency matters.

### Standard vs Professional mode
- **Standard** — faster, cheaper. Good for portraits, animals, big motion. Soft, pleasing color.
- **Professional** — richer detail, better composition, **more stable camera**. Better for
  architecture and landscape. Use for final.

---

## Pricing (Kling credits, per second)

### VIDEO 3.0
| Mode | 1080p | 720p |
|------|-------|------|
| Native Audio ON | 12 cr/s | 9 cr/s |
| Native Audio OFF | 8 cr/s | 6 cr/s |
| Voice Control (add-on) | +2 cr/s | +2 cr/s |

Worked examples: 5s @ 1080p with audio = **60 cr** · 5s @ 720p no audio = **30 cr** ·
5s @ 1080p audio + voice control = **70 cr**.

**Audio costs +50%** (8→12 cr/s). Confirms the prototype-silent rule with exact numbers.

### VIDEO 3.0 Omni
| | No video input | With video input |
|---|---|---|
| | 1080p / 720p | 1080p / 720p |
| Native Audio ON | 12 / 9 cr/s | not supported |
| Native Audio OFF | 8 / 6 cr/s | **16 / 12 cr/s** |

⚠️ Supplying a video input **doubles** the cost and disables native audio.

### VIDEO 2.6
Native Audio ON 10 cr/s (Pro) · OFF 5 cr/s (Pro), 3 cr/s (Standard) · Voice Control +2 cr/s
(**free and unlimited for subscribers**).

### Motion Control
| Model | Professional | Standard |
|-------|-------------|----------|
| VIDEO 3.0 Motion Control | 12 cr/s | 9 cr/s |
| VIDEO 2.6 Motion Control | 8 cr/s | 5 cr/s |

Billing rounds to the nearest whole second (3.4s → 3s; 3.6s → 4s).

### Lip Sync (standalone)
5s = 5 credits · 10s = 10 credits.

---

## Element Library — the consistency system

Kling's answer to Soul ID. **Creating elements is free.**

**Two ways to build an element:**
1. **Multi-image** — 2–4 images (1 main + 1–3 supplementary). Front-facing main image recommended.
2. **Video character** — upload/record a 3–8s single-character clip; extracts appearance **and native
   voice** in one step.

**Voice binding:** attach a 5–30s single-speaker audio clip (mp3/wav/mp4/m4a/mov). Requirements: clean
background, moderate speed, neutral consistent emotion. Once bound, don't re-specify voice in the prompt.

**Element types:** Characters · Animals · Props · Costumes & Accessories · Scenes · Special Effects · Other

**Reference limits:**
| Context | Max |
|---------|-----|
| VIDEO 3.0 Omni / O1 (no video input) | 7 images/elements |
| VIDEO 3.0 Omni / O1 (with video input) | 4 total |
| VIDEO 3.0 (bound to start/end frame) | 3 elements |
| IMAGE 3.0 Omni / O1 | 10 |

**Element quotas by tier:** Non-member 30 · Standard 50 · Pro & Premier 150 · Ultra 500.
AI multi-view completion: 3 free/day for members, then 5 credits each.

**Description best practice:** include the element's core characteristics, its key details, and
**features you want the model to ignore.**

**Input specs:** images ≥300px, ≤10MB, jpg/jpeg/png · video 3–10s, ≤200MB, ≤2K.

---

## Motion Control — motion transfer

Drive a character image with motion extracted from a reference video (or the Motion Library).

- **Bind a facial element** to hold identity. The Motion Control element library uses **facial
  information only** — not clothing, hair, makeup, or props. Upload clear facial close-ups.
- Face reference sets by goal:
  - *Head turns* → front + left/right profiles
  - *Expressions* → neutral front + smiling front
  - *360° smiling rotation* → front, left, right, up, down — all smiling
  - *Complex emotional transitions* → front, smiling, sad, plus profiles
  - *Highest fidelity* → upload a **video** rather than stills
- Element binding requires the character orientation to match the video orientation.
- **Motion reference requirements:** single continuous shot, no cuts or camera moves, character fully
  visible and unobstructed, single character (largest subject wins if several), steady moderate speed,
  short edge ≥340px, long edge ≤3850px, duration 3–30s.
- Output duration matches the upload. If motion is too fast/complex the model extracts only valid
  continuous segments (min 3s) and the result may be shorter — **credits are non-refundable.**
- **Character Orientation:** "Matches Video" (default; movement, expression, camera and orientation all
  follow the reference) vs "Matches Image" (orientation follows your image; **supports camera movement**
  via prompt).

---

## Motion Brush — per-element motion control

Paint regions of an image and assign motion trajectories.

- Up to **6 elements** with individual trajectories
- **Static Brush** fixes pixels — use it to prevent unwanted camera drift (tip: brush the bottom of
  the frame)
- Prompt must match, in `element + motion` form (e.g. `"a puppy running on the road"`)
- **Select only the key part** (e.g. an animal's head) for precise control — selecting the whole body
  is less accurate
- One motion brush = one element, one *connected* area. A static brush may cover multiple disconnected
  areas.
- Trajectory **direction and length both matter**; the endpoint is where the element lands at clip end
- Assigning a trajectory to something that can't physically move (a building) is reinterpreted as a
  **camera move** — use Static Brush to prevent that

---

## Camera Movement controls (UI, not prompt)

6 basic: `horizontal` · `vertical` · `zoom` · `pan` · `tilt` · `roll`, with adjustable displacement.
4 Master Shots: `move left + zoom in` · `move right + zoom in` · `move forward + zoom up` ·
`move down + zoom out`.

These are absolute commands — distinct from "camera language" described in the prompt text.

---

## Extend — how to get past 15 seconds

- Extends **4–5s at a time**, repeatable, to a total of **up to 3 minutes**
- **Auto-Extend** (no prompt, model continues) vs **Customized Extend** (you direct it)
- Customized Extend prompt formula: **`Subject + Movement`**
- ⚠️ The prompt must stay consistent with the original subject — **unrelated text causes a camera cut**
- Extension is probabilistic; expect several attempts

## Start & End Frames
Upload two images to generate the transition. **They must be similar** — large differences trigger a
shot switch. Best within 5s.

## Lip Sync (standalone feature)
Needs a complete visible face. Upload audio or use TTS (speed 0.8x–2.0). **Human characters only —
real, 3D, or 2D. Not animals.** Audio longer than the video is cropped.

## Sound Effect Generation
A standalone module: **Text-to-Sound-Effects** or **Video-to-Sound-Effects** — generates pure audio
with no video. Useful for building a sound bed without paying video rates.

---

## Aspect Ratios & Duration
16:9, 9:16, 1:1 (older modes). VIDEO 3.0: flexible **3–15s**. Extend to 3 min.
Voice output languages: Chinese and English (2.6) → **ZH/EN/JA/KO/ES** (3.0), plus dialects and accents
(Chinese: Northeastern, Beijing, Taiwanese, Cantonese, Sichuanese; English: American, British, Indian).
