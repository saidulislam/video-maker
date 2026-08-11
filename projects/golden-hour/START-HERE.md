# START HERE — Golden Hour Production Handoff

**You are picking up a project mid-flight.** Everything you need is on disk. Read in this order,
then act. Written 2026-08-08 by the previous session.

---

## 1. Read these, in order (~10 minutes)

1. **`../../CLAUDE.md`** — operating doctrine. Non-negotiable workflow, quality bar, cost rules.
2. **`SPEC.md`** (this folder) — the film. Every shot, prompt, framing lock, and the production order.
3. **`../../LESSONS.md`** — our own empirical findings. **Outranks the vendor docs.**
4. **`../../knowledge/12-kling-prompting.md`** — Kling wants *simple* prompts. Do not write dense
   Seedance-style specs for Kling; it's the most common mistake available here.
5. Skim `../../knowledge/00-INDEX.md` to know what else exists before you go looking or experimenting.

Everything else in `knowledge/` is reference — pull it when a specific question comes up.

---

## 2. Where the project actually stands

**Done:**
- Knowledge base built from 29 Higgsfield guides + all 26 Kling official docs
- Both platforms verified logged in via `browser-use` (CDP into Saidul's live Chrome)
- Assets received and analyzed in `../../seed-samples/`
- Design brainstormed and **approved by Saidul** — cold open on the climax, cut *across* the catch,
  high-neck wardrobe for the pilot
- `SPEC.md` written and approved

**Not started:**
- No character elements built yet
- **Zero generations. Nothing has been paid for. No attempts-per-shot data exists yet.**

**Asset notes:**
| File | Use |
|---|---|
| `saidul-3.jpg` | **Main** reference — front, clear face |
| `saidul-2.jpg` | 3/4 profile — supplementary |
| `saidul-1.jpg` | Front close-up — supplementary |
| `pilot-ref-1.jpg` | **Main** reference — only photo that exists |
| `saidul-fight-scene.MOV` | Style reference only ⚠️ |

⚠️ **The fight video is NOT usable for Motion Control.** Its shots run ~1–1.5s each; Motion Control
requires ≥3s unbroken with no cuts. Already checked — don't re-litigate it. It *is* useful as a look
reference (golden-hour NYC rooftop, black jacket, sunglasses) and for extracting action stills.

**Kling account:** Standard plan, **428 credits**, refill Aug 18. The film needs ~1,700.
Recommendation already given to Saidul: **Kling Pro, $25.99 → 3,000 credits** — cheaper per credit than
any top-up pack. Confirm he's purchased before planning a full run.

---

## 3. Your first actions

1. Verify browser access: `browser-use --doctor`. If the daemon is down, Chrome needs remote-debugging
   re-allowed at `chrome://inspect/#remote-debugging` — ask Saidul to click Allow.
2. Check the live Kling credit balance. Don't trust the number above; it moves.
3. **Phase A** in `SPEC.md` — build the `@saidul` and `@pilot` character elements. **Free.** the pilot has
   only one photo, so use Kling's AI multi-view completion (3 free/day).
4. **Phase B** — generate ONLY the three risk-test shots (S17b, S15, S11) at 720p. ~150 credits.
5. **STOP. Report to Saidul with extracted frames.** Do not proceed to Phase C without his go-ahead.

---

## 4. Saidul's expectations — in his own terms

- **"Mind-blowing, stunning, memorable."** Every shot deliberate. If a shot is merely fine, it's not
  done. He has said this repeatedly and means it.
- **"Money is never unlimited."** He'll top up when needed — so never silently scale down the work to
  fit a balance. Say a top-up is needed. But optimize **cost per finished minute** relentlessly.
- **"Test, learn, and store the lessons."** Append to `LESSONS.md` after every session that spends
  credits. A lesson lost is a lesson paid for twice.
- **"Don't waste anything."** Prototype cheap, one variable at a time, hardest shot first.
- **Be strategic and holistic** — he wants judgment, not just execution. If the spec is wrong, say so.
- **The point of the film** is to make people curious and excited about AI, and to inspire them to try
  things themselves. That purpose should influence the edit: clarity and impact over complexity.

### Working rules he has endorsed
- **Never trigger a paid generation without explicit approval.** Draft, show, wait.
- **State estimated cost before any run over ~$10.**
- **You cannot watch video.** Verify with `ffmpeg` frame extraction — never assume a generation
  succeeded because the click worked.
- Report honestly. If a shot fails, show the failed frames and say so.

---

## 5. The one thing you must not get wrong

**A real person plays the pilot.** `SPEC.md` §1 carries hard constraints on how she is portrayed.

These are **correctness requirements, not style preferences.** They hold in every frame of every take,
including prototypes and discarded attempts. If a generation violates them, discard it — do not ship it
because it was expensive. If a shot cannot be achieved within them, redesign the shot.


---

## 6. Traps already identified — don't rediscover these

| Trap | Reality |
|---|---|
| Writing dense prompts for Kling | Kling wants **simple sentences, one core theme**. Density belongs in elements and camera controls. |
| Mixing credit currencies | Kling credits ≠ Higgsfield credits. Never combine the price tables. |
| Buying top-up packs | Worst rate available. Upgrade the tier instead. |
| Buying on a countdown | Higgsfield's "expiring" unlimited offers are permanent rotating marketing. |
| Generating with native audio | This film is **silent generation** (8 cr/s vs 12). Sound is built in post. |
| Trusting Higgsfield's docs about Kling | They're older and describe Kling from outside. Kling's own docs win. |
| WebFetch on kling.ai | Returns HTTP 446. Use `curl` with a browser User-Agent, or `browser-use`. |
| `screenshot()` | The helper is `capture_screenshot()`; it writes to `~/.config/browser-harness/tmp/shot.png`. |

---

## 7. Definition of done
A ~75-second film where every shot survives the six failure modes in `CLAUDE.md` §3, the pilot's
constraints hold in every frame, the first two seconds are arresting on their own, cost is logged in
`cost-log.md`, and what we learned is written into `LESSONS.md` for the next project.
