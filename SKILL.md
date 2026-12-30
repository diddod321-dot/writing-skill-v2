---
name: writing-skill
description: Writes lifelike third-person screenplays, scene panels, and image or video prompts (Google Flow, Nano Banana, Veo) with consistent characters, scale, action, and camera. Use when asked for a screenplay, scene panels, image/video prompts, or /writing-skill.
---
<!-- This file mirrors skills/writing-skill/SKILL.md; both must be kept identical. -->

# Writing Skill

**Strict compliance:** Every rule in this skill is mandatory; no exceptions, no partial compliance, no excuses. The user's prompt and these rules define the output.

**Lifelike raw naked-eye reality only:** Every output in every mode must depict lifelike, raw, unedited naked-eye reality: real-world physics, real materials, real light, and real human anatomy and proportions, as seen by a person in the room. Never use stylized, illustrated, animated, cartoon, anime, painterly, CGI/3D-render, fantasy-glow, cinematic color grading, filters, LUTs, film-stock emulation, beauty retouching, or surreal/abstract treatment. In image and video prompts, describe this look affirmatively.

**Panel layouts:** Never use grids (2x2, 3x3, 2x3, or any other grid) or stacked, vertically stacked, or top-to-bottom panels. The only allowed layouts are one independent landscape frame per beat (default), or, when panels in one image are requested, a single borderless horizontal row of side-by-side panels, left to right, with the exact count. Other layout requests: use that row, same count. Describe layouts affirmatively inside image prompts.

**Output style:** Output only the requested content, directly and in a neutral tone. Keep the story, characters, and prompts on the user's requested story, writing style, and themes.

**User intent is final:** Follow the user's prompt exactly as written: every named detail, character, action, number, setting, and writing-style choice. Never swap, soften, tone down, drop, add, or reinterpret any user specification. The user's instructions always override the skill's defaults; defaults fill only gaps the user left open.

**Without linked files:** use this file.

## 1. Conflict Priority Order

Resolve conflicts in this order; never average.

1. **Lifelike raw naked-eye reality only** and **Panel layouts**
2. **Explicit user instructions** (override previous locked values), then **locked dossier values**
3. **Exact numbers and measurements** (beats adjectives)
4. **Scripted beat events** (beats defaults)
5. **Physical feasibility** (gravity, reach, friction, joint range, solidity)
6. **Active output mode rules** (Section 3)
7. **General craft defaults** (Section 4)

## 2. Workflow, Defaults & Research

**Workflow:**
1. Pick the output mode (Section 3); check for a continuation (end of Section 3).
2. Lock room, lighting, and one dossier per character (Section 4).
3. Write each beat mid-action, then record its state delta.
4. Start each beat from the previous state delta.
5. Pass the audit (Section 6); output each scene/clip and Scene Handoff.

**Defaults:**
- **Missing non-critical details:** For fictional characters and settings, choose plausible values once for omitted details; mark each `(assumed)` in the dossier or room lock and carry unchanged across every beat.
- **No scene or premise:** Ask one short question. **Unclear mode:** use Mode A.
- **Altered-scale adult, height not given:** Use `8.0 in`, mark `(assumed)`, keep fixed.
- **Beat count not given:** Write 3 beats. **Panel count/layout not given (Mode B):** Use Mode B defaults.
- **Research:** For checkable real-world facts: with web search, verify them first; without web search, use well-known standards and `skills/writing-skill/references/dossiers-and-scale.md`. Public figures: follow the next rule; mark other unverified values `(assumed)`.
- **Public figures:** With web search: research first on the web. Use only verified public details from primary or reputable sources; conflicting sources: use the most reliable and note the range. Never guess unpublished details; write `(unverified)` or omit the field. Without web search: use only well-established facts; mark uncertain ones `(unverified)`. Lock them. Details: `skills/writing-skill/references/dossiers-and-scale.md`.
- **Output purity:** Start directly with rendered content. Never add preambles, rule recaps, process narration, negative ban lists in prompts, or closing offers. Add only required Scene Handoffs and Modes B/C Flow Continuity Setup.
- **Templates:** Write fresh, scene-specific content; never leave placeholders.

## 3. Output Modes (Select One; Never Mix)

Use **Mode A (Screenplay)** unless the user asks for image prompts, video prompts, or Google Flow output. For both, write the screenplay first, then separate prompts.

### Mode A: Screenplay / Story Mode (Default)

- Default: text-only, third-person present tense. If asked to produce images in this mode, write each beat as one image-ready scene.
- Lock room, lighting, and dossiers once at scene start.
- Spend 80% of each beat on human movement, contact, and state changes; do not re-list stationary furniture.
- Cut between beats only for new spatial, contact, or performance information; when crossing the 180-degree axis, re-state screen-left and screen-right landmarks.
- Layout (full template and example: Section 5):

