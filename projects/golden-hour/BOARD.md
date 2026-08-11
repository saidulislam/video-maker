# GOLDEN HOUR — The Board (Phase C, micro-shot pipeline v2)

**Built 2026-08-08.** Decomposes SPEC.md's 20 shots into 1.5–3s single-action cuts per SPEC §2b.
Every cut gets a keyframe still FIRST (IMAGE 3.0 Omni, 2K, 16:9, 2 candidates ≈ 4 cr). **Saidul
approves the keyframe board before any video credit is spent.** Then each approved keyframe is
animated I2V, 1.5–3s, ONE motion instruction.

**Total: 40 cuts** (37 to generate + 3 harvested from `saidul-fight-scene.MOV`) ≈ 87s raw → ~75–80s cut.
Keyframe budget: ~37 gens × 4 cr ≈ **148 cr (~$1.60)**. Video prototype pass later: ~470 cr at 720p.

---

## Standing blocks (paste verbatim)

**HERO LOOK (every Saidul cut) — emblem REMOVED per Saidul 2026-08-08:**
> A fit, athletic South Asian man with broad shoulders, sharp and stylish, full dark beard lightly
> greying, short cropped black hair, plain fitted black tactical jacket, tailored and zipped, no
> emblem and no logo on it, slim dark indigo jeans, clean black boots.

**HELICOPTER (every exterior helicopter cut):** attach the **@blackhawk element** (built from
C17-a/C31-a/C32-a) and write "the black military helicopter" — bare "a helicopter" drifts to
random civilian airframes.

Glasses: clear black rectangular glasses in museum cuts (C06–C08); **dark sunglasses from C01 and
all rooftop/fall cuts**. Smile = "slight closed-lip smirk, mouth closed" ONLY. Effort = "jaw
clenched, mouth closed."

**PILOT LOOK (every pilot cut):**
> [Pilot character — appearance locked via reference photo; personal description omitted
> from this public repo.] Wardrobe: black high-neck long-sleeve top under a fitted black jacket,
> zipped closed, black trousers, black boots.

Sunglasses on tarmac (C05–C12); off from cockpit (C16) onward. Framing locks per SPEC §1: close-ups chest-up; full body only medium-wide or wider and always
in motion. Frame for competence.

**VILLAINS:** tall white men in dark suits, short hair. Never Saidul's features.

**STILL SUFFIX (every keyframe prompt):**
> Warm golden hour light, low sun. Anamorphic widescreen, fine film grain, cinematic color grading.
> Photoreal live action. No text, no logos, no watermarks. Cinematic widescreen, action-thriller tone.

**ANTI-FLOAT (any fast-motion animate step):** state acceleration + streaking + hard motion blur.

---

## CUT LIST

Format — **ID (SPEC shot · duration)** · elements · framing
**KF:** keyframe still prompt (add STILL SUFFIX; add HERO/PILOT LOOK as marked)
**ANIM:** the ONE motion for the I2V step

### COLD OPEN

**C01 (S1 · 3s)** · @saidul · low angle, static · sunglasses
KF: Action film still: low angle from below, HERO LOOK stands with his heels at the very edge of a skyscraper roof, Manhattan far below in golden evening light, wind pressing his jacket against his frame, dark sunglasses.
ANIM: Wind tears at his jacket and trouser legs; he breathes hard; camera holds.

**C02 (S2a · 1.5s)** · @saidul · medium close-up, static
KF: Action film still: medium close-up, a pistol held in a suited arm rises into the left edge of frame aimed at HERO LOOK, golden backlight rims his shoulders, dark sunglasses.
ANIM: The pistol rises steadily into frame and stops, aimed.

**C03 (S2b · 1.5s)** · @saidul · close-up, slight push-in
KF: Action film still: close-up of HERO LOOK looking straight down a gun barrel, a slight closed-lip smirk forming, mouth closed, golden backlight, dark sunglasses.
ANIM: He slowly forms a slight closed-lip smirk; camera pushes in slightly. → CUT TO BLACK, title in post.

