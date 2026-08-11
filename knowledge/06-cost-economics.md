# Cost & Credit Economics

> ⚠️ **TWO SEPARATE CURRENCIES.** Everything on this page is **Higgsfield credits**. Kling bills in its
> own credits at completely different rates — see `11-kling-platform.md`. Never compare or combine the
> two tables. (Higgsfield's blog lists "Kling 3.0 = 12.5 credits for 5s/1080p"; Kling's own docs price
> that same clip at 40–60 *Kling* credits. Both are true in their own currency.)
>
> **Current Kling balance: 428 credits (2026-08-08), refill Aug 18.** ≈14 five-second 720p silent
> prototypes, or ~7 finished 1080p clips with audio. Saidul tops up when needed — credits are not a
> hard ceiling. Flag when a top-up is required; never silently reduce scope to fit a balance.

> **True cost = (credit cost of one generation) × (average number of attempts).**

Optimizing the first number while ignoring the second is how budgets disappear. Specification
discipline is the cheapest thing you can do.

---

## Credit Cost Table (Higgsfield)

**5 seconds**
| Model | 720p | 1080p |
|-------|------|-------|
| Wan 2.7 | 8 cr ($0.40) | 13 cr ($0.65) |
| Kling 3.0 | 10 cr ($0.50) | 12.5 cr ($0.63) |
| Seedance 2.0 | 23 cr ($1.15) | 45 cr ($2.25) |
| Cinema Studio | 25 cr ($1.25) | 50 cr ($2.50) |

**10 seconds**
| Model | 720p | 1080p |
|-------|------|-------|
| Wan 2.7 | 15 cr ($0.75) | 25 cr ($1.25) |
| Kling 3.0 | 20 cr ($1.00) | 25 cr ($1.25) |
| Seedance 2.0 | 45 cr ($2.25) | 90 cr ($4.50) |
| Cinema Studio | 50 cr ($2.50) | 100 cr ($5.00) |

**Read the table:** Kling 3.0 at 10s/1080p costs **25 credits**; Cinema Studio the same shot costs
**100**. That is a **4x** difference. And Kling's 720p→1080p jump is only 10→12.5 credits, while
Seedance doubles. *Kling is where you iterate.*

### Non-video costs
| Item | Cost |
|------|------|
| Soul ID training (per character, once) | ~$1.25 |
| Popcorn storyboard (up to 8 frames) | ~$0.25 |
| Seed Audio 1.0 (per 30s) | ~$0.30 |
| Seedance 2.0 with references | ~$1.55 standard / ~$1.20 fast |
| Cinema Studio 720p, 8s shot | ~$3.75 |
| Cinema Studio 1080p, 15s shot | ~$7.50 |
| Soul Cinema stills | 8 batches per 1 credit |
| HeyGen Avatar V | 20 credits/minute |
| Supercomputer, two-step workflow | ~90 cr (~$4.50) |
| Supercomputer, full production | ~200 cr (~$10) |

**Benchmark:** a 5-minute short totals **$150–160**.

### ⚠️ Audio is a hidden multiplier
**Audio adds 50–100% to credit cost.** Prototype silent at 720p, lock the prompt, then do one final
pass with audio. This is one of the largest and least obvious savings available.

### Enhanced Fast Tier
A separate paid add-on optimized for 480p/720p output — full quality at lower resolution, built for
volume work (social testing, ad iteration, multi-shot sequences). Worth evaluating if we do
high-volume short-form.

---

## Plan Tiers

| Plan | Credits | Rough capacity |
|------|---------|----------------|
| Basic | 120 | ~40–50 photos |
| Plus | 1,000 | ~40–50 clips on Kling 3.0 / Wan 2.7 |
| Ultra | 3,000 | motion-heavy production |
| Unlimited | — | 365-day inclusion in higher plans + separate All-Unlimited windows (1–7 days) |

Higgsfield entry pricing referenced at **$9/month** for multi-model access.

---

## Unlimited Mode — read before batch work

- ⚠️ **You must manually toggle "Unlimited" in the model menu.** Otherwise generations silently draw
  from your credit balance. Check this before every batch.
- ⚠️ **Concurrency is 1** — one image, video, or audio generation at a time, shared across all models.
  Sequence batch work; parallelism will not help.
- Unlimited tiers historically capped quality (e.g. 720p/8s on Seedance 2.0, 1080p/8s on Kling 3.0).
  Verify current ceilings in the UI.

*(The specific 1-day $0 trial documented in the official post expired July 23 — treat any promotional
specifics as stale and confirm live.)*

---

## The Cost Playbook

**Biggest lever: resolution.** *"Resolution creates the single biggest multiplier"* — a 720p→1080p
jump costs more than adding seconds. Validate at 720p, upgrade once. (Caveat: re-check faces after
upgrade — 1080p reveals what 720p hides.)

**Second lever: attempts.** Reduce with:
1. Explicit settings instead of vague prompts
2. Cheap models first (Wan 2.7 / Kling 3.0), escalate only when iteration demands multi-reference consistency
3. Popcorn storyboards ($0.25) instead of video tests ($1–7.50)
4. Hardest shot first
5. One variable per iteration
6. Train each recurring character once and reuse everywhere
7. **Start image-to-video, not text-to-video** — a sharp reference image is a free anchor that cuts
   iterations. Text-to-video leaves far more undetermined.

**Third lever: audio.** Prototype silent (saves 50–100%), add audio once on the final pass.

> *"One well-written specific prompt beats five vague iterations."* — the whole economics in a line.

**Third lever: length.** Short clips chained are cheaper per attempt than long generations, *and*
avoid the >30s drift cliff that forces full re-dos.

---

## Budget Rule For This Project

Before any run exceeding ~$10 of credits, state the estimated cost and get approval. Log actual spend
per project in `projects/<name>/cost-log.md` so estimates improve over time.

**Track this metric:** `attempts per usable shot`. It is the single best indicator of whether our
prompt craft is improving. Driving it from 5 to 2 halves the cost of every future project.
