# video-maker — a production system for cinematic AI video

This is the complete operating system behind **Golden Hour**, a 2m35s action short generated with
[Higgsfield](https://higgsfield.ai) (Seedance 2.0) and [Kling](https://kling.ai) — written, shot,
scored and cut in a single day.

It is not a tutorial. It's the actual working repo: the doctrine, the distilled vendor knowledge,
the shot specs, the verbatim prompts that shipped, and — most usefully — **the log of everything
that failed and what it cost.**

---

## The thesis

> **A prompt only carries what gets written into it. Everything left out still gets decided —
> just by the model instead of by you.**

Every "AI-looking" artifact traces back to an unspecified variable. Faces drift because identity
wasn't anchored. Hands fuse because contact points weren't named. Motion floats because physics
wasn't stated.

And the cost corollary, which is the whole economic argument:

```
True cost = (credits per generation) × (average attempts per usable shot)
```

Attempts are driven by underspecification. So **spec discipline is the quality strategy and the cost
strategy — the same lever.** Writing a looser prompt to save money is the most expensive thing you
can do.

---

## What's here

| Path | What it is |
|------|-----------|
| [`CLAUDE.md`](CLAUDE.md) | The operating doctrine — workflow, quality bar, cost rules, model routing |
| [`LESSONS.md`](LESSONS.md) | **Empirical findings from real paid generations.** Outranks everything else |
| [`knowledge/`](knowledge/) | 14 files distilled from ~30 Higgsfield guides + all 26 Kling official docs |
| [`projects/golden-hour/`](projects/golden-hour/) | The film: spec, keyframe board, cost log, and every shipped prompt |

Start with `CLAUDE.md`, then `LESSONS.md`. The `knowledge/` files are reference — pull them when a
specific question comes up.

---

## Findings worth stealing

Learned the expensive way, on real credits:

- **A 15-second generation is coverage, not a take.** Harvest the good seconds and cut the rest —
  most "failed" generations contain 3–6 usable seconds.
- **Two independently-moving subjects in one frame is a physics fail.** A falling body plus an
  aircraft made the model freeze one of them mid-air, twice. Fix: every shot is single-subject;
  convergence happens in the edit.
- **Give motion a physical cause.** "He falls" rendered as a floaty T-pose; "he sprints two steps and
  launches head-first" produced a real dive. State the push-off, not just the result.
- **References are casting.** Attach only the people who belong in the scene — a stray reference puts
  that person in the room.
- **Reference photos are wardrobe too.** Elements reproduce the clothes in their source images;
  wardrobe belongs in the prompt, and references should be curated to avoid leaking it.
- **Content filters lie about their reasons.** A rejected shot reported "copyright restrictions"
  when the actual trigger was a held trigger-pull close-up. Rejections refund; editorial workarounds
  beat prompt-fighting.
- **Negative constraints leak.** "No emblem, no logo" still produced emblem specks on chest close-ups.
  Verify frames; don't trust the prompt.
- **Upscale, don't regenerate, once picture is locked.** Same prompt ≠ same take. A fidelity upscale
  preserved every approved performance for ~2 credits; regeneration would have re-rolled all of them.
- **Verify by frame extraction, never by vibes.** Every claim in `LESSONS.md` was checked with
  `ffmpeg` contact sheets at 2–8fps. Two artifacts (a fused airframe, a reappearing logo) were
  invisible at thumbnail scale and only surfaced in dense scans.

---

## Working method

```
spec → cheap keyframe → approve → generate 15s chunk → frame-verify →
harvest the good seconds → assemble → score & sound design → upscale
```

Storyboard in the cheap medium. Generate the hardest shot first. Change one variable per iteration.
Prototype at low resolution and silent, then finish once. Log every outcome — a generation you
don't learn from is one you pay for twice.

---

## Notes on this repo

- **Media is not included.** The film's raw and cut footage runs to several GB, well past GitHub's
  limits. The docs are the transferable part.
- **A real person co-stars.** Her name, photographs, and all personal description have been removed;
  she appears throughout as "the pilot." The portrayal rules written for her are summarized as a
  principle rather than reproduced, because they're hers, not mine.
- **Prices and model names go stale fast.** Everything here was accurate in August 2026 and should be
  re-verified in the live UI before you rely on a number.
- Vendor documentation is marketing as much as documentation. Where their claims and our measured
  results disagreed, `LESSONS.md` is the one that was paid for.

---

## License

[MIT](LICENSE) for the documentation and methodology. Generated media, third-party model outputs,
and vendor documentation quoted herein remain subject to their respective terms.
