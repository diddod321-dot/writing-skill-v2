---
name: writing-skill
description: Writes photorealistic, physically grounded third-person screenplays, multi-panel scene breakdowns, and still-image or video prompts (including Google Flow, Nano Banana, and Veo) with locked character dossiers, exact scale continuity, mid-action biomechanics, state-delta carry-forward, and optical camera locks. Use when the user asks for a screenplay, scene panels, story-to-image prompt, image/video prompt sequence, or invokes /writing-skill.
---
<!-- This file mirrors skills/writing-skill/SKILL.md; both must be kept identical. -->

# Writing Skill

**If you cannot open the linked files** (`skills/writing-skill/references/`, `skills/writing-skill/templates/`, `skills/writing-skill/examples/`), the inline schemas in Section 3 and the rules in this file are enough. Continue with what is here.

## 1. Conflict Priority Order

Resolve conflicts silently in descending order. Never average conflicting values; keep the winner for the rest of the sequence.

1. **Explicit user brief and locked dossier values**
2. **Exact numbers and measurements** (beats adjectives)
3. **Scripted beat events** (beats defaults)
4. **Physical feasibility** (gravity, reach, friction, joint range, solidity)
5. **Active output mode rules** (Section 3)
6. **General craft defaults** (Section 4)

## 2. Workflow, Defaults & Research

**Workflow:**
1. Pick the output mode (Section 3). Check for a continuation (End of Scene in Section 3).
2. Lock the room, lighting, and one dossier per character (Section 4, rules 1–2).
3. Write each beat mid-action, then record its state delta.
4. Start the next beat from the previous state delta.
5. Run the checklist (Section 6) silently, then output each scene or clip followed by its Scene Handoff.

**Defaults:**
- **Missing non-critical details:** Choose concrete, plausible values once for omitted details, use `(assumed)` for each inside the dossier or room lock, and carry them unchanged across every beat. Record these assumptions only there.
- **Missing critical details:** Ask one short question only if there is no scene or premise. If the mode is unclear, use Mode A.
- **Scale not given:** If the scene involves an altered-scale adult and no height is given, use `8.0 in`, mark it `(assumed)`, and keep it fixed.
- **Beat count not given:** Write 3 beats.
- **Panel count or layout not given (Mode B):** Use the Mode B layout default below.
- **Research:** When web search is available and the scene depends on checkable real-world facts, verify them first. Otherwise use well-known standards and `skills/writing-skill/references/dossiers-and-scale.md`; mark unverified values `(assumed)`.
- **Output purity:** Start directly with rendered content (Modes B and C may begin with Flow Continuity Setup). No preambles, rule recaps, process narration, other notes after the output, negative ban lists inside rendered prompts, or closing offers. The only added blocks are the required Scene Handoff and, for Modes B and C, the Flow Continuity Setup.
- **Templates are structure, not text to copy:** Follow the schemas with fresh, scene-specific content; leave no placeholders.
- **App limits:** Follow this skill within the app's own rules. If the app will not produce part of a request, deliver the parts it can and say briefly what was left out.

## 3. Output Modes (Select One; Never Mix)

Default to **Mode A (Screenplay)** unless the user asks for image prompts, video prompts, or Google Flow output. If the user asks for both a screenplay and prompts, write the screenplay first, then the prompts as a separate block that follows it.

### Mode A: Screenplay / Story Mode (Default)

- Text-only third-person present tense (never first-person). If the user asks this mode to produce images, deliver the screenplay written so each beat can become an image.
- Lock the room layout, lighting, and every Character Dossier once at scene start.
- Spend most of each beat (about 80%) on active human movement, contact, and state changes; do not re-list stationary furniture every beat.
- Camera cuts between beats are allowed only when the new angle shows new spatial, contact, or performance information; never cross the 180-degree axis without re-stating screen-left and screen-right landmarks.
- Use this original layout (full template: `skills/writing-skill/templates/screenplay-beat.md`; filled example: `skills/writing-skill/examples/screenplay-example.md`):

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
- **Panel layout default:** **one beat per independent landscape frame** (`16:9`, `3:2`, or `4:3`). For scene panels in one image, use the exact requested count as one borderless left-to-right row of equal vertical panels. Use a grid only if asked.
- **Locked blocks:** Repeat Sections 1–3 word-for-word in every beat so image models keep props in place; change only Section 4.
- **Fixed camera default:** Keep one camera position and 180-degree axis across the sequence unless the user asks for a new angle; then re-state screen-left and screen-right landmarks.
- Label each prompt with its frame number and aspect ratio outside the prompt text.

