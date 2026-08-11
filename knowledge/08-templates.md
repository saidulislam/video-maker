# Prompt Templates — Copy & Fill

The Shot Spec is the core artifact of this system. **We iterate on specs, not on vibes.**
Every field left blank is a decision handed to the model.

---

## THE SHOT SPEC (master template)

```
=== SHOT [n] — [working title] ===
FORMAT: [duration]s / [shot count] shot(s) / [aspect ratio] / [fps]
MODEL: [Kling 3.0 | Seedance 2.0 | Veo 3.1 | Wan 2.7] @ [720p|1080p|4K]

STYLE
  [e.g. Photoreal live-action, fine film grain, 8K master, ARRI ALEXA aesthetic,
   professional color grading, sharp focus, natural motion blur]

REFERENCES
  @[tag] — [what it is] — 100% matches the reference; identity, face and wardrobe locked.
           Studio sheet background and layout NOT inherited.
  @[loc_tag] — [location] — geography, light direction and landmarks locked.

LOCATION MAP
  [Spatial geography: what is screen-left, screen-right, deep background, foreground.
   If words struggle, sketch it — a drawing beats ten sentences.]

BLOCKING / FIRST FRAME
  [Who stands where at t=0. Use screen-left / camera-right. Lock the 180° axis.]

CAST (exact count: [n] — no twins, no duplicated wardrobe)
  P1: [age, build, hair, wardrobe, ONE distinguishing detail]
  P2: [...]

CAMERA
  FOV: [29° close | 47° neutral | 63° wide | 84° epic]   Focal: [8|14|35|50|75]mm
  Aperture: [f/1.4 | f/4 | f/11]
  Movement: ONE continuous [pan|dolly|zoom|orbit|track], single direction,
            [describe the physical rig and constant speed]

ACTION
  [Beat 1: start position → end position. Explicit angles.]
  [Beat 2: ...]
  CONTACT POINTS: [every hand — position, open/closed, finger count visible]

PHYSICS
  [Rigid-body vs soft-body. Mass. Gravity. Fabric behavior. Correct contact shadows.
   Zero flex on solid objects. No floating.]

LIGHTING
  Source: [what physically emits light] · Direction: [from where] ·
  Temperature: [####K] · Intensity: [constant|ramping] · Fill: [direction or none]
  [Single source only — no competing sources.]

AUDIO
  [Diegetic only: dialogue, ambience, mechanical. Layer micro-sounds with texture words.]
  NO MUSIC (music added in post).

POSITIVE LOCKS
  [Object] stays [state] in every cut.
  Never [condition]; [subject] always [requirement].

CONSTRAINTS
  No auto-cuts — cuts only at specified points, the camera does not cut on its own.
  No slow motion except where explicitly ramped.
  No readable text, logos, or watermarks.
  No warping or melting geometry. No design drift.
  [If creature/realism: no 3D, no cartoon, no VFX]

Total: [duration]s / [shot count] shot(s) / [aspect ratio]
```

---

## MULTI-SHOT SEQUENCE HEADER (Seedance)

```
[STYLE LINE]: Montage, multi-shot [genre] cinema — [premise], built around a gripping
2-second hook. [Handheld/locked], cinematic lighting, photorealistic, 35mm film quality,
professional color grading, sharp focus, high detail texture, film grain,
depth of field mastery, ARRI ALEXA aesthetic.

Sequence of cuts, no timecodes — cuts only at the specified points,
the camera does not cut on its own.

Shot 1: [one job for this shot]
Shot 2: [one job]
...
Total: [n]s / [n] shots / [aspect]
```

---

## POV / ORB (single continuous first-person)

```
One shot, first-person POV, [n] seconds. The camera is the character's eyes.

CAMERA: hyper-chaotic handheld motion, completely unstabilized, violent raw human
movement, constant micro-jitters, aggressive head swings, abrupt jerks, frequent
over-rotation and harsh correction, moments of near motion blur loss, no smoothness
at all, no stabilization. Wide-angle lens (strong distortion), subtle chromatic
aberration near frame edges. Her hands always visible in frame.

EXPLICIT NEGATIVES: No cuts, no zoom, natural head movement.

ACTION: [beat by beat] [VFX: inline effect description]

AUDIO: no music only raw SFX
```
> Being explicit about what the camera is **not** doing is what locks the perspective.
> Without it the model defaults to cutting between angles and the illusion breaks.

---

## STORYBOARD (Popcorn)

```
Cinematic photorealistic style.
SUBJECT: [specific — "middle-aged detective in a rumpled suit, tired, suspicious"]
SETTING: [sensory location detail]
ACTION: [a narrative arc across the frames — not a frozen moment]
ATMOSPHERE: [light, mood, emotional texture]

Frames: [4 = 2-3 beats | 6 = beginning-middle-end | 8 = action/complex blocking]
Mode: [Auto | Manual]   Aspect: [3:4 | 2:3 | 3:2 | 1:1 | 9:16]
References: [character] [location] [prop] [style]  (max 4)
```

**Combining multiple references — phrase it naturally, not as tags:**
```
The man from image one standing in the forest from image two,
holding the object from image three.
```

Popcorn rules: put the **main subject first** · state style early (`"Cinematic lighting, wide-angle
shot, soft backlight"`) · give specific action (`"A woman running through an alley chased by light
reflections"`) · use natural descriptions rather than brand names or celebrities · **match aspect
ratio between input references and output.**

**Auto mode** = one prompt → complete 4/6/8-shot sequence.
**Manual mode** = frame-by-frame control, up to 4 refs per shot, with per-shot camera angle, tone,
and lighting.