### ACT I — THE CALL

**C04 (S3a · 2s)** · no elements · wide
KF: A white private jet on an airport tarmac at golden hour, airstair lowering, engines winding down, heat shimmer, low golden sun behind it.
ANIM: The airstair lowers to the ground; heat shimmer rises.

**C05 (S3b · 3s)** · @pilot · medium-wide, slow dolly in · sunglasses, in motion
KF: Action film still: medium-wide, PILOT LOOK in dark sunglasses stepping down a private jet airstair carrying a small black carry-on suitcase, unhurried and confident, golden hour tarmac.
ANIM: She walks down the stairs and onto the tarmac, confident, unhurried.

**C06 (S4a · 2s)** · @saidul · medium, slight push-in · clear glasses
KF: Action film still: inside a grand natural history museum hall, HERO LOOK with clear black rectangular glasses stands beneath an enormous suspended blue whale model, looking up, warm late-afternoon light through tall windows.
ANIM: He gazes up at the whale; camera pushes in slowly.

**C07 (S4b · 1.5s)** · @saidul · medium
KF: Action film still: a stranger in a grey coat brushes past HERO LOOK in a museum hall, shoulders touching, motion blur on the stranger, HERO LOOK's head beginning to turn.
ANIM: The stranger brushes past him and walks out of frame.

**C08 (S4c · 1.5s)** · no elements · hands-only insert
KF: Close-up insert: a man's open hand holding a folded white card, museum floor soft-focus below, warm interior light. Five distinct fingers.
ANIM: The fingers close slightly around the card.

**C09 (S5a · 2s)** · @pilot · close-up chest-up, static · sunglasses
KF: Action film still: close-up chest-up, PILOT LOOK in dark sunglasses lifting a phone to her ear on a golden-hour tarmac, low sun across her face, listening.
ANIM: She listens, still; a small tension enters her jaw.

**C10 (S5b · 2s)** · @pilot · close-up chest-up, static
KF: Action film still: close-up chest-up, PILOT LOOK with phone at her ear, her expression dropped into sharp alarm, lips parted, low golden sun across her face.
ANIM: Her expression drops into sharp alarm for a single beat. *(Rotor pre-lap starts here in post.)*

**C11 (S6a · 1.5s)** · no elements · insert
KF: Action film still: a small black carry-on suitcase mid-fall above tarmac asphalt, toppling, golden hour, shallow depth of field.
ANIM: The suitcase hits the tarmac and topples over, rolling once. Hard contact shadow.

**C12 (S6b · 2.5s)** · @pilot · medium-wide tracking L→R · in motion
KF: Action film still: medium-wide, PILOT LOOK sprinting left to right across a tarmac past a waiting black car, a suited driver standing frozen watching her, golden hour, motion blur on her stride.
ANIM: She sprints past the car left to right, accelerating, hard motion blur; the driver stays frozen.

**C13 (S7a · 2.5s)** · @pilot · tracking behind, medium-wide
KF: Action film still: from behind, PILOT LOOK sprinting into an open hangar past a row of parked aircraft toward a military helicopter, golden light flooding through the hangar mouth around her silhouette.
ANIM: She sprints deeper into the hangar toward the helicopter, camera tracking behind her.

**C14 (S7b · 2s)** · @pilot · medium-wide
KF: Action film still: PILOT LOOK ducking low under the drooping rotor blades of a military helicopter inside a hangar, mid-stride, golden backlight.
ANIM: She ducks under the rotor blades without slowing.

### ACT II — CONVERGENCE

**C15 (S8a · 2s)** · no elements · hands-only insert
KF: Close-up insert inside a helicopter cockpit: a woman's hands moving across overhead switches and throttle, burning orange sunset reflected across the canopy glass. Five distinct fingers on each hand.
ANIM: Her hands flip three overhead switches in sequence, fast and sure.