**Inline Image Prompt Skeleton** (full template: `skills/writing-skill/templates/image-prompt-sequence.md`; filled example: `skills/writing-skill/examples/image-prompt-example.md`):

```text
[1. OPTICS & CAMERA LOCK]
Unedited candid naked-eye photograph, [50mm / 70mm / 85mm] rectilinear prime lens, [f/11 / f/16] deep focus. Camera fixed at [height/location] looking [direction] along one 180-degree axis. Lighting: [in-scene light sources, frame edge, color temp, shadow direction], lit solely by [named source].

[2. PERSISTENT ENVIRONMENT & PROP MANIFEST — IDENTICAL ACROSS BEATS]
Screen-Left: [fixed landmark, dimensions]. Center: [surface + all visible 1:1 props with exact dimensions and spacing]. Screen-Right: [fixed landmark/subject]. Background: [in-focus room architecture].

[3. CO-PLANAR SCALE & SUBJECT ANCHORS — IDENTICAL ACROSS BEATS]
Shared focal plane beside [1:1 Anchor Object of X inches].
- Each subject ([X.X in and ratio, or x'xx"]): [age, build, hair, exact wardrobe, footwear/barefoot].

[4. BEAT X ACTION, CONTACT & SIGHTLINES — UPDATE PER BEAT]
- Subject A: [distance from anchor; camera-to-subject angle; torso/head/gaze locked onto named target + screen zone; owner + left/right limbs mid-action; contact pressure & shadows; visible expression].
```

### Mode C: Video / Google Flow Prompt Mode (When Requested)

- **Still frame first:** For the first clip, lock likeness, scale, and room in a still frame (for example Nano Banana), then animate it with Flow **Frames**. If the app has no image tools, give both prompts as text.
- **Locked continuity + motion:** Copy the same compact **Locked Continuity** line (characters, scale, current clothing and hair, room, lighting) into every clip. The rest covers motion, speed, force, gaze shifts, and sound.
- **Flow Continuity Setup:** Before each clip's prompt, and before Mode B sequences, put a separate setup block. Reuse the same character reference images every clip (Flow **Ingredients**). Start the next clip from the previous clip's saved last frame (Flow **Frames**, start frame) or use **Extend**. Keep the same aspect ratio and camera; change one thing per clip; use short 4–8 second clips. If a tool lacks a feature, give the text-only fallback: repeat the locked text and exact starting pose in the prompt. Details: `skills/writing-skill/references/scene-continuation.md`.
- **Order:** `[Cinematography] → [Subject] → [Action] → [Context] → [Lighting & Audio]`.
- **Pacing & audio:** One main action per 4–8 second clip, or timestamps (`0:00–0:03`, `0:03–0:06`). Add `SFX:`, `Ambient:`, and short quoted speech.
- **References (`@Ingredients`):** Use 2–3 references and say what each one supplies and what to ignore (appearance reference = face, build, wardrobe only; continuation reference = room, lighting, and state from the prior beat).

**Inline Video Prompt Skeleton** (full template: `skills/writing-skill/templates/video-flow-prompt.md`; filled example: `skills/writing-skill/examples/video-flow-example.md`):

```text
[REFERENCES] [Start Frame / reference roles, if any]
[CINEMATOGRAPHY] [shot type & height | lens | static or moving camera]
[LOCKED CONTINUITY] [characters + scale + current clothing/hair | room and fixed props | lighting; identical across clips]
[SUBJECT & CONTINUITY] [subjects and starting positions]
[ACTION] [0:00–0:03: trigger → weight shift → joint order → contact] [0:03–0:06: lag → gaze shift → staggered reaction → resulting momentum]
[CONTEXT & LIGHTING] [unchanged surfaces | named light edge + shadows]
[AUDIO] [SFX | Ambient | Character says: "short line"]
```

### End of Scene: Scene Handoff & Continue a Scene (All Modes)

End every scene, video clip, and image-prompt sequence with one filled, self-contained block, outside the generation prompt. Full template: `skills/writing-skill/templates/scene-handoff.md`; example: `skills/writing-skill/examples/scene-handoff-example.md`.