---

## SEEDANCE QUICK TEMPLATES (official, verbatim)

```
# Cinematic character scene
@character walks through [setting], [action], camera [move], [lighting], [mood].
SFX: [ambient sound].

# Product visualization
@product sits on [surface] in [setting], [lighting], camera [move], [atmosphere].
No people, no text, no logos.

# Multi-shot sequence opener
Wide establishing shot of [location], [time of day], [weather], camera [move],
[atmosphere]. [Character] enters frame...
```

Seedance order is fixed: **subject/action → setting/lighting → camera movement → mood/atmosphere**.

---

## ANIMATION (timecoded)

```
[Style setup + @image keyframe reference]
Opening frame (0–4s):  [scene establishment / character arrival]
Development (4–8s):    [main action, specific interactions]
Climax (8–12s):        [the turn]
Resolution (12–15s):   [exit / transition]
[Particle/dust/energy VFX described with precision matching character actions]
2.35:1 widescreen, 24fps.
```

**Chaining animated scenes:**
```
Extend @video1. Continue exactly from the white flash of the last frame.
```
White-flash transitions work well as narrative connectors between scenes.

**Animation reference rules (important, counterintuitive):**
- Create the character keyframe first (Soul Cinema), and an **orthographic prop sheet** for any object
  that must stay identical
- Reference the prop sheet in **every** scene
- When extending: *"DO NOT copy characters from keyframe images"* — match visual style references only
  (lighting, color, environment) and create new original characters per scene where the style demands it

**Supported animation styles:** anime/paper cutout · 2D graphic novel (Moebius) · low-poly 3D chibi ·
3D claymation · 1980s–90s seinen manga (screentone, cross-hatching) · claymation slow-motion neon
cyberpunk · 2D cartoon composited into live action · live-action cinematic.

---

## LIPSYNC

```
SOURCE IMAGE: front-facing, sharp focus, even lighting, light natural expression,
              no glasses, no heavy makeup.
SCRIPT (conversational, ≤20s):
  [excited] Opening line that sounds spoken, not written.
  [calm] Second beat with a natural pause here.
VOICE: natural pacing, pauses at sentence breaks, emphasis variation. Not monotone.
IDENTITY: @[soul_id_tag]
REVIEW: eyes, expression shifts, head rhythm, emotional alignment — not just mouth.
```

---

## KLING TEMPLATES

> Kling wants **simple prose + structured features** — not the dense Shot Spec above. Use the Shot Spec
> for Seedance/Cinema Studio; use these for Kling. See `12-kling-prompting.md`.

```
# Text-to-Video
[Subject + short descriptive phrases] [Subject movement] [Scene]
[optional: camera language, lighting, atmosphere]

# Image-to-Video  — ALWAYS name subject + movement, never movement alone
[Subject] [movement], [background] [movement]

# Extend  (must stay on the same subject or you get a cut)
[Subject] [movement]

# Motion Brush
[element] + [motion]        e.g. "a puppy running on the road"
```

### Kling multi-shot with timecodes and per-shot audio (strongest form)
```
[00:00 - 00:03] Medium shot: @Character [action]. Audio: [diegetic sound].
[00:03 - 00:07] Close-up: @Character says, "[line]". Audio: [ambience].
[00:07 - 00:10] Wide shot: [action]. Audio: [sound].
```

### Kling multi-shot with durations
```
Shot 1 (3s): [framing], [action], @Element.
Shot 2 (4s): [framing]. @Element says, "[dialogue]"
Shot 3 (2s): [cutaway].
```

### Kling voice-bound dialogue (two characters max for reliability)
```
[Scene description]. [Role A @VoiceA] [action] and says, "[line]."
[Role B @VoiceB] [action] and replies, "[line]." [Tone, framing.]
```
Never: `@Voice` without a character · same voice on two characters · tag after or inside the dialogue ·
voice bound to an action or object.

---

## Camera Movement Phrasings (proven wording)

| Move | Phrasing |
|------|----------|
| **Pan** | `"The camera body is locked on the fixed tripod... the only motion is one smooth continuous horizontal rotation LEFT of about 90 degrees."` |
| **Dolly** | `"One continuous decisive dolly in on straight ground rails, pure forward travel at constant speed along the axis toward the subject."` |
| **Zoom** | `"A purely OPTICAL zoom out, a focal-length pull from telephoto to wide on a stationary camera."` |
| **Orbit** | `"One continuous 360-degree orbit, the camera travels a full circle around the subject on a locked constant radius."` |
| **Track** | `"One continuous lateral tracking move, the camera glides parallel to the subject at exactly the speed that keeps their framing constant."` |

**Pattern:** name the rig, state *one* continuous move, give the geometry (degrees, radius, axis),
and fix the speed. Never mood adjectives.

---

## Useful Fragments

- Ultra-realism on creatures: `no 3D, no cartoon, no VFX`
- Slow-motion control: `RAMPS TO SLOW MOTION` … `SNAPS BACK`
- Comedy: `add a visual gag in the background`
- HUD/graphics: `STAYS PINNED on every shot (numbers may tick, layout locked)`
- Continuity: `SAME [subject], SAME [subject], SAME [environment] across all cuts`
- Quality floor: `8K ultra-high-definition, hyperdetailed, 35mm film quality, film grain, steadicam fluidity`
- Anti-artifact: `no warping or melting geometry, no design drift, no plastic CGI gloss`

⚠️ **Density ≠ length.** *"Sometimes the shortest prompts hit hardest."* Fill the fields that matter
for *this* shot; don't pad every field on a simple one.
