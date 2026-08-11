# Buying Credits — Purchase Strategy

Verified live 2026-08-08. **Prices change; re-check before any purchase.**

> **The headline finding: top-up packs are the most expensive credits on either platform.**
> Upgrading the subscription tier is cheaper per credit at every level. Top up only when you need
> credits *this minute* and cannot wait for a cycle.

---

## Kling — subscription vs. top-up

### Subscription (monthly billing, renewal rate)
| Tier | First month | Renews at | Credits/mo | **$ per 100 cr** |
|------|------------|-----------|-----------|------------------|
| Standard | $6.99 | $8.80 | 660 | $1.33 |
| Pro | $25.99 | $32.56 | 3,000 | **$1.09** |
| Premier | $64.99 | $80.96 | 8,000 | **$1.01** |
| Ultra | $127.99 | $159.99 | 26,000 | **$0.62** |

*(First-month prices are first-subscription-only promos. Budget on the renewal rate.)*

### Annual billing
Advertised **−34%** (vs −12% monthly). Estimated effective rates — **confirm at checkout**:
Standard ≈$1.00 · Pro ≈$0.81 · Premier ≈$0.76 · **Ultra ≈$0.46 per 100 cr**.

### One-time top-up packs
| Price | Credits | $ per 100 cr |
|-------|---------|--------------|
| $5 | 330 | $1.52 |
| $10 | 660 | $1.52 |
| $20 | 1,320 | $1.52 |
| $50 | 3,500 (3,300 + 200 bonus) | $1.43 |
| $100 | 7,500 (6,600 + 900 bonus) | $1.33 |
| $200 | 16,000 (13,200 + 2,800) | **$1.25** |
| $600 | 48,000 (39,600 + 8,400) | $1.25 |
| $1,200 | 96,000 (79,200 + 16,800) | $1.25 |

**Packs plateau at $1.25/100 — worse than the Pro subscription ($1.09) and double Ultra ($0.62).**
Buying the $1,200 pack is strictly worse value than subscribing to Ultra.

- Credits are valid **2 years**; non-refundable, non-transferable, cannot be exchanged for membership.
- **Referral code: 10% bonus credits on first month, up to 1,500 bonus** — free, use it on any first
  subscription.

### What credits buy (Kling VIDEO 3.0)
| Output | Credits |
|--------|---------|
| 5s 720p, silent (prototype) | 30 |
| 5s 1080p, silent | 40 |
| 5s 1080p + native audio | 60 |
| 10s 1080p + audio | 120 |

**Cost per finished minute** (12 × 5s shots, 2 attempts each, prototype at 720p silent + final at
1080p w/ audio = 90 cr per usable shot → ~1,080 cr/min):

| Buying at | $/finished minute |
|-----------|------------------|
| Top-up packs ($1.25/100) | ~$13.50 |
| Pro sub ($1.09/100) | ~$11.77 |
| Premier sub ($1.01/100) | ~$10.91 |
| Ultra sub ($0.62/100) | **~$6.70** |
| Ultra annual (≈$0.46/100) | **~$4.97** |

Without the prototype-silent discipline (2 × full-price attempts = 120 cr/shot) the same minute costs
**33% more**. The discipline is worth roughly one tier upgrade.

---

## Higgsfield

| Plan | Credits/mo | Annual price | Notes |
|------|-----------|-------------|-------|
| **Ultra** | 6,000 (slider to 9,000) | **$194/mo** (from $258, 25% off) | "Lowest cost per credit"; 8 parallel video/image |
| Team | 2,000 total (1,000/seat) | $65/seat/mo (from $79) | 2–9 members |
| Scale | 12,500 (2,500/seat) | $150/seat/mo (from $245) | 5–15 members |

**Ultra includes 7 unlimited & free generation models**, notably **Kling 3.0 (7-day unlimited)** and
Nano Banana Pro 2K — i.e. a route to Kling capacity without spending Kling credits.

### ⚠️ Two constraints that decide the automation strategy
1. *"Unlimited models and Free Generations on plans are accessible only via higgsfield.ai and are **not
   accessible on MCP/CLI, Canvas or Supercomputer**."*
   → **Unlimited and programmatic automation are mutually exclusive.** If we buy an unlimited window,
   drive it through the web UI (browser-use), not the MCP. Plan the two modes separately.