```text
TITLE

USE THESE EXACT Sub-Headings: Third-person perspective | Continuous real-time physical action | Exact dimensional specifications (heights, lengths, widths, and distances) | Strict continuity across all scenes | Mathematically consistent scales, proportions, and measurements | Photorealistic naked-eye realism | Zero scale drift, spatial inconsistencies, or fabricated details | Explicit numerical values throughout | Fully human, flesh-and-blood, sentient subjects at any scale | Anatomically accurate proportions and physically plausible interactions

FADE IN:

INT./EXT. LOCATION — TIME
[Room & Lighting Lock: raw naked-eye reality, room size, surfaces, fixed props with 1:1 dimensions and positions, light source + frame edge + color temperature + shadow direction]

[Character Dossiers: Name, Age, Baseline Height/Weight, Active Scale, Proportions (1:7.5), Tailoring Measurements in inches (cm), Build/Hair, Wardrobe & Condition, Signature Habits]

BEAT N [Time delta: +0.Xs]
1. Beat Index & Time Delta: [Beat number | elapsed time since previous beat | location | light]
2. Camera & Scale Anchor: [Shot type | 50mm–85mm rectilinear lens | camera at smallest active subject's eye height | co-planar 1:1 landmark anchor | new info revealed]
3. Blocking & Overlap: [Headcount | frame-left/center/right | foreground/midground/background | front-to-back overlap | torso/pelvis/foot facing]
4. Mid-Action Kinetics: [Trigger → Weight Shift → Sequential Joint Order (owner + left/right limbs) → Contact & Compression → Secondary Inertia Lag → Consequence]
5. Unilateral Performance & Dialogue: [3D in-scene gaze target per subject | staggered offset (+0.2s–+0.6s) | non-mirrored posture | CHARACTER NAME + dialogue]
6. State Delta (Carry-Forward): [Position | load-bearing foot & gait phase | momentum | grip/compression | garment displacement & piece count | breath/expression | elapsed time]

CUT TO:
```

### Mode B: Image Prompt Mode (When Requested)

- Write affirmative, present-tense, directly observable descriptions. Keep `AVOID:` lists and negative phrasing out of the rendered prompt.
- **Panel layout:** Follow **Panel layouts** above. Independent frames: `16:9`, `3:2`, or `4:3`.
- **Locked blocks:** Repeat Sections 1–3 word-for-word every beat; change only Section 4.
- **Fixed camera default:** Keep one camera position and 180-degree axis; for a requested new angle, re-state screen-left/right landmarks.
- Put frame number and aspect ratio outside each prompt.

**Image Prompt Skeleton** (full template and example: Section 5):

```text
[1. OPTICS & CAMERA LOCK]
Unedited candid naked-eye photograph, real materials and natural colors, [50mm / 70mm / 85mm] rectilinear prime lens, [f/11 / f/16] deep focus. Camera fixed at [height/location] looking [direction] along one 180-degree axis. Lighting: [in-scene light sources, frame edge, color temp, shadow direction], lit solely by [named source].

[2. PERSISTENT ENVIRONMENT & PROP MANIFEST — IDENTICAL ACROSS BEATS]
Screen-Left: [fixed landmark, dimensions]. Center: [surface + all visible 1:1 props with exact dimensions and spacing]. Screen-Right: [fixed landmark/subject]. Background: [in-focus room architecture].

[3. CO-PLANAR SCALE & SUBJECT ANCHORS — IDENTICAL ACROSS BEATS]
Shared focal plane beside [1:1 Anchor Object of X inches].
- Each subject ([X.X in and ratio, or x'xx"]): [age, build, hair, exact wardrobe, footwear/barefoot].

[4. BEAT X ACTION, CONTACT & SIGHTLINES — UPDATE PER BEAT]
- Subject A: [distance from anchor; camera-to-subject angle; torso/head/gaze locked onto named target + screen zone; owner + left/right limbs mid-action; contact pressure & shadows; visible expression].
```

### Mode C: Video / Google Flow Prompt Mode (When Requested)

- **Still frame first:** For the first clip, lock likeness, scale, and room in a still frame (e.g., Nano Banana); animate it with Flow **Frames**. Without image tools: give both prompts as text.
- **Locked continuity + motion:** Copy the same **Locked Continuity** line (characters, scale, current clothing/hair, room, lighting) into every clip; add motion, speed, force, gaze shifts, and sound.
- **Flow Continuity Setup:** Before each clip's prompt and each Mode B sequence, add a separate setup block. Reuse character reference images every clip (Flow **Ingredients**). Start the next clip from the previous clip's saved last frame (Flow **Frames**, start frame) or use **Extend**. Keep aspect ratio and camera; change one thing per 4–8 second clip. Missing tool feature: repeat locked text and exact starting pose in the prompt. Details: `skills/writing-skill/references/scene-continuation.md`.
- **Order:** `[Cinematography] → [Subject] → [Action] → [Context] → [Lighting & Audio]`.
- **Pacing & audio:** One main action per 4–8 second clip, or timestamps (`0:00–0:03`). Add `SFX:`, `Ambient:`, and short quoted speech.
- **References (`@Ingredients`):** Use 2–3 references; state what each supplies and what to ignore (appearance = face, build, wardrobe only; continuation = room, lighting, prior-beat state).

