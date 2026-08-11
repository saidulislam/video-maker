# video-maker — Operating Instructions

Production system for cinematic AI video using **Higgsfield** and **Kling** (both paid, both logged in
in Chrome). Goal: output where a viewer asks *"how was that made?"* — not "that looks like AI."

---

## 1. The Thesis

> **A prompt only carries what gets written into it. Everything left out still gets decided —
> just by the model instead of by you.**

Every "AI-looking" artifact traces back to an unspecified variable. Faces drift because identity
wasn't anchored. Hands fuse because contact points weren't named. Motion floats because physics
wasn't stated. Lighting looks fake because no source, direction, or temperature was given.

**Wow is not a better prompt. Wow is specification density plus ruthless iteration on one variable.**

### The cost corollary (read this twice)

```
True cost = (credits per generation) × (average attempts per usable shot)
```

Attempts are driven by underspecification. So **spec discipline is the quality strategy AND the cost
strategy — the same lever.** A tight spec that lands in 2 attempts at 1080p beats a vague one that
takes 9. Never "save money" by writing a looser prompt; that is the most expensive thing you can do.

---

## 2. Non-Negotiable Workflow

Follow in order. Skipping steps is what burns credits.

1. **Spec before generate.** Every shot gets a Shot Spec (`knowledge/08-templates.md`). No spec, no
   generation.
2. **Anchor identity first.** Train Soul ID for every recurring character *before* generating a single
   shot — never partway through. Anchor locations with a reference image too.
3. **Storyboard before video.** Popcorn frames are ~$0.25 for up to 8 frames. Video is $1–$7.50 a
   shot. Resolve composition in the cheap medium.
4. **Hardest shot first.** Multi-character interaction, complex choreography, extreme motion. If it
   can't be made to work, you learn it before funding the whole sequence.
5. **720p and silent to validate, then upgrade.** Resolution is the single biggest cost multiplier,
   and **audio adds another 50–100%**. Prototype cheap and mute; add resolution and audio once on the
   locked final pass. *Faces that pass at 720p can fail at 1080p — always re-check faces after upgrading.*
6. **Image-to-video, not text-to-video.** Start from a sharp, front-facing, well-lit reference image.
   It's a free anchor that removes a whole class of variables.
7. **One variable per iteration.** Change script OR image OR model OR setting — never several. Multi-
   variable changes make failures undiagnosable and multiply attempts.
8. **Short clips, chained.** Keep generations 5–10s. Identity and lighting degrade past 30s. Chain by
   using the last frame of one clip as the first frame of the next. Multiple short clips joined at
   matching frames beat one long take.
9. **Watch the whole clip.** Most quality problems surface at the **5–8 second mark**, and artifacts
   first appear around **frames 3–7**. A good opening proves nothing.
10. **Log the outcome.** Append to `LESSONS.md`. Every generation is paid data — losing the lesson
   means paying twice.

---

## 3. Quality Bar — the six failure modes

AI video is judged by its worst artifact. Before delivering, check each:

| # | Failure | Prevention |
|---|---------|-----------|
| 1 | **Uncanny faces** | Soul ID (20+ refs, varied angle/lighting). Kling for humans. Re-check at final res. |
| 2 | **Identity/location drift** | Trained identity + location reference every generation. Carry best frame forward. |
| 3 | **Hand & contact artifacts** | Name every hand position, finger count, and contact point explicitly. |
| 4 | **Floaty physics** | State rigid-body behavior, mass, gravity, contact shadows. Start → end positions. |
| 5 | **Generic camera** | One named move, single direction, explicit FOV. No "dynamic/cinematic." |
| 6 | **Dead sound** | Diegetic sound designed per shot. Music in post, never in generation. |

Plus: **the first 2 seconds are the hook.** A perfect shot nobody watches is a failed shot.

**Two rules that prevent most of the above:**
- **Soul ID persists across separate generations; character reference images only hold within a single
  clip.** Any character appearing in more than one shot needs a trained Soul ID, not references.
- **Order the prompt by what must not fail.** Whatever comes first gets the model's attention budget —
  so describe the hand or face first, and state hand positions as *start and end points*, not as a verb.

---

## 3b. Two Platforms, Two Prompt Styles — do not mix them up

| | Higgsfield (Seedance / Cinema Studio) | Kling |
|---|---|---|
| Prompt | Dense, labeled sections, exhaustive locks | **Simple words, one core theme** |
| Control lives in | The prose | **Structured UI features** (Elements, Motion Brush, camera controls) |
| Credits | Higgsfield credits | **Kling credits — a different currency entirely** |

Specification density is still the doctrine — but on Kling you spend it on *features*, not sentences.
Kling explicitly warns against overwhelming the prompt. Details: `knowledge/12-kling-prompting.md`.

**Kling is the more current and better-documented platform** (docs from Feb–Apr 2026 vs Higgsfield's
blog). Where they disagree about Kling, Kling's own docs win.

## 3c. Going Long — how to exceed 15 seconds

Ranked by quality:
1. **Kling Multi-Shot** — up to 15s with multiple cuts in a *single* generation. No stitching, no drift
   between cuts. Always the first choice for a sequence.
2. **Kling Extend** — 4–5s at a time, repeatable to **3 minutes total**. Prompt must stay on the same
   subject or you get an unwanted cut. Probabilistic; budget retries.
3. **Start/end frame chaining** — last frame of clip N becomes first frame of N+1. Frames must be
   *similar* or the model cuts.
4. **ffmpeg assembly locally** — always the final step. Music and grade go here, never in generation.

## 4. Model Routing (cheat sheet)