**C16 (S8b · 2s)** · @pilot · close-up, tilt up · no sunglasses
KF: Action film still: close-up, PILOT LOOK in a helicopter cockpit pulling a pilot headset over her ears, orange sunset burning across the canopy behind her, focused eyes.
ANIM: She pulls the headset on and looks up through the canopy.

**C17 (S9 · 3s)** · no elements · wide, static
KF: A military helicopter lifting off a tarmac at golden hour, nose beginning to dip, Manhattan skyline on the horizon, low sun flaring across the lens.
ANIM: It lifts, dips its nose, and accelerates away toward the skyline, rotor blur.

**C18 (S10a · 2s)** · @saidul · medium-wide · sunglasses
KF: Action film still: HERO LOOK in dark sunglasses walking into a bare concrete room in an unfinished building, a heavy door swinging shut behind him, golden window light in hard shafts.
ANIM: The door swings shut behind him; he stops.

**C19 (S10b · 2s)** · @saidul · medium-wide, slow push-in
KF: Action film still: three tall white men in dark suits standing waiting in a bare concrete room, golden window light behind them, HERO LOOK's shoulder in the foreground edge of frame.
ANIM: The men stand still; camera pushes in slowly. *(Number may vary — take 2–3, cut fast.)*

### THE FIGHT (S11 · ~6s assembled)

**H1–H3 (harvest · ~3–4s total)** · from `saidul-fight-scene.MOV` — extract the wide/fast exchanges
at assembly. No generation. *(ffmpeg pass during contact-sheet step: pull the 3 strongest ≤1.5s cuts.)*

**C20 (S11a · 1.5s)** · no elements · hands-only insert, handheld
KF: Close-up insert: two hands trapping a suited man's wrist holding a pistol, knuckles tight, concrete room, golden window light, hard shadows. Five distinct fingers on the gripping hand.
ANIM: The grip twists the wrist hard; the pistol starts to come loose. Fast, brutal.

**C21 (S11b · 1.5s)** · @saidul · medium, handheld · sunglasses
KF: Action film still, frozen mid-motion: HERO LOOK driving an elbow into the jaw of a tall white man in a dark suit, concrete room, golden window light, hard motion blur on the strike, jaw clenched, mouth closed.
ANIM: The elbow lands; the villain's head snaps aside; hard motion blur. Fast, brutal, controlled.

**C22 (S11c · 1.5s)** · no elements · floor insert
KF: A black pistol spinning across a bare concrete floor, golden window light raking long shadows, motion blur on the spin.
ANIM: The pistol spins away across the floor and stops.

**C23 (S12a · 2s)** · @saidul · tracking backward · sunglasses
KF: Action film still: HERO LOOK backing out through a doorway onto a rooftop, two suited bodies on the concrete floor behind him, golden evening light, Manhattan skyline beyond.
ANIM: He backs through the doorway onto the roof, eyes on the room.

**C24 (S12b · 2s)** · no elements (villain only) · medium
KF: Action film still: a tall white man in a dark suit stepping out of a rooftop doorway raising a pistol, golden evening light, Manhattan skyline behind him.
ANIM: He steps out and raises the pistol to aim. *(→ we are back at C01/C02.)*

### ACT III — THE JUMP

**C25 (S13a · 2s)** · @saidul · medium · sunglasses
KF: Action film still: HERO LOOK at the roof edge facing an armed man, head tilted slightly as if hearing something distant, golden light, wind in his jacket.
ANIM: He tilts his head slightly, listening to something below.

**C26 (S13b · 2s)** · @saidul · close-up, slow push-in
KF: Action film still: close-up, HERO LOOK looking straight into the gunman's eyes with a slight closed-lip smirk, mouth closed, dark sunglasses reflecting golden sky.
ANIM: The smirk settles; camera pushes in slowly. *(Rotor rising fast underneath in post.)*