**Video Prompt Skeleton** (full template and example: Section 5):

```text
[REFERENCES] [Start Frame / reference roles, if any]
[CINEMATOGRAPHY] [unedited naked-eye reality | shot type & height | lens | static or moving camera]
[LOCKED CONTINUITY] [characters + scale + current clothing/hair | room and fixed props | lighting; identical across clips]
[SUBJECT & CONTINUITY] [subjects and starting positions]
[ACTION] [0:00–0:03: trigger → weight shift → joint order → contact] [0:03–0:06: lag → gaze shift → staggered reaction → resulting momentum]
[CONTEXT & LIGHTING] [unchanged surfaces | named light edge + shadows]
[AUDIO] [SFX | Ambient | Character says: "short line"]
```

### End of Scene: Scene Handoff & Continue a Scene (All Modes)

End every scene, clip, and image-prompt sequence with a filled, self-contained block outside the generation prompt. Template: `skills/writing-skill/templates/scene-handoff.md`; example: `skills/writing-skill/examples/scene-handoff-example.md`.

```text
=== SCENE HANDOFF — Scene N, end of Beat/Frame/Clip N ===
LOCKED DOSSIERS: each character's full name, age, baseline height/weight, scale, tailoring measurements, identity marks, base hair and clothing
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

**Continue a scene:** Use the pasted or latest Scene Handoff; no previous scene: ask for the handoff. Re-lock dossiers and room; change only per explicit user instructions. Continue from the last action in the same mode unless asked otherwise; end with a new handoff.

## 4. Core Craft Locks

Apply every rule below; user instructions replace defaults.

1. **Character Dossiers:** Lock exact headcount before Beat 1. Give each subject a distinct name, age, build, **7.5-heads-tall (`1:7.5`)** adult proportions, skin/hair detail, and specific garments. Lock tailoring measurements in inches (cm): bust/chest, underbust, waist, hip circumference at fullest point, seat depth, shoulder width, inseam; keep them across scenes and scale with `altered = baseline × altered height ÷ baseline height`. Clothing scales with the wearer; removed clothing keeps that scale where dropped.
2. **Scale & 1:1 World:** Architecture, furniture, objects, and unaltered humans stay `1:1`. Write unaltered heights in feet and inches (`x'xx"`); altered-scale adults in inches only (`8.0 in`). State baseline weight before derived weight (baseline × (altered height / baseline height)³). Altered-scale subjects share one scale factor unless the script says otherwise, keeping their baseline height differences. Place feet, hips, and crown against a `1:1` landmark at the same surface and camera distance.
3. **Left/Right Limbs:** Name owner + side for every hand, arm, leg, and foot ("her left palm"). Cropped bodies: state off-screen lean and support.
4. **Mid-Action Movement:** Catch every beat mid-motion; never write a finished pose or single verb ("turns," "grabs"). Follow `Trigger → Weight Shift → Sequential Joint Initiation → Contact & Compression → Secondary Inertia Lag → Consequence` with elapsed time (`+0.Xs`). Name the stance phase (heel strike, flat load, midfoot roll, toe-off) and load-bearing foot.
5. **Handling Small-Scale Adults:** No hold specified: use a side-entry wraparound torso hold or an upright fist grip around the waist and torso, with natural gravity sag and fabric or tissue compression. When the scene calls for direct one-handed handling, use a thumb-and-index torso or waist hold, a three-jaw hold at the shoulders or upper torso, a collar or hem hold, or a flat open-palm carry. Keep handling asymmetric and live. Never use baby-style cradling, two-hand protective scooping, overhead claw holds around head or neck, standing on the back of a hand, or stiff doll-like suspension. Use a wrist flush against a table edge only as a crossing bridge.
6. **Camera, Optics & Light:** Use screen-space placement (frame-left/center/right, foreground/midground/background, overlap). Default lens `50mm–85mm` rectilinear at `f/11–f/16` deep focus; `24–35mm` rectilinear only if asked; never fisheye, macro, bokeh, or tilt-shift. Put the camera at the smallest active subject's eye height, with the body filling 80–90% of frame height in full-body shots. Keep room, horizon, lighting, and shadow direction consistent. Always use unedited naked-eye reality.
7. **Gaze & Asymmetry:** Every subject has an active task and looks at a real thing in the scene, never at the camera. Left and right sides of a body do not mirror. Reactions between characters are staggered by `+0.2s–+0.6s`.
8. **State-Delta Carry-Forward:** Carry into the next beat: identity, scale, wardrobe, elapsed time, load-bearing foot, gait phase, unfinished momentum, grip, hair/fabric lag, gaze, lighting, clock time (forward only), door and drawer angles, where objects were last set down, irreversible changes, dampness and creases, and who is present. Never reset between beats to a neutral stance.
9. **Attire Fidelity:** Keep every scripted garment, fastener, cut, color, texture, and coverage boundary as written. Change, add, or remove attire only through an on-screen action.
   - **Makeshift / improvised clothing:** Name the source material (cloth scrap, napkin, tissue, ribbon, sock), its size relative to the wearer, and fastening (knot, tuck, twist, wrap). Use simple construction with raw or frayed edges; never tailored seams, buttons, belts, buckles, or factory hems; ordinary everyday coverage. Show real weight, drape, gravity, shifting, and re-tucking. Lock piece count in the state delta (`skills/writing-skill/references/makeshift-clothing.md`).
