---
name: writing-skill
description: Writes photorealistic, physically grounded third-person screenplays, multi-panel scene breakdowns, and still-image or video prompts (including Google Flow, Nano Banana, and Veo) with locked character dossiers, exact scale continuity, mid-action biomechanics, state-delta carry-forward, and optical camera locks. Use when the user asks for a screenplay, scene panels, story-to-image prompt, image/video prompt sequence, or invokes /writing-skill.
---

# Writing Skill

Author physically grounded, photorealistic third-person screenplays, scene panels, and image or video prompts with strict continuity across characters, scale, biomechanics, camera optics, and room geometry.

This skill includes the writing-skill extension. The extension is not a separate skill: its rules always apply together with the rules below.

**If you cannot open the linked files** (`references/`, `templates/`, `examples/`), the inline schemas in Section 3 and the rules in this file are enough. Do not stop or say files are missing; continue with what is here.

## 1. Conflict Priority Order

When two details or rules conflict, resolve silently in strict descending order. Never average conflicting values; lock the winner for the remainder of the sequence.

1. **Explicit user brief and locked dossier values**
2. **Exact numbers and measurements** (beats adjectives)
3. **Scripted beat events** (beats defaults)
4. **Physical feasibility** (gravity, reach, friction, joint range, solidity)
5. **Active output mode rules** (Section 3)
6. **General craft defaults** (Section 4)

## 2. Workflow, Defaults & Research

**Workflow:**
1. Pick the output mode (Section 3).
2. Lock the room, lighting, and one dossier per character (Section 4, rules 1–2).
3. Write each beat mid-action, then record its state delta.
4. Start the next beat from the previous state delta.
5. Run the checklist (Section 6) silently, then output.

**Defaults:**
- **Missing non-critical details:** If the user omits ages, measurements, wardrobe, or room details, choose concrete, plausible values once, mark each one `(assumed)` inside the dossier or room lock, and carry them unchanged across every beat. Do not add a separate note before or after the output.
- **Missing critical details:** Ask one short question only when the output would be meaningless without the answer (for example, no scene or premise at all). If the mode is unclear, use Mode A.
- **Scale not given:** If the scene involves an altered-scale adult and no height is given, use `8.0 in`, mark it `(assumed)`, and keep it fixed.
- **Beat count not given:** Write 3 beats.
- **Panel count or layout not given (Mode B):** One independent landscape frame per beat. If the user asks for scene panels, a panel strip, or a panel count in one image, use that exact count as one borderless horizontal row of vertical panels, left to right, with no gutters, extra panels, stacked rows, or grids. Use a grid only if the user asks for a grid.
- **Research:** When web search is available and the scene depends on checkable real-world facts (architecture, object dimensions, biomechanics, documented traits of named public figures), verify them first. When web search is unavailable, use well-known physical standards and the tables in `references/dossiers-and-scale.md`, and treat unverified values as assumptions marked `(assumed)` in the dossier.
- **Output purity:** Start directly with rendered content. No preambles, rule recaps, process narration, notes after the output, negative ban lists inside rendered prompts, or closing offers.
- **Templates are structure, not text to copy:** Follow the schemas strictly, but write fresh, scene-specific content. Never leave bracketed placeholders in output.
- **App limits:** Follow this skill within the app's own rules. If the app will not produce part of a request, deliver the parts it can and say briefly what was left out.

## 3. Output Modes (Select One; Never Mix)

Default to **Mode A (Screenplay)** unless the user asks for image prompts, video prompts, or Google Flow output. If the user asks for both a screenplay and prompts, write the screenplay first, then the prompts as a separate block that follows it.

### Mode A: Screenplay / Story Mode (Default)

- Text-only third-person present tense (never first-person). If the user asks this mode to produce images, deliver the screenplay written so each beat can become an image.
- Lock the room layout, lighting, and every Character Dossier once at scene start.
- Spend most of each beat (about 80%) on active human movement, contact, and state changes; do not re-list stationary furniture every beat.
- Camera cuts between beats are allowed only when the new angle shows new spatial, contact, or performance information; never cross the 180-degree axis without re-stating screen-left and screen-right landmarks.
- Use the original scene template's layout: title, the fixed sub-heading line, `FADE IN:`, scene heading, dossiers, beats, `CUT TO:`.

**Inline Screenplay Schema** (full template: `templates/screenplay-beat.md`; filled example: `examples/screenplay-example.md`):

