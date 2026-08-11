# Audio & LipSync

---

## ElevenLabs — our voice layer (Saidul has access + a cloned voice)

This is both a **quality** and a **cost** lever, and it should be the default for anything narrated.

### Why it matters cost-wise
Kling charges **12 cr/s with native audio vs 8 cr/s without**. Supplying voice externally means
generating **silent at 8 cr/s** — a **33% saving on every clip**, with no quality loss when nothing
on screen has to lip-sync.

### Decision rule
| Situation | Route |
|---|---|
| Narration, VO, faceless, b-roll, cutaways | **Generate silent + ElevenLabs VO in post** |
| On-camera dialogue, visible lips | Native audio (Kling 3.0) or Kling Lip Sync |
| Character must speak in many videos over time | ElevenLabs clone → bind as the character's voice |

### Why it matters creatively
- **A cloned voice is a brand asset.** The same narrator across every video is the cheapest continuity
  we have — far more reliable than visual consistency, and viewers register it immediately.
- **Direction quality.** ElevenLabs gives finer control over delivery, pacing and emotion than
  in-platform TTS, and Kling's own docs stress that *"voice drives facial animation"* and that
  monotone delivery limits facial motion range. Better VO literally produces better faces.

### Audio-first workflow (Kling's own recommendation, now cheaper)
1. Write the script conversationally, with emotion cues
2. **Generate the VO in ElevenLabs first** — pennies, not credits
3. Confirm pacing and length against the intended shot duration *before* generating any video
4. Either attach it as an audio reference, or generate silent and lay it in with ffmpeg
5. Review motion-to-audio sync

A pacing mistake now costs one cheap VO render instead of a 60-credit video regeneration.

### Untested idea worth one experiment
Kling binds a voice to a character **element** from a 5–30s uploaded clip (clean background, neutral
emotion, steady rate). An ElevenLabs-generated sample of the cloned voice should satisfy that — which
would give a Kling character both a locked face *and* Saidul's cloned voice, reusable across every
generation. **Unverified — test before relying on it.** Logged in `LESSONS.md`.

### Also worth using ElevenLabs for
Sound effects and music generation — Higgsfield has **no standalone music/SFX generator** independent
of dialogue, so ElevenLabs fills a real gap for the post-production sound bed.

---

Sound is the most under-used lever in AI video. Most AI clips are silent or scored with stock music —
designed diegetic sound is a large part of what reads as "real."

> ⚠️ **Cost rule: audio adds 50–100% to credit cost.** Prototype silent at 720p; add audio only on the
> locked final pass.

---

## Audio Models (Higgsfield)

| Model | Best for | Key feature |
|-------|----------|-------------|
| **Seed Audio 1.0** | Multi-speaker scenes | Speech *and ambience generated together* |
| **Eleven v3** | Emotional delivery | Inline emotion tags for tone |
| **Qwen Audio 3.0** | General natural speech | Voice, style, emotion in one pass; 13+ languages |
| **MiniMax Speech 2.8 HD** | Single-narrator fidelity | High-polish voiceover |
| **Seed Speech** | Multilingual | 30+ languages |
| **VibeVoice** | Long-form narration | Audiobooks, podcasts |

**Settings (Seed Audio 1.0 / Qwen):** 50+ voice presets · sample rate 8000–48000 Hz (default 24000) ·
speed default 0.5 · volume default 1.0 · output MP3 / WAV / Opus · `@` to reference attachments.

### ⚠️ Platform limitation
*"No dedicated music or sound-effects generator working independently of dialogue yet. Ambience comes
bundled into multi-speaker scene generation specifically."*

**This confirms the pipeline rule from a second direction: score and standalone SFX are a post
step.** Generate diegetic sound with the video; build the music bed in ffmpeg.

---

## Three Features

1. **Voiceover** — speech from a text script
2. **Change Voice** — swap the voice in existing video without regenerating video
3. **Translation** — convert dialogue to another language, preserving timing