2. *"Unlimited mode allows fewer parallel gens"* and may be speed-throttled at peak. Unlimited trades
   throughput for cost.

### The "33-day Unlimited" offer — resolved 2026-08-08

**It is not a separate purchase.** It's a bundled benefit of the **Ultra plan at $194/mo billed
annually** (list $258, 25% off) — i.e. a **~$2,328/year commitment**, not a small promo buy.

What Ultra's unlimited bundle actually contains (the card's fine print, which differs from the banner):
| Model | Unlimited window | Cap |
|-------|-----------------|-----|
| Seedance 2.5 | **33 days** | 720p, 25s |
| Seedance 2.0 | **14 days** | 1080p, 10s |
| Nano Banana 2 | 7 days | 2K |
| **Kling 3.0** | 7 days | — |
| Nano Banana Pro | 7 days | 2K |

⚠️ **The banner overstates it.** It headlines "33-day Unlimited Seedance 2.5 **& Seedance 2.0**", but
Seedance 2.0 actually gets **14 days**, not 33. Read the card, not the banner.

### ⚠️ The urgency is manufactured — do not buy on a countdown
Evidence this is a permanent rotating promo, not a rare event:
- Higgsfield's own blog post `free-unlimited-ai-video-generation-2026` documented an unlimited offer
  expiring **"July 23, 1:30 PM UTC."**
- On **Aug 8** the site showed another countdown — labelled *"**Extended** Unlimited offer expires
  in..."*, which openly admits it is an extension of a prior deadline.
- Every plan card carries a permanent "25–30% OFF" badge.

**Treat all Higgsfield countdowns as marketing.** There will be another one. Never let a timer drive
a subscription decision — decide on measured burn rate instead.

---

---

## 🔑 The Biggest Cost Lever: external voice instead of native audio

Kling VIDEO 3.0 charges **12 cr/s with native audio vs 8 cr/s without** — audio is a **+50% surcharge**
(equivalently, going silent saves **33%** of every clip).

Saidul has **ElevenLabs** with a cloned voice. So:

| Content type | Route | Why |
|---|---|---|
| **Narration / VO / faceless** (no visible lips) | Generate **silent at 8 cr/s**, add ElevenLabs VO in post | Saves 33% per clip with zero quality loss — nothing on screen needs to sync |
| **On-camera dialogue** (lips visible) | Native audio, or Kling Lip Sync | Sync can't be faked after the fact |

For any narrated or faceless format this is free money — it cuts a third off the video budget on every
single generation. See `07-audio-lipsync.md` for the full ElevenLabs integration.

---

## Decision Rules

1. **Never buy top-up packs as the default.** They're the worst rate on both platforms. Upgrade the
   subscription instead.
2. **Top up only for:** an urgent mid-cycle shortfall on a deadline, or a genuinely one-off burst where
   a recurring plan would sit idle afterward.
3. **Buy unlimited windows during the *learning* phase, not the polished phase.** Attempts-per-shot is
   highest while we're calibrating; unlimited makes that learning free. Once attempts/shot is low,
   metered credits get cheaper than a subscription bump.
4. **Match the tier to a measured burn rate, not a guess.** Track credits/finished-minute in
   `LESSONS.md` for one project, then size the plan. Overbuying a tier wastes more than top-ups do.
5. **Annual only after a full month of measured usage.** −34% is real, but it locks a year.
6. **Prefer Higgsfield unlimited windows for volume/experimentation; Kling metered credits for
   precision finals.** Kling's per-second billing punishes iteration; unlimited doesn't.
7. **Use a referral code** on any first subscription (10% bonus, up to 1,500 credits).
8. Kling credits last **2 years** — buying ahead during a genuine sale is not wasted, but only after
   the burn rate is known.

---

## Current State (2026-08-08)
- **Kling:** Standard plan, **428 credits**, refill Aug 18, 20 credits expiring within 5 days.
- **Higgsfield:** logged in; plan tier and balance not yet confirmed — **verify before purchasing.**
- Saidul tops up when needed; credits are not a hard ceiling, but money is finite — optimize
  **cost per finished minute**, not raw credit count.