```text
=== SCENE HANDOFF — Scene N, end of Beat/Frame/Clip N ===
LOCKED DOSSIERS: each character's full name, age, baseline height/weight, scale, identity marks, base hair and clothing
LOCKED ROOM: location and fixed landmarks with sizes
CHARACTERS (one line each): name | scale | exact position | pose and load-bearing support | facing | left hand holds | right hand holds | clothing / hair / accessory state
CHANGES THIS SCENE: net totals since this scene began
PROPS: each prop's position and condition
ROOM STATE & TIME: doors | lights on/off | time of day | clock | elapsed time
CAMERA & FORMAT: position | lens | height | direction | aspect ratio
LIGHTING: sources | Kelvin | shadow direction
LAST ACTION IN PROGRESS: who, which limbs, direction, stopping point
=== END SCENE HANDOFF ===
```

**Continue a scene:** If the user pastes a Scene Handoff or says continue, use that handoff (or the latest one in this conversation). Re-lock the dossiers and room from it. Never reset or contradict it unless the user explicitly changes a fact. Start the next beat as a direct continuation of the last action, keeping the same mode unless the user asks for another. End with a new handoff. If there is no handoff and no previous scene, ask for the handoff.

## 4. Core Craft Locks

1. **Character Dossiers:** Lock exact headcount before Beat 1. Each subject gets a distinct name, age, distinct build, canonical **7.5-heads-tall (`1:7.5`)** adult proportions, numbered measurements, skin/hair detail, and specific garment cut, fabric, and fit. Clothing scales with the wearer and, if removed, stays at that scale where it was dropped.
2. **Scale & 1:1 World:** Architecture, furniture, objects, and unaltered humans stay `1:1`. Write unaltered heights in feet and inches (`x'xx"`) and altered-scale adult heights in inches only (`X.X in`, e.g., `8.0 in`). State baseline weight before derived scaled weight (derived = baseline × (altered height / baseline height)³). Altered-scale subjects share one scale factor unless the script says otherwise, keeping their baseline height differences. Place feet, hips, and crown against a `1:1` landmark on the same surface and distance from camera.
3. **Left/Right Limbs:** Never write a bare "hand," "arm," "leg," or "foot." Name owner + side ("her left palm," "his right heel"). For bodies cut off by the frame, state where the off-screen torso leans and what supports it.
4. **Mid-Action Movement:** Catch every beat partway through motion, never a finished pose or a single verb ("turns," "grabs"). Follow `Trigger → Weight Shift → Sequential Joint Initiation → Contact & Compression → Secondary Inertia Lag → Consequence` with elapsed time (`+0.Xs`). Name the stance phase (`heel strike`, `flat load`, `midfoot roll`, `toe-off`) and the load-bearing foot.
5. **Handling Small-Scale Adults:** If no hold is specified, use a side-entry wraparound torso hold or an upright fist grip around the waist and torso, with natural gravity sag and visible fabric or tissue compression. When the scene calls for direct one-handed handling, a thumb-and-index torso or waist hold, a three-jaw hold at the shoulders or upper torso, a collar or hem hold, or a flat open-palm carry is also allowed. Keep handling asymmetric and live. Never use baby-style cradling, two-hand protective scooping, overhead claw holds around the head or neck, standing on the back of a hand, or stiff doll-like suspension. A wrist flush against a table edge may be a crossing bridge only.
6. **Camera, Optics & Light:** Use screen-space placement (`frame-left / center / right`, `foreground / midground / background`, overlap). Default lens `50mm–85mm` rectilinear at `f/11–f/16` deep focus; `24–35mm` only if asked; never fisheye, macro, bokeh, or tilt-shift. Put the camera at the smallest active subject's eye height, with the full body filling about 80–90% of frame height in full-body shots. Keep room, horizon, light source, color temperature, and shadow direction consistent. Default look is unedited naked-eye; film stock (e.g., Kodak Portra 800) only if asked.
7. **Gaze & Asymmetry:** Every subject has an active task and looks at a real thing in the scene, never at the camera. Left and right sides of a body do not mirror. Reactions between characters are staggered by `+0.2s–+0.6s`.
8. **State-Delta Carry-Forward:** Carry identity, scale, wardrobe, elapsed time, load-bearing foot, gait phase, unfinished momentum, grip, hair/fabric lag, gaze, and lighting from Beat N into Beat N+1. Also carry clock time (forward only), door and drawer angles, where objects were last set down, irreversible changes, dampness and creases, and who is present. Never reset to a neutral stance between beats.
9. **Attire Fidelity:** Keep every scripted garment, fastener, cut, color, texture, and coverage boundary as written. Do not silently add, remove, recolor, lengthen, layer, or reset attire unless an on-screen action causes the change.
10. **Literal Execution:** In image and Flow prompts, follow every written clause: exact count, left/right limbs, contact points, attire, and placement. The written prompt overrides a reference image's pose, framing, lighting, and background.
11. **Concrete Prose:** Use literal, observable details and physical causes. Cut filler, purple prose, and stock words ("cinematic," "photorealistic," "miniature," "tiny"). Baseline examples are skeletons to rewrite for the scene, never copied verbatim.

