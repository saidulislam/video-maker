# GOLDEN HOUR — 180-Second Trailer Master Plan (Higgsfield / Seedance manual generation)

> 🏁 **PICTURE LOCKED 2026-08-09: `projects/golden-hour/GOLDEN-HOUR-FINAL.mp4` (2:39.9, 720p,
> scored, no title card).** All chunks below were generated and cut per Saidul; see `cost-log.md`
> for every verdict and `LESSONS.md` for the wrap. This document is now the production record +
> the recipe for any future 1080p finals pass.

**Written 2026-08-09.** Supersedes the 75s runtime in SPEC.md per Saidul's restated original brief:
a **2–3 minute Hollywood-style, award-winning, mind-blowing intense trailer.** This plan delivers
exactly 180 seconds in **13 chunks of 12–14s**, each generated as ONE Seedance multi-shot prompt with
internal cuts, **no shot longer than 2 seconds**, native **diegetic SFX only** (score added at stitch),
stitched in ffmpeg afterward.

**The brief (Saidul, verbatim intent):** Saidul and the pilot are secret agents. She returns from
business travel on a private jet, walks the tarmac with her carry-on, gets the call to save him —
completely unprepared. About to get in the car, she abandons the carry-on, sprints to a hangar,
takes a military helicopter to downtown NYC. He is at the Natural History Museum, gets tricked into
going downtown, finds himself cornered in a room, fights his way out — no shots fired, staying cool.
On the building's edge, a villain ready to pull the trigger, he hears her helicopter rising below —
and falls backward, smiling, looking the villain in the eyes. As he falls, she rolls the helicopter
sideways so he drops in through one door — about to fall straight through and out the other side —
and she catches him mid-pass-through. Then: he stands on the skid, holding the doorframe. She looks
at him — can't believe they did this and they're alive — and smiles. Purpose: show people how
powerful AI has become and make them want to try it.

---

## 0. HOW TO USE THIS DOCUMENT (read once, follow every time)

1. **Platform & model:** Higgsfield web UI → **Seedance 2.0**, multi-shot. 16:9. Set bitrate High
   if offered.
2. **Two passes:** generate every chunk at **720p first** to validate; re-run approved prompts at
   **1080p** for finals. Re-check faces after the resolution upgrade (1080p reveals what 720p hides).
3. **Audio:** native audio **ON**, but every prompt ends with `no music, only raw diegetic SFX` —
   the score is one continuous piece laid over the stitched film, never generated per chunk.
4. **References (attach to EVERY chunk that features them):**
   - `@saidul` → `seed-samples/saidul-3.jpg` — **front-facing** (v5 lesson: front photo = identity
     holds; 3/4 or side photos drift). Optionally add `saidul-1.jpg` (front close-up).
   - `@pilot` → `seed-samples/pilot-ref-1.jpg`.
   - `@heli` → the 2–3 approved helicopter keyframes (C17-a / C31-a / C32-a from the board harvest) —
     same images on every helicopter chunk, or the airframe drifts to random civilian types.
   - Keep reference tag names identical across all chunks.
5. **Generation order = risk order, not story order:** **CH12 (the catch) → CH11 (the fall) →
   CH8 (the fight) → everything else.** If the hardest three can't be made to work, we redesign
   before funding the rest.
6. **Paste the standing blocks verbatim.** Never paraphrase, trim, or "improve" a cast line —
   identical strings across chunks are what hold identity, wardrobe, and tone. Every drifted word
   is a variable handed back to the model.
7. **Verify each result by watching the whole clip** — artifacts surface at frames 3–7 and again at
   the 5–8s mark. Check: faces, hands/contact points, physics (no float), camera obeying the shot
   list, teeth (never visible on Saidul), the pilot's framing locks.
8. **Log every generation** in `cost-log.md` (attempts, credits, result) and append lessons to
   `LESSONS.md`. Sanity-check the credit cost shown on the Generate button before clicking.
9. **Title cards are post:** `GOLDEN HOUR` and `4 HOURS EARLIER` are added at stitch over black —
   never generated (in-model text garbles).
10. **The reference fight video** (`seed-samples/saidul-fight-scene.MOV`) is approved for reuse:
    harvest its strongest ≤1.5s cuts as extra fight coverage to intercut inside CH8–CH9 at assembly.

---

## 1. CONTINUITY BIBLE — standing blocks (paste verbatim)

### P1 — SAIDUL (every chunk he appears in)
```
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Composed and dangerous. 100% matches @saidul;
identity, face and wardrobe locked.
```
- Sunglasses in **every** shot, all scenes including the museum (eyewear lock, 2026-08-09).
- **Teeth are NEVER visible.** Smile = `a slight closed-lip smirk, mouth closed`.
  Effort = `jaw clenched, mouth closed`.
- **THE DELIBERATE STUNT RULE (Saidul, 2026-08-09): P1 is NEVER scared.** Every jump, fall, or
  leap is a planned, deliberate move — calm, controlled, precise, like a professional stuntman
  executing a rehearsed routine. Never accidental, never flailing, never panicked: no wide eyes,
  no open-mouth fear, no scrambling limbs. Write jumps as *chosen actions on his own terms*
  ("he steps off", "he tips backward deliberately"), never as mishaps. Applies to every prompt
  that shows him jumping, falling, or landing.
- **THE DIVE (Saidul, 2026-08-09):** his signature fall is a **head-first stuntman's dive angled
  away from the building** — inverted, arched, controlled, like a professional high-altitude
  stuntman — never a flat backward drop, never feet-first, never tumbling. (Reference feel:
  Spider-Man's dive / the MI rooftop jumps — but NEVER name those franchises in a prompt; IP
  names pull copyrighted imagery. Write it as stunt language.)
- **HELICOPTER PROXIMITY:** beside a building the helicopter flies **tight to the tower — close
  enough to feel reckless, rotor tips always keeping a clear margin from the glass.** Never
  touching, never comfortably far.
- **THE ALL-SOLO RULE (learned 2026-08-09, 136 cr):** a falling body and the helicopter (two
  independently-moving subjects) **never share a frame** — the model freezes one and you get
  mid-air hovering. Every shot is single-subject; convergence exists only in the edit. State it
  in the prompt: "The man and the helicopter NEVER appear in the same shot." Give jumps a
  physical cause (a run-up, a push-off) — "falls" without cause render floaty.

### P2 — PILOT (every chunk she appears in)
```
P2: [Pilot character — appearance locked via reference photo; personal description omitted from this public repo.] Black high-neck long-sleeve top
under a fitted black jacket, zipped closed; black trousers, black boots. 100% matches @pilot;
identity, face and wardrobe locked.
```
- `black rectangular sunglasses` on the tarmac (CH2, CH4, CH5); **no sunglasses from the cockpit
  onward** (CH6, CH11, CH12, CH13).
- **Framing locks (hard constraints, every shot):** close-ups are chest-up; full body only medium-wide or wider **and always in motion**. Frame her for **competence**: hands on controls, running, eyes, decisions.

### THE VILLAIN (lead — CH1, CH9, CH10)
```
V1: A tall white man in a charcoal suit, short sandy hair, clean-shaven, pale grey eyes, black
pistol. Never resembles P1.
```
### HENCHMEN (CH7, CH8)
```
Tall white men in dark suits, short hair, clean-shaven. Never resembling P1.
```

### THE HELICOPTER (every helicopter chunk: CH5, CH6, CH9, CH11, CH12, CH13)
```
The black military utility helicopter: Black Hawk-class silhouette, matte black, four-blade main
rotor, two open side cabin doors. 100% matches @heli; airframe design locked in every shot.
```
Never write bare "a helicopter" — it drifts to random civilian airframes.

