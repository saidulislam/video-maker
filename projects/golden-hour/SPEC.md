# GOLDEN HOUR — Production Spec

**Approved by Saidul 2026-08-08.** A ~75-second action short. Two agents, one impossible rescue.
Purpose: showcase what AI video can now do, and make people want to try it themselves.

| | |
|---|---|
| Runtime | 20 shots, **81s of generated material → ~75s finished** after trim |
| Format | **16:9 cinematic** |
| Platform | **Kling VIDEO 3.0**, 1080p, **silent generation** (8 cr/s — audio added in post) |
| Look | Golden hour throughout. Anamorphic, fine film grain, warm gold vs cold blue shadow |
| Sound | Near-silent: sound design + score. No dialogue except optionally one final line |
| Budget | **~1,380 cr** at 1.5 proto attempts/shot · **~1,620** at 2.0 · **~1,860** at 2.5 (≈$15–20 at Kling Pro rates). Prototype 720p → finalize 1080p |

**Cost math:** 81s × 6 cr/s = 486 cr per full 720p prototype pass; 81s × 8 cr/s = 648 cr for the
1080p final pass. Attempts-per-shot is the only unknown — **measure it in Phase B and update this line.**

---

## 1. GLOBAL RULES — apply to every shot

### Hard constraints on the co-lead's portrayal (non-negotiable)
A real person plays the pilot. Her framing and wardrobe rules were agreed in advance and treated as
**correctness requirements, not style preferences** — any generation that violated them was discarded
regardless of cost. The specific rules are personal and are omitted from this public repo. The
transferable lesson is what matters:

> When a real person appears in generated video, write their portrayal rules into the spec as hard
> constraints, enforce them on every take including prototypes and discards, and redesign the shot
> if it cannot be achieved within them.


### ⭐ THE HERO LOOK (added 2026-08-09 after Phase B v1 — non-negotiable, every Saidul shot)
Phase B v1 failed on styling: the element carried a baggy vacation jacket and the model rendered him
unfit and unfashionable. Never again. **Every prompt featuring Saidul includes:**
```
A fit, athletic South Asian man with broad shoulders, sharp and stylish. Plain fitted black
tactical jacket, tailored and zipped, sitting clean on his frame — NO emblem, NO logo on it.
Slim dark indigo jeans, clean black boots. Composed and dangerous.
```
- **NO EMBLEM (Saidul, 2026-08-08): the green lion emblem is REMOVED everywhere.** It rendered
  differently in every generation. The jacket is plain black. Never mention an emblem in a prompt.
- **Helicopter consistency: always attach the `@blackhawk` element** (built from C17/C31/C32
  keyframes) to any shot showing the helicopter's exterior, and write "the black military
  helicopter". Never bare "a helicopter" — it drifts to random civilian airframes.
- **EYEWEAR LOCK (Saidul, 2026-08-09): ONE pair everywhere — "black rectangular dark sunglasses" in
  EVERY Saidul shot, all scenes including the museum.** The clear-glasses-in-museum rule is dead.
  Never "utility shades", never bare "sunglasses" (style drifts).
- **PILOT EYEWEAR LOCK: one style — "black rectangular sunglasses"** on the tarmac shots; off in
  the cockpit and after. Same phrasing every time.
- **VILLAIN LOCK: build a villain element** from the C24-a/C27-a keyframes (tall white man, dark
  suit, short sandy hair) and attach it to every villain shot. All villains are this element.
- **ELEMENT REBUILD for the 1080p final pass:** rebuild `saidul-hero-v2` and `pilot-v2` elements
  FROM OUR OWN APPROVED KEYFRAMES (locked jacket + locked eyewear visible in the refs) — the same
  trick that fixed the helicopter. Elements built from real photos leak old wardrobe/eyewear.
- **FIGHT: Jason Bourne grammar** — 1.0–1.5s cuts, inserts between wide beats, more coverage from
  `saidul-fight-scene.MOV` (the reference bar), impacts cut early.