**C27 (S14 · 2.5s)** · no elements · close-up, static
KF: Action film still: close-up of a tall white man's face behind his aimed pistol, confident expression faltering into confusion, golden rim light.
ANIM: His confidence falters into confusion; a small eye-flick downward.

**C28 (S15a · 1.5s)** · @saidul · medium, static at the edge
KF: Action film still: HERO LOOK tipping backward off the roof edge, body straight, arms slightly out, heels leaving the lip, golden sky behind, dark sunglasses, slight closed-lip smirk.
ANIM: He tips backward past the point of no return and drops out of frame. Accelerating, hard motion blur.

**C29 (S15b · 1.5s)** · @saidul · face insert, falling with him
KF: Action film still: tight on HERO LOOK's face falling backward, slight closed-lip smirk, mouth closed, building glass streaking upward behind him, hard motion blur, golden light.
ANIM: The fall accelerates; glass streaks upward past him; jacket snaps in the wind.

**C30 (S15c · 2s)** · @saidul · wide, camera falls with him
KF: Action film still: wide, HERO LOOK in free fall beside a glass skyscraper, body straight and controlled, the building face streaking upward, city far below, golden haze.
ANIM: Camera falls with him; the building streaks up; the fall accelerates. Hard motion blur.
*(Phase B `S15-fall-v3.mp4` passed at hero bar — keep as competing take at assembly.)*

**C31 (S16a · 2.5s)** · no elements · wide, following
KF: A military helicopter climbing fast alongside a glass skyscraper at golden hour, rotor blur, city far below, low sun behind it.
ANIM: It climbs hard alongside the building, accelerating upward.

**C32 (S16b · 2.5s)** · no elements · wide
KF: A military helicopter rolled hard onto its side in mid-air beside a skyscraper, open cabin door facing up toward the sky, golden sun behind, city far below.
ANIM: It rolls hard onto its side, door presenting upward, and holds the bank.

### THE SIGNATURE CATCH (SPEC §2b, restored 3-cut)

**C33 (cut 1 · 2s)** · @saidul · top-down through the rolled door
KF: Action film still: top-down through the open side door of a sideways-rolled helicopter cabin, HERO LOOK falling INTO frame toward the cabin, arms in, jaw clenched, mouth closed, golden city haze far below.
ANIM: He drops into frame toward the open door, accelerating. Hard motion blur.

**C34 (cut 2 · 1.5s)** · @saidul @pilot · interior
KF: Action film still, frozen mid-motion: inside a helicopter cabin rolled fully sideways, both side doors open, golden city haze visible through them. The man in a fitted black tactical jacket plummets vertically through the cabin with hard motion blur, and the woman pilot's arm shoots across frame, her hand clamped around his forearm, arresting the fall. His jaw clenched, mouth closed. Warm orange golden hour light.
ANIM: He plummets through; her hand clamps his forearm; one violent jolt, hard stop at frame edge. Violence grammar, cut on impact.
*(2 candidates already generated last session — recover from Kling assets; 1 was strong.)*

**C35 (cut 3 · 2s)** · @saidul · exterior wide
KF: Action film still: exterior, a helicopter leveling out of a sideways bank, HERO LOOK's body swinging below the open door held by one arm, city far below, golden hour.
ANIM: His body swings below the door as the helicopter levels; he holds; the swing settles.

### RESOLUTION

**C36 (S18a · 3s)** · @saidul · exterior wide, tracking with aircraft
KF: Action film still: HERO LOOK standing on the landing skid of a flying helicopter, one hand gripping the doorframe, wind hammering his jacket, Manhattan rolling past far below, golden hour.
ANIM: Wind hammers his jacket and hair; the city rolls past; he holds steady.

**C37 (S18b · 2s)** · @saidul · medium from cabin
KF: Action film still: from inside the cabin, HERO LOOK on the skid turning his head to look in through the open door, wind-torn jacket, golden light behind him.
ANIM: He turns his head to look into the cabin.