### LOCATIONS (verbatim line per location, reused across chunks)
```
TARMAC: a wide private-airfield tarmac at golden hour, low warm sun, heat shimmer off the
asphalt, a white private jet, distant hangars.

MUSEUM: a grand natural history museum hall, an enormous blue whale model suspended from the
ceiling, warm late-afternoon light through tall windows.

ROOM: a bare concrete room high in an unfinished skyscraper, raw pillars, hanging plastic
sheeting, golden light in hard shafts through glassless window openings.

ROOF: the flat gravel rooftop of a glass skyscraper, low golden sun, full Manhattan skyline
panorama, hard wind.
```

### STYLE HEADER (opens every prompt; premise changes per chunk)
```
Montage, multi-shot action-thriller cinema — [CHUNK PREMISE], built around a gripping 2-second
hook. Photoreal live action. Golden hour, warm low sun throughout. Anamorphic widescreen, fine
film grain, 35mm film quality, professional color grading, sharp focus, natural motion blur,
ARRI ALEXA aesthetic. Cuts ONLY at the specified points; the camera never cuts on its own.
```

### GLOBAL CONSTRAINTS (closes every prompt)
```
CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. No gunshots ever — no
pistol fires in any shot. Rigid-body physics, real mass and inertia, correct contact shadows;
fast motion always accelerates with hard motion blur, never floats. No warping or melting
geometry, no design drift, no plastic CGI gloss. Exact person count per shot as written — no
extra people. No music, only raw diegetic SFX.
```

---

## 2. MASTER BEAT MAP — 0:00 → 3:00

| Chunk | Time | Len | Shots | Content | Who |
|-------|------|-----|-------|---------|-----|
| CH1 | 0:00–0:14 | 14s | 8 | COLD OPEN — the edge, the gun, the smirk → black + TITLE | P1, V1 |
| CH2 | 0:14–0:28 | 14s | 7 | *(post: "4 HOURS EARLIER")* Jet lands, the pilot walks the tarmac | P2 |
| CH3 | 0:28–0:42 | 14s | 8 | Museum — the brush-past, the card, downtown | P1 |
| CH4 | 0:42–0:56 | 14s | 8 | THE CALL — her alarm ⟂ him entering the trap | P2, P1 |
| CH5 | 0:56–1:10 | 14s | 8 | Carry-on drops — the sprint — the hangar — into the cockpit | P2 |
| CH6 | 1:10–1:24 | 14s | 8 | Spool-up and liftoff toward Manhattan | P2, heli |
| CH7 | 1:24–1:38 | 14s | 8 | Cornered — door booms shut, three suits, first swing | P1, henchmen |
| CH8 | 1:38–1:52 | 14s | 8 | THE FIGHT — wrist-trap, disarm, elbow, pillar slam | P1, henchmen |
| CH9 | 1:52–2:06 | 14s | 8 | Onto the roof — heels at the lip — rotor rising below | P1, V1, heli |
| CH10 | 2:06–2:20 | 14s | 8 | THE SMILE — payoff of CH1 — he tips backward | P1, V1 |
| CH11 | 2:20–2:34 | 14s | 8 | THE FALL ⟂ she climbs and ROLLS the helicopter | P1, P2, heli |
| CH12 | 2:34–2:48 | 14s | 8 | THE CATCH — through one door, caught mid-pass-through | P1, P2, heli |
| CH13 | 2:48–3:00 | 12s | 7 | On the skid — the look — her smile — away into the sun | P1, P2, heli |

**Structure notes:** CH1 is a cold open teasing the climax and cuts to black *before* the fall —
CH10 returns to the same moment with context and pays it off. CH9-S5 (grit spilling off the roof
lip) deliberately mirrors CH1-S3. The rotor sound pre-lap (her thread bleeding into his) is built
at stitch, but shots are designed for it.

---

## 3. THE 13 CHUNK PROMPTS

Each chunk: **ATTACH** (references) · **PASTE** (the full prompt) · **STITCH** (in/out continuity)
· **WATCH FOR** (known failure modes from LESSONS.md).

---

### CH1 · 0:00–0:14 · COLD OPEN — "The Edge"

**ATTACH:** `@saidul` (saidul-3.jpg front + saidul-1.jpg close-up)

```
Montage, multi-shot action-thriller cinema — a lone man at the very edge of a skyscraper roof at
golden hour, a pistol rising to face him, built around a gripping 2-second hook. Photoreal live
action. Golden hour, warm low sun throughout. Anamorphic widescreen, fine film grain, 35mm film
quality, professional color grading, sharp focus, natural motion blur, ARRI ALEXA aesthetic.
Cuts ONLY at the specified points; the camera never cuts on its own.

CAST
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Composed and dangerous. 100% matches @saidul;
identity, face and wardrobe locked.
V1: A tall white man in a charcoal suit, short sandy hair, clean-shaven, pale grey eyes, black
pistol. Never resembles P1.

LOCATION: the flat gravel rooftop of a glass skyscraper, low golden sun, full Manhattan skyline
panorama, hard wind.

SHOT LIST
Shot 1 (0.0–2.0s): Extreme wide aerial over Manhattan in golden haze, one rooftop below, a tiny
lone figure standing at its edge. Camera drifts slowly forward. Audio: high wind, the city
humming far below.
Shot 2 (2.0–4.0s): Low angle from the rooftop gravel: P1 stands with his heels at the very lip
of the roof, wind tearing at his jacket and trouser legs. Camera static. Audio: hard wind gusts,
fabric snapping.
Shot 3 (4.0–5.5s): Insert: his black boots at the roof lip, loose grit trickling off the edge
and falling away into the void. Audio: grit skittering, wind.
Shot 4 (5.5–7.5s): Reverse medium shot: V1's black pistol rises steadily into the left edge of
frame, aimed at P1's chest, V1 blurred behind it. Audio: leather glove creak, the hammer cocking.
Shot 5 (7.5–9.5s): Close-up: P1 looks straight down the barrel and a slight closed-lip smirk
forms, mouth closed. Camera pushes in slowly. Audio: his one calm breath; the wind drops away.
Shot 6 (9.5–11.0s): Extreme close-up on P1's dark sunglasses: the armed man and the golden sky
reflected in the lenses. Audio: near silence, a single heartbeat.
Shot 7 (11.0–13.0s): Extreme close-up: V1's finger tightening on the trigger, knuckle whitening
— it never fires. Audio: the slow metal creak of the trigger, heartbeat rising.
Shot 8 (13.0–14.0s): Fast whip-tilt from P1's boots down the sheer glass face of the building to
the streets impossibly far below. Audio: a rushing wind howl, cut to silence.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. No gunshots ever — no
pistol fires in any shot. Rigid-body physics, real mass and inertia, correct contact shadows;
fast motion always accelerates with hard motion blur, never floats. No warping or melting
geometry, no design drift, no plastic CGI gloss. Exact person count per shot as written — no
extra people. No music, only raw diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** ends on the whip-tilt → hard cut to black → `GOLDEN HOUR` title card (post) →
`4 HOURS EARLIER` → CH2.
**WATCH FOR:** teeth on the smirk (Shot 5) — reject any take with visible teeth. V1 inventing a
gunshot. The model cutting to a reverse of V1's face (off-screen-actor invention) — the shot list
keeps him behind the pistol on purpose.

---

### CH2 · 0:14–0:28 · "Arrival"

**ATTACH:** `@pilot` (pilot-ref-1.jpg)

```
Montage, multi-shot action-thriller cinema — a private jet lands at golden hour and a composed
professional woman walks the tarmac, built around a gripping 2-second hook. Photoreal live
action. Golden hour, warm low sun throughout. Anamorphic widescreen, fine film grain, 35mm film
quality, professional color grading, sharp focus, natural motion blur, ARRI ALEXA aesthetic.
Cuts ONLY at the specified points; the camera never cuts on its own.