- **Smile rule: closed-lip smirk ONLY. Teeth are NEVER visible.** Write "a slight closed-lip smirk",
  never "smiles".
- **Anti-float rule** for any fast motion: state acceleration + streaking + hard motion blur. Slow
  drifting motion is the #1 "cheap AI" tell.
- **Villain casting:** all antagonists are **white men in dark suits** — distinct from Saidul, which
  also prevents element-bleed (v1 gave an attacker his face).
- **Tone rule for any Saidul+the pilot beat: violence/professionalism grammar, never romance grammar.**
  Impacts are fast and cut early; no lingering hand-holds, no soft gazes.

### Character locks
**@saidul** — element rebuilt 2026-08-09: close-up master + AI Multi-Shot angles (baggy beach
full-bodies REMOVED). South Asian man, 5'9", full dark beard lightly greying, short cropped black
hair, **black rectangular glasses** (clear in museum, **dark sunglasses from the rooftop onward**).
Wardrobe comes from the HERO LOOK block, never from reference photos. **No emblem, no logo on the
jacket — removed per Saidul 2026-08-08 (it drifted between shots).**

**@pilot** — [Pilot character — appearance locked via reference photo; personal description omitted from this public repo.] Wardrobe: black high-neck long-sleeve top under a fitted black jacket, closed; black trousers, black boots. Sunglasses on the tarmac, off from the cockpit onward.


### Standing prompt suffix (append to every shot)
```
Golden hour, warm low sun. Anamorphic widescreen, fine film grain, cinematic color grading.
Photoreal live action. No text, no logos, no watermarks, no subtitles. No slow motion
unless specified. Rigid-body physics, correct contact shadows, natural motion blur.
```

### Height continuity
The male lead is taller; state the difference in any two-shot. State it in any two-shot.

---

## 2. SHOT LIST

> **Kling prompting style:** simple sentences, one core theme per generation. Complexity goes into
> elements and camera controls, **not** into dense prose. (See `knowledge/12-kling-prompting.md`.)
> Formula: **Subject + Movement + Scene + [camera, lighting, atmosphere]**

---

### COLD OPEN — 0:00–0:06

**S1 · 3s · The edge** ⚠️ *hook shot — must be extraordinary*
```
Low angle from below. A man in a black jacket stands with his heels at the very edge of a
skyscraper roof, Manhattan far below him in golden evening light. Wind tears at his jacket
and trouser legs. He is breathing hard. The camera holds steady, tilted slightly up.
```
`@saidul` · sunglasses · Camera: low angle, static · **Sound:** wind, distant traffic, breath

**S2 · 3s · The smile**
```
Reverse angle, medium close-up. A pistol rises steadily into the left of frame, aimed at the
man. He looks straight down the barrel and slowly smiles. Golden backlight rims his shoulders.
```
`@saidul` · Camera: static, slight push in · **Cut to black. Title: `4 HOURS EARLIER`**
**Sound:** wind drops away to near silence

---

### ACT I — THE CALL — 0:06–0:28

**S3 · 5s · Arrival**
```
A white private jet sits on an airport tarmac, engines winding down, low golden sun behind it.
The airstair lowers. A woman in black steps down carrying a small carry-on suitcase, unhurried
and confident. Heat shimmer rises from the tarmac.
```
`@pilot` · sunglasses · Camera: wide, slow dolly in · **Sound:** turbine spooling down
**Framing:** medium-wide, full figure, walking

**S4 · 4s · The museum**
```
Inside a grand natural history museum hall, a man stands beneath an enormous suspended blue
whale, looking up. A stranger brushes past him and is gone. He looks down and a folded white
card is in his hand.
```
`@saidul` · clear glasses · Camera: medium, slight push in · **Sound:** hushed interior, footsteps