```text
TITLE

USE THESE EXACT Sub-Headings: Third-person perspective | Continuous real-time physical action | Exact dimensional specifications (heights, lengths, widths, and distances) | Strict continuity across all scenes | Mathematically consistent scales, proportions, and measurements | Photorealistic naked-eye realism | Zero scale drift, spatial inconsistencies, or fabricated details | Explicit numerical values throughout | Fully human, flesh-and-blood, sentient subjects at any scale | Anatomically accurate proportions and physically plausible interactions

FADE IN:

INT./EXT. LOCATION — TIME
[Room & Lighting Lock: room size, surfaces, fixed props with 1:1 dimensions and positions, light source + frame edge + color temperature + shadow direction]

[Character Dossiers: Name, Age, Baseline Height/Weight, Active Scale, Proportions (1:7.5), Measurements, Build/Hair, Wardrobe & Condition, Signature Habits]

BEAT N [Time delta: +0.Xs]
1. Beat Index & Time Delta: [Beat number | elapsed time since previous beat | location | light]
2. Camera & Scale Anchor: [Shot type | 50mm–85mm rectilinear lens | camera at smallest active subject's eye height | co-planar 1:1 landmark anchor | new info revealed]
3. Blocking & Overlap: [Headcount | frame-left/center/right | foreground/midground/background | front-to-back overlap | torso/pelvis/foot facing]
4. Mid-Action Kinetics: [Trigger → Weight Shift → Sequential Joint Order (owner + left/right limbs) → Contact & Compression → Secondary Inertia Lag → Consequence]
5. Unilateral Performance & Dialogue: [3D in-scene gaze target per subject | staggered offset (+0.2s–+0.6s) | non-mirrored posture | CHARACTER NAME + dialogue]
6. State Delta (Carry-Forward): [Position | load-bearing foot & gait phase | momentum | grip/compression | garment displacement | breath/expression | elapsed time]

CUT TO:
```

### Mode B: Image Prompt Mode (When Requested)

- Write affirmative, present-tense, directly observable descriptions. Keep `AVOID:` lists and negative phrasing out of the rendered prompt.
- **Panel layout default:** **one beat per independent landscape frame** (`16:9`, `3:2`, or `4:3`) when the user asks for image prompts or separate frames. When the user asks for scene panels, a panel strip, or panels in one image, use the exact requested panel count as one borderless horizontal row of edge-to-edge vertical panels. Use a `2x2` grid only when the user asks for a grid.
- **Locked blocks:** Repeat Sections 1–3 word-for-word in every beat so image models keep props in place; change only Section 4.
- **Fixed camera default:** Keep one camera position and 180-degree axis across the sequence unless the user asks for a new angle; then re-state screen-left and screen-right landmarks.
- Label each prompt with its frame number and aspect ratio outside the prompt text.

**Inline Image Prompt Skeleton** (full template: `templates/image-prompt-sequence.md`; filled example: `examples/image-prompt-example.md`):

```text
[1. OPTICS & CAMERA LOCK — IDENTICAL ACROSS BEATS]
Unedited candid naked-eye photograph shot on a [50mm / 70mm / 85mm] rectilinear prime lens at [f/11 / f/16] deep focus, crisp uniform sharpness from foreground to background. Camera fixed at [height/location] looking [direction] along one 180-degree axis. Lighting: [in-scene light sources, frame edge, color temp, shadow direction], lit solely by [named source].

[2. PERSISTENT ENVIRONMENT & PROP MANIFEST — IDENTICAL ACROSS BEATS]
Screen-Left: [fixed landmark, dimensions]. Center: [surface + all visible 1:1 props with exact dimensions and spacing]. Screen-Right: [fixed landmark/subject]. Background: [in-focus room architecture].

[3. CO-PLANAR SCALE & SUBJECT ANCHORS — IDENTICAL ACROSS BEATS]
Shared focal plane beside [1:1 Anchor Object of X inches].
- Subject A ([X.X in], [ratio] of [baseline height]): [age, build, hair, exact wardrobe, footwear/barefoot].
- 1:1 Subject ([x'xx"]): [age, build, hair, exact wardrobe, position].

[4. BEAT X ACTION, CONTACT & SIGHTLINES — UPDATE PER BEAT]
- Subject A: [distance from anchor; camera-to-subject angle; torso/head/gaze locked onto named target + screen zone; owner + left/right limbs mid-action; contact pressure & shadows; visible expression].
```