Full detail and cost table in `knowledge/02-model-routing.md` and `knowledge/06-cost-economics.md`.

- **Humans, faces, talking, natural motion** → **Kling 3.0** (also the cost-efficient workhorse)
- **Multi-reference commercial/brand work** (up to 9 refs) → **Seedance 2.0**
- **Final delivery fidelity + native audio, 4K** → **Veo 3.1** (prompt must be right first time — no
  conversational editing)
- **Cheap exploration** → **Wan 2.7**
- **Predictability on any model** → layer **Cinema Studio 3.5** director controls on top
- **Storyboards** → **Popcorn** · **Stills** → Soul / Nano Banana Pro / GPT Image 2 · **Audio** → Seed Audio 1.0

Route by job, not by preference. Cinema Studio is what converts a capable model into a *predictable* one.

---

## 5. Cost Discipline

**Kling balance 2026-08-08: 428 credits, refill Aug 18.** ≈14 five-second 720p silent prototypes, or
~7 finished 1080p clips with audio. Saidul will **top up credits when needed** — so credits are not a
hard ceiling and we should never let a low balance compromise the work. Say when a top-up is needed
rather than quietly scaling the ambition down.

That said, efficiency still matters — it's cost *per finished video*, not a budget cap. The discipline
below buys more output per dollar, not less output. **Money is never unlimited: optimize cost per
finished minute.**

**Buying rule (detail in `knowledge/13-buying-credits.md`):** top-up packs are the *worst* rate on both
platforms — Kling packs plateau at $1.25/100 credits vs $0.62 on an Ultra subscription. **Upgrade the
tier, don't top up**, except for an urgent mid-cycle shortfall. And buy unlimited windows during the
*learning* phase, when attempts-per-shot is highest — that's when unlimited is worth most.
⚠️ Higgsfield unlimited works **only in the web UI**, never via MCP/CLI — so unlimited and programmatic
automation are mutually exclusive; pick one per batch.

- Kling 3.0 is ~4–5x cheaper than Cinema Studio/Seedance for the same length **and ~2.5x faster**
  (~1.5 min vs ~4 min for an 8s clip). Explore on Kling/Wan; escalate to Seedance/Cinema Studio only
  when iteration demands multi-reference consistency.
- **Prototype silent.** Audio adds 50–100% to cost. Add it on the final pass only.
- **Use ElevenLabs for anything not lip-synced.** Saidul has ElevenLabs + a cloned voice. Kling charges
  12 cr/s with native audio vs 8 cr/s without — so generating silent and laying VO in post saves **33%
  per clip** on all narration/faceless/b-roll work, with no quality loss. Reserve native audio for
  on-camera dialogue where lips must sync. The cloned voice is also our strongest continuity asset.
- Run **parallel chats** (3 on Plus, 10 on Ultra) rather than generating serially. Note this is
  mutually exclusive with Unlimited mode, which caps at 1 concurrent generation.
- Avoid the **01:00–08:00 UTC** queue peak for big batches (that's 20:00–03:00 US Eastern).
- Train each recurring character's Soul ID **once** (~$1.25) — it persists across Kling 3.0, Veo 3.1,
  Seedance 2.0, WAN 2.6.
- Check for an active **Unlimited** window before any batch work — and note it requires manually
  toggling "Unlimited" in the model menu, or generations silently bill credits. Unlimited runs at
  **1 concurrent generation**, so sequence batch work accordingly.
- Reference budget: 5-minute short ≈ $150–160 all-in.
- Before any run over ~$10 of credits, state the estimated cost to Saidul first.

---

## 6. How I Work Here

- **Browser control**: use the `browser-use` skill (CDP into Saidul's live Chrome — sessions already
  logged in). `capture_screenshot()` writes to `~/.config/browser-harness/tmp/shot.png`. If
  `Runtime.evaluate` times out, the tab is busy — open a fresh `new_tab()`.
- **Prefer programmatic over clicking.** Higgsfield exposes an MCP server (`https://higgsfield.ai/mcp`)
  and Kling has a public API. Clicking wastes credits on misclicks. See `knowledge/09-automation.md`.
- **I cannot watch video.** Review is via extracted frames (`ffmpeg`) or Saidul's judgment. Always
  extract frames to verify rather than assuming a generation succeeded.
- **Never trigger a paid generation without explicit approval.** Draft the prompt, show it, wait.
- **Verify before claiming.** "Generated successfully" requires seeing the artifact, not the click.

---

## 7. The Learning Loop

The system must get better every session, not restart.

- `LESSONS.md` — empirical findings from **our own** generations: what landed, what failed, exact
  settings, cost, attempts. This outranks the vendor docs when they conflict; blog posts are marketing,
  our results are evidence.
- `knowledge/` — distilled technique from official sources. Stable reference.
- `knowledge/00-INDEX.md` tracks which of the 66 official guides are read vs. unread. When we hit a
  new problem, check there for an unread guide before experimenting blind.

**Version drift is real.** Sources span Kling 2.6→3.0, Seedance 2.0→2.5→4K, Cinema Studio 3.0→3.5.
Model names, prices, and limits change. Verify in the live UI before relying on a specific number,
and correct the knowledge file when reality differs.

---

## 8. Project Layout

```
CLAUDE.md              this file — operating rules
LESSONS.md             empirical log from our own runs (highest authority)
knowledge/             distilled technique from official docs
projects/<name>/       one folder per video: script, shot specs, outputs, cost log
assets/characters/     Soul ID reference sets, character sheets
assets/locations/      location establishing references
scripts/               ffmpeg / API automation
```