**S5 · 4s · The call** ⚠️ *the pre-lap begins here*
```
Close-up on the tarmac. The woman lifts a phone to her ear. She listens. Her expression drops
into sharp alarm for a single beat. Low golden sun across her face.
```
`@pilot` · Camera: close-up, static · **Framing: chest-up**
**Sound:** ⚠️ **rotor noise begins bleeding in here, before any helicopter is on screen**

**S6 · 4s · Abandon everything**
```
The carry-on suitcase drops onto the tarmac and topples over, rolling. The woman is already
sprinting away from it toward a hangar, moving left to right past a waiting black car. A driver
stands frozen watching her go.
```
`@pilot` · Camera: tracking left to right · **Sound:** case hitting ground, running footsteps

**S7 · 5s · The hangar**
```
The woman sprints into an open hangar past a row of parked aircraft toward a military
helicopter. She ducks under the rotor blades without slowing. Golden light floods in behind her
through the hangar mouth.
```
`@pilot` · Camera: tracking behind her · **Sound:** footsteps echoing, metal, rising rotor

---

### ACT II — CONVERGENCE — 0:28–0:49

**S8 · 4s · Spool up**
```
Inside a helicopter cockpit. A woman's hands move fast across overhead switches and throttle.
Rotors begin turning outside the canopy. Burning orange sunset reflects across the glass. She
pulls a headset on.
```
`@pilot` · no sunglasses · Camera: close on hands, then tilt up to her face
**Sound:** switches, igniters, rotors building

**S9 · 3s · Launch**
```
A military helicopter lifts off from the tarmac, dips its nose, and accelerates away toward the
Manhattan skyline on the horizon. Low golden sun flares across the lens.
```
Camera: wide, static, aircraft moving away · **Sound:** rotor roar, then Doppler away

**S10 · 4s · Cornered**
```
A man walks into a bare concrete room in an unfinished building. The door swings shut behind
him. Three men in dark clothing stand waiting. He stops. His expression hardens as he
understands.
```
`@saidul` · sunglasses · Camera: medium wide, slow push in · **Sound:** door boom, then silence

**S11 · 6s · The fight** ⚠️ *v2: villains cast as white men in suits; 1v1 exchanges (numbers unreliable)*
```
Fast close-quarters fight in a concrete room. A fit man in a fitted black tactical jacket
fights a tall white man in a dark suit. He traps the attacker's wrist, drives an elbow into
his jaw, and twists the pistol out of his hand. The gun spins away across the concrete floor.
Fast, brutal, controlled. Handheld camera, golden window light, no gunshots.
```
`@saidul` · Camera: handheld tracking · **Sound:** cloth, impacts, breath. **No score.**
**Coverage plan:** the 6s beat is one 1v1 exchange; second exchange is its own shot if needed.

**S12 · 4s · Onto the roof**
```
The man backs out through a doorway onto a rooftop, two bodies on the floor behind him. A third
man follows him out and raises a pistol at him. Golden evening light, Manhattan skyline behind.
```
`@saidul` · Camera: tracking backward with him · **Sound:** wind returns

---

### ACT III — THE JUMP — 0:49–1:21

**S13 · 4s · The decision** *(pays off S1/S2)*
```
The man stands at the roof edge, the armed man in front of him. He tilts his head slightly as if
hearing something distant. Then he looks straight into the gunman's eyes and smiles.
```
`@saidul` · Camera: medium, slow push in · **Sound:** rotor rising fast underneath

**S14 · 3s · Confusion**
```
Close-up of the gunman's face behind his pistol. His confident expression falters into confusion.
Golden rim light.
```
Camera: close-up, static · **Sound:** rotor now loud

**S15 · 4s · The fall** ⚠️ *risky — v2 direction after v1 read floaty/goofy*
```
The man falls backward off the roof edge, body straight and controlled, arms slightly out,
jacket snapping in the wind. A slight closed-lip smirk, eyes locked on the rooftop above.
The fall accelerates, the building glass streaking upward past him, hard motion blur.
The camera falls with him.
```
`@saidul` · Camera: falling with subject, subject centered
**Sound:** ⚠️ **everything drops out — wind and heartbeat only**

