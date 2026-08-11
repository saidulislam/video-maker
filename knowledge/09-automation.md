# Automation — MCP, API, Browser

Clicking a UI wastes credits on misclicks and cannot batch. Prefer programmatic control.

---

## Higgsfield MCP (highest leverage — set this up)

A Model Context Protocol connector letting Claude talk **directly to Higgsfield's generation engine**
instead of manual file shuffling.

**Setup (claude.ai web/desktop connectors):**
1. Settings → Connectors
2. "Add custom connector"
3. Name: `Higgsfield` · Server URL: `https://higgsfield.ai/mcp`
4. Connect

**For Claude Code**, add to MCP config instead:
```json
{
  "mcpServers": {
    "higgsfield": { "type": "http", "url": "https://higgsfield.ai/mcp" }
  }
}
```
Or: `claude mcp add --transport http higgsfield https://higgsfield.ai/mcp`

**Capabilities documented:** motion-design generation, approve-and-generate flow, parallel multi-project
rendering, storyboard planning. Rendering runs on Seedance 2.0. Maintains stylistic consistency across
shots automatically.

**Unknown / to verify:** authentication method, exact tool names, whether it exposes full Cinema
Studio parameters, rate limits, and how credits are billed through MCP. **Verify before trusting a
batch run to it.**

---

## Kling API

Kling has a public API (Kling Open Platform). Requires an API key — none configured yet.

If Saidul provisions one, store it in `.env` (never commit) and script generation + polling in
`scripts/`. Batch submission plus polling beats UI clicking for any volume work.

---

## Browser Control (fallback, works today)

Use the `browser-use` skill — CDP into Saidul's live Chrome, where both services are already logged in.

```bash
browser-use <<'PY'
new_tab("https://higgsfield.ai/")
wait_for_load()
print(page_info())
PY
```

**Learned gotchas:**
- Screenshot helper is `capture_screenshot()` (not `screenshot()`); writes to
  `~/.config/browser-harness/tmp/shot.png`
- `Runtime.evaluate` timing out = the attached tab is busy (e.g. a playing video). Open a fresh
  `new_tab()` rather than debugging the daemon
- Prefer the accessibility tree over screenshots for finding elements:
  `cdp("Accessibility.getFullAXTree")["nodes"]`
- Kling's SPA renders sparse in the DOM — screenshot to inspect it visually
- `browser-use --doctor` for connection diagnostics

**Rule: never click Generate without explicit approval.** Every click is billable.

---

## Prompt-Builder Skill

Higgsfield distributes a `prompt-builder.skill` / "Motion Design Skill" file for Claude
(Customize → Skills). The official workflow: upload the skill, attach the script plus all asset
sheets to one chat, and have it emit the element list and shot prompts.

**Our equivalent lives here** — `knowledge/08-templates.md` plus `CLAUDE.md`. If we find the official
skill adds something ours lacks, fold it in rather than switching.

---

## Local Post-Production (ffmpeg)

Assembly, music, and grading happen locally — never in the generation.

```bash
# Extract frames for review (I cannot watch video — this is how I verify output)
ffmpeg -i shot.mp4 -vf fps=2 frames/f_%03d.png

# Grab first/last frame for chaining clips
ffmpeg -i shot.mp4 -vf "select=eq(n\,0)" -vframes 1 first.png
ffmpeg -sseof -0.1 -i shot.mp4 -vframes 1 last.png

# Concatenate a shot list
ffmpeg -f concat -safe 0 -i shots.txt -c copy out.mp4

# Add the music bed in post
ffmpeg -i out.mp4 -i music.wav -filter_complex "[1:a]volume=0.3[m];[0:a][m]amix=inputs=2" final.mp4
```

**Always extract frames to verify a generation rather than assuming it succeeded.**

---

## Automation Priority

1. **Higgsfield MCP** — set up and validate first; biggest leverage
2. **Kling API** — if/when a key exists; best for volume
3. **browser-use** — works now, use for anything not yet automated
4. **ffmpeg locally** — all assembly and post