CAST
P2: [Pilot character — appearance locked via reference photo; personal description omitted from this public repo.] Black high-neck long-sleeve top
under a fitted black jacket, zipped closed; black trousers, black boots. Black rectangular
sunglasses. 100% matches @pilot; identity, face and wardrobe locked.

LOCATION: a wide private-airfield tarmac at golden hour, low warm sun, heat shimmer off the
asphalt, a white private jet, distant hangars.

FRAMING RULES: Close-ups on P2 are chest-up. Full body only at medium-wide or wider and always in motion. Frame her for competence.

SHOT LIST
Shot 1 (0.0–2.0s): Wide: the white private jet rolls to a stop on the tarmac, engines winding
down, low golden sun flaring behind it, heat shimmer rising. Audio: turbines spooling down.
Shot 2 (2.0–4.0s): The airstair lowers to the asphalt; P2 stands silhouetted in the cabin door.
Audio: hydraulic whine, wind.
Shot 3 (4.0–6.0s): Medium-wide tracking: P2 descends the airstair carrying a small black
carry-on, unhurried and confident. Audio: her shoes on the metal steps.
Shot 4 (6.0–7.5s): Insert: the carry-on's wheels touch the tarmac and begin to roll behind her.
Audio: wheels rumbling on asphalt.
Shot 5 (7.5–9.5s): Close-up chest-up: P2 walking, low golden sun raking across her face,
the skyline reflected in her sunglasses. Audio: distant airfield ambience, wind.
Shot 6 (9.5–11.5s): Wide: she walks the tarmac toward a waiting black sedan, a suited driver
standing at the rear door. Audio: idling engine, her footsteps.
Shot 7 (11.5–14.0s): Medium: she nears the car, the driver opens the rear door — and a phone
begins buzzing inside her jacket. She slows one step. Audio: door latch, the phone's buzz,
turbines dying behind her.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. Rigid-body physics, real
mass and inertia, correct contact shadows. No warping or melting geometry, no design drift, no
plastic CGI gloss. Exact person count per shot as written — no extra people. No music, only raw
diegetic SFX.

Total: 14s / 7 shots / 16:9
```

**STITCH:** the phone buzz carries across the cut into CH3 (suspense delay — she answers in CH4).
**WATCH FOR:** framing locks on P2 in every frame including drift mid-shot; wardrobe leaking from
the reference photo (high-neck jacket must stay zipped); carry-on changing design between shots.

---

### CH3 · 0:28–0:42 · "The Museum"

**ATTACH:** `@saidul`

```
Montage, multi-shot action-thriller cinema — a man alone beneath a giant museum whale receives a
silent summons and heads downtown, built around a gripping 2-second hook. Photoreal live action.
Golden hour, warm low sun throughout. Anamorphic widescreen, fine film grain, 35mm film quality,
professional color grading, sharp focus, natural motion blur, ARRI ALEXA aesthetic. Cuts ONLY at
the specified points; the camera never cuts on its own.

CAST
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Composed and dangerous. 100% matches @saidul;
identity, face and wardrobe locked.

LOCATION: a grand natural history museum hall, an enormous blue whale model suspended from the
ceiling, warm late-afternoon light through tall windows.