**S16 · 5s · The roll** ⚠️ *risky — test early*
```
A military helicopter rises fast alongside a skyscraper and rolls hard onto its side, its open
cabin door facing upward toward the falling man. Golden sun behind it, city far below.
```
Camera: wide, following the aircraft · **Sound:** still suppressed, rotor thump felt not heard

**S17 · 4s · The catch** ⚠️⚠️ **HIGHEST RISK — cut across it, do not show mid-air contact**
> Generate as **two shots with a hard cut between them.** We never see the catch itself.
> This is how Bourne and MI cut impossible physics — and it is far more reliable.
```
17a (2s): The falling man drops toward the open side door of the banked helicopter, filling frame.

17b (2s): Hard cut. A palm SLAMS onto the helicopter doorframe. A woman's hand shoots in and
YANKS his forearm inward — one violent jolt, hard stop. Fast and brutal, cut on the impact.
```
`@saidul` `@pilot` · Camera: 17a falling POV-adjacent, 17b tight on hands
**⚠️ Violence grammar, not romance grammar** — no lingering hold, no soft framing. Cut early.
**Sound:** ⚠️ **hard impact — then full rotor roar floods back in**

**S18 · 5s · On the skid**
```
A man stands on the landing skid of a flying helicopter, one hand gripping the doorframe, wind
hammering his jacket and hair. The city rolls past far below him. He turns his head to look into
the cabin.
```
`@saidul` · Camera: exterior wide, tracking with aircraft · **Sound:** rotor, wind, fabric

**S19 · 4s · The look** *(emotional payoff — the last beat that matters)*
```
Inside the helicopter, a woman at the controls turns her head and looks at him. She holds it a
beat, then breaks into a wide disbelieving smile and shakes her head slightly. Warm golden light
fills the cabin.
```
`@pilot` · Camera: medium close-up from his eyeline · **Framing: chest-up**
**Sound:** rotor softens under, score arrives

**S20 · 3s · Away**
```
Extreme wide shot. A helicopter banks away between skyscrapers into the low golden sun, becoming
a silhouette against the Manhattan skyline.
```
Camera: locked wide · **Sound:** score peaks → cut to black

---

## 2b. ⭐ PRODUCTION PIPELINE v2 — MICRO-SHOT ASSEMBLY (2026-08-09, supersedes single-take generation)

**Why:** v1–v3 generated 3–6s continuous takes and every "AI slop" artifact (morphy turns, floaty
physics, vanishing characters) came from asking one generation to sustain multiple state changes.
Saidul's reference bar (his fight video + 4 Seedance showcases) is built from **1.5–3s cuts, one
action each, assembled**. Films are edited; that is the fix.

**The pipeline per cut:**
1. **KEYFRAME FIRST** — generate a still (Kling Image w/ elements, ~1–3 cr) for the cut's first
   frame. Stills lock identity, wardrobe, composition, light. Iterate cheap. **Saidul approves the
   keyframe board BEFORE any video credits are spent.**
2. **ANIMATE** — image-to-video from the approved keyframe, 2–3s, ONE motion instruction only
   ("he tips backward", "her hand clamps the forearm"). No compound actions, no turns + falls + smirks
   in one clip.
3. **CHAIN** — where continuity matters, last frame of cut N = start frame of cut N+1.
4. **CUT ON ACTION** — state changes happen ACROSS cuts, never inside one (villain grabs → CUT →
   hands-only wrist-twist insert → CUT → gun clatters on floor). Hands-only inserts are cheap and
   always look real.
5. **REUSE licensed footage** — Saidul's existing 15s rooftop fight (saidul-fight-scene.MOV) is
   approved for reuse: harvest its wide/fast cuts for the fight sequence; generate only new close-up
   inserts (hero-look) to intercut.
