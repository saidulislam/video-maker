# Prompt Craft — The Core Discipline

Source: Higgsfield official guides (`ai-video-prompt-mistakes`, `seedance-prompting-guide`,
`how-to-avoid-distortions-ai-videos`, `case4k`).

---

## The Six-Step Prompt Formula

1. **Set scene & lock cast** — duration, location, each character's age/build/outfit + *one
   distinguishing detail*. State exact headcount.
2. **Block before action** — relative positions, screen direction. Respect the 180° axis rule.
3. **Define camera physically** — FOV in degrees, distance, named movement type. Never mood words.
4. **Write action as a shot list** — start position → end position per beat. Name all contact points.
5. **Set physics & lighting as real events** — gravity, fabric behavior, rigid-body; light source,
   direction, Kelvin temperature.
6. **Decide audio & finish** — who speaks, music yes/no, grain level; explicitly rule out text, logos,
   watermarks.

**Why detail distribution matters:** *"A single dense paragraph trying to cover the face, the gesture,
the lighting, and the camera all at once forces the model to split its attention, and hands,
expressions, and exact positioning are usually what suffers for it."* Use labeled sections, not prose.

---

## The Seven Mistakes (with verbatim fixes)

### 1. Plastic / generic characters
- ❌ `"A man in the middle and some girls around him in scarves and jackets. Add more people if it looks better."`
- ✅ `"P1 man 32, dark-blond, light grey henley. P2 man 29, dark curls, stubble, dark green shirt-jacket. Exactly five people. No twins, no duplicated wardrobe."`
- **Rule:** exact age, build, clothing, one distinguishing detail each. State exact count.

### 2. Extra fingers, fused hands
- ❌ `"Their hands come together into one soft romantic embrace, fingers intertwined and melting into each other"`
- ✅ `"His right hand rests flat and open on her upper back, fingers distinct. Her left hand sits on his shoulder with five separate visible fingers."`
- **Rule:** points of contact left unspecified get invented. Name every hand, finger count, and contact.

### 3. Wrong emotion / unclear narrative
- ❌ `"She breathes deeply and turns her head. Her hands move expressively on the carpet, fingers curling, flexing and grasping the fabric, emotional hand gestures throughout."`
- ✅ `"Her chest rises on a long inhale, lips parting slightly, then she turns her head to camera-right and lifts her gaze past the lens. Both hands stay still and relaxed on the carpet, palms up, fingers loose and unmoving."`
- **Rule:** replace mood words with *visible behavior*. Emotion = a held breath, a gaze lifting, a sigh.

### 4. Lighting misses the mood
- ❌ `"Gorgeous sunlight bursting through the curtains with cinematic lens flare and pulsing god rays, dynamic light, magical atmosphere"`
- ✅ `"Warm 4000K afternoon sun as backlight through sheer curtains, constant intensity, soft rim on hair and shoulders. Gentle even fill from camera-left."`
- **Rule:** name source, direction, Kelvin, time of day, constant vs varying. Never two competing sources.

### 5. Unnatural movement
- ❌ `"The jet bends and flexes as it banks, fluid dynamic motion, the whole ship moving organically through the turn."`
- ✅ `"Banks left through a wide arc, levels out, drops under the skybridge, then accelerates straight into depth. Rigid-body aircraft, nose, wings, tail move as one solid unit through the bank, zero flex."`
- **Rule:** movement = path (start → end) with explicit angles. Enforce rigid-body where applicable.

### 6. Camera clutter / lost focal point
- ❌ `"Eleven shots... Whatever angle looks coolest for each shot. Dynamic cinematic angles, choose the best angle for each shot, make it intense."`
- ✅ `"Shot 1: Macro pan across chain. Shot 2: Macro dolly along the tyre tread. Shot 3: Studio side tracking of the whole bike... Shot 8: Detail of the hand squeezing the brake lever."`
- **Rule:** number every shot; give each exactly one job; cut what doesn't serve it.

### 7. Characters lose position in complex scenes
- ❌ `"Quarterback throws, receiver runs... epic aerial shot of the whole stadium going wild."`
- ✅ `"Shot 1: Wide static, grass-level, both lines set in three-point stance... Shot 5: Medium wide, number 44 leaps, takes the ball, is hit by a defender and rolls onto the turf."`
- **Rule:** storyboard first; write position + background action per shot; lock screen direction.

---

## Language Rules

**Banned — adjectives with no geometry behind them:**
`dynamic` · `cinematic` · `epic` · `beautiful` · `hyperrealistic` · `moody` · `dramatic` · `tense` ·
`whatever looks best` · `add more if it looks better` · `emotional hand gestures`

**Preferred — specifiable quantities:**
- Exact ages, builds, named colors
- Kelvin temperature + direction + source (`4000K backlight through sheer curtains, camera-left fill`)
- FOV in degrees (`47 degree FOV`)
- Physical verbs: `rises`, `lifts`, `settles`, `compresses`, `arcs`
- Blocking notation: `screen-left`, `camera-right`, `deep background`, `three-point stance`
- Technical: `shutter 270-360 degrees`, `natural motion blur`, `rigid-body`, `contact shadows`