SHOT LIST
Shot 1 (0.0–2.0s): Grand wide: the enormous blue whale suspended over the hall, warm light
through tall windows, P1 a small lone figure beneath it looking up. Audio: hushed reverberant
interior, distant murmurs.
Shot 2 (2.0–4.0s): Medium push-in: P1 beneath the whale, face tilted up, still. Audio: a single
set of footsteps approaching somewhere off frame.
Shot 3 (4.0–5.5s): A stranger in a grey coat brushes past P1's shoulder — motion blur on the
stranger, P1's head beginning to turn. Audio: the fabric brush, footsteps continuing away.
Shot 4 (5.5–7.0s): Insert: P1's open right hand at his side — a folded white card now rests in
his palm; his five distinct fingers close around it. Audio: paper crinkling softly.
Shot 5 (7.0–9.0s): Close-up: P1 lowers his gaze from the whale to his closed hand; his jaw sets,
mouth closed. Audio: low interior hum.
Shot 6 (9.0–11.0s): Wide from behind: P1 walks out of the hall toward the tall bright windows,
a dark silhouette in the gold light. Audio: his footsteps quickening on stone.
Shot 7 (11.0–12.5s): Exterior: P1 descends the museum's grand stone steps toward a waiting
yellow cab, golden light down the street. Audio: city traffic, wind in trees.
Shot 8 (12.5–14.0s): From inside the cab: P1 gets in and the cab pulls into traffic, glass
towers of downtown rising ahead through the windshield. Audio: door slam, engine pulling away.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. Rigid-body physics, real
mass and inertia, correct contact shadows. No warping or melting geometry, no design drift, no
plastic CGI gloss. Exact person count per shot as written — no extra people. No music, only raw
diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** in post, P2's phone buzz can run faintly under Shots 1–2, tying the threads. Out: cab
heading downtown → CH4 opens on P2 answering.
**WATCH FOR:** the card must stay a *folded blank* card — any readable text garbles; the whale
reading toy-like (known issue — prefer takes where it's dim and partially out of frame); museum
crowd appearing (person count is locked).

---

### CH4 · 0:42–0:56 · "The Call"

**ATTACH:** `@saidul`, `@pilot`

```
Montage, multi-shot action-thriller cinema — a phone call lands like a blow: her alarm on a
golden tarmac intercut with him walking into a trap downtown, built around a gripping 2-second
hook. Photoreal live action. Golden hour, warm low sun throughout. Anamorphic widescreen, fine
film grain, 35mm film quality, professional color grading, sharp focus, natural motion blur,
ARRI ALEXA aesthetic. Cuts ONLY at the specified points; the camera never cuts on its own.

CAST
P2: [Pilot character — appearance locked via reference photo; personal description omitted from this public repo.] Black high-neck long-sleeve top
under a fitted black jacket, zipped closed; black trousers, black boots. Black rectangular
sunglasses. 100% matches @pilot; identity, face and wardrobe locked.
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Composed and dangerous. 100% matches @saidul;
identity, face and wardrobe locked.

LOCATIONS: a wide private-airfield tarmac at golden hour, low warm sun, heat shimmer; and a
downtown street at the base of an unfinished skyscraper, raw concrete floors and scaffolding
above.

FRAMING RULES: Close-ups on P2 are chest-up. Frame her for competence.

SHOT LIST
Shot 1 (0.0–2.0s): Close-up chest-up: P2 at the car door lifts the phone to her ear,
listening, low sun across her face. Audio: a low urgent male voice through the phone, words
unintelligible.
Shot 2 (2.0–4.0s): Same framing: she goes very still; a small tension enters her jaw. Audio:
the voice continues low and fast; wind.
Shot 3 (4.0–5.5s): Intercut downtown: through a cab windshield, the unfinished skyscraper looms
ahead, scaffolding and raw floors in golden glare. Audio: muffled traffic.
Shot 4 (5.5–7.5s): Close-up chest-up: P2's expression drops into sharp alarm — one hard
beat, lips parting. Audio: the phone line goes dead; a flat dial tone; wind rising.
Shot 5 (7.5–9.0s): Insert: her hand tightens around the phone, knuckles whitening. Audio: the
case creaking in her grip; a heartbeat begins.
Shot 6 (9.0–11.0s): Intercut: P1 steps out of the cab at the base of the unfinished building and
looks up its raw concrete floors. Audio: wind moving through the open structure, plastic
sheeting flapping high above.
Shot 7 (11.0–12.5s): Close-up chest-up: P2 lowers the phone slowly; behind her the driver
waits at the open car door. Audio: heartbeat; very faint, a helicopter rotor somewhere.
Shot 8 (12.5–14.0s): She turns her head from the car toward a distant hangar across the tarmac;
camera arcs behind her shoulders as her decision lands. Audio: the faint rotor grows.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. Rigid-body physics, real
mass and inertia, correct contact shadows. No warping or melting geometry, no design drift, no
plastic CGI gloss. Exact person count per shot as written — no extra people. No music, only raw
diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** out on her turn toward the hangar → CH5 opens on the carry-on dropping. The rotor
pre-lap starts here and builds continuously through CH5–CH6 (reinforce at mix).
**WATCH FOR:** the intercut confusing identity — verify P1/P2 never swap features across the
cuts; alarm reading as fear-grimace instead of sharp professional alarm.

---

### CH5 · 0:56–1:10 · "Abandon Everything"

**ATTACH:** `@pilot`, `@heli`

```
Montage, multi-shot action-thriller cinema — a woman drops everything and sprints for a military
helicopter, built around a gripping 2-second hook. Photoreal live action. Golden hour, warm low
sun throughout. Anamorphic widescreen, fine film grain, 35mm film quality, professional color
grading, sharp focus, natural motion blur, ARRI ALEXA aesthetic. Cuts ONLY at the specified
points; the camera never cuts on its own.

CAST
P2: [Pilot character — appearance locked via reference photo; personal description omitted from this public repo.] Black high-neck long-sleeve top
under a fitted black jacket, zipped closed; black trousers, black boots. Black rectangular
sunglasses. 100% matches @pilot; identity, face and wardrobe locked.

OBJECT: The black military utility helicopter: Black Hawk-class silhouette, matte black,
four-blade main rotor, two open side cabin doors. 100% matches @heli; airframe design locked.

LOCATION: a wide private-airfield tarmac at golden hour, low warm sun, heat shimmer off the
asphalt, distant hangars.

FRAMING RULES: P2 full body only at medium-wide or wider and always sprinting. Frame her for competence.

SHOT LIST
Shot 1 (0.0–1.5s): Insert: the black carry-on drops from her hand, hits the tarmac and topples
over, wheels still spinning, hard contact shadow. Audio: the case slamming asphalt, wheels
whirring.
Shot 2 (1.5–3.5s): Medium-wide tracking left to right: P2 explodes from stillness into a full
sprint past the black sedan — hard acceleration, ponytail whipping, hard motion blur — the
suited driver frozen watching her go. Audio: pounding footstrikes, her sharp breath.
Shot 3 (3.5–5.0s): Ground-level lateral tracking insert: her black boots hammering the tarmac,
golden sun flaring between strides, grit kicking up. Audio: hard footstrikes, wind rush.
Shot 4 (5.0–7.0s): Static extreme wide: a small figure sprinting flat-out across the vast golden
tarmac toward a hangar, her long shadow chasing her. Audio: wind, distant turbine, faint rotor.
Shot 5 (7.0–9.0s): Tracking behind her: she sprints through the hangar mouth into shadow, past a
row of parked aircraft, silhouetted against interior work lights. Audio: footsteps turning
echoic, big hollow space.
Shot 6 (9.0–10.5s): Push-in: the black military utility helicopter waits in the hangar, dark
and heavy, rotors drooping and still. Audio: her running steps approaching, echo.
Shot 7 (10.5–12.5s): She ducks low under the drooping rotor blades without breaking stride,
one fluid motion. Audio: steps, a low metallic creak of the blades.
Shot 8 (12.5–14.0s): She hauls the cockpit door open and swings up into the pilot seat in one
motion, the door clunking shut behind her. Audio: door clunk, harness clatter, sudden quiet.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. Rigid-body physics, real
mass and inertia, correct contact shadows; fast motion always accelerates with hard motion blur,
never floats. No warping or melting geometry, no design drift, no plastic CGI gloss. Exact
person count per shot as written — no extra people. No music, only raw diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** out on the cockpit door shutting → CH6 opens inside the cockpit.
**WATCH FOR:** the sprint floating (anti-float language is in — reject drifty takes); the
helicopter drifting off-design (compare against @heli refs frame by frame); sunglasses vanishing
mid-chunk (they stay on until the cockpit).

---

### CH6 · 1:10–1:24 · "Spool Up"

**ATTACH:** `@pilot`, `@heli`

```
Montage, multi-shot action-thriller cinema — cold start to full power: a military helicopter
wakes up and launches toward Manhattan, built around a gripping 2-second hook. Photoreal live
action. Golden hour, warm low sun throughout. Anamorphic widescreen, fine film grain, 35mm film
quality, professional color grading, sharp focus, natural motion blur, ARRI ALEXA aesthetic.
Cuts ONLY at the specified points; the camera never cuts on its own.

CAST
P2: [Pilot character — appearance locked via reference photo; personal description omitted from this public repo.] Black high-neck long-sleeve top
under a fitted black jacket, zipped closed. NO sunglasses from here on. 100% matches @pilot;
identity, face and wardrobe locked.

OBJECT: The black military utility helicopter: Black Hawk-class silhouette, matte black,
four-blade main rotor, two open side cabin doors. 100% matches @heli; airframe design locked.

LOCATION: hangar interior opening onto a golden-hour tarmac; then open sky over water toward the
Manhattan skyline.

FRAMING RULES: Close-ups on P2 are chest-up.

SHOT LIST
Shot 1 (0.0–1.5s): Insert: her hands flip three overhead cockpit switches in fast sequence —
five distinct fingers on each hand, sure and practiced. Audio: hard switch clacks; an igniter
begins to whine.
Shot 2 (1.5–3.0s): Insert: instrument needles sweep awake and panel lamps bloom across the dark
cockpit, orange sunset light bleeding across the glass. Audio: turbine igniting, whine climbing.
Shot 3 (3.0–5.0s): Close-up chest-up: P2 pulls the pilot headset over her ears, eyes
locked forward, burning orange sunset reflected across the canopy behind her. Audio: rotor
spool-up going muffled as the headset seats.
Shot 4 (5.0–6.5s): Exterior: the four rotor blades begin to turn, faster with each pass, golden
light strobing through them. Audio: rising rotor wash, deep and building.
Shot 5 (6.5–8.5s): Wide at the hangar mouth: the black military utility helicopter rolls out
onto the pad, low sun blazing across its matte black skin. Audio: rotor at full power, echo
collapsing into open air.
Shot 6 (8.5–10.5s): The skids leave the concrete — dust rings blast outward, the nose dips as it
lifts. Audio: full rotor roar, grit hissing across the pad.
Shot 7 (10.5–12.0s): Interior close-up: her hand eases the throttle forward, jaw set, eyes
forward. Audio: the roar muffled under the headset, her one steady breath.
Shot 8 (12.0–14.0s): Extreme wide: the helicopter accelerates away low and fast over golden
water, the Manhattan skyline waiting on the horizon in warm haze. Audio: rotor Doppler
stretching away, wind.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. Rigid-body physics, real
mass and inertia, correct contact shadows; fast motion always accelerates with hard motion blur,
never floats. No warping or melting geometry, no design drift, no plastic CGI gloss. Exact
person count per shot as written — no extra people. No music, only raw diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** out over water toward the skyline → hard cut to CH7's interior silence (the contrast
is the cut). Rotor bed continues faintly under CH7 at mix.
**WATCH FOR:** instrument panel rendering readable text (keep takes where gauges stay soft);
airframe drift on the exterior shots; the liftoff floating instead of blasting dust.

---

### CH7 · 1:24–1:38 · "Cornered"

**ATTACH:** `@saidul`

```
Montage, multi-shot action-thriller cinema — a man walks into a concrete room and the door shuts
behind him: three killers are waiting, built around a gripping 2-second hook. Photoreal live
action. Golden hour, warm low sun throughout. Anamorphic widescreen, fine film grain, 35mm film
quality, professional color grading, sharp focus, natural motion blur, ARRI ALEXA aesthetic.
Cuts ONLY at the specified points; the camera never cuts on its own.

CAST
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Composed and dangerous. 100% matches @saidul;
identity, face and wardrobe locked.
HENCHMEN: Tall white men in dark suits, short hair, clean-shaven. Never resembling P1.

LOCATION: a bare concrete room high in an unfinished skyscraper, raw pillars, hanging plastic
sheeting, golden light in hard shafts through glassless window openings.

SHOT LIST
Shot 1 (0.0–2.0s): P1 steps through a doorway into the bare concrete room, hard golden shafts
cutting the dust, plastic sheeting breathing on the walls. Audio: his footsteps, sheeting
flapping, the city faint below.
Shot 2 (2.0–3.5s): Behind him the heavy steel door swings and BOOMS shut. He stops mid-stride.
Audio: the door boom, then dead silence.
Shot 3 (3.5–5.5s): Reverse wide: three tall white men in dark suits stand spaced across the room
in the golden shafts, waiting, motionless. Audio: silence; one slow exhale.
Shot 4 (5.5–7.0s): Close-up: P1's face — the smallest tilt of his head, unreadable behind the
dark sunglasses, mouth closed. Audio: a single heartbeat, wind through the empty windows.
Shot 5 (7.0–8.5s): Insert: a henchman's hand draws a black pistol from a shoulder holster,
deliberate and slow. Audio: leather sliding, the slide racking.
Shot 6 (8.5–10.0s): Medium: P1 rolls his shoulders once and settles his weight — perfect
stillness before the storm, jaw clenched, mouth closed. Audio: fabric shifting, one knuckle
crack.
Shot 7 (10.0–12.0s): Two henchmen stride at him fast from both sides, suit coats flaring,
converging. Audio: hard footsteps closing from left and right.
Shot 8 (12.0–14.0s): The first swing — P1 slips it by inches, RAMPS TO SLOW MOTION at the miss,
the fist shaving past his jaw, then SNAPS BACK to speed. Audio: the whoosh past his ear, a sharp
exhale.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. No gunshots ever — no
pistol fires in any shot. Rigid-body physics, real mass and inertia, correct contact shadows;
fast motion always accelerates with hard motion blur, never floats. No warping or melting
geometry, no design drift, no plastic CGI gloss. Exact person count per shot as written — no
extra people. No music, only raw diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** out mid-fight-start → CH8 continues the fight directly (match energy at the cut).
**WATCH FOR:** headcount — "three men" may render as 2 or 4 (numbers are unreliable); take the
best and cut fast. Henchmen inheriting P1's face (element-bleed — the "never resembling P1" line
guards it, but verify every take).