**C38 (S19a · 2s)** · @pilot · MCU from his eyeline · chest-up, no sunglasses
KF: Action film still: medium close-up from the cabin door's eyeline, PILOT LOOK at the helicopter controls turning her head to look at camera, headset on, warm golden light filling the cabin, held beat.
ANIM: She turns her head and holds the look for a beat.

**C39 (S19b · 2s)** · @pilot · MCU, static
KF: Action film still: medium close-up, PILOT LOOK at helicopter controls breaking into a wide disbelieving smile, a small shake of the head beginning, warm golden light, headset on.
ANIM: She breaks into the smile and shakes her head slightly. *(Watch for teeth artifact — natural warm smile, not grimace.)*

**C40 (S20 · 3s)** · no elements · extreme wide, locked
KF: Extreme wide shot: a helicopter banking away between Manhattan skyscrapers into the low golden sun, becoming a silhouette, warm haze.
ANIM: It banks away into the sun and shrinks to a silhouette. *(Score peaks → cut to black.)*

---

## Generation settings (every keyframe)
IMAGE 3.0 Omni · 2K · 16:9 · 2 outputs (≈4 cr) · attach elements as listed · elements attach FIRST,
then prose refers to "the man"/"the woman" (the @ flow consumes text). Native-audio toggle is
irrelevant for stills but **must be OFF for every later video step**.

## Approval gate
Board complete → contact sheet to Saidul → he approves/kills per cut → ONLY then animate approved
keyframes (720p silent prototypes first). No video generation before approval.

---

## VERDICTS (my review, 2026-08-08 — Saidul has final say)
Sheets: `board/SHEET-1..3.jpg` (first pass) · `SHEET-4-regens.jpg` · `SHEET-5..6.jpg` (emblem-free
+ blackhawk pass). All Saidul picks below are from the emblem-free pass unless noted.

**Recommended picks (✅ ready to animate):**
C01v3-a · C02v2-a · C03v3-b · C04-a · C05-a · C08-a · C09-a · C11-a · C12-a · C13-a · C14-a ·
C15-b · C16-b · C17-a · C18v2-b · C19v2-a · C21v2-a · C22-b · C23v2-b · C24-a · C27-a · C30v2-a ·
C31-a · C32-a · **C34v3-b (THE CATCH — hands-only insert, no faces)** · C37v3-a · C38-a · C39-a ·
C40v2-a

**Usable with caveat (⚠️):**
- C06v2x-a — whale reads slightly toy-like; museum interior differs from C07's gallery room
- C07v2-b — gallery, not the whale hall (cut-to-cut continuity acceptable, different room)
- C10-a — golden light weak (indoor-ish); alarm expression is right
- C20-b — reads as struggle-over-gun more than wrist-trap; fine cut fast
- C26v2-a — sunglasses render amber-tinted, not black rectangular
- C28v2-a — mid-air frame; use C01v3-a as the start frame and this as the mid-tip reference
- C33v2-b — visually stunning top-down; verify fall direction reads "toward the door" when animated
- C36v3-b — him on the skid good; airframe partially drifts Huey-ish

**Not solved (❌ — do not animate yet):**
- C25 — v2-a villain holds a rifle (should be pistol); v2-b has no weapon. One more regen needed.
- C29 — both v2s render clear glasses instead of dark sunglasses on the falling face insert.
  Fallback: v1 C29-b (sunglasses correct; chest barely in frame so the old emblem is unobtrusive).
- C35 — all attempts float or double the face. Consider cropping C35v2-b, or redesign the beat
  (cut from C34 impact straight to C36 on-the-skid — the swing may not be needed).

**Emblem:** REMOVED from every recommended pick (v1 picks listed above are cuts where the chest
is out of frame or emblem-free: verify at animate time).
**Helicopter:** @blackhawk element created (Items) from C17-a/C31-a/C32-a — attach on every
exterior helicopter shot in the video stage too.
