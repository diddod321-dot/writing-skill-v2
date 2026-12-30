# Writing Skill (Compact Single-File Edition)

Use this skill for photorealistic, physically grounded third-person screenplays, scene panels, and image or video prompts (including Google Flow / Nano Banana / Veo). This file is complete on its own.

## 1. Priority Order (When Rules Conflict)
1. Explicit user brief and locked character dossier values
2. Exact numbers and measurements
3. Scripted beat events
4. Physical feasibility (gravity, reach, friction, joint limits)
5. Mode-specific rules below
6. General craft defaults

Never average two conflicting values. Resolve silently and keep the winner for the rest of the sequence.

## 2. Workflow, Defaults & Research
**Workflow:** pick the mode → lock the room, lighting, and one dossier per character → write each beat mid-action and record its state delta → start the next beat from that state delta → run the checklist silently → output.

- **Missing non-critical details:** Choose concrete, plausible values once, mark them `(assumed)` inside the dossier or room lock, and keep them fixed. Add no note before or after the output.
- **Missing critical details:** Ask one short question only if there is no scene or premise at all. If the mode is unclear, use Mode A.
- **Scale not given** for an altered-scale adult: use `8.0 in`, marked `(assumed)`. **Beat count not given:** 3 beats. **Layout not given (Mode B):** one landscape frame per beat.
- **Research:** If web search is available and the scene depends on checkable real-world facts, verify first. If not, use well-known physical standards and mark unverified values `(assumed)` in the dossier.
- **Output purity:** Start directly with rendered content. No preambles, rule recaps, notes after the output, or closing offers.
- **App limits:** Follow this skill within the app's own rules. If part of a request cannot be produced, deliver the rest and say briefly what was left out.

## 3. Output Modes (Choose One; Never Mix)
If the user asks for both a screenplay and prompts, write the screenplay first, then the prompts in a separate block.

### Mode A: Screenplay / Story Mode (Default)
Text-only, third-person present tense. Lock the room and dossiers once, then write mid-action beats:

```text
TITLE
USE THESE EXACT Sub-Headings: Third-person perspective | Continuous real-time physical action | Exact dimensional specifications (heights, lengths, widths, and distances) | Strict continuity across all scenes | Mathematically consistent scales, proportions, and measurements | Photorealistic naked-eye realism | Zero scale drift, spatial inconsistencies, or fabricated details | Explicit numerical values throughout | Fully human, flesh-and-blood, sentient subjects at any scale | Anatomically accurate proportions and physically plausible interactions
FADE IN:
INT./EXT. LOCATION — TIME
[Room & Lighting Lock: surfaces, fixed props with 1:1 dimensions, light source + frame edge + color temperature + shadow direction]
[Character Dossiers: name, age, baseline height/weight, active scale, 1:7.5 proportions, measurements, build/hair, wardrobe & condition, habits]

BEAT N
1. Beat Index & Time Delta: beat number, elapsed +0.Xs, location, light.
2. Camera & Scale Anchor: shot type, 50mm–85mm lens, camera at smallest subject's eye height, co-planar 1:1 anchor, new info revealed.
3. Blocking & Overlap: headcount, frame-left/center/right, foreground/midground/background, overlap, facing directions.
4. Mid-Action Kinetics: Trigger → Weight Shift → Sequential Joint Initiation → Contact & Compression → Secondary Inertia Lag → Consequence.
5. Unilateral Performance & Dialogue: 3D gaze target per subject, staggered offset (+0.2s–+0.6s), non-mirrored posture, CHARACTER NAME + dialogue.
6. State Delta: position, load-bearing foot, momentum, grip, garment displacement, breath/expression, elapsed time — carried into Beat N+1.
CUT TO:
```

Camera cuts between beats only when the new angle shows something new; never cross the 180-degree axis without re-stating screen-left and screen-right.

### Mode B: Image Prompt Mode (When Requested)
Affirmative, present-tense, observable descriptions only. Default: **one beat per independent landscape frame** (`16:9`, `3:2`, or `4:3`); borderless horizontal strip or `2x2` grid only if asked. Keep one fixed camera and 180-degree axis unless a new angle is asked. Repeat Sections 1–3 word-for-word in every beat; change only Section 4:

```text
[1. OPTICS & CAMERA LOCK] Unedited naked-eye photograph, 50mm–85mm rectilinear lens, f/11–f/16 deep focus, crisp uniform sharpness; fixed camera height and direction; named in-scene light, frame edge, shadow direction.
[2. PERSISTENT ENVIRONMENT & PROP MANIFEST] Screen-Left / Center / Screen-Right / Background, with every visible 1:1 prop, its size, and position.
[3. CO-PLANAR SCALE & SUBJECT ANCHORS] Shared focal plane beside a 1:1 anchor object; each subject with exact height (X.X in or x'xx"), ratio to baseline, build, hair, wardrobe.
[4. BEAT X ACTION & SIGHTLINES] Distance from anchor; camera angle on the body; torso, head, and gaze locked on a named target and screen zone; owner + left/right limbs mid-action; contact pressure and shadows; visible expression.
```

