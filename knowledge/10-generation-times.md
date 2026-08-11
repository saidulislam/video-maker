# Generation Times & Throughput

Time is the second budget. A 4x slower model changes how many iterations fit in a session, which
changes what's achievable in a day.

---

## Baseline: 8-second clip @ 720p

| Model | Queue | Generation | Total |
|-------|-------|------------|-------|
| **Kling** | ~10s | ~77s | **~1.5 min** |
| **WAN** | ~4s | ~85s | **~1.5 min** |
| **Veo** (1080p) | ~3s | ~127s | **~2 min** |
| **Seedance** | ~10–34s | ~206s | **~3.5–4 min** |

**Seedance is ~2.5x slower than Kling** — on top of being ~2–4x more expensive. The case for
iterating on Kling and escalating only when you need Seedance's 9-reference capability is now
both a cost *and* a time argument.

---

## Duration Scaling (roughly linear)

**Kling @ 720p**
| Clip | Time |
|------|------|
| 5s | ~60s |
| 8s | ~77s |
| 15s | ~130s |

**Seedance @ 1080p**
| Clip | Time |
|------|------|
| 4s | ~226s |
| 15s | ~307s |

---

## Resolution Impact (Kling, 8s)

| Resolution | Time | Multiplier |
|------------|------|-----------|
| 720p | ~77s | baseline |
| 1080p | ~191s | **2.5x** |
| 4K | ~170s | ~2.2x |

Resolution multiplies **time** as well as credits. Validating at 720p saves both.

---

## Queue & Concurrency

- **Peak traffic ≈ 01:00–08:00 UTC** — queue waits run meaningfully longer. That is **20:00–03:00
  US Eastern**, i.e. exactly Saidul's likely evening working window. Schedule heavy batches outside it
  where possible.
- **Parallel chats:** 3 on Plus · 10 on Ultra. Run generations in parallel rather than sequentially.
- ⚠️ **But Unlimited mode is capped at 1 concurrent generation** — parallelism and Unlimited are
  mutually exclusive. Choose per batch: cheap-and-serial, or fast-and-billed.

---

## Planning Math

A 25-shot short at 3 attempts per shot = 75 generations.

| Route | Per gen | Serial | With 10 parallel |
|-------|---------|--------|------------------|
| Kling 720p | ~1.5 min | ~1.9 hrs | ~11 min |
| Seedance 720p | ~4 min | ~5 hrs | ~30 min |

**Implication:** prototype passes belong on Kling in parallel. Reserve Seedance for the final pass on
shots that genuinely need it.

---

## Speed Playbook

1. Run parallel chats instead of sequential generation
2. Validate at 720p — 2.5x faster as well as cheaper
3. Avoid the 01:00–08:00 UTC peak for large batches
4. **Prototype without audio** — audio adds 50–100% to cost and to processing
5. Batch the same-settings shots together to avoid re-deciding parameters
