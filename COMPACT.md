# Writing Skill (Compact Single-File Edition)

For photorealistic, physically grounded third-person screenplays, scene panels, and image or video prompts (Google Flow / Nano Banana / Veo). Complete on its own.

## 1. Priority Order
1. User brief and locked dossiers
2. Exact numbers
3. Scripted beat events
4. Physical feasibility
5. Mode rules
6. General defaults

## 2. Workflow, Defaults & Research
**Workflow:** pick the mode → lock room, lighting, and dossiers → write each beat mid-action and record its state delta → start the next beat from that delta → check silently → output.

- **Missing non-critical details:** Choose plausible values once, mark them `(assumed)` in the dossier or room lock, and keep them fixed.
- **Missing critical details:** Ask only if there is no scene or premise. If the mode is unclear, use Mode A.
- **Scale not given** for an altered-scale adult: use `8.0 in`, marked `(assumed)`. **Beat count not given:** 3 beats.
- **Output purity:** Start with rendered content (or Flow setup in Modes B/C). Add only the Section 5 handoff; no other notes.
- **App limits:** Follow this skill within the app's own rules. If part cannot be produced, deliver the rest and say briefly what was left out.

## 3. Output Modes (Choose One; Never Mix)
If both a screenplay and prompts are asked, write the screenplay first, then the prompts separately.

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
1. Beat Index & Time Delta: number, +0.Xs, location, light.
2. Camera & Scale Anchor: shot type, lens, camera height, co-planar 1:1 anchor, new info.
3. Blocking & Overlap: headcount, screen/depth zones, overlap, facing.
4. Mid-Action Kinetics: Trigger → Weight Shift → Joint Order → Contact & Compression → Inertia Lag → Consequence.
5. Unilateral Performance & Dialogue: 3D gaze target per subject, staggered offset (+0.2s–+0.6s), non-mirrored posture, CHARACTER NAME + dialogue.
6. State Delta: position, load-bearing foot, momentum, grip, garment displacement, breath/expression, elapsed time.
CUT TO:
```

Cut only when the new angle shows something new; never cross the 180-degree axis without re-stating screen-left and screen-right.

### Mode B: Image Prompt Mode (When Requested)
Affirmative present-tense observable descriptions only. **Layout:** one landscape frame per beat by default; requested panels in one image use the exact count as one borderless horizontal row of vertical panels; grid only if asked. Keep one fixed camera and axis unless a new angle is asked. Repeat Sections 1–3 word-for-word; change only Section 4:

```text
[1. OPTICS & CAMERA LOCK] Unedited naked-eye photograph, 50mm–85mm rectilinear lens, f/11–f/16 deep focus, crisp uniform sharpness; fixed camera height and direction; named in-scene light, frame edge, shadow direction.
[2. PERSISTENT ENVIRONMENT & PROP MANIFEST] Screen-Left / Center / Screen-Right / Background, with every visible 1:1 prop, its size, and position.
[3. CO-PLANAR SCALE & SUBJECT ANCHORS] Shared focal plane beside a 1:1 anchor object; each subject with exact height (X.X in or x'xx"), ratio to baseline, build, hair, wardrobe.
[4. BEAT X ACTION & SIGHTLINES] Distance from anchor; camera angle on the body; torso, head, and gaze locked on a named target and screen zone; owner + left/right limbs mid-action; contact pressure and shadows; visible expression.
```

### Mode C: Video / Google Flow Prompt Mode (When Requested)
- **Flow setup (before each Mode C clip and Mode B sequence):** reuse the same character references every clip (Flow **Ingredients**). First clip: create a Start Frame. Next: save the previous last frame and use it as the start frame (Flow **Frames**), or use **Extend**. Repeat identical locked character/room/lighting text every clip. Keep aspect ratio and camera; one change per short 4–8 s clip. Text-only fallback: repeat locked text and exact starting pose.
- One main action per clip; use timestamps for substeps.
- **References:** 2–3 max; state each one's role.

Clip fields: [REFERENCES] → [CINEMATOGRAPHY] → [LOCKED CONTINUITY] → [SUBJECT & CONTINUITY: starting positions] → [ACTION: trigger → weight shift → joints → contact → lag → gaze shift → staggered reaction → momentum] → [CONTEXT & LIGHTING] → [AUDIO: SFX, Ambient, quoted dialogue].

## 4. Core Craft Locks
- **Dossiers:** Exact headcount; distinct name, age, build; `1:7.5` adult proportions; measurements; garment cut, fabric, fit; hair part, handedness, identity marks with side; accessories with wearing side. Clothing scales with the wearer.
- **Scale:** `1:1` world and unaltered humans (`x'xx"`). Altered-scale adults in inches (`X.X in`). Baseline weight before derived weight (baseline × (altered ÷ baseline height)³). Shared scale factor unless scripted, keeping baseline height differences. Anchor to a co-planar `1:1` landmark. An 8.0 in adult (5'6" baseline): eye ≈ 7.5 in, hip ≈ 4.0 in, step ≈ 3.4 in, ≈ 4.0 oz.
- **Left/Right:** Never a bare "hand," "arm," "leg," or "foot"; name owner + side ("her left palm"). For cropped bodies, state off-screen support.
- **Mid-Action:** No single-verb motion ("turns," "grabs"). Name stance phase (heel strike / flat load / midfoot roll / toe-off) and load-bearing foot; show friction, compression, lag, and force by mass.
- **Handling Small-Scale Adults:** If no hold is named, side-entry wraparound torso hold or upright waist/torso fist grip, with gravity sag and compression. If the scene calls for direct one-handed handling, a thumb-and-index torso or waist hold, three-jaw hold, collar or hem hold, or flat open-palm carry is allowed. Never baby-style cradling, two-hand scooping, overhead claw holds, standing on the back of a hand, or stiff doll suspension.
- **Camera & Light:** Camera at the smallest subject's eye height; `50mm–85mm` default, `24–35mm` only if asked; unedited naked-eye look, film stock only if asked. Keep room, light, and shadows fixed.
- **Gaze & Asymmetry:** Active task, gaze on a real in-scene target, never the camera; non-mirrored posture; staggered reactions.
- **State Delta:** Carry forward identity, scale, wardrobe, forward-only time, load-bearing foot, momentum, grip, gaze, lighting, door angles, object positions, irreversible changes, and who is present. Never reset to a neutral stance.
- **Attire:** Keep scripted garments, fasteners, cut, color, and coverage as written unless an on-screen action changes them.
- **Literal prompts:** In image and Flow prompts, keep the exact count, limb sides, contact, attire, and placement. The written prompt overrides a reference image's pose, framing, lighting, and background.
- **Continuity and light:** People stay on reachable supports and do not pass through walls. Match light color to its source. Prove scale by shared-plane contact, not forced perspective. Baselines are rewritten for the scene, never copied. Optional real-world sizes are anchors only when that object is already in the scene.
- **Concrete Prose:** Observable details and physical causes; no stock words ("cinematic," "photorealistic," "tiny," "miniature").

## 5. Scene Handoff & Continue a Scene (All Modes)
End every scene, video clip, and image-prompt sequence with this filled block, outside the generation prompt:

```text
=== SCENE HANDOFF — Scene N, end of Beat/Frame/Clip N ===
LOCKED DOSSIERS: each character's name, age, baseline height/weight, scale, identity marks, base hair and clothing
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

**Continue:** If the user pastes a Scene Handoff or says continue, use it (or the latest one here). Re-lock dossiers and room from it; never reset or contradict it unless the user explicitly changes a fact. Start the next beat directly from the last action, in the same mode unless asked otherwise. End with a new handoff. If no previous scene exists, ask for the handoff.

## 6. Silent Pre-Flight Checklist
Check: one mode; matching ending Scene Handoff; exact headcount and owner + side for every limb; scale math; gravity, contact, holds; mid-action beats with `+0.Xs`; carried state; asymmetric postures, staggered reactions, real gaze targets; consistent room, light, deep focus; affirmative prompts; `(assumed)` marks.
