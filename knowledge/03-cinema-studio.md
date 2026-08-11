# Cinema Studio 3.5 — Full Settings Reference

Eight parameters applied at generation time. These are the **foundational visual logic**; the prompt
only describes what happens inside it.

> *"The prompt describes what happens. The settings describe the world it happens in. Getting both
> right is what makes Cinema Studio 3.5 produce output that does not look like AI video."*

---

## The Eight Parameters

### Genre (7)
`General` · `Action` · `Epic` · `Drama` · `Comedy` · `Horror` · `Noir`

- **Action** — kinetic compression
- **Epic** — scale; environment as protagonist
- **Drama** — witness-mode lighting
- **Comedy** — lighter framing
- **Horror** — uncomfortable angles
- **Noir** — shadow logic

### Color Palette (9)
`Auto` · `Naturalistic Clean` · `Bleached Warm` · `Hyper Neon` · `Teal & Orange Epic` ·
`Sodium Decay` · `Cold Steel` · `Bleach Bypass` · `Classic B&W`

- **Naturalistic Clean** — true-to-life, documentary
- **Bleach Bypass** — hard contrast, blown highlights (war/grit)
- **Cold Steel** — cold steel-blue drape
- **Teal & Orange Epic** — cold shadow vs warm gold

### Camera MoveSet Style (10)
`Auto` · `Classic Static` · `Silent Machine` · `One Take` · `Epic Scale` · `Intimate Observer` ·
`Impossible Camera` · `Documentary Snap` · `Raw Chaos` · `Dreamy Flow`

- **Raw Chaos** — aggressive shake, drifting focus; ground-zero immersion
- **Epic Scale** — IMAX-level movement

### Lighting (7)
`Auto` · `Soft Cross` · `Overhead Fall` · `Contre-jour` · `Window` · `Practicals` · `Silhouette`

**⚠️ The most important setting.** *"The mistake most people make is treating lighting as a style
preference. It is causal."* Every preset tells the model something about the physical world.

| Preset | Behavior | Use when |
|--------|----------|----------|
| **Contre-jour** | Source behind subject facing camera; warm halo | Sunset fields, romantic/heroic rim |
| **Soft Cross** | Half face lit, half deep shadow; smooth transition, high contrast | Interrogation, tension |
| **Silhouette** | Subject against bright background; face unreadable | Skyline, mystery |
| **Practicals** | Only sources visible in frame; no hidden fill | Candlelight, headlights, muzzle fire |
| **Window** | Soft flow fading with distance from source | Interiors with natural light |
| **Overhead Fall** | Top-down | Industrial, clinical |

*Mismatch example: a lavender field at sunset with `Overhead Fall` turns romantic golden-hour into
"an industrial location."*

### Camera (3)
`Raw 16mm` · `Fine Film` · `Clean Digital` — base image character and grain structure.
**Fine Film** = warmth and organic detail of 35mm.

### Lens (6)
`Auto` · `Clinical Sharp` · `Extreme Macro` · `Anamorphic` · `Warm Halation` · `Vintage Haze`
**Anamorphic** = horizontal sweep and oval bokeh.

### Focal Length (5)
`8mm` · `14mm` · `35mm` · `50mm` · `75mm` — **35mm ≈ natural human perspective**, versatile default.

### Aperture (3)
`f/1.4 Wide Open` · `f/4 Moderate` · `f/11 Deep Focus`
**f/11** keeps foreground and background simultaneously sharp.

---

## Proven Recipes (from official examples)

### War / sea crossing under bombardment — 15s
```
Genre: Action | Color: Bleach Bypass | MoveSet: Raw Chaos | Lighting: Practicals
Camera: Fine Film | Lens: Clinical Sharp | Focal: 14mm | Aperture: f/4
```
7 shots. Opening line used:
`"8K visceral, photoreal WAR-DRAMA cinema — soldiers crossing the sea to a hostile shore under
bombardment, then landing under fire, built around a gripping 2-second hook. Handheld, alive,
immersive, documentary-grade."`

### Rally chase at dusk — 14s
```
Genre: Action | Color: Cold Steel | MoveSet: Raw Chaos | Lighting: Practicals
Camera: Fine Film | Lens: Anamorphic | Focal: 14mm | Aperture: f/4
```
6 shots: drift spray → cockpit CU → acceleration tracking → pothole splash → airborne → landing impact.

### Dark fantasy — paladin vs titan — 15s
```
Genre: Epic | Color: Teal & Orange Epic | MoveSet: Epic Scale | Lighting: Contre-jour
Camera: Fine Film | Lens: Anamorphic | Focal: 35mm | Aperture: f/4
```
8 shots: macro hook → sword extraction keyframe → clash → strike/recoil → knockback → blade charge →
cleaving swing → impact finale.

**Pattern across all three:** a 2-second hook shot opens, `Fine Film` is the default camera, `f/4` the
default aperture, and lighting is always chosen *causally* from what physically lights the scene.

---

## Workflow

1. Select or create project
2. Establish character / location / prop assets in the **Elements** system (reusable across shots)
3. Set the eight director-panel parameters
4. Write (or have Claude generate) the shot-specific prompt
5. **Review the prompt before generating** — Claude never triggers generation directly
6. Click Generate manually
7. Iterate the shot list with consistent settings and asset references

**Lock genre, lighting, and lens once per scene — not per shot.** Consistency across shots comes from
holding settings still.

### Scene continuation
- *"Leave the prompt empty. Select your character and your location. Cinema Studio handles the rest."*
- For multi-shot: upload the scene keyframe as start frame, attach character sheet + location as refs.
- To continue: upload the previous clip as context and describe the next beat — model continues with
  same face, clothes, environment.

### Claude Chat integration
Adjusts settings conversationally, sees all project characters/locations/props via `@tags`, breaks
scripts into shot lists with pre-filled camera parameters, writes prompts for review. **Never
auto-generates.**