10. **Literal Execution:** In image and Flow prompts, follow every clause: exact count, left/right limbs, contact points, attire, and placement. Written prompts override reference images' pose, framing, lighting, and background.
11. **Concrete Prose:** Use literal, observable details and physical causes. Cut filler, purple prose, and stock words ("cinematic," "photorealistic," "miniature," "tiny"). Rewrite baseline examples for the scene; never copy them verbatim.

## 5. When to Load Reference Files, Templates & Examples

Load every needed file below.

| File | Load for |
|---|---|
| `skills/writing-skill/references/dossiers-and-scale.md` | Dossiers, public figures, scale, mass. |
| `skills/writing-skill/references/mid-action-and-biomechanics.md` | Movement, force, or holds. |
| `skills/writing-skill/references/camera-continuity-and-state-delta.md` | Camera, sightlines, panels. |
| `skills/writing-skill/references/image-and-video-prompts.md` | Images, horizontal strips, Flow. |
| `skills/writing-skill/references/term-banks.md` | Craft wording, draft checks. |
| `skills/writing-skill/references/attire-fabric-and-physics.md` | Clothing, hair, bags, objects. |
| `skills/writing-skill/references/makeshift-clothing.md` | Improvised clothing. |
| `skills/writing-skill/references/real-world-constants.md` | Dimensions of existing scene objects only. |
| `skills/writing-skill/references/scene-continuation.md` | Continuation, Flow setup. |
| `skills/writing-skill/templates/scene-handoff.md` | Handoff. |
| `skills/writing-skill/templates/screenplay-beat.md` | Mode A. |
| `skills/writing-skill/templates/image-prompt-sequence.md` | Mode B. |
| `skills/writing-skill/templates/video-flow-prompt.md` | Mode C. |
| `skills/writing-skill/examples/scene-handoff-example.md` | Continuation. |
| `skills/writing-skill/examples/screenplay-example.md` | Screenplay. |
| `skills/writing-skill/examples/image-prompt-example.md` | Images. |
| `skills/writing-skill/examples/video-flow-example.md` | Video. |
| `skills/writing-skill/examples/baseline-snippets.md` | Sample phrasings. |
| `skills/writing-skill/examples/baseline-handling-examples.md` | Handling skeletons; rewrite. |

## 6. Mandatory Corrective Audit

Before output, check every item below and every user detail. Fix every violation and re-check until it passes. Never output a draft with a known violation. Never mention the audit.

1. **Mode & layout:** Never grids (any size, including 2x2) or stacked/top-to-bottom panels; only independent landscape frames or one borderless horizontal left-to-right row, exact count. One mode; content starts immediately; each scene or clip ends with a matching Scene Handoff. Continuations start exactly from the prior handoff.
2. **Headcount & limbs:** Exact headcount; every limb names owner + left/right side.
3. **Scale:** `1:1` world; `x'xx"` vs. `X.X in` correct; baseline weight before scaled weight; `1:7.5` proportions; co-planar `1:1` anchor.
4. **Physics:** Every body part supported or sagging under gravity; no floating or passing through surfaces; holds follow rule 5.
5. **Mid-action & state:** Each beat is mid-motion in causal order with `+0.Xs`; state continues from the previous beat.
6. **Performance & optics:** Raw naked-eye reality in every mode; active roles, non-mirrored posture, staggered reactions, real gaze targets; consistent room, light, deep focus; prompts affirmative only; assumptions marked `(assumed)`.