---

## Attention Priority — order matters inside the prompt

Prompt overload dilutes the model's focus, and **hands, expressions, and exact positioning are what
suffer first.** So order the prompt by what must not fail:

> **Describe the hand or face FIRST, in specific language.** Whatever comes first gets the attention
> budget. Everything competing for it should come after.

For hands specifically: **describe the endpoints, not the gesture.** State hand position at start and
at end — the model guesses the motion path when only given a verb. Better still, upload an exact
hand-position reference (Seedance accepts 9 inputs).

Why hands fail more than faces: they *"pack an enormous amount of detail into a small area"* — many
joints and overlapping fingers compressed into few pixels — and *"training data has real gaps around
hands specifically."* This is a structural weakness; compensate with references, not adjectives.

---

## Physics Language for Human Motion

**Describe physics, not appearance.** The model executes cause-and-effect it can parse; it averages
anything it can't.

- ❌ `"He swings the bat"`
- ✅ `"He uncoils from a coiled stance, the bat flexes at contact, his body follows through completely
  and his weight shifts forward into the first step."`

**Phrases that carry real physics:**
`bat flexes and ball compresses at contact` · `dust and spray fly` · `follow-through whips the body` ·
`cleats tear dust` · `the ball climbs` · `real inertia and force`

**Build contrast between physical states** — `stillness-to-explosion`, `tension-to-release`,
`slow-to-fast`. Motion at a uniform energy level reads as arbitrary. This is what separates motion
that feels *performed* from motion that feels *generated*.

**Break complex actions into numbered beats** across separate shots rather than one continuous prompt:
`shot 1: the held stare · shot 2: the snap into the swing · shot 3: the sprint`.

**Match the camera to the motion:** handheld for chaos, locked for tension, crane for scale.

---

## Camera Verbs That Execute Directly

These terms are parsed as instructions rather than interpreted as mood:

`dolly in` · `truck left` · `arc shot` · `push in` · `pull back wide` · `handheld follow` ·
`crane up` · `orbital move`

> *"The more specific the instruction, the more reliably it executes."*

---

## Seedance 4-Part Prompt Order

For Seedance specifically, this exact order is specified:

```
1. subject / action
2. setting / lighting
3. camera movement
4. mood / atmosphere
```

---

## Anti-Distortion Checklist (10 rules)

1. Specific prompt — subject, scene, action, camera position.
2. High-quality references — front-facing **plus** three-quarter view.
3. Trained identity anchor (Soul ID/LoRA) over text description — *"a hard constraint the model cannot reinterpret."*
4. Avoid extreme camera moves — smooth, **single-direction** only. No fast spins or direction changes.
5. Lock lens/lighting/camera as explicit production parameters, identically across every shot.
6. Upload a **location** reference alongside the character reference in every generation.
7. Actions with start and end body positions — *"Left foot forward, right arm back, torso leaning into the motion, head level."*
8. Change one variable at a time between shots.
9. Short clips chained with frame locks — drift accumulates past 30s.
10. Test the hardest shot first.

---

## Seedance-Specific Syntax

- **Always state upfront:** number of shots, total duration, aspect ratio.
- Close the prompt with: `Total: [duration]s / [shot count] shot(s) / [aspect ratio]`
- **Shot numbering:** `Shot 1: [description]`
- **Inline VFX:** `[VFX: branching electric circuits pulsing with white-blue current]`
- **Reference tags:** `@image_1`, `@eduardo`, `@loc_cabin` — names must match Higgsfield elements *exactly*.
- **Lock strength:** `"100% matches the reference; identity, face and wardrobe locked. Studio sheet background and layout NOT inherited."`
- **Suppress auto-cuts:** `"Sequence of cuts, no timecodes — cuts only at the specified points, the camera does not cut on its own."`
- **Positive locks** (state prohibitions as affirmatives): `"The lantern stays lit in every cut. The door stays closed until CUT 4."` Format: `Never [condition]; [subject] always [requirement]`.
- **Ultra-realism on creatures:** append `"no 3D, no cartoon, no VFX"`.
- **Timecoded segments** (animation): `0–3s`, `3–6s` per beat.
- **Comedy:** `"add a visual gag in the background"` — the model will invent one.
- Note: *"sometimes the shortest prompts hit hardest."* Density ≠ length. Specify what matters; don't pad.

---

## Field of View Reference

| FOV | Use |
|-----|-----|
| 29° | Portrait compression — close-ups |
| 47° | Neutral / medium shot |
| 63° | Observational wide |
| 84° | Architectural / epic wide |

Focal length equivalents available in Cinema Studio: 8mm, 14mm, 35mm, 50mm, 75mm (35mm ≈ natural
human perspective).
