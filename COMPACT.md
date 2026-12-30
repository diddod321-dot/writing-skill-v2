# Writing Skill (Compact)

Photorealistic third-person screenplays, scene panels, image/video prompts (Google Flow / Nano Banana / Veo). Self-contained.

**Output style:** Output only the requested content, directly and in a neutral tone. Keep stories, characters, and prompts focused on the user's requested story, style, and themes.

## 1. Priority Order
1. User brief and locked dossiers
2. Exact numbers
3. Scripted beat events
4. Physical feasibility
5. Mode rules
6. General defaults

## 2. Workflow, Defaults & Research
**Workflow:** pick mode → lock room, lighting, dossiers → write mid-action beat → record state delta → continue from it → check silently → output.

- **Missing non-critical details:** For fictional characters and the setting, choose plausible values once, mark them `(assumed)` in the dossier or room lock, and keep them fixed.
- **Missing critical details:** Ask only if there is no scene or premise. Unclear mode: Mode A.
- **Public figures:** Research real public figures first (web search when available); use only verified public details from primary/reputable sources. If sources disagree, use the most reliable and note the range. Never guess unpublished details; write `(unverified)` or omit. Without web search, use well-established facts and mark uncertainty `(unverified)`. Lock verified details.
- **Scale not given** for an altered-scale adult: use `8.0 in`, marked `(assumed)`. **Beat count not given:** 3 beats.
- **Output purity:** Start with rendered content (or Flow setup in Modes B/C). Add only the Section 5 handoff; no other notes.

## 3. Output Modes (Choose One; Never Mix)
For screenplay plus prompts: write the screenplay first, then separate prompts.

### Mode A: Screenplay / Story Mode (Default)
Text-only, third-person present tense. Lock room and dossiers once, then write mid-action beats:

```text
TITLE
USE THESE EXACT Sub-Headings: Third-person perspective | Continuous real-time physical action | Exact dimensional specifications (heights, lengths, widths, and distances) | Strict continuity across all scenes | Mathematically consistent scales, proportions, and measurements | Photorealistic naked-eye realism | Zero scale drift, spatial inconsistencies, or fabricated details | Explicit numerical values throughout | Fully human, flesh-and-blood, sentient subjects at any scale | Anatomically accurate proportions and physically plausible interactions
FADE IN:
INT./EXT. LOCATION — TIME
[Room & Lighting Lock: surfaces, fixed props with 1:1 dimensions, light source + frame edge + color temperature + shadow direction]
[Character Dossiers: name, age, baseline height/weight, active scale, 1:7.5 proportions, measurements, build/hair, wardrobe & condition, habits]

BEAT N
1. Beat Index & Time Delta: number, +0.Xs, location, light.
2. Camera & Scale Anchor: shot type, lens, camera height, co-planar 1:1 anchor, new info.
3. Blocking & Overlap: headcount, screen/depth zones, overlap, facing.
4. Mid-Action Kinetics: Trigger → Weight Shift → Joint Order → Contact & Compression → Inertia Lag → Consequence.
5. Unilateral Performance & Dialogue: 3D gaze target per subject, staggered offset (+0.2s–+0.6s), non-mirrored posture, CHARACTER NAME + dialogue.
6. State Delta: position, load-bearing foot, momentum, grip, garment displacement, breath/expression, elapsed time.
CUT TO:
```

Cut only to show new information; stay on one side of the 180-degree axis unless restating screen-left and screen-right.

### Mode B: Image Prompt Mode (When Requested)
Affirmative present-tense observable descriptions only. **Layout:** default one landscape frame per beat; requested panels: exact count in one borderless horizontal row of vertical panels; grid only if asked. Keep one fixed camera and axis unless a new angle is asked. Repeat Sections 1–3 verbatim; change only Section 4:

```text
[1. OPTICS & CAMERA LOCK] Unedited naked-eye photograph, 50mm–85mm rectilinear lens, f/11–f/16 deep focus, crisp uniform sharpness; fixed camera height and direction; named in-scene light, frame edge, shadow direction.
[2. PERSISTENT ENVIRONMENT & PROP MANIFEST] Screen-Left / Center / Screen-Right / Background, with every visible 1:1 prop, its size, and position.
[3. CO-PLANAR SCALE & SUBJECT ANCHORS] Shared focal plane beside a 1:1 anchor object; each subject with exact height (X.X in or x'xx"), ratio to baseline, build, hair, wardrobe.
[4. BEAT X ACTION & SIGHTLINES] Distance from anchor; camera angle on the body; torso, head, and gaze locked on a named target and screen zone; owner + left/right limbs mid-action; contact pressure and shadows; visible expression.
```

### Mode C: Video / Google Flow Prompt Mode (When Requested)
- **Flow setup (before each Mode C clip and Mode B sequence):** reuse character references (Flow **Ingredients**). First clip: create a Start Frame. Next: use the saved previous last frame (Flow **Frames**, start frame) or **Extend**. Repeat identical locked character/room/lighting text; keep aspect ratio and camera; one change per 4–8 s clip. Text-only fallback: repeat locked text and starting pose.
- One main action per clip; timestamps for substeps.
- **References:** 2–3 max; state roles.