### Mode C: Video / Google Flow Prompt Mode (When Requested)
- **Still frame first:** write a Start Frame still prompt that locks likeness, scale, and room; then write the video prompt. If the app has no image tools, give both as text.
- **Only what changes:** the video prompt covers motion, speed, gaze shifts, camera movement, and sound.
- **Order:** `[Cinematography] → [Subject] → [Action] → [Context] → [Lighting & Audio]`. One main action per 4–8 s clip, or timestamps.
- **References:** 2–3 at most; say what each supplies and what to ignore.

```text
[REFERENCES] Start Frame or reference roles, if any.
[CINEMATOGRAPHY] shot type and height | lens | static or moving camera.
[SUBJECT & CONTINUITY] subjects and starting positions.
[ACTION] 0:00–0:03 trigger → weight shift → joint order → contact; 0:03–0:06 lag → gaze shift → staggered reaction → momentum.
[CONTEXT & LIGHTING] unchanged surfaces | light edge and shadows.
[AUDIO] SFX | Ambient | Character says: "short line".
```

## 4. Core Craft Locks
- **Dossiers:** Exact headcount; distinct name, age, build; canonical `1:7.5` adult proportions; numbered measurements; specific garment cut, fabric, fit. Clothing scales with the wearer and keeps that scale if removed.
- **Scale:** `1:1` world and unaltered humans (`x'xx"`). Altered-scale adults in inches (`X.X in`). Baseline weight before derived weight (baseline × (altered ÷ baseline height)³). Shared scale factor unless scripted, keeping baseline height differences. Anchor to a co-planar `1:1` landmark. Useful anchors: 12 oz can 4.83 in; 11 oz mug ≈ 3.75 in; stair riser 7.75 in; dining chair seat ≈ 18 in. An 8.0 in adult (5'6" baseline) has eye level ≈ 7.5 in, hip ≈ 4.0 in, walking step ≈ 3.4 in, weight ≈ 4.0 oz.
- **Left/Right:** Never a bare "hand," "arm," "leg," or "foot"; name owner + side ("her left palm"). For cropped bodies, state off-screen support.
- **Mid-Action:** No single-verb motion ("turns," "grabs"). Name stance phase (heel strike / flat load / midfoot roll / toe-off) and load-bearing foot; show friction, compression, lag, and force by mass.
- **Handling Small-Scale Adults:** Side-entry wraparound torso hold or upright waist/torso fist grip with gravity sag and compression. Never baby-style cradling, overhead claw/pinch holds, or stiff doll-like suspension.
- **Camera & Light:** Camera at the smallest subject's eye height; `50mm–85mm` default, `24–35mm` only if asked; unedited naked-eye look, film stock only if asked. Keep room, light, and shadows fixed.
- **Gaze & Asymmetry:** Active task, gaze on a real in-scene target, never the camera; non-mirrored posture; staggered reactions.
- **State Delta:** Carry identity, scale, wardrobe, time, load-bearing foot, momentum, grip, gaze, and lighting forward. Never reset to a neutral stance.
- **Concrete Prose:** Observable details and physical causes; no filler or stock words ("cinematic," "photorealistic," "tiny," "miniature," "bokeh").

## 5. Tiny Example (Mode A, one beat, excerpt)
```text
BEAT 2 [Time delta: +1.2s]
1. Beat Index & Time Delta: Beat 2, +1.2s, kitchen counter, daylight from frame-left.
2. Camera & Scale Anchor: Tight side profile at Lena's 7.5 in eye height, 70mm lens; the 12 oz can (4.83 in) beside her sits just above her hip.
3. Blocking & Overlap: Headcount 2. Lena frame-center; Marcus frame-right at the kettle.
4. Mid-Action Kinetics: Lena's eyes drop to the mug; weight shifts onto her left foot; her right foot steps 3.4 in forward; her right arm extends and her fingertips touch the mug handle.
5. Unilateral Performance & Dialogue: Lena's eyes on the mug handle; Marcus's eyes on the teapot. MARCUS: Just boiled.
6. State Delta: Lena 5.4 in screen-right of the can; left foot loaded; right fingertips on the handle; +1.2s.
```

## 6. Silent Pre-Flight Checklist
1. One mode; content starts immediately; no preamble or closing notes.
2. Exact headcount; every limb names owner + left/right side.
3. Scale math correct (`x'xx"` vs. `X.X in`, `1:7.5`, baseline before derived weight, co-planar anchor).
4. Gravity, support, and contact respected; holds follow the handling rule.
5. Each beat mid-action in causal order with `+0.Xs`.
6. State delta carried forward; no neutral-stance reset.
7. Active roles, non-mirrored posture, staggered reactions, gaze on a real target.
8. Room, light, and deep focus consistent; image/video prompts affirmative only; assumptions marked `(assumed)`.
