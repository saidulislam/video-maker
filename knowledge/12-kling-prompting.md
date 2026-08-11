# Kling Prompting — Formulas & Syntax

Source: Kling official docs. **Kling rewards a different prompt style than Seedance/Cinema Studio —
see the warning below before applying `01-prompt-craft.md` here.**

---

## ⚠️ The Two Platforms Want Opposite Things

| | Seedance / Cinema Studio (Higgsfield) | Kling |
|---|---|---|
| Prompt style | Dense, labeled sections, exhaustive locks | **Simple words, simple sentences** |
| Scope | Many elements specified at once | **One core theme per generation** |
| Guidance | "Specify everything or the model decides" | *"Avoid overwhelming the prompt with too many complex instructions"* |
| Structure | Custom section headers | **Fixed formulas** (below) |

Kling's own advice: *"Simplify the creation scene: focus on one core theme in each creation to avoid
stacking too many elements (e.g. multiple ambient sounds + complex speech)."* and *"describe each
element separately."*

**How to reconcile:** specification density still wins — but on Kling you spend it on the **structured
controls** (Elements, Motion Brush, camera controls, start/end frames, per-shot syntax) rather than on
prose. Push complexity into the UI features, keep the text clean. On Seedance, the prose *is* the
control surface.

---

## Core Formulas

### Text-to-Video
```
Prompt = Subject (+ description) + Subject Movement + Scene (+ description)
         + [Camera Language + Lighting + Atmosphere]   ← optional
```
- **Subject description** — list as several short phrases: build, hair, clothing, facial features, posture
- **Movement** — keep it achievable in 5–10s
- **Camera language** — ultra-wide, bokeh, close-up, telephoto, low-angle, high-angle, aerial, depth of field
- **Lighting** — ambient, morning light, sunset, interplay of light and shadow, Tyndall effect, artificial

Escalation example from the docs:
1. `A giant panda is reading a book in a café.`
2. `A giant panda wearing black-framed glasses is reading a book in a café, with the book placed on the table. On the table, there is also a cup of coffee emitting steam, and next to it is the café's window.`
3. `In the shot, a medium shot with a blurred background and ambient lighting captures a scene where a giant panda, adorned with black-framed glasses, is reading a book in a café... with a cinematic color grading applied.`

### Image-to-Video
```
Prompt = Subject + Movement, Background + Movement, ...
```
The scene already exists in the image — describe only subjects and intended motion. List multiple
subjects sequentially.

**Critical:** `"Put on sunglasses"` fails — the model may just pan across the painting. `"Mona Lisa puts
on sunglasses with her hand"` works. **Always name subject + movement**, never movement alone.

### Extend
```
Prompt = Subject + Movement
```
Must match the original subject. Unrelated text causes a camera cut.

### Motion Brush
```
element + motion       e.g. "a puppy running on the road"
```

---

## Voice Control Syntax (the highest-value syntax on the platform)

```
Prompt = Scene + [Element @ Voice Name] + Motion
         + Audio (dialogue / singing / SFX / music) + Others (style / emotion / camera)
```

### ✅ Correct format
```
[Role Name] @VoiceName: "Dialogue."
```

Working example:
```
Police interrogation scene. In a tense police interrogation, [Detective Li @Mr. Wang's voice]
stands and demands, "Where's the evidence?" [Suspect Zhang @Xiaohong's voice] lowers his head,
trembling slightly, and replies, "I don't know anything." The overall tone is serious and
intense, with close-up shots focusing on their exchange.
```

**Best for two-character dialogue. Performance degrades at three or more speakers.**

### ❌ Six formats that break voice binding
| Mistake | Bad example |
|---------|-------------|
| Voice used as the element (no character) | `[@Female Narrator Voice] calmly says: "..."` |
| Two characters bound to the same voice | `[Guard A@Friend's Voice] ... [Guard B@Friend's Voice]` |
| Voice tag placed after the dialogue | `[A]: "Line A." [B]: "Line B." @Voice` |
| Voice tag embedded inside the dialogue | `[Protagonist]: "I've decided @My Voice to leave."` |
| Voice bound to an action or non-human sound | `[police siren @my voice] wailing` |
| Binding conflicts with the character | `[A tall man @a sharp, high-pitched female child voice]` |

### Voice creation requirements
5–30s clip · **single speaker, no overlap** · neutral emotion · steady rate · no background noise ·
mp3/wav/mp4 (app: video only). Up to **200 voices**. Cannot extract from sound-effect works, pre-2.6
videos, or 2.6 videos generated without Native Audio.

Limits: voice output is Chinese + English (2.6); VIDEO 3.0 adds Japanese, Korean, Spanish with
code-switching. Singing consistency is weaker.

---

## Multi-Shot Syntax (VIDEO 3.0)

**Multi-Shot toggle on** → the model plans shot transitions itself (AI Director).
**Custom Multi-Shot** → you control count, duration, and content per shot. Requires Multi-Shot on.

Two proven notations:

```
Shot 1 (3s): Close-up on the comedy open-mic stage, with a large retro neon "KLING" sign...
Shot 2 (4s): Mid-close shot of @Little Scholar, who says, "Forget the crazy diets..."
Shot 3 (2s): Switch to the audience laughing loudly.
```

```
[00:00 - 00:02] Medium shot: @Goro gestures emphatically with a lit cigarette...
                Audio: The faint, organic crackle of the cigarette tip under his words.
[00:02 - 00:04] Close-up: @Goro's weathered face fills the frame...
                Audio: Cigarette crackle continues; room tone low and tight.
```

The timecode form with a per-shot `Audio:` line is the strongest structure — it's how Kling's own
creative partners write.

Simple shot-list form also works:
```
shot 1, profile shot of black man driving a truck, cinematic handheld.
Shot 2, frontal macro shot of black man driving a truck, cinematic handheld.
Shot 3, macro shot of hands on the steering wheel, cinematic handheld.
```

Referencing elements: `@ElementName` or `[@ElementName]`, and `@Image1` for reference images.

---

## Multi-Character Dialogue (VIDEO 3.0)

Pair each character with their line directly; the model matches speaker to dialogue. Handles 3+
characters (2.6 could not).

```
Mom (softly, in a surprised tone): Wow, I didn't expect this plot at all.
Dad (in a low voice, agreeing, in a calm tone): Yeah, it's totally unexpected.
Boy (in an excited tone): It's the best twist ever!
```

**Dialects/accents:** simply tag them — `speaks in English with an Indian accent`, `in Cantonese`.
Supported: Chinese (Northeastern, Beijing, Taiwanese, Cantonese, Sichuanese), English (American,
British, Indian).

---

## Known Model Weaknesses (design around these)

- **Numbers are unreliable** — *"current large video models are not sensitive to numbers"*; don't
  expect `10 puppies` to yield exactly ten
- **Complex physics fails** — ball bouncing, high-altitude throw trajectories
- Deviating far from the source image triggers a camera cut
- Start/end frames that differ too much trigger a shot switch
- Motion Brush trajectories on immovable objects become camera moves

## Useful Tricks
- Split-screen: `4 camera angles, representing spring, summer, autumn, and winter`
- Style cue: words like `Oriental mood`, `China`, `Asia` steer toward Chinese subjects and styling
- Text in frame: VIDEO 3.0 renders signs/captions/logos accurately and preserves them from the source image

## Improving Results (official)
1. Clear, specific prompt — but describe each element **separately**
2. Image–text alignment: don't pair "outdoor camping" text with an indoor reference
3. Set duration/resolution explicitly rather than accepting defaults
4. One core theme per generation
