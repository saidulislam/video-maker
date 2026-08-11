# Golden Hour — Cost Log

Append one row per generation batch. This is how we learn our real attempts-per-shot,
which is the number that determines every future budget.

| Date | Phase | Shot(s) | Model / res / audio | Attempts | Credits | Result |
|------|-------|---------|--------------------|----------|---------|--------|
| 2026-08-08 | A | @saidul element (3 real refs) | Element Library | 1 | 0 | ✅ created |
| 2026-08-08 | A | @pilot element (1 real + 3 AI Multi-Shot angles) | Element Library | 1 | 0 | ✅ created (used 1/3 free multi-shot) |

| 2026-08-08 | B | S17b catch (3s) | 3.0 Omni / 720p / silent | 1 | 18 | ✅ passed — contact physics works |
| 2026-08-08 | B | S15 fall (4s) | 3.0 Omni / 720p / silent | 1 | 24 | ✅ passed — identity + falling camera excellent |
| 2026-08-08 | B | S11 fight (6s) | 3.0 Omni / 720p / silent | 1 | 36 | ✅ passed — disarm choreography landed; 1 attacker not 2 |

| 2026-08-09 | B-v2 | S15 fall v2 | 3.0 Omni / 720p / silent | 1 | 24 | ⚠️ motion/smirk pass; lost golden hour (prompt omission) |
| 2026-08-09 | B-v2 | S11 fight v2 | 3.0 Omni / 720p / silent | 1 | 36 | ✅ white villain, disarm+toss, golden light |
| 2026-08-09 | B-v2 | S17b catch v2 | 3.0 Omni / 720p / silent | 1 | 18 | ⚠️ violence pass; teeth grimace + extra person |
| 2026-08-09 | B-v3 | S15 fall v3 | 3.0 Omni / 720p / silent | 1 | 24 | ✅ HERO BAR — poster-grade frames |
| 2026-08-09 | B-v3 | S17b catch v3 | 3.0 Omni / 720p / silent | 1 | 18 | ✅ skyline, 2 people, mouth closed, the pilot strong |

| 2026-08-09 | C-pre | Catch C2 keyframes ×2 (IMAGE 3.0 Omni, 2K, 16:9) | image | 1 | 4 | ⚠️ 1 strong candidate, 1 teeth-fail — gate worked |

| 2026-08-08 | C-board | C34 catch re-fire (queued prompt) | IMAGE 3.0 Omni 2K 16:9 | 1 | 4 | ❌ superman-fly + teeth grin — element face-forward bias |
| 2026-08-08 | C-board | Full keyframe board: 40 cuts + C34v2 grip-first + 2 accidental dupes (C06, C16) | IMAGE 3.0 Omni 2K 16:9 ×2 outputs | 42 gens | ~168 | ✅ ~34/40 cuts have a passing candidate |
| 2026-08-08 | C-board | Regens: C01v2 low-angle, C03v2 muzzle-FG, C19v2 no-face, C36v2/C37v2 military heli, C34v3 hands-insert | IMAGE 3.0 Omni 2K 16:9 | 6 gens | 24 | ✅ all passed incl. THE CATCH (C34v3-b, hands-only) |

| 2026-08-08 | C-board | Emblem-free pass (13 Saidul cuts + C06 dupe) + @blackhawk heli pass (C33/35/36/37+dupe/40) per Saidul's mid-session directions | IMAGE 3.0 Omni 2K 16:9 | 20 gens | 80 | ✅ emblem gone everywhere; helicopter consistent; 3 cuts still open (C25, C29, C35) |

| 2026-08-09 | C-anim | Keyframe fixes C25v3 + C29v3 | IMAGE 3.0 Omni 2K | 2 | 8 | ✅ both solved |
| 2026-08-09 | C-anim | Full animation pass: 40 I2V clips (39 selects + C01 alt), 3s each, C35 cut from film | VIDEO 3.0 Omni / 720p / silent / start-frame+element | 40 | 720 | ⏳ harvesting |

