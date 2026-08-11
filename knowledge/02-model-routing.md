# Model Routing — Which Model For Which Job

> This page routes **within Higgsfield**. For Kling-direct models, pricing and features see
> `11-kling-platform.md`. Platform-level choice:
>
> | Job | Platform |
> |-----|----------|
> | Human performance, dialogue, voice-consistent characters | **Kling direct** (Element Library + voice binding) |
> | Motion transfer from a reference video | **Kling** (Motion Control — no Higgsfield equivalent) |
> | Animating specific parts of a still | **Kling** (Motion Brush, 6 elements) |
> | Multi-shot sequence in one generation | **Kling** VIDEO 3.0 Multi-Shot |
> | Going past 15s | **Kling** Extend (to 3 min) |
> | 9-reference commercial composition | **Higgsfield** Seedance 2.0 |
> | Explicit director controls (genre/lighting/lens/aperture) | **Higgsfield** Cinema Studio 3.5 |
> | Orchestrated multi-step production | **Higgsfield** Supercomputer |


Route by job. No model is universally best; reliability comes from matching model to task and
layering Cinema Studio controls on top.

---

## Video Models

### Kling 3.0 — humans and motion
- **Strength:** *"Skin tones, body movement, micro-expressions, and the physical logic of how people move all come out more accurately."*
- **Use for:** talking heads, spokespeople, fashion, any human-centric shot, natural motion.
- **Capability:** up to **six connected scenes in one pass** with physical continuity. Multi-reference
  system. Native lip sync (5+ languages).
- **Also:** the cheapest quality tier — ~5x cheaper than Seedance/Cinema Studio. Default workhorse.

### Veo 3.1 — final delivery fidelity
- **Strength:** highest fidelity, **native audio generated in the same pass**, 4K, clips up to 60s.
- **Use for:** hero shots, large-screen viewing, anything where audio coherence matters.
- **Critical limit:** *"does not have conversational editing, which means the prompt needs to be right before generating."* Spec must be final. Expensive to iterate — validate the shot elsewhere first.

### Seedance 2.0 — multi-reference composition
- **Strength:** accepts **up to 9 reference inputs simultaneously** — character, location, product,
  style, and audio track at once, without manual compositing.
- **Use for:** commercial/brand work, product placement, complex multi-element scenes.
- **Seedance 4K variant:** native 4K (2160p), 10-bit color, 24/30/60fps, physics simulation with true
  mass and fluid dynamics, real-footage VFX compositing without green screen or rotoscoping,
  persistent HUD elements. Set bitrate **High** to avoid banding.

### Wan 2.7 — cheap exploration
- Lowest cost per generation. Use for blocking tests and composition checks before committing.

### Others named
Hailuo 2.3, LTX-2.3, Gen-4.5, Gemini Omni Flash (7s; VFX/real-footage editing), Sora 2.

---

## Cinema Studio 3.5 — the reliability layer

Not a model — a **director panel that applies on top of any model**. *"Converts a capable model into a
predictable one by giving it explicit production parameters rather than leaving it to interpret."*

If output is inconsistent across generations, this is the fix. Full settings: `03-cinema-studio.md`.

---

## Supporting Tools

| Tool | Job | Notes |
|------|-----|-------|
| **Soul ID** | Persistent character identity | 20+ refs; ~$1.25 once; persists across Kling 3.0, Veo 3.1, Seedance 2.0, WAN 2.6 |
| **Popcorn** | Storyboard sequences | 4/6/8 frames per pass, up to 4 refs, ~$0.25 |
| **Seed Audio 1.0** | Dialogue, ambience, score | Generate per scene, ~$0.30 per 30s |
| **Supercomputer** | Orchestration agent | See below |
| **Cast** | Fictional-character identity | Counterpart to Soul ID, which is for real people |
| **LipSync Studio** | Talking video | 10 models in one workspace; Soul ID integration; 8+ languages |
| **Higgsfield Angles** | Re-angle any still | 3D rotation / sliders / quick-select; "generate from all angles" |
| **Soul Cinema** | Character & location stills | 8 batches per 1 credit — very cheap for asset passes |
| **GPT Image 2** | Text, motion, storyboard refinement | Better for legible text than most |
| **Marketing Studio** | Campaign assets | |

---

---

## Supercomputer — the orchestration agent

A chat-driven agent that consolidates multi-step production: it picks models, sets parameters, hands
assets between steps, and asks for approval before spending.

**Five-step flow:** plain-language brief → agent generates a 4K character image → agent proposes the
animation step **with credit cost shown upfront** → you approve → finished clip becomes reusable
project memory.

Its real value is that *"it passes the output from each step into the next without you downloading or
re-uploading anything"* — character images automatically become references for the animation step.

| Spec | Value |
|------|-------|
| Cost | ~90 cr (~$4.50) two-step · ~200 cr (~$10) full production |
| Max clip | 15 seconds |
| Output | 480p–4K; 16:9, 9:16, 4:3, 1:1, 3:4, 21:9 |
| Parallel chats | 3 (Plus) · 10 (Ultra) |
| Scheduled tasks | Up to 10 CronJobs (Ultra) |
| Availability | Paid plans only |
| **Not** | A real-time editor — frame-level work happens in external tools |

Underlying LLM choice: Sonnet for routine jobs, Opus for complex multi-step campaigns.

---

## Image / Still Models Available

Seedream 5.0 Pro · Seedream 5.0 Lite · Seedream 4.5 · Nano Banana Pro · Nano Banana 2 · Nano Banana ·
Kling O1 Image · GPT Image 2 · GPT Image (High) · Soul 2.0 · Flux.2 Pro

## Audio Models Available

Seed Audio 1.0 · Eleven v3 · MiniMax Speech 2.8 HD · VibeVoice · Seed Speech

---

## Decision Table

| Need | Route |
|------|-------|
| Human face / performance | Kling 3.0 |
| Cheap composition test | Wan 2.7 or Kling 3.0 @ 720p |
| Product + character + location together | Seedance 2.0 (9 refs) |
| Hero shot, max fidelity, native audio | Veo 3.1 |
| 4K, real-footage VFX, physics | Seedance 4K |
| Inconsistent results across takes | Add Cinema Studio 3.5 controls |
| Talking head | LipSync Studio or Kling 3.0 native |
| Storyboard | Popcorn |
| Re-angle an existing still | Higgsfield Angles |

⚠️ **Version drift:** these names and capabilities change fast (Kling 2.6→3.0, Seedance 2.0→2.5→4K,
Cinema Studio 3.0→3.5). Verify in the live UI before depending on a specific limit or price.