6. **ASSEMBLE** in ffmpeg: hard cuts, 24fps conform, pacing to sound design.

**Physics rule:** a fall/impact reads real when EDITED across 3 cuts (leave the edge → face insert
with world streaking → wide accelerating away), never when simulated in one take.

**Prompt grammar (from the reference showcases):** one line, logline form —
`[character look] + [ONE event] + [camera behavior] + [light] + [tone tag]`
e.g. "...The camera pushes in from a wide silhouette to an extreme close-up... Golden hour light,
action-thriller tone, cinematic widescreen framing."

**The signature catch (Saidul's original, restored) — 3 cuts:**
- C1 (2s, top-down through the rolled helicopter's open door): he drops INTO frame toward the cabin.
- C2 (1.5s, interior): he plummets THROUGH the cabin toward the far open door — her hand shoots in
  and CLAMPS his forearm. Hard stop at frame edge. Jaw clenched, mouth closed.
- C3 (2s, exterior): his body swings below the sideways door, held by one arm, as the helicopter
  levels. City far below, golden hour.

## 3. PRODUCTION ORDER — do not deviate

Per `CLAUDE.md`: hardest shot first, one variable at a time, prototype cheap.

### Phase A — Elements (before any shot)
1. **@saidul element** — main: `saidul-3.jpg` (front, clear face). Supplementary: `saidul-2.jpg`
   (3/4 profile), `saidul-1.jpg` (front close-up). Optionally a clean sunglasses frame extracted from
   `saidul-fight-scene.MOV`.
2. **@pilot element** — main: `pilot-ref-1.jpg`. **Only one photo exists** → use Kling's **AI multi-view
   completion** (3 free uses/day for members) to generate additional angles. Consistency will be weaker
   than Saidul's; compensate with tighter framing and shorter holds.
3. Element creation is **free**. Do this first, always.

### Phase B — Risk tests (~150 credits, 720p)
Generate **only these three**, in this order:
1. **S17b** — the doorframe catch. If two-person contact fails, the whole ending needs redesign.
2. **S15** — the backward fall with camera following.
3. **S11** — the fight choreography.

**STOP and report to Saidul after Phase B.** If any fail, redesign before spending further.

### Phase C — Prototype pass
All 20 shots at **720p silent** (30 cr per 5s). Assemble a rough cut in ffmpeg. Check pacing and
continuity before any 1080p spend.

### Phase D — Final pass
Re-generate approved shots at **1080p silent** (40 cr per 5s). Extract frames to verify.

### Phase E — Post (local, free)
ffmpeg assembly · sound design (ElevenLabs SFX: rotor, impacts, wind) · score · the audio pre-lap
in S5 · final grade.

---

## 4. RISK REGISTER

| Shot | Risk | Mitigation |
|------|------|-----------|
| S17 | Mid-air catch — complex physics, two-subject contact | **Already redesigned**: cut across it, never show contact |
| S15 | Falling body with tracking camera | Test first. Fallback: static camera, he drops out of frame |
| S16 | Helicopter roll | Fallback: show it already banked rather than rolling |
| S11 | Multi-person fight | Fallback: split into 2 × 3s single-exchange shots |
| All @pilot | One reference photo → identity drift | AI multi-view completion; tighter framing; shorter holds |
| S3–S9 | the pilot full-body shots | Standing framing locks in §1. Motion, three-quarter, jacket closed |

**Known model weaknesses** (`12-kling-prompting.md`): numbers are unreliable — don't specify "three
attackers" and expect exactly three. Complex physics (thrown/bouncing objects) fails. Deviating far
from a start frame triggers an unwanted camera cut.

---

## 5. WHAT "DONE" MEANS
- Every shot passes the six failure modes in `CLAUDE.md` §3
- the pilot's portrayal constraints hold in **every single frame** — this is a correctness requirement
- The first two seconds are arresting on their own
- Cost logged in `cost-log.md`; lessons appended to `LESSONS.md`