---

## Audio-First Workflow (preferred for dialogue scenes)

1. Generate audio in Seed Audio 1.0 first, from a sound description
2. **Confirm pacing and length match the intended shot duration** — before spending on video
3. Attach the finished audio as a reference in Cinema Studio, Seedance 2.0, or Kling 3.0
4. Generate video with the audio reference embedded
5. Review motion-to-audio sync

Doing it in this order means a pacing problem costs an audio generation, not a video one.

**Best practice:** pick the right model upfront rather than regenerating after poor delivery.

---

## Audio Prompting (native audio in Kling / Seedance)

**Core insight:** the model understands that *"a crashing wave looks like a crash and sounds like a
crash simultaneously."* Prompt sight and sound **together**, not in separate sections.

- Layer **micro-sounds** with texture words: `"sharp metallic crinkle"`, `"soft micro-pops"`, `"subtle scratch"`
- Specify ambient context so the focal sound is isolated
- Request `"one uninterrupted shot"` for sustained soundscapes
- For scale, name multiple sources: `"rumble of collapsing structures, the violent churn of water"`
- Tie texture to the visual: `"grainy paper"`, `"textured label"`

**Rules:**
- Generation audio = **real-world sound only** (dialogue, ambience, mechanical)
- `"no music only raw SFX"` where the model tends to add score
- `"NO MUSIC / NO SFX"` when silence is intended
- Generate per scene, matching register to the Cinema Studio genre

**ASMR pattern** (a proven high-performing format): visual close-ups with specific actions + layered
micro-sound elements + isolating ambient context + one uninterrupted shot.

---

## LipSync

**Core principle:** *"The real work happens before you hit generate."*

### Six steps
1. **Script** — conversational, not formal. Emotion cues in brackets: `[excited]`, `[calm]`, `[direct]`.
2. **Audio first** — voice drives facial animation. Natural pacing, pauses at sentence breaks,
   emphasis variation. **Monotone delivery limits facial motion range.**
3. **Source image** — sharp focus, even lighting, visible features, no heavy makeup or glasses.
   Front-facing with a **light natural expression**, not passport-neutral.
4. **Pick workflow** — talking avatar from photo · persistent avatar platform · real-footage dubbing
5. **Review the whole performance** — eyes, expression shifts, head rhythm, emotional alignment.
6. **One variable per iteration** — script → image → model → workflow.

### Tools
| Tool | Notes |
|------|-------|
| LipSync Studio | 10 models in one workspace, Soul ID integration, 8+ languages |
| Kling 3.0 | Native lip sync at generation, 5+ languages |
| Veo 3 / 3.1 | Sync, expression, head movement, eye behavior in one pass |
| HeyGen Avatar V | 175+ languages, 20 credits/min |
| Synthesia Express-2 | 100+ avatars with micro-expressions |
| Magic Hour | Video-to-video re-sync, 60–90s clips |

### Duration limits — strict
- **Under 30s** per clip, always
- **Under 20s** optimal — unnatural eye behavior becomes visible beyond this
- Magic Hour dubbing is the exception at 60–90s

### Pitfalls
| Problem | Cause | Fix |
|---------|-------|-----|
| Frozen expression | Neutral source image; separate passes | Natural-expression source + emotion cues in script |
| Emotional mismatch | Voice and face generated separately | Performance-based workflow generating both together |
| Unnatural eyes | Fixed blink interval, low gaze variation | Keep under 20s; tools with native eye control |
| Repetitive gestures | Motion-library recycling | Keep under 30s; cut between segments |
| Character drift | No persistent anchor | Soul ID across generations |

### Still unsolved
Multi-speaker overlapping dialogue · subtle emotions (skepticism, distraction, irony) · non-frontal
source material · clips beyond 30s without repetition artifacts.

**Design around these.** Cut between single-speaker clips rather than attempting overlapping dialogue.