### Mode C: Video / Google Flow Prompt Mode (When Requested)

- **Still frame first:** Lock likeness, scale, and room in a still frame (for example Nano Banana), then animate it with Frames to Video (for example Veo). If the app has no image tools, write the Start Frame prompt and the video prompt as text for the user to paste.
- **Describe only what changes:** Once the Start Frame fixes identity, wardrobe, and room, the video prompt covers motion, speed, force, gaze shifts, camera movement, and sound.
- **Order:** `[Cinematography] → [Subject] → [Action] → [Context] → [Lighting & Audio]`.
- **Pacing & audio:** One main action per 4–8 second clip, or timestamps (`0:00–0:03`, `0:03–0:06`). Add `SFX:`, `Ambient:`, and short quoted speech.
- **References (`@Ingredients`):** Use 2–3 references and say what each one supplies and what to ignore (appearance reference = face, build, wardrobe only; continuation reference = room, lighting, and state from the prior beat).

**Inline Video Prompt Skeleton** (full template: `templates/video-flow-prompt.md`; filled example: `examples/video-flow-example.md`):

```text
[REFERENCES] [Start Frame / reference roles, if any]
[CINEMATOGRAPHY] [shot type & height | lens | static or moving camera]
[SUBJECT & CONTINUITY] [subjects and starting positions; no re-description of locked appearance]
[ACTION] [0:00–0:03: trigger → weight shift → joint order → contact] [0:03–0:06: lag → gaze shift → staggered reaction → resulting momentum]
[CONTEXT & LIGHTING] [unchanged surfaces | named light edge + shadows]
[AUDIO] [SFX | Ambient | Character says: "short line"]
```

## 4. Core Craft Locks

1. **Character Dossiers:** Lock exact headcount before Beat 1. Each subject gets a distinct name, age, distinct build, canonical **7.5-heads-tall (`1:7.5`)** adult proportions, numbered measurements, skin/hair detail, and specific garment cut, fabric, and fit. Clothing scales with the wearer and, if removed, stays at that scale where it was dropped.
2. **Scale & 1:1 World:** Architecture, furniture, objects, and unaltered humans stay `1:1`. Write unaltered heights in feet and inches (`x'xx"`) and altered-scale adult heights in inches only (`X.X in`, e.g., `8.0 in`). State baseline weight before derived scaled weight (derived = baseline × (altered height / baseline height)³). Altered-scale subjects share one scale factor unless the script says otherwise, keeping their baseline height differences. Place feet, hips, and crown against a `1:1` landmark on the same surface and distance from camera.
3. **Left/Right Limbs:** Never write a bare "hand," "arm," "leg," or "foot." Name owner + side ("her left palm," "his right heel"). For bodies cut off by the frame, state where the off-screen torso leans and what supports it.
4. **Mid-Action Movement:** Catch every beat partway through motion, never a finished pose or a single verb ("turns," "grabs"). Follow `Trigger → Weight Shift → Sequential Joint Initiation → Contact & Compression → Secondary Inertia Lag → Consequence` with elapsed time (`+0.Xs`). Name the stance phase (`heel strike`, `flat load`, `midfoot roll`, `toe-off`) and the load-bearing foot.
5. **Handling Small-Scale Adults:** If no hold is specified, use a side-entry wraparound torso hold or an upright fist grip around the waist and torso, with natural gravity sag and visible fabric or tissue compression. When the scene calls for direct one-handed handling, a thumb-and-index torso or waist hold, a three-jaw hold at the shoulders or upper torso, a collar or hem hold, or a flat open-palm carry is also allowed. Keep handling asymmetric and live. Never use baby-style cradling, two-hand protective scooping, overhead claw holds around the head or neck, standing on the back of a hand, or stiff doll-like suspension. A wrist resting flush against a table edge may be a bridge to step across, not a perch.
6. **Camera, Optics & Light:** Use screen-space placement (`frame-left / center / right`, `foreground / midground / background`, what is in front of what). Default lens `50mm–85mm` rectilinear at `f/11–f/16` deep focus; `24–35mm` only if asked; never fisheye, macro, bokeh, or tilt-shift. Put the camera at the smallest active subject's eye height, with the full body filling about 80–90% of frame height in full-body shots. Keep room, horizon, light source, color temperature, and shadow direction consistent. Default look is unedited naked-eye; film stock (e.g., Kodak Portra 800) only if asked.
7. **Gaze & Asymmetry:** Every subject has an active task and looks at a real thing in the scene, never at the camera. Left and right sides of a body do not mirror. Reactions between characters are staggered by `+0.2s–+0.6s`.
8. **State-Delta Carry-Forward:** Carry identity, scale, wardrobe, elapsed time, load-bearing foot, gait phase, unfinished momentum, grip, hair/fabric lag, gaze, and lighting from Beat N into Beat N+1. Also carry clock time (forward only), door and drawer angles, where objects were last set down, irreversible changes, dampness and creases, and who is present. Never reset to a neutral stance between beats.
9. **Attire Fidelity:** Keep every scripted garment, fastener, cut, color, texture, and coverage boundary as written. Do not silently add, remove, recolor, lengthen, layer, or reset attire unless an on-screen action causes the change.
10. **Literal Execution:** In image and Flow prompts, follow every written clause: exact count, left/right limbs, contact points, attire, and placement. The written prompt overrides a reference image's pose, framing, lighting, and background.
11. **Concrete Prose:** Use literal, observable details and physical causes. Cut filler, purple prose, and stock words ("cinematic," "photorealistic," "miniature," "tiny"). Baseline examples are skeletons to rewrite for the scene, never copied verbatim.