---

### CH7b · NEW SCENE (inserted before CH8) · "The Bathroom Fight"

> ✅ **Added and PASSED 2026-08-09** (68 cr). Recreated from Higgsfield publication
> `2daac1ff-f14d-4db6-9ec8-5d248a842c04` via the **Recreate button** (loads the original prompt
> + settings into the composer), hero swapped to Saidul: HERO LOOK block + saidul-3 reference,
> attacker kept as a man in a dark suit. Saidul's cut: **0–8s + 11–15s** →
> `trailer-180/cuts/CH7b-bathroom-saidul-cut.mp4` (12.1s). Notes: dark sunglasses held even in
> close-up (cool fluorescent light — the sunglasses bleed may be a golden-backlight problem);
> cool-blue palette kept as a deliberate look-break before the golden climax. Timeline effect:
> the film now runs long of 180s — resolve at final assembly (trim elsewhere or accept ~190s).

### CH8 · 1:38–1:52 · "The Fight"

> ✅ **v1 PASSED first take, 2026-08-09** (68 cr) — Saidul kept the **entire 15s uncut**
> (`trailer-180/cuts/CH8-v1-full-keep.mp4`). Setup that worked: ONLY the saidul reference
> attached (the pilot/heli refs removed — refs are casting); henchmen cast by prompt; one henchman
> per shot. The walk-out wide (12–15s) is a signature frame. ⚠️ Known recurring: emblem specks
> on the jacket in wides, clear glasses in extreme CUs — both queued for the 1080p finals fix.
> Composer note: thumbnails are removed via the ✕ at the thumb's top-right corner (center-click
> opens a "Use as Reference/Start Frame/End Frame" menu — Start Frame exists for future chaining).

**ATTACH:** `@saidul`

```
Montage, multi-shot action-thriller cinema — close-quarters fight, fast and brutal and
controlled: one man dismantles armed killers without a shot fired, built around a gripping
2-second hook. Photoreal live action. Golden hour, warm low sun throughout. Anamorphic
widescreen, fine film grain, 35mm film quality, professional color grading, sharp focus, natural
motion blur, ARRI ALEXA aesthetic. Handheld camera throughout. Cuts ONLY at the specified
points; the camera never cuts on its own.

CAST
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Composed and dangerous. 100% matches @saidul;
identity, face and wardrobe locked.
HENCHMEN: Tall white men in dark suits, short hair, clean-shaven. Never resembling P1. One
henchman per shot as written.

LOCATION: a bare concrete room high in an unfinished skyscraper, raw pillars, hanging plastic
sheeting, golden light in hard shafts through glassless window openings.

SHOT LIST
Shot 1 (0.0–2.0s): Handheld: P1's two hands trap one henchman's wrist holding a black pistol —
the grip locks, the wrist twists hard against the joint. Audio: cloth wrenching, joint strain, a
grunt.
Shot 2 (2.0–3.5s): Insert on the hands: the twist finishes and the pistol pops loose from
splayed fingers — five distinct fingers on P1's gripping hand. Audio: metal scraping free, a
gasp of pain.
Shot 3 (3.5–5.0s): Floor insert: the pistol spins away across bare concrete through a golden
light shaft and stops. Audio: metal skittering on concrete, then still.
Shot 4 (5.0–7.0s): Handheld: P1 drives an elbow into the same henchman's jaw — the head snaps
aside with hard motion blur on the strike, P1's jaw clenched, mouth closed. Audio: one deep
concussive impact, breath bursting out.
Shot 5 (7.0–8.5s): The henchman crumples past the lens; behind him P1 is already pivoting to the
next threat. Audio: the body hitting concrete, fabric snapping around.
Shot 6 (8.5–10.5s): A second henchman charges — P1 sidesteps and redirects the man's own
momentum, slamming him into a concrete pillar. Audio: a booming pillar impact, dust hissing
down.
Shot 7 (10.5–12.0s): Close-up between exchanges: P1's breathing is controlled and even, jaw
clenched, mouth closed, dark sunglasses unmoved. Audio: his measured breath against ringing
silence.
Shot 8 (12.0–14.0s): Wide: two suited bodies down in the golden light shafts; P1 straightens
his jacket with one sharp tug and walks toward the far doorway. Audio: the fabric tug, his
footsteps, a helicopter rotor very faint outside.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. No gunshots ever — no
pistol fires in any shot. Rigid-body physics, real mass and inertia, correct contact shadows;
fast motion always accelerates with hard motion blur, never floats. No warping or melting
geometry, no design drift, no plastic CGI gloss. Exact person count per shot as written — no
extra people. No music, only raw diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** at assembly, intercut the strongest ≤1.5s cuts harvested from
`saidul-fight-scene.MOV` between Shots 4–6 for extra coverage (Bourne grammar — impacts cut
early). Out: P1 walking to the doorway → CH9 opens on him backing onto the roof.
**WATCH FOR:** contact points inventing extra hands/fingers (checked per insert); faces blurring
in fast motion is fine and cinematic; any take where P1's teeth show on impact — reject.

---

### CH8b · REAL FOOTAGE (inserted between CH8 and CH9) · Saidul's reference fight

> ✅ **Added 2026-08-09, free.** `seed-samples/saidul-fight-scene.MOV` seconds **1–11** per Saidul
> → `trailer-180/cuts/CH8b-real-fight-1to11.mp4` (10s, native 720p/24). The three fights now run
> as one block: bathroom (cool blue) → concrete room (golden) → real footage —
> `trailer-180/cuts/FIGHT-BLOCK-v1-mix.mp4` (37.2s, mixed).

### CH9 · 1:52–2:06 · "Onto the Roof"

**ATTACH:** `@saidul`, `@heli`

```
Montage, multi-shot action-thriller cinema — out of the fire and onto the roof edge: the last
gunman follows, and far below a rotor is rising, built around a gripping 2-second hook.
Photoreal live action. Golden hour, warm low sun throughout. Anamorphic widescreen, fine film
grain, 35mm film quality, professional color grading, sharp focus, natural motion blur, ARRI
ALEXA aesthetic. Cuts ONLY at the specified points; the camera never cuts on its own.