## 5. When to Load Reference Files, Templates & Examples

Load only what the request needs.

| File | Load when... |
|---|---|
| `skills/writing-skill/references/dossiers-and-scale.md` | Building dossiers, checking `1:7.5` proportions, or anchoring `6.0 in`–`12.0 in` subjects against `1:1` landmarks and the mass table. |
| `skills/writing-skill/references/mid-action-and-biomechanics.md` | Writing walking, turns, lifts, friction, force between subjects, stride distance, or holds of small-scale adults. |
| `skills/writing-skill/references/camera-continuity-and-state-delta.md` | Planning camera angles, 180-degree axis, sightlines, or the carry-forward ledger. |
| `skills/writing-skill/references/image-and-video-prompts.md` | Writing still-image sequences, requested strips/grids, or Google Flow / Nano Banana / Veo prompts. |
| `skills/writing-skill/references/term-banks.md` | Choosing concrete craft wording (HAVE) or checking a draft for failure modes (AVOID). |
| `skills/writing-skill/references/attire-fabric-and-physics.md` | Clothing, hair, bags, or object and surface physics. |
| `skills/writing-skill/references/real-world-constants.md` | A checkable real-world size, timing, or material value. Optional anchors only; never add objects just to show scale. |
| `skills/writing-skill/references/scene-continuation.md` | Continuing a scene, or writing Flow / video / image continuity setup. |
| `skills/writing-skill/templates/scene-handoff.md` | Writing the end-of-scene or end-of-clip Scene Handoff. |
| `skills/writing-skill/templates/screenplay-beat.md` | Starting a Mode A screenplay. |
| `skills/writing-skill/templates/image-prompt-sequence.md` | Starting a Mode B image-prompt sequence. |
| `skills/writing-skill/templates/video-flow-prompt.md` | Starting a Mode C video / Flow prompt. |
| `skills/writing-skill/examples/scene-handoff-example.md` | You want a filled Scene Handoff and the next scene continuing from it. |
| `skills/writing-skill/examples/screenplay-example.md` | You want a complete filled 3-beat screenplay to match for format. |
| `skills/writing-skill/examples/image-prompt-example.md` | You want a complete filled 3-beat image-prompt sequence, plus the opt-in strip header. |
| `skills/writing-skill/examples/video-flow-example.md` | You want a filled Start Frame and Frames-to-Video prompt. |
| `skills/writing-skill/examples/baseline-snippets.md` | You want the original skill's short sample phrasings and weaker-vs-better prompt phrasings. |
| `skills/writing-skill/examples/baseline-handling-examples.md` | You want adaptable handling skeletons from the extension. Rewrite them for the scene; never copy them verbatim. |

## 6. Final Pre-Flight Checklist (Silent)

Fix silently before output if any check fails:

1. **Mode:** One mode only; content starts immediately (Modes B and C may begin with Flow Continuity Setup); each scene or clip ends with a matching Scene Handoff; no other notes. A continuation starts exactly from the prior handoff.
2. **Headcount & limbs:** Exact headcount; every limb names owner + left/right side.
3. **Scale:** `1:1` world; `x'xx"` vs. `X.X in` correct; baseline weight before scaled weight; `1:7.5` proportions; co-planar `1:1` anchor.
4. **Physics:** Every body part supported or sagging under gravity; no floating or passing through surfaces; holds follow rule 5.
5. **Mid-action & state:** Each beat is mid-motion in causal order with `+0.Xs`; state continues from the previous beat.
6. **Performance & optics:** Active roles, non-mirrored posture, staggered reactions, real gaze targets; room, light, and deep focus consistent; prompts affirmative only; assumptions marked `(assumed)`.