| 2026-08-09 | C-anim | Regens for missing clips (C25/C26/C36/C38) — 2 usable (C38 ✓, C26 drifted), 2 covered by edit fallbacks | VIDEO 3.0 Omni 720p silent | 4 | 72 | ⚠️ mixed |

| 2026-08-09 | v2-fix | Overnight notes pass: elements saidul-hero-v2 + villain (free), 3 keyframes (C03v4/C06v3-dino/C28v3 — all passed 1st try with v2 element), 6 replacement clips (C03/C06/C18/C20/C28/C33) | mixed | 9 | ~120 | ⏳ |

| 2026-08-09 | v2-fix | Overnight completion: C03/C28 re-shoots (minimal prompts; C03 ✓, C28 failed 3rd time → keyframe zoompan fallback), C18/C33/C28-video/C34b/C35/X1/C29 all CUT from film | VIDEO 3.0 Omni 720p | 2 | 36 | ✅ v2 assembled |

**Running total: ~1,442 credits (~$15.70)** (balance ~2.0k on Pro)
**DELIVERED: `rough/GOLDEN-HOUR-v2.mp4` — 68.6s, 42 cuts, silent. Dense-verified at 2fps, both halves.**
**Attempts learning: beats implying an off-screen actor or complex body physics fail ~50% — the
keyframe-zoompan fallback and hands-only inserts are the reliable escape hatches.**

| 2026-08-09 | v4-extend | ⚠️ HIGGSFIELD CREDITS (separate currency): Recreate flow on Saidul's 2 reference publications, adapted to his look via photo reference — bathroom fight 15s + rooftop heli reveal 15s, Seedance 2, 720p | 2 | 136 HF cr | ✅ fight excellent; reveal wide half usable |
| 2026-08-09 | v5-seedance | Beat-sheet reshoot on Seedance 15s chunks w/ FRONT photo ref (identity fixed per Saidul): corridor, THE CATCH (beats 13-17 in one take ✅), skid/smile finale, pilot tarmac, museum→cornered, hangar→liftoff | 6 | 408 HF cr | ⏳ 4 rendering |