CAST
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Composed and dangerous. 100% matches @saidul;
identity, face and wardrobe locked.
V1: A tall white man in a charcoal suit, short sandy hair, clean-shaven, pale grey eyes, black
pistol. Never resembles P1.

OBJECT: The black military utility helicopter: Black Hawk-class silhouette, matte black,
four-blade main rotor, two open side cabin doors. 100% matches @heli; airframe design locked.

LOCATION: the flat gravel rooftop of a glass skyscraper, low golden sun, full Manhattan skyline
panorama, hard wind.

SHOT LIST
Shot 1 (0.0–2.0s): P1 backs out through a rooftop doorway into hard wind and golden light, eyes
still on the dark room behind him. Audio: wind arriving at full force, the room's silence
falling away.
Shot 2 (2.0–4.0s): Wide: the rooftop and the blazing Manhattan panorama; P1 backs steadily
toward the roof edge. Audio: wind, the city far below.
Shot 3 (4.0–5.5s): V1 steps out of the same doorway, raising his black pistol level as he
advances. Audio: gravel underfoot, the hammer cocking.
Shot 4 (5.5–7.0s): Wide profile two-shot: V1 advancing left, P1 retreating right, the gap
closing, the low sun burning between them. Audio: two sets of slow footsteps on gravel.
Shot 5 (7.0–9.0s): Insert: P1's heels reach the roof lip — loose grit spills over the edge and
falls away into the void. Audio: grit trickling, a hard gust.
Shot 6 (9.0–11.0s): Close-up: P1 tilts his head slightly, listening to something beneath the
wind. Audio: under the wind, a rotor thump rising from far below.
Shot 7 (11.0–12.5s): Close-up: V1's confident expression falters into confusion — his eyes flick
downward past the roof edge. Audio: the rotor louder now, unmistakable.
Shot 8 (12.5–14.0s): High aerial behind the rooftop: far below in the street canyon, the black
military utility helicopter climbing fast between the buildings, rotor blur catching the sun.
Audio: full rotor roar rising.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. No gunshots ever — no
pistol fires in any shot. Rigid-body physics, real mass and inertia, correct contact shadows;
fast motion always accelerates with hard motion blur, never floats. No warping or melting
geometry, no design drift, no plastic CGI gloss. Exact person count per shot as written — no
extra people. No music, only raw diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** Shot 5 deliberately mirrors CH1 Shot 3 (the grit at the lip) — we are arriving back
at the cold open. Out on the rising helicopter → CH10 is the payoff.
**WATCH FOR:** V1 consistency with CH1 (same charcoal suit, sandy hair — compare frames);
helicopter airframe drift in the aerial.

---

### CH10 · 2:06–2:20 · "The Smile" *(payoff of CH1)*

**ATTACH:** `@saidul`

```
Montage, multi-shot action-thriller cinema — a man at gunpoint on a roof edge smiles, spreads
his arms, and steps backward into the sky, built around a gripping 2-second hook. Photoreal live
action. Golden hour, warm low sun throughout. Anamorphic widescreen, fine film grain, 35mm film
quality, professional color grading, sharp focus, natural motion blur, ARRI ALEXA aesthetic.
Cuts ONLY at the specified points; the camera never cuts on its own.

CAST
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Composed and dangerous. 100% matches @saidul;
identity, face and wardrobe locked.
V1: A tall white man in a charcoal suit, short sandy hair, clean-shaven, pale grey eyes, black
pistol. Never resembles P1.

LOCATION: the flat gravel rooftop of a glass skyscraper, low golden sun, full Manhattan skyline
panorama, hard wind.

SHOT LIST
Shot 1 (0.0–2.0s): Medium: P1 at the very lip of the roof, V1's pistol trained on him from six
feet away, wind hammering both their jackets. Audio: wind and rotor mixed, building.
Shot 2 (2.0–4.0s): Close-up push-in: P1 looks straight into V1's eyes and the slight closed-lip
smirk arrives, mouth closed, utterly calm. Audio: the rotor building underneath everything.
Shot 3 (4.0–5.5s): Extreme close-up: V1's finger tightening on the trigger, knuckle whitening —
it never fires. Audio: the slow creak of the trigger.
Shot 4 (5.5–7.0s): Extreme close-up on P1's dark sunglasses: reflected in the lenses, the golden
sky — and a dark shape rising into it. Audio: the rotor almost on top of them.
Shot 5 (7.0–9.0s): Medium: P1 spreads his arms slightly from his sides, palms open — an
invitation. Audio: the wind cuts to near silence; one heartbeat.
Shot 6 (9.0–11.0s): RAMPS TO SLOW MOTION: P1 tips backward off the lip in one deliberate,
chosen movement — a planned stunt executed on his own terms, calm and in complete control, heels
leaving the lip, jacket beginning to lift, the smirk holding, mouth closed, zero fear. Audio:
one deep sub-bass boom, nothing else.
Shot 7 (11.0–12.5s): Close-up: V1 lunges one step forward, too late, pistol still raised, mouth
open in a shout. Audio: his shout torn away thin by the wind.
Shot 8 (12.5–14.0s): SNAPS BACK to full speed — top-down over V1's shoulder: P1 drops away from
the lens toward the streets far below, accelerating hard and rolling smoothly into a head-first
dive, body composed and controlled like a professional stuntman mid-routine — this fall is his
plan working. Audio: a falling wind roar beginning to build.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. No gunshots ever — no
pistol fires in any shot. Rigid-body physics, real mass and inertia, correct contact shadows;
fast motion always accelerates with hard motion blur, never floats. No warping or melting
geometry, no design drift, no plastic CGI gloss. Exact person count per shot as written — no
extra people. No music, only raw diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** out mid-drop, accelerating → CH11 continues the fall without a beat of pause.
**WATCH FOR:** the #1 risk is a floaty, comedic fall — Shot 6's slow motion is *deliberate*
(ramped), Shot 8 must visibly accelerate with hard motion blur. Reject any drifting take. Teeth
on the smirk. V1 firing (never happens).

---

### CH11 · 2:20–2:34 · "The Fall / The Roll"

> ✅ **v3 PASSED 2026-08-09** (204 cr total across 3 runs; see LESSONS). The shipped prompt is the
> **all-solo v3**: run-up launch + inverted dive, man and helicopter never in one frame. Cut keeps
> 0–5 + 5.5–7 + 7.5–9.5 + 12–15 → `trailer-180/cuts/CH11-v3cut.mp4` (11.6s). Stitched with CH12 →
> `trailer-180/cuts/ACT3-assembly-v1.mp4`. The shot list below is the proven v3. ⚠️ Watch: extreme
> face inserts leak clear glasses from the reference photo — keep them short or regen.

**ATTACH:** `@saidul`, `@pilot`, `@heli`

```
Montage, multi-shot action-thriller cinema — a man in free fall beside a glass tower while a
helicopter climbs to meet him and rolls onto its side, built around a gripping 2-second hook.
Photoreal live action. Golden hour, warm low sun throughout. Anamorphic widescreen, fine film
grain, 35mm film quality, professional color grading, sharp focus, natural motion blur, ARRI
ALEXA aesthetic. Cuts ONLY at the specified points; the camera never cuts on its own.