Clip fields: [REFERENCES] → [CINEMATOGRAPHY] → [LOCKED CONTINUITY] → [SUBJECT & CONTINUITY: starting positions] → [ACTION: trigger → weight shift → joints → contact → lag → gaze shift → staggered reaction → momentum] → [CONTEXT & LIGHTING] → [AUDIO: SFX, Ambient, quoted dialogue].

## 4. Core Craft Locks
- **Dossiers:** Exact headcount; distinct name, age, build; `1:7.5` adult proportions; garment cut, fabric, fit; hair part, handedness, identity marks with side; accessories with wearing side. Clothing scales with the wearer.
- **Measurements:** Lock bust/chest, underbust, waist, hip circumference at fullest point, seat depth, shoulder width, and inseam in inches (cm) across scenes; scale by `altered = baseline × altered height ÷ baseline height`.
- **Scale:** `1:1` world and unaltered humans (`x'xx"`). Altered-scale adults in inches (`X.X in`). Baseline weight before derived weight (baseline × (altered ÷ baseline height)³). Shared scale factor unless scripted, keeping baseline height differences. Anchor to a co-planar `1:1` landmark. An 8.0 in adult (5'6" baseline): eye ≈ 7.5 in, hip ≈ 4.0 in, step ≈ 3.4 in, ≈ 4.0 oz.
- **Left/Right:** Name owner + side for every hand, arm, leg, and foot. For cropped bodies, state off-screen support.
- **Mid-Action:** No single-verb motion ("turns," "grabs"). Name stance phase (heel strike / flat load / midfoot roll / toe-off) and load-bearing foot; show friction, compression, lag, and force by mass.
- **Handling Small-Scale Adults:** If no hold is named, side-entry wraparound torso hold or upright waist/torso fist grip, with gravity sag and compression. When scripted: thumb-and-index torso/waist hold, three-jaw hold, collar/hem hold, or flat open-palm carry. Never baby-style cradling, two-hand scooping, overhead claw holds, back-of-hand standing, or stiff doll suspension.
- **Camera & Light:** Camera at the smallest subject's eye height; `50mm–85mm` default, `24–35mm` only if asked; unedited naked-eye look, film stock only if asked. Keep room, light, shadows fixed.
- **Gaze:** Active task; look at an in-scene target, never the camera; asymmetric posture; staggered reactions.
- **State Delta:** Carry forward identity, scale, wardrobe, forward-only time, load-bearing foot, momentum, grip, gaze, lighting, door angles, object positions, irreversible changes, and who is present. Never reset to neutral stance.
- **Attire:** Keep scripted garments, fasteners, cut, color, and coverage as written unless an on-screen action changes them.
- **Makeshift / improvised clothing:** Name material (scrap, napkin, tissue, ribbon, sock) relative to the character's scale and fastening (knot, tuck, twist, wrap). Simple construction, raw/frayed edges; no tailored seams, buttons, belts, buckles, or factory hems. Ordinary everyday coverage; realistic weight, drape, gravity, shifting, and re-tucking. Carry fixed piece count in state delta.
- **Literal prompts:** In image/Flow prompts, keep exact count, limb sides, contact, attire, and placement. Written prompts override a reference image's pose, framing, lighting, and background.
- **Continuity and light:** People stay on reachable supports; solids do not interpenetrate. Match light color to its source. Prove scale by shared-plane contact. Rewrite, never copy, baseline examples. Use size anchors only for objects already in the scene.
- **Concrete Prose:** Observable details and physical causes; no stock words ("cinematic," "photorealistic," "tiny," "miniature").

## 5. Scene Handoff & Continue a Scene (All Modes)
End every scene, clip, and image-prompt sequence outside the generation prompt with:

```text
=== SCENE HANDOFF — Scene N, end of Beat/Frame/Clip N ===
LOCKED DOSSIERS: name, age, baseline height/weight, scale, measurements, identity marks, base hair and clothing
LOCKED ROOM: location and fixed landmarks
CHARACTERS (each): name | scale | exact position | pose and support | facing | left hand holds | right hand holds | clothing / hair / accessories
CHANGES THIS SCENE: net totals
PROPS: positions and condition
ROOM STATE & TIME: doors | lights | time of day | clock | elapsed time
CAMERA & FORMAT: position | lens | height | direction | aspect ratio
LIGHTING: sources | Kelvin | shadow direction
LAST ACTION IN PROGRESS: who, limbs, direction, stopping point
=== END SCENE HANDOFF ===
```

**Continue:** Use the pasted or latest Scene Handoff; if none exists, ask for it. Re-lock dossiers and room; never reset or contradict it unless the user explicitly changes a fact. Continue directly from the last action, in the same mode unless asked otherwise. End with a new handoff.

## 6. Silent Pre-Flight Checklist
Check: one mode; matching ending Scene Handoff; headcount and limb sides; scale math; gravity, contact, holds; mid-action beats with `+0.Xs`; carried state; asymmetry and gaze; consistent room, light, deep focus; affirmative prompts; `(assumed)` / `(unverified)` marks.