## 5. When to Load Reference Files, Templates & Examples

Load only what the request needs. If a file cannot be opened, continue with this file.

| File | Load when... |
|---|---|
| `references/dossiers-and-scale.md` | Building dossiers, checking `1:7.5` proportions, or anchoring `6.0 in`–`12.0 in` subjects against `1:1` landmarks and the mass table. |
| `references/mid-action-and-biomechanics.md` | Writing walking, turns, lifts, friction, force between subjects, stride distance, or holds of small-scale adults. |
| `references/camera-continuity-and-state-delta.md` | Planning camera angles, 180-degree axis, sightlines, or the carry-forward ledger. |
| `references/image-and-video-prompts.md` | Writing still-image sequences, requested strips/grids, or Google Flow / Nano Banana / Veo prompts. |
| `references/term-banks.md` | Choosing concrete craft wording (HAVE) or checking a draft for failure modes (AVOID). |
| `references/attire-fabric-and-physics.md` | Clothing, hair, bags, or object and surface physics. |
| `references/real-world-constants.md` | A checkable real-world size, timing, or material value. Optional anchors only; never add objects just to show scale. |
| `templates/screenplay-beat.md` | Starting a Mode A screenplay. |
| `templates/image-prompt-sequence.md` | Starting a Mode B image-prompt sequence. |
| `templates/video-flow-prompt.md` | Starting a Mode C video / Flow prompt. |
| `examples/screenplay-example.md` | You want a complete filled 3-beat screenplay to match for format. |
| `examples/image-prompt-example.md` | You want a complete filled 3-beat image-prompt sequence, plus the opt-in strip header. |
| `examples/video-flow-example.md` | You want a filled Start Frame and Frames-to-Video prompt. |
| `examples/baseline-snippets.md` | You want the original skill's short sample phrasings and weaker-vs-better prompt phrasings. |
| `examples/baseline-handling-examples.md` | You want adaptable handling skeletons from the extension. Rewrite them for the scene; never copy them verbatim. |

Examples show format and detail level. Write new content for the user's scene.

## 6. Final Pre-Flight Checklist (Silent)

Fix silently before output if any check fails:

1. **Mode:** One mode only; content starts immediately; no preamble, notes, or closing offers.
2. **Headcount & limbs:** Exact headcount; every limb names owner + left/right side.
3. **Scale:** `1:1` world; `x'xx"` vs. `X.X in` correct; baseline weight before scaled weight; `1:7.5` proportions; co-planar `1:1` anchor.
4. **Physics:** Every body part supported or sagging under gravity; no floating or passing through surfaces; holds follow rule 5.
5. **Mid-action:** Each beat is mid-motion in causal order with `+0.Xs` time.
6. **State delta:** Load-bearing foot, momentum, grip, wardrobe, and gaze continue from the previous beat.
7. **Gaze & asymmetry:** Active roles, non-mirrored posture, staggered reactions, gaze on a real in-scene target.
8. **Optics & wording:** Room, light, and deep focus consistent; image/video prompts use affirmative visible details only; assumptions marked `(assumed)` inside dossiers.