CAST
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Composed and dangerous. 100% matches @saidul;
identity, face and wardrobe locked.
P2: [Pilot character — appearance locked via reference photo; personal description omitted from this public repo.] Black high-neck long-sleeve
top under a fitted black jacket, zipped closed. No sunglasses; pilot headset on. 100% matches
@pilot; identity, face and wardrobe locked.

OBJECT: The black military utility helicopter: Black Hawk-class silhouette, matte black,
four-blade main rotor, two open side cabin doors. 100% matches @heli; airframe design locked.

LOCATION: the sheer glass face of a Manhattan skyscraper at golden hour, the city far below in
warm haze.

FRAMING RULES: Close-ups on P2 are chest-up.

SHOT LIST
Shot 1 (0.0–2.0s): High behind the roof edge: P1 sprints two steps and LAUNCHES head-first off
the skyscraper roof into a swan dive, arms sweeping back, body arcing over and down away from
the building, boots leaving the lip last, hard motion blur. A deliberate, athletic stunt
push-off with real forward momentum. Audio: two hard footfalls on gravel, then roaring wind.
Shot 2 (2.0–4.0s): Side profile falling with him: P1 fully inverted, head pointing at the street
below, boots to the sky, arms swept back along his sides like a professional high-diver, body a
clean arrow accelerating downward, the glass face streaking upward behind him. Audio: violent
wind, jacket snapping.
Shot 3 (4.0–5.5s): Tight on his face mid-dive, camera falling with him: head-down, completely
calm, the slight closed-lip smirk, mouth closed, dark sunglasses holding, the sunlit street
canyon rising behind the top of his head. Audio: wind roar and one steady heartbeat.
Shot 4 (5.5–7.0s): P1's head-down POV: past his outstretched hands the street canyon rushes up
toward him, taxis and rooftops growing, vertiginous. Audio: pure violent wind.
Shot 5 (7.0–9.0s): Cockpit: P2 hauls the cyclic over — through her canopy the horizon tilts
hard, golden light wheeling across the glass, her jaw set, eyes forward. Audio: rotor straining,
an alarm chime, her sharp exhale.
Shot 6 (9.0–11.0s): Exterior, helicopter only: the black military utility helicopter climbs hard
beside the tower, flying tight to the building, rotor tips keeping a clear margin from the
glass, rotor blur, sun flaring off the canopy. Audio: full climbing rotor roar.
Shot 7 (11.0–12.5s): Cockpit close-up: P2's eyes flick up through the canopy, tracking something
falling fast; her grip tightens on the cyclic. Audio: the roar muffled under her headset; one
breath.
Shot 8 (12.5–15.0s): Exterior, helicopter only: she throws the cyclic — the helicopter ROLLS
hard onto its side mid-climb tight beside the tower, both open cabin doors now facing up and
down, the rotor disc going vertical, blades clearing the glass by a thrilling margin, holding
the sideways bank. Audio: rotor pitch bending hard, airframe groaning.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. Rigid-body physics, real
mass and inertia, correct contact shadows; the fall always accelerates with hard motion blur,
never floats or drifts. No warping or melting geometry, no design drift, no plastic CGI gloss.
Exact person count per shot as written — no extra people. No music, only raw diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** out on the completed roll, doors vertical → CH12 opens top-down through the upper
door. This cut is the breath before the catch.
**WATCH FOR:** float on the fall (reject instantly); the roll rendering as a turn instead of a
true 90° bank — the "rotor disc going vertical" line is the check; airframe drift; P2's headset
appearing/disappearing between her shots.

---

### CH12 · 2:34–2:48 · "THE CATCH" ⚠️ *generate this chunk FIRST*

> ✅ **v1 PASSED first take, 2026-08-09** (Seedance 2.0, 15s, 720p, audio ON, 68 HF cr, 6 refs).
> Saidul-approved edit keeps **3.0–5.0s + 8.0–15.0s** → `trailer-180/cuts/CH12-v1.mp4` (9.07s,
> raw in `trailer-180/raw/`). Discarded midsection contained an **emblem ghost** on a jacket
> close-up (~5.5s) and an out-of-spec cabin beat (~6s) — check chest inserts in every review.
> A 15s chunk is *coverage*, not a take: harvest the best seconds, drop the rest.

**ATTACH:** `@saidul`, `@pilot`, `@heli`

```
Montage, multi-shot action-thriller cinema — a falling man drops through the open door of a
sideways-rolled helicopter and is caught by the wrist mid-pass-through, built around a gripping
2-second hook. Photoreal live action. Golden hour, warm low sun throughout. Anamorphic
widescreen, fine film grain, 35mm film quality, professional color grading, sharp focus, natural
motion blur, ARRI ALEXA aesthetic. Cuts ONLY at the specified points; the camera never cuts on
its own.

CAST
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. Jaw clenched, mouth closed. 100% matches @saidul;
identity, face and wardrobe locked.
P2: [Pilot character — appearance locked via reference photo; personal description omitted from this public repo.] Black high-neck long-sleeve top under a fitted
black jacket, zipped closed. No sunglasses; pilot headset on. 100% matches @pilot; identity,
face and wardrobe locked.

OBJECT: The black military utility helicopter rolled fully onto its side in flight beside a
glass skyscraper: Black Hawk-class silhouette, matte black, four-blade main rotor, BOTH side
cabin doors open — one facing the sky, one facing the city far below. 100% matches @heli;
airframe design locked.

TONE RULE: violence and professionalism grammar, never romance — the catch is a hard, brutal
save. No lingering holds, no soft gazes. Cut on impact.

SHOT LIST
Shot 1 (0.0–2.0s): Top-down through the sky-facing open door: the cabin interior below like a
vertical shaft, the far door open to golden city haze impossibly far beneath — and P1 drops INTO
frame toward the door, accelerating, hard motion blur. Audio: wind roar and rotor thunder
together.
Shot 2 (2.0–3.5s): Interior of the sideways cabin: P1 plummets straight THROUGH the cabin space,
a human blur crossing frame from the upper door toward the far open door and the void beyond.
Audio: the whip of fabric tearing through the space.
Shot 3 (3.5–5.0s): RAMPS TO SLOW MOTION: from the pilot seat P2's arm shoots across frame — hand
open, fingers spread wide, five distinct fingers reaching into his falling path. Audio:
everything drops out; a single heartbeat.
Shot 4 (5.0–6.5s): Extreme close-up: her hand CLAMPS around his forearm, the grip biting deep
into the jacket sleeve — SNAPS BACK to full speed. Audio: one HARD concussive impact slam.
Shot 5 (6.5–8.5s): The violent jolt: his fall arrests at the lower doorframe, his boots swinging
out through the far open door into empty sky, his whole weight hanging from her one grip. Audio:
a joint-wrenching thud, the rotor roar flooding back in at full force.
Shot 6 (8.5–10.0s): Interior close-up: her arm at full extension from the pilot seat, tendons
straining, jaw clenched, holding him. Audio: her strained breath against the roar.
Shot 7 (10.0–12.0s): Exterior wide: the sideways helicopter beside the glass tower with a man's
body dangling from its lower open door, city far below, low golden sun blazing behind —
impossible and true. Audio: full rotor, wind.
Shot 8 (12.0–14.0s): The helicopter levels out of the roll — his body swings beneath the door in
one pendulum arc and his boots find the landing skid, his free hand slamming onto the doorframe.
Audio: the rotor pitch settling, one boot-on-metal clang.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. Rigid-body physics, real
mass and inertia, correct contact shadows; the fall and the jolt carry real weight — hard
deceleration, never floaty. No warping or melting geometry, no design drift, no plastic CGI
gloss. Exactly two people in this scene, P1 and P2 — no extra people. No music, only raw
diegetic SFX.

Total: 14s / 8 shots / 16:9
```

