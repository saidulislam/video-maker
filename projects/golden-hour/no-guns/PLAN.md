# GOLDEN HOUR — NO-GUNS EDITION · Plan

**Brief (Saidul, 2026-08-10):** remove firearms from every scene; regenerate shots where needed.
**Creative direction approved:** fight = **pure hand-to-hand, no weapons of any kind**;
rooftop threat = **outnumbered, men closing in** (no weapon forces the jump).
**Existing masters are untouched** — `GOLDEN-HOUR-FINAL.mp4` / `GOLDEN-HOUR-FINAL-1080.mp4` and the
whole `trailer-180/` folder stay exactly as delivered. All new work lands in `no-guns/`.

---

## 1. AUDIT — every firearm in the delivered film (frame-verified at 4fps)

| # | Film time | Source chunk | What is on screen | Length |
|---|-----------|--------------|-------------------|--------|
| 1 | 2.0 – 3.6s | **CH1** cold open | Gloved hand raises a black pistol into frame, held aimed at him | ~1.6s |
| 2 | 101.0 – 101.9s | **CH7** cornered | Insert: pistol drawn from a shoulder holster | ~0.9s |
| 3 | 102.7 – 108.0s | **CH8** concrete fight | Wrist-trap on the gun hand, disarm CU, pistol spinning + lying on the floor | ~5.3s |
| 4 | 119.2 – 120.5s | **CH8b** *(Saidul's real footage)* | Pistol aimed — two brief flashes | ~1.3s |
| 5 | 132.4 – 135.0s | **CH9** onto the roof | Villain aims a pistol in the doorway; silhouette standoff with pistol extended | ~2.6s |

**Total firearm screen time: ~11.7s across 4 generated chunks + 1 real clip.**
Clean (no guns, no work needed): CH2, CH3, CH4, CH5, CH6, CH7b bathroom, CH11, CH12, CH13.

---

## 2. TREATMENT PER REGION

| Region | Action | Cost |
|---|---|---|
| **CH1** cold open | **Regenerate.** Threat becomes two men advancing across the roof behind him; the raised-pistol beat becomes a fist closing / a man stepping into frame. Keep: aerial, heels-at-the-lip insert, the smirk, the sunglasses reflection (now reflecting advancing men), the whip-tilt plunge. | 68 cr |
| **CH7** cornered | **Regenerate.** Holster-draw insert replaced by knuckles cracking / a man rolling his shoulders. Everything else (door boom, three suits waiting, the first swing) unchanged. | 68 cr |
| **CH8** concrete fight | **Regenerate.** Disarm choreography → **joint-lock takedown**: wrist-trap becomes an arm-drag, the disarm CU becomes a wrist-lock that folds him, the floor insert becomes **his sunglasses skittering across the concrete** (same visual rhythm, no weapon). Elbow, pillar slam, breathing CU, walk-out wide all retained. | 68 cr |
| **CH8b** real footage | **Trim only** — cannot regenerate real footage. Cut the two flashes (≈1.3s); the surrounding hand-to-hand is already clean. | 0 |
| **CH9** onto the roof | **Regenerate.** Villain-with-pistol → **two men stepping out of the doorway and advancing**, backing him to the lip. The confusion beat survives intact (they hear the rotor too). | 68 cr |

**Generation budget: 272 cr at 1.0 attempts; ~350–400 cr realistic (~$4).** Failures refund.

---

## 3. EXECUTION ORDER

1. **Regenerate CH8** first — hardest (choreography carries the most weight without a prop).
2. **CH9**, then **CH1**, then **CH7**.
3. Saidul reviews each as an individual file in `~/Downloads/golden-hour-noguns-review/`; gives
   keep-ranges exactly as before.
4. **Trim CH8b** to drop the two real-footage gun flashes.
5. **Re-assemble** in the locked order:
   CH1 → CH2 → CH4(call) → CH3(museum) → CH5 → CH6 → CH7b(bathroom) → CH7 → CH8 → CH8b → CH9 →
   CH11(dive 3s) → CH12(catch) → CH13.
6. **Re-place the score** — the music must still hit the carry-on drop; that frame moves if CH1's
   length changes, so re-locate it in the new assembly rather than reusing 56.0s blindly.
7. **Re-apply sound design** (existing synthesized elements in `no-guns/audio/`), re-anchored.
8. **Re-upscale** to 1080p — ByteDance model, Standard, 1080p, split under 50MB (~3.2 cr total).
9. Deliver `GOLDEN-HOUR-NOGUNS-1080.mp4`; log everything.

---

## 4. STANDING PROMPT CHANGES (apply to every regenerated chunk)

Replace the old constraint line `No gunshots ever — no pistol fires in any shot` with:

```
NO WEAPONS OF ANY KIND anywhere in this scene: no guns, no pistols, no rifles, no holsters,
no knives, no blades, no batons. Empty hands only. Hands are visible and empty in every shot.
```

Everything else in the continuity bible is unchanged: HERO LOOK, dark sunglasses, teeth never
visible, deliberate-stunt rule, villains as white men in dark suits, exact person counts,
golden-hour light, diegetic SFX only.

---

## 5. RISKS

- **Prompt-adherence risk:** models add weapons to fight scenes unprompted. Mitigation: the explicit
  negative block above **plus** frame-verify every take at 4fps before accepting — the same audit
  method used to build this plan.
- **Runtime shrink:** removing ~11.7s of gun footage will be partly offset by new choreography, but
  expect the no-guns cut to land slightly shorter (~2:30–2:40).
- **Continuity:** new takes will not match the old ones shot-for-shot. The old film remains
  available if any new chunk fails to beat its predecessor.