| 2026-08-09 | TRAILER-180 CH12 | THE CATCH — Seedance 2.0, 15s, 720p, **audio ON**, 6 refs (saidul-3, pilot + pilot-2 profile, 3× @heli keyframes), natural-language ref phrasing | 1 | 68 HF cr | ✅ **PASS first take.** Saidul edit: keep 3–5s + 8–15s → `trailer-180/cuts/CH12-v1.mp4` (9.07s). Emblem ghost + odd cabin beat in discarded midsection |
| 2026-08-09 | TRAILER-180 CH11 v1 | THE FALL — flat free-fall version, same setup | 2 | 136 HF cr | ❌ both runs: floaty T-pose fall; hover-beside-heli at 9–10s (convergence-wide shot). NOTE: 2nd run accidentally re-used the v1 prompt — an upsell modal had hijacked the composer; the dive prompt never ran |
| 2026-08-09 | TRAILER-180 CH11 v3 | THE DIVE — all-solo shots (man and heli never share a frame), run-up launch, inverted dive geometry | 1 | 68 HF cr | ✅ **PASS — dive is real.** Cut keeps 0–5 + 5.5–7 + 7.5–9.5 + 12–15 → `cuts/CH11-v3cut.mp4` (11.6s). ⚠️ clear glasses (not sunglasses) on the inverted face insert |
| 2026-08-09 | assembly | ACT3: CH11-v3cut + CH12-v1 stitched | — | 0 | ✅ `cuts/ACT3-assembly-v1.mp4` (20.7s, 720p, 24fps, SFX) |
| 2026-08-09 | assembly | **ACT3 v2 (Saidul's cut): first 3.0s of dive only + CH12** | — | 0 | ✅ `cuts/ACT3-assembly-v2.mp4` (12.1s) — dive→catch direct, roll implied. Saidul: only the first 3s of the dive shot matter |
| 2026-08-09 | TRAILER-180 CH13 | THE LOOK — skid, smirk exchange, her smile, fly-away | 1 | 68 HF cr | ✅ **PASS first take.** Her natural smile landed ("never a grimace" wording works). ⚠️ clear glasses on his close-ups (3rd time — systematic). Cut → `cuts/CH13-v1cut.mp4` (9.1s) |
| 2026-08-09 | assembly | **ACT3 FULL ending block: dive 3s → catch → skid/smile → fly-away** | — | 0 | ✅ `cuts/ACT3-full-v1-mix.mp4` (21.3s, −14.7 dB mixed) — the film's last 21 seconds assembled |
| 2026-08-09 | assembly | **ACT3 FULL v2 — Saidul's CH13 cut (0–3 + 6–7 + 9–15)** | — | 0 | ✅ `cuts/CH13-saidul-cut.mp4` (10.1s) + `cuts/ACT3-full-v2-mix.mp4` (22.3s, mixed) — **CURRENT MASTER of the ending** |
| 2026-08-09 | TRAILER-180 CH8 | THE FIGHT — wrist-trap, disarm, floor inserts, elbow, pillar slam, walk-out wide. 1 ref only (saidul), henchmen prompt-cast | 1 | 68 HF cr | ✅ **PASS first take, Saidul: "the whole thing" — no cut needed.** `cuts/CH8-v1-full-keep.mp4` (full 15s). ⚠️ emblem specks on chest in wides + clear glasses in CU (known, fix at finals) |
| 2026-08-09 | TRAILER-180 CH7b (new scene) | BATHROOM FIGHT — Recreate flow on publication 2daac1ff (almasyan), hero swapped to Saidul via hero-look prompt + saidul-3 ref, 15s 720p audio ON | 1 | 68 HF cr | ✅ **PASS.** Saidul cut: 0–8 + 11–15 → `cuts/CH7b-bathroom-saidul-cut.mp4` (12.1s). Dark sunglasses HELD in CU (cool light). Cool-blue palette = intentional look-break before the gold. Slots before CH8 |
| 2026-08-09 | TRAILER-180 CH8b (real footage) | Saidul's reference fight (`seed-samples/saidul-fight-scene.MOV`), cut 1–11s per Saidul, slots between CH8 and CH9 | — | 0 | ✅ `cuts/CH8b-real-fight-1to11.mp4` (10s, already 720p/24). **Fight block assembled: `cuts/FIGHT-BLOCK-v1-mix.mp4` (37.2s: bathroom → concrete room → real footage, mixed)** |
| 2026-08-09 | TRAILER-180 CH9 | ONTO THE ROOF — doorway exit, silhouette standoff, boot-on-lip, head tilt, V1 confusion, top-down heli reveal. saidul + 3 heli refs | 2 | 68 HF cr (1 dup fail refunded) | ✅ **PASS** — standoff silhouette wides + top-down reveal are signature frames. Cut → `cuts/CH9-v1cut.mp4` (12.6s). ⚠️ my automation dup-submitted once (refunded); gate rule added |
| 2026-08-09 | TRAILER-180 CH10 | THE SMILE — 3 attempts (w/ ARRI, w/o ARRI, standoff-only rewrite) | 3 | 0 (all refunded) | ❌❌❌ **"Rejected due to copyright restrictions" every time.** Diagnosis: the trigger-pull ECU on a person (imminent-execution imagery); label is a catch-all. **DECISION: CH10 cut from the shoot — its beats are covered by CH9 + CH11.** Old Kling V-C28 has arms-spread tip if ever needed (grey-sky era) |
| 2026-08-09 | assembly | **WIP MASTER v2: fight block + CH9 bridge + ending block** | — | 0 | ✅ `cuts/WIP-MASTER-v2-mix.mp4` (**72.0s**, mixed) — copied to `~/Downloads/GOLDEN-HOUR-WIP-master-v2.mp4` |
| 2026-08-09 | TRAILER-180 CH1–CH7 batch | 7 chunks, all passed generation (CH1 filter-safe redesign incl.) | 7 | 476 HF cr | ✅ Saidul verdicts: CH1 cut (0–2,4–9,14–15)+title card · CH2/CH3/CH5/CH6 full keeps · CH4 full + ElevenLabs call line (Adam, urgent, phone-chain, 4 iterations) · CH7 cut (0–2,7–10,14–15). **Story swap: call now precedes museum** |
| 2026-08-09 | **FINAL ASSEMBLY** | **GOLDEN HOUR full cut v1: CH1→CH2→call→museum→CH5→CH6→CH7→bathroom→concrete→real fight→CH9→dive→catch→CH13** | — | 0 | ✅ **`cuts/GOLDEN-HOUR-FULL-v1-mix.mp4` — 2:43.8, 720p, mixed → `~/Downloads/GOLDEN-HOUR-FULL-CUT-v1.mp4`** |
| 2026-08-09 | **FINAL ASSEMBLY v2** | Saidul reorder: **bathroom fight moved BEFORE CH7 (cornered)** | — | 0 | ✅ `cuts/GOLDEN-HOUR-FULL-v2-mix.mp4` — 2:43.8 |
| 2026-08-09 | **FINAL v3 + v4** | Saidul trims: −1s @1:19, @2:16, @2:34 (v3) · then removed the **fused-airframe skid shot** (tail rotor grafted on the nose, CH13 0–3 sliver, v3 151.6–152.55) | — | 0 | ✅ `cuts/GOLDEN-HOUR-FULL-v4-mix.mp4` — 2:39.9. Lesson: airframe fusion = new artifact class; check heli NOSE in every exterior |
| 2026-08-09 | **v5 SCORED** | Saidul's own instrumental (`Golden Hour.wav`, 148s) mixed in from **0:56 (carry-on drop)** at 60% under SFX, fade-out over ending. Saidul: "freaking awesome" | — | 0 | ✅ **FINAL** |
| 2026-08-09 | v6/v7 title cards | GOLDEN HOUR end cards (small, then 2/3-height stacked) | — | 0 | ❌ Saidul rejected the on-screen title — **v5-scored IS the film** |
| 2026-08-09 | 🏁 **PICTURE LOCK** | **`projects/golden-hour/GOLDEN-HOUR-FINAL.mp4` — 2:39.9, 720p, scored, no title card** (= v5-scored) · also `~/Downloads/GOLDEN-HOUR-FINAL.mp4` | — | 0 | ✅ **THE FILM IS DONE** |
| 2026-08-09 | SOUND DESIGN pass | Synthesized (ffmpeg lavfi): riser→sub-boom on the launch (2:17.6–2:20.1), catch slam + jolt rumble (2:25), bathroom wall hit (1:34.9), pillar slam (1:51.3); limited −0.97 | — | 0 | ✅ `cuts/GOLDEN-HOUR-FINAL-SD.mp4` |
| 2026-08-10 | 1080p UPSCALE | **ByteDance Upscale (fidelity model, NOT Topaz-diffusion), Standard, 1080p, 30fps** — film split at 84.6s scene cut (50MB upload limit), 2 jobs, seam invisible. Regeneration rejected: new takes would destroy approved performances | 2 | **3.2 cr total** | ✅ Detail up, zero face drift. Note: output is 30fps (no 24fps option) |
| 2026-08-10 | 🏆 **DELIVERED MASTER** | **`projects/golden-hour/GOLDEN-HOUR-FINAL-1080.mp4` — 1920×1080, 2:39.7, scored + sound-designed** · also `~/Downloads/GOLDEN-HOUR-FINAL-1080-SD.mp4` | — | 0 | ✅ **FINAL FINAL** |

**Seedance lesson: front-facing reference photo = identity holds; side/3-4 photo = drift. The 15s
multi-shot chunks are internally edited and film-grade — superior to micro-cut assembly for this.**
**Keyframe-stage: 68 gens / 40 cuts ≈ 1.7 attempts/cut including two creative-direction changes
(emblem removal, helicopter element) — all caught at 4 cr/try instead of 18–36 cr video tries.**

**Attempts-per-shot: 2.67 including the creative-direction reset** (8 attempts / 3 shots).
Last round under corrected direction: 2/2 first take. Learning cost of the hero-look reset: 120 cr (~$1.30).

---

## Baseline to establish
`attempts per usable shot` — target ≤2. Measure in Phase B, then update `SPEC.md`'s budget line
and `../../LESSONS.md`.

## Reference rates (Kling VIDEO 3.0, silent)
| Res | Rate | 5s clip |
|-----|------|---------|
| 720p | 6 cr/s | 30 cr |
| 1080p | 8 cr/s | 40 cr |

Full 81s pass: 486 cr at 720p · 648 cr at 1080p.

## NO-GUNS EDITION (2026-08-10)

| Date | Phase | Shot(s) | Model / res / audio | Attempts | Credits | Result |
|------|-------|---------|--------------------|----------|---------|--------|
| 2026-08-10 | audit | Frame-verified all firearms in delivered film @4fps: CH1 2.0–3.6s · CH7 101.0–101.9 · CH8 102.7–108.0 · CH8b(real) 119.2–120.5 · CH9 132.4–135.0 (~11.7s total) | — | 0 | ✅ 9 chunks already clean |
| 2026-08-10 | CH8-noguns | THE FIGHT, unarmed: arm-drag→wrist-lock, **sunglasses skitter across concrete replaces the sliding pistol**, elbow, pillar slam, empty-hand guard CU, walk-out wide. 1 ref (saidul-3) | 1 | 68 HF cr | ✅ **PASS first take — 60/60 frames weapon-free** (4fps verify). `no-guns/raw/CH8-noguns-v1.mp4` |
| 2026-08-10 | CH9/CH1/CH7/CH8b no-guns | **Trim-only solution** (Saidul: "perhaps you can cut and stitch"): CH9 −2.75s (villain aiming + silhouette standoff) · CH1 −1.5s (pistol rise) · CH7 −0.75s (holster draw) · CH8b real footage −1.55s (2 gun flashes) | — | **0 cr** | ✅ All four salvaged by editing — **204 cr saved**, approved performances preserved |
| 2026-08-10 | assembly | NO-GUNS picture + score (re-anchored to new carry-on drop @54.02s) + sound design re-anchored (bathroom hit 93.4 · fight impacts 106.35/108.5 · dive riser 134.9 + boom 135.0 · catch slam 140.55 + rumble 140.7) | — | 0 | ✅ **`no-guns/cuts/GH-NOGUNS-scored.mp4` — 2:37.1, 720p** → `~/Downloads/GOLDEN-HOUR-NOGUNS-720.mp4` |
| 2026-08-10 | VERIFY | Whole-film 2fps scan (4 sheets, 0→157s) + 4fps scans of every edited region | — | 0 | ✅ **ZERO weapons in any frame of the film** |
| 2026-08-10 | fix v2 | **Fused-airframe skid shot returned** (rebuild used untrimmed CH13 — the v4 fix wasn't carried into the no-guns branch). Cut CH13 0→1.83s entirely; ending now runs catch-wides → his profile CU → her smile → cockpit → fly-away | — | 0 | ✅ **`no-guns/cuts/GH-NOGUNS-scored-v2.mp4` — 2:35.4** → `~/Downloads/GOLDEN-HOUR-NOGUNS-720-v2.mp4`. **Rule: re-apply known artifact fixes when rebuilding from source chunks** |