**STITCH:** out with boots on the skid, hand on the doorframe → CH13 opens on exactly that pose
(match the pose at the cut; if the end frames differ, bridge with a 6-frame whip at assembly).
**WATCH FOR:** this is the highest-risk chunk in the film — camera-facing grins (reject),
romance grammar (reject), P1 passing behind rather than through the cabin, her arm geometry
(shoulder can't reach — takes where the arm reads wrong die), extra crew appearing in the cabin.
Fallbacks proven in LESSONS.md: hands-only insert for Shots 3–4 (remove faces from frame), or
cut Shot 8's swing and go straight to CH13.

---

### CH13 · 2:48–3:00 · "The Look"

> ✅ **v1 PASSED first take, 2026-08-09** (68 cr). Cut keeps 7 segments (~9.1s) →
> `trailer-180/cuts/CH13-v1cut.mp4`. Full ending block assembled:
> `trailer-180/cuts/ACT3-full-v1-mix.mp4` (21.3s: dive → catch → skid → her smile → fly-away).
> Her natural smile worked ("never a grimace" wording). ⚠️ Systematic issue: his extreme
> close-ups render clear glasses (reference bleed, 3rd occurrence) — fix at the 1080p finals
> pass or grade the lenses. Avoid 11.5–12.0s of the raw (stray second aircraft).

**ATTACH:** `@saidul`, `@pilot`, `@heli`

```
Montage, multi-shot action-thriller cinema — a man standing on a flying helicopter's skid and
the pilot who cannot believe they are alive, golden hour over Manhattan, built around a gripping
2-second hook. Photoreal live action. Golden hour, warm low sun throughout. Anamorphic
widescreen, fine film grain, 35mm film quality, professional color grading, sharp focus, natural
motion blur, ARRI ALEXA aesthetic. Cuts ONLY at the specified points; the camera never cuts on
its own.

CAST
P1: A fit, athletic South Asian man in his 40s, broad shoulders, sharp and stylish, full dark
beard lightly greying, short cropped black hair, black rectangular dark sunglasses. Plain fitted
black tactical jacket, tailored and zipped, sitting clean on his frame — no emblem, no logo.
Slim dark indigo jeans, clean black boots. 100% matches @saidul; identity, face and wardrobe
locked.
P2: [Pilot character — appearance locked via reference photo; personal description omitted from this public repo.] Black high-neck long-sleeve top under a fitted
black jacket, zipped closed. No sunglasses; pilot headset on. 100% matches @pilot; identity,
face and wardrobe locked.

OBJECT: The black military utility helicopter in level flight: Black Hawk-class silhouette,
matte black, four-blade main rotor, side cabin doors open. 100% matches @heli; airframe design
locked.

FRAMING RULES: Close-ups on P2 are chest-up.

SHOT LIST
Shot 1 (0.0–2.0s): Exterior tracking alongside the flying helicopter: P1 stands on the landing
skid, one hand gripping the doorframe, wind hammering his jacket and hair, Manhattan rolling
past far below in golden haze. Audio: steady rotor, wind, fabric snapping.
Shot 2 (2.0–3.5s): Close-up: P1 turns his head to look in through the open door — the slight
closed-lip smirk, softer now, mouth closed. Audio: the rotor softening underneath.
Shot 3 (3.5–5.5s): From his eyeline into the cabin: P2 at the controls turns her head and looks
at him, headset on, warm golden light filling the cabin. She just looks, holding it. Audio: low
rotor, her breath.
Shot 4 (5.5–7.5s): Close-up chest-up: her face breaks into a wide disbelieving smile — a
natural warm smile, not a grimace — with a small shake of her head. Audio: half a laugh, lost in
the rotor.
Shot 5 (7.5–9.0s): Close-up: P1's smirk deepens one degree, mouth still closed; he turns his
face forward into the wind. Audio: wind and rotor, steady.
Shot 6 (9.0–10.5s): Interior wide past P2's shoulder to the open door: P1 framed on the skid in
pure gold, the city beyond him. Audio: the rotor, warm and even.
Shot 7 (10.5–12.0s): Locked extreme wide: the helicopter banks away between the skyscrapers
into the low golden sun and becomes a silhouette, shrinking. Audio: the rotor Dopplering away
into wind.

CONSTRAINTS: No readable text, no logos, no watermarks, no subtitles. Rigid-body physics, real
mass and inertia, correct contact shadows. No warping or melting geometry, no design drift, no
plastic CGI gloss. Exactly two people in this scene, P1 and P2 — no extra people. No music, only
raw diegetic SFX.

Total: 12s / 7 shots / 16:9
```

**STITCH:** out on the silhouette → cut to black → score peaks → `GOLDEN HOUR` end card (post).
**WATCH FOR:** her smile turning into a teeth-grimace (known failure — "natural warm smile, not
a grimace" is in the prompt; still verify); P1's teeth staying hidden; the eyeline between
Shots 2–3 actually connecting (his look and her look must feel like one exchange).

---

## 4. ASSEMBLY PLAN (post, local, free)

1. Harvest all approved 1080p finals + the ≤1.5s fight cuts from `saidul-fight-scene.MOV`.
2. ffmpeg conform to 24fps, concat in chunk order with hard cuts at the marked boundaries.
3. Title cards over black: `GOLDEN HOUR` after CH1 Shot 8 · `4 HOURS EARLIER` before CH2 ·
   end card after CH13.
4. Sound mix: the generated diegetic SFX beds + reinforced pre-laps (rotor bleeding in from
   CH4 onward; the CH10 silence-drop; the CH12 impact) + ElevenLabs SFX where a generated bed
   is weak.
5. Score: one continuous piece across the whole film, built to the three dynamic drops
   (CH1 title, CH10 Shot 5 silence, CH12 Shot 3 heartbeat). Music never comes from generation.
6. Grade pass for golden-hour consistency across chunks (match warmth chunk to chunk).

## 5. COST FRAME (Higgsfield credits — verify live before the run)

Measured baseline (cost-log v4/v5): ~68 HF cr per 15s Seedance chunk at 720p. Audio adds
50–100% per the official guide → est. **~100–135 cr per chunk with SFX**.

| Pass | Est. credits |
|---|---|
| 13 chunks · 720p validate w/ audio · 1.0 attempt | ~1,300–1,750 |
| Realistic validate at ~1.5 attempts/chunk | ~2,000–2,600 |
| 13 approved chunks · 1080p final w/ audio | ~2,600–3,500 (verify 1080p rate live) |

**Check the credit cost shown on the Generate button before every click** — it doubles as a
settings check (resolution, duration, audio state). Log actuals in `cost-log.md`.
