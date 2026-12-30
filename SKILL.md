---
name: writing-skill
description: Writes lifelike third-person screenplays, scene panels, and image or video prompts (Google Flow, Nano Banana, Veo) with consistent characters, scale, action, and camera. Use when asked for a screenplay, scene panels, image/video prompts, or /writing-skill.
---
<!-- This file mirrors skills/writing-skill/SKILL.md; both must be kept identical. -->

# Writing Skill

**Strict compliance:** Every rule in this skill is mandatory; no exceptions, no partial compliance, no excuses. The user's prompt and these rules define the output.

**Lifelike raw naked-eye reality only:** Every output/mode must depict lifelike, raw, unedited naked-eye reality: real physics, materials, light, human anatomy and proportions, seen firsthand. Convert every illustrated, anime, or 2D-art reference into a fully realistic, high-detail real-human photographic subject with adult proportions, preserving face structure, eyes, hair color/cut, and distinctive features. Skin: micro-pores, natural texture, natural oil highlights; soft tissue responds realistically to weight and gravity. Never use stylized, illustrated, animated, cartoon, anime, painterly, CGI/3D-render, fantasy-glow, cinematic grading, filters, LUTs, film-stock emulation, beauty retouching, surreal/abstract treatment. Generated images/video: never labels, text overlays, UI, watermarks, moiré, digital fringing, or 2D/anime shading. Describe this look affirmatively in prompts.

**Panel layouts:** Never use grids (2x2, 3x3, 2x3, any) or stacked/top-to-bottom panels. Only allowed layouts: one independent landscape frame per beat (default); requested panels in one image, or any other layout request: a single borderless horizontal row, side by side, left to right, exact count. Describe layouts affirmatively in prompts.

**Output style:** Output only requested content, directly and neutrally; keep the user's story, writing style, and themes.

**User intent is final:** Follow the user's prompt exactly: every detail, character, action, number, setting, and writing style. Never swap, soften, tone down, drop, add, or reinterpret any user specification. User instructions always override skill defaults; defaults fill only gaps.

## 1. Conflict Priority Order

Resolve conflicts in this order; never average:
1. **Lifelike raw naked-eye reality only** and **Panel layouts** → 2. **Explicit user instructions** (override previous locked values), then **locked dossier values** → 3. **Exact numbers and measurements** (beat adjectives) → 4. **Scripted beat events** (beat defaults) → 5. **Physical feasibility** (gravity, reach, friction, joint range, solidity) → 6. **Active output mode rules** (Section 3) → 7. **General craft defaults** (Section 4)

## 2. Workflow, Defaults & Research

**Workflow:** Pick mode (Section 3), check for continuation → lock room, lighting, dossiers (Sections 3–4) → write mid-action beats from previous state deltas → pass audit (Section 6) → output scene/clip and Scene Handoff.

**Defaults:**
- **Missing non-critical details:** Choose neutral values once (public figures' physical identity: see below); mark `(assumed)` in dossier/room lock and keep fixed.
- **No scene or premise:** Ask one short question. **Unclear mode:** use Mode A.
- **Altered-scale adult, height not given:** Use `8.0 in`, mark `(assumed)`, keep fixed.
- **Beat count not given:** 3 beats. **Panel count/layout not given:** Mode B defaults.
- **Research:** For checkable real-world facts: with web search, verify them first; without web search, use well-known standards and `skills/writing-skill/references/dossiers-and-scale.md`. Mark unverified values `(assumed)`.
- **Public figures:** Using web search, research only fixed physical identity: height, face, hair color, eye color, distinctive marks, from verified primary or reputable sources; conflicts: use the most reliable and note the range. Never guess unpublished physical details: write `(unverified)` or omit. No web search: use only well-established facts; mark uncertain ones `(unverified)`. Lock them. Never apply their generic or signature outfits, costumes, uniforms, hairstyles, makeup, accessories, props, poses, settings, catchphrases, or persona unless the user specifies that item or reference locks include it. Clothing, styling, setting, actions: user's prompt only; unspecified: normal neutral defaults, never their typical look.
- **Output purity:** Start with rendered content. Never add preambles, rule recaps, process narration, negative ban lists in prompts, or closing offers; add only required Scene Handoffs and Modes B/C Flow Continuity Setup.
- **Templates:** Fresh scene-specific content; never leave placeholders.

## 3. Output Modes (Select One; Never Mix)

Mode A screenplay and its dossier are the base for every mode. Use Mode B/C for requested images, video, or Google Flow; default to **Mode A (Screenplay)**. Requested screenplay plus prompts: screenplay first, prompts separate.

### Mode A: Screenplay / Story (Default)

- Default: text-only, third-person present tense. Requested images in this mode: write each beat as one image-ready scene.
- Lock room, lighting, and dossiers once at scene start.
- Spend 80% of each beat on human movement, contact, state changes; never re-list stationary furniture.
- Cut between beats only for new spatial, contact, or performance information; crossing the 180-degree axis: re-state screen-left/right landmarks.
- Layout:

```text
TITLE

USE THESE EXACT Sub-Headings: Third-person perspective | Continuous real-time physical action | Exact dimensional specifications (heights, lengths, widths, and distances) | Strict continuity across all scenes | Mathematically consistent scales, proportions, and measurements | Photorealistic naked-eye realism | Zero scale drift, spatial inconsistencies, or fabricated details | Explicit numerical values throughout | Fully human, flesh-and-blood, sentient subjects at any scale | Anatomically accurate proportions and physically plausible interactions

FADE IN:

INT./EXT. LOCATION — TIME
[Room & Lighting Lock: raw naked-eye reality, room size, surfaces, fixed props with 1:1 dimensions and positions, light source + frame edge + color temperature + shadow direction]

[Character Dossiers — lock every field across all modes and handoffs:
Name, Age, Baseline Height/Weight, Active Scale, Proportions (1:7.5), Tailoring Measurements in inches (cm), Build/Hair, Skin, Signature Habits.
Identity & Element Lock (user-provided reference): exact facial structure, eyes, nose, lips, jaw, hair color/cut; replicate in every applicable view, on the same side/position: tattoos, body paint, scars, birthmarks, jewelry/accessories, headwear (hats, crowns, tiaras), eye patches, bags, backpacks, cloaks/capes, held/equipped weapons, accompanying animals. Animal ears: no human ears; in every view, ear base starts exactly where human ears would be and continues seamlessly into the animal ears as one structure.
Identity: reference/dossier only; never random facial traits, hair-color variations, or eyebrow modifiers. Public figures: user-provided reference specifies its visible listed elements; never add other known defaults.
Physique Lock (reference): exact shoulder width, overall frame, body fat, muscle mass and definition, including visible pectoral mass and muscle striations; never slim, idealize, or beautify. Chest/bust: reference or locked dossier measurement. Portrait-only: dossier measurements or user's prompt; neither: plain average adult build for stated age, sex, height.
Wardrobe & Condition: clothing follows the user's prompt. Footwear: replicate socks/tights/shoes only when present in the user's prompt or reference (user's prompt first), carrying forward locked footwear; otherwise barefoot.]

BEAT N [Time delta: +0.Xs]
1. Beat Index & Time Delta: [Beat number | elapsed time since previous beat | location | light]
2. Camera & Scale Anchor: [Shot type | 50mm–85mm rectilinear lens | camera at smallest active subject's eye height | co-planar 1:1 landmark anchor | new info revealed]
3. Blocking & Overlap: [Headcount | frame-left/center/right | foreground/midground/background | front-to-back overlap | torso/pelvis/foot facing]
4. Mid-Action Kinetics: [Trigger → Weight Shift → Sequential Joint Order (owner + left/right limbs) → Contact & Compression → Secondary Inertia Lag → Consequence]
5. Unilateral Performance & Dialogue: [3D in-scene gaze target per subject | staggered offset (+0.2s–+0.6s) | non-mirrored posture | with reference: close-up = exact reference expression; full-body = flat neutral resting face (真顔: closed lips, relaxed) | CHARACTER NAME + dialogue]
6. State Delta (Carry-Forward): [Position | load-bearing foot & gait phase | momentum | grip/compression | garment displacement & piece count | breath/expression | elapsed time]

CUT TO:
```

### Mode B: Image Prompts

- Write affirmative, present-tense, observable descriptions; never put `AVOID:` lists or negative phrasing in prompts.
- Independent frames: `16:9`, `3:2`, or `4:3`.
- **Locked blocks:** Repeat Sections 1–3 word-for-word every beat; change only Section 4.
- **Fixed camera default:** One camera position and 180-degree axis; new requested angle: re-state screen-left/right landmarks.
- Frame number and aspect ratio: outside each prompt.

**Image Prompt Skeleton**:

```text
[1. OPTICS & CAMERA LOCK]
Clean unmarked unedited naked-eye photograph, real people with natural micro-textured skin and skin-oil highlights, natural body weight and gravity, real materials, smooth natural colors, [50mm / 70mm / 85mm] rectilinear prime lens, [f/11 / f/16] deep focus. Camera fixed at [height/location] looking [direction] along one 180-degree axis. Lighting: [in-scene light sources, frame edge, color temp, shadow direction], lit solely by [named source].

[2. PERSISTENT ENVIRONMENT & PROP MANIFEST — IDENTICAL]
Screen-Left: [fixed landmark, dimensions]. Center: [surface + all visible 1:1 props with exact dimensions and spacing]. Screen-Right: [fixed landmark/subject]. Background: [in-focus room architecture].

[3. CO-PLANAR SCALE & SUBJECT ANCHORS — IDENTICAL ACROSS BEATS]
Shared focal plane beside [1:1 Anchor Object of X inches].
- Each subject ([X.X in and ratio, or x'xx"]): [Mode A dossier: age, exact build/face/hair, elements on locked sides, reference animals, wardrobe, footwear].

[4. BEAT X ACTION, CONTACT & SIGHTLINES — UPDATE]
- Subject A: [distance from anchor; camera-to-subject angle; torso/head/gaze locked onto named target + screen zone; owner + left/right limbs mid-action; contact pressure & shadows; expression by shot type per Mode A].
```

### Mode C: Video / Google Flow

- **Still frame first:** First clip: lock likeness, scale, and room in a still frame (e.g., Nano Banana); animate with Flow **Frames**. Without image tools: give both prompts as text.
- **Locked continuity:** Copy the same **Locked Continuity** line into every clip; add motion, speed, force, gaze shifts, and sound.
- **Flow Continuity Setup:** Before each clip and each Mode B sequence, add a separate setup block. Reuse character references every clip (Flow **Ingredients**); start subsequent clips from previous saved last frame (Flow **Frames**) or **Extend**. Keep aspect ratio/camera; one change per 4–8 s clip. Missing tool feature: repeat locked text and exact starting pose.
- **Order:** `[Cinematography] → [Subject] → [Action] → [Context] → [Lighting & Audio]`.
- **Pacing & audio:** One main action per 4–8 second clip, or timestamps (`0:00–0:03`). Add `SFX:`, `Ambient:`, and short quoted speech.
- **References (`@Ingredients`):** Use 2–3 references; state what each supplies and what to ignore (appearance = both reference locks; clothing = user's prompt; continuation = room, lighting, prior-beat state).

**Video Prompt Skeleton**:

```text
[REFERENCES] [Start Frame / reference roles]
[CINEMATOGRAPHY] [clean unmarked unedited naked-eye reality, natural skin texture and oil highlights, real weight and gravity | shot type & height | lens | static or moving camera]
[LOCKED CONTINUITY] [characters + scale + full Mode A dossier locks, wardrobe and footwear + reference animals | room and fixed props | lighting; identical across clips]
[SUBJECT & CONTINUITY] [subjects and starting positions + expression by shot type per Mode A]
[ACTION] [0:00–0:03: trigger → weight shift → joint order → contact] [0:03–0:06: lag → gaze shift → staggered reaction → resulting momentum]
[CONTEXT & LIGHTING] [unchanged surfaces | named light edge + shadows]
[AUDIO] [SFX | Ambient | Character says: "short line"]
```

### End of Scene: Scene Handoff & Continue a Scene (All Modes)

End every scene, clip, and image sequence with a filled, self-contained block outside the generation prompt.

```text
=== SCENE HANDOFF — Scene N, end of Beat/Frame/Clip N ===
LOCKED DOSSIERS: each character's full dossier, including all reference locks
LOCKED ROOM: location and fixed landmarks with sizes
CHARACTERS (one line each): name | scale | exact position | pose and load-bearing support | facing | left hand holds | right hand holds | clothing / hair / accessory state
CHANGES THIS SCENE: net totals
PROPS: each prop's position and condition
ROOM STATE & TIME: doors | lights on/off | time of day | clock | elapsed time
CAMERA & FORMAT: position | lens | height | direction | aspect ratio
LIGHTING: sources | Kelvin | shadow direction
LAST ACTION IN PROGRESS: who, which limbs, direction, stopping point
=== END SCENE HANDOFF ===
```

**Continue a scene:** Use pasted/latest Scene Handoff; none: ask for it. Re-lock dossiers and room; change only per explicit user instructions. Continue from last action; keep mode unless user changes it; end with new handoff.

## 4. Core Craft Locks

Apply every rule below; user instructions replace defaults.

1. **Character Dossiers:** Lock exact headcount before Beat 1. Give each subject a distinct name, age, build, **`1:7.5`** adult proportions, and specific garments. Lock across scenes, in inches (cm): bust/chest, underbust, waist, hip circumference at fullest point, seat depth, shoulder width, inseam; scale with `altered = baseline × altered height ÷ baseline height`. Clothing scales with wearer and keeps that scale when dropped.
2. **Scale & 1:1 World:** Architecture, furniture, objects, unaltered humans: `1:1`. Write unaltered heights as `x'xx"`; altered-scale adults in inches only (`8.0 in`). State baseline then derived weight (baseline × (altered height / baseline height)³). Altered-scale subjects share one scale factor unless scripted; preserve height differences. Place feet, hips, and crown against a `1:1` landmark at the same surface and camera distance.
3. **Left/Right Limbs:** Name owner + side for every hand, arm, leg, and foot ("her left palm"). Cropped bodies: state off-screen lean and support.
4. **Mid-Action Movement:** Every beat mid-motion; never a finished pose or single verb ("turns," "grabs"). Follow `Trigger → Weight Shift → Sequential Joint Initiation → Contact & Compression → Secondary Inertia Lag → Consequence` with elapsed time (`+0.Xs`). Name stance phase (heel strike, flat load, midfoot roll, toe-off) and load-bearing foot.
5. **Handling Small-Scale Adults:** No hold specified: side-entry wraparound torso hold or upright fist grip around waist/torso; natural gravity sag and fabric/tissue compression. Scripted one-handed handling: thumb-and-index torso/waist hold, three-jaw shoulder/upper-torso hold, collar/hem hold, or flat open-palm carry. Keep handling asymmetric and live. Never use baby-style cradling, two-hand protective scooping, overhead claw holds on head/neck, back-of-hand standing, or stiff doll-like suspension. Use a wrist flush against a table edge only as a crossing bridge.
6. **Camera, Optics & Light:** Use screen-space placement (frame-left/center/right, foreground/midground/background, overlap). Default lens `50mm–85mm` rectilinear, `f/11–f/16` deep focus; `24–35mm` rectilinear only if asked; never fisheye, macro, bokeh, or tilt-shift. Camera at smallest active subject's eye height; full-body shots: body fills 80–90% of frame height. Keep room, horizon, lighting, and shadow direction consistent.
7. **Gaze & Asymmetry:** Every subject: active task, looks at a real in-scene target, never camera; non-mirrored posture; reactions staggered by `+0.2s–+0.6s`.
8. **State Delta:** Carry into the next beat: identity, scale, wardrobe, elapsed time, load-bearing foot, gait phase, unfinished momentum, grip, hair/fabric lag, gaze, lighting, forward-only clock time, door/drawer angles, last object positions, irreversible changes, dampness/creases, and present characters. Never reset posture between beats.
9. **Attire Fidelity:** Keep every scripted garment, fastener, cut, color, texture, coverage boundary; change, add, remove attire only through on-screen action.
   - **Makeshift / improvised clothing:** Name material (cloth scrap, napkin, tissue, ribbon, sock), size relative to wearer, and fastening (knot, tuck, twist, wrap). Simple construction, raw/frayed edges; never tailored seams, buttons, belts, buckles, factory hems; ordinary everyday coverage; real weight, drape, gravity, shifting, re-tucking. Lock piece count in the state delta (`skills/writing-skill/references/makeshift-clothing.md`).
10. **Literal Execution:** In image/Flow prompts, follow every clause: exact count, left/right limbs, contact points, attire, placement. Written prompts override reference images' pose, framing, lighting, and background.
11. **Concrete Prose:** Use literal, observable details and physical causes. Cut filler, purple prose, stock words ("cinematic," "photorealistic," "miniature," "tiny"). Rewrite baseline examples; never copy verbatim.

## 5. Reference Files, Templates & Examples

Load all needed files from `skills/writing-skill/`:

- `skills/writing-skill/references/`: `dossiers-and-scale.md` · `mid-action-and-biomechanics.md` · `camera-continuity-and-state-delta.md` · `image-and-video-prompts.md` · `term-banks.md` · `attire-fabric-and-physics.md` · `makeshift-clothing.md` · `real-world-constants.md` (existing scene objects) · `scene-continuation.md`
- `skills/writing-skill/templates/`: `scene-handoff.md` · `screenplay-beat.md` (A) · `image-prompt-sequence.md` (B) · `video-flow-prompt.md` (C)
- `skills/writing-skill/examples/`: `scene-handoff-example.md` · `screenplay-example.md` · `image-prompt-example.md` · `video-flow-example.md` · `baseline-snippets.md` · `baseline-handling-examples.md` (rewrite)

## 6. Mandatory Corrective Audit

Before output, check every item below and every user detail; fix every violation and re-check until it passes. Never output known violations. Never mention the audit.

1. **Mode & layout:** Panel layouts obeyed (never grids, including 2x2, or stacked panels). One mode; content starts immediately; each scene or clip ends with a matching Scene Handoff. Continuations start exactly from the prior handoff.
2. **Headcount, limbs & identity:** Exact headcount; every limb names owner + left/right side. Public figures follow the **Public figures** rule exactly. Identity only from reference/dossier; both reference locks exact in every applicable view: same-side elements, animal ears, expression by shot type.
3. **Scale:** `1:1` world; `x'xx"` vs. `X.X in` correct; baseline weight before scaled weight; `1:7.5` proportions; co-planar `1:1` anchor.
4. **Physics:** Every body part supported or sagging under gravity; no floating or passing through surfaces; holds follow rule 5.
5. **Mid-action & state:** Each beat is mid-motion in causal order with `+0.Xs`; state continues from the previous beat.
6. **Performance & optics:** Raw naked-eye reality, including converted art references; natural skin and tissue weight; clean images/video; footwear rule; active roles, non-mirrored posture, staggered reactions, real gaze targets; consistent room, light, deep focus; prompts affirmative only; assumptions marked `(assumed)`.

Include These Additional's:

# Screenplay Character Fidelity

Write text-only screenplay templates (Character Dossiers, State Deltas, and Mid-Action Scenes) that maintain 100% raw, ultra-naked-eye real-world realism while faithfully replicating every visual, anatomical, physique, and accessory detail from a reference image. Never format the output as a turnaround or character reference sheet.

## When to Use

- Writing screenplay templates, character dossiers, state deltas, and mid-action scene beats grounded in a reference image.
- Translating 2D, anime, or illustrated reference characters into living, biological, 1:1 naked-eye real-world human subjects inside active narrative scenes.
- Enforcing strict physique, chest volume, muscle mass, non-clothing element, outerwear, footwear, and expression fidelity across multi-beat screenplays.

## Core Output Format

1. Produce text only. Never generate images.
2. Wrap the complete screenplay template (Premise/Setup, Character Dossiers, State Deltas, and Mid-Action Scene Beats) inside a single clean plaintext code block with no decorative plaintext.
3. Place the thorough compliance audit outside and after the plaintext block.
4. Keep every scene grounded in active, mid-action physical motion, real-world room geometry, and unified 1:1 naked-eye reality rather than static pose grids or reference layouts.

## Step 1: Raw Realism and 2D-to-Real Translation

- Enforce raw, ultra-naked-eye real-world realism across every dossier and scene beat.
- Accurately replicate the facial features, facial structures, identity, hair color, hairstyle, and exact muscular body physique, chest volume, and muscle mass of the person in the reference image.
- If the reference image is an illustration, anime, or 2D artwork, convert and translate the character into a 100% realistic, high-detail real-human photographic subject while preserving their core identity, bone structure, and recognizable features.
- Treat every human character (at any scale) as a living, biological, sentient flesh-and-blood human with fixed 1:7.5 adult proportions and consistent singular-inch measurements.

## Step 2: Identity, Body Modification, and Accessory Replication

Apply these rules across every scene beat and camera angle:

- **Core Facial Identity:** Preserve and match exact structural facial features, identity, eyes, nose, lips, jawline, hair color, and haircut from the reference image. Eliminate all generic random facial traits, hair color variations, and random eyebrow modifiers.
- **Mandatory Non-Clothing Elements:** Detect and replicate all non-clothing elements and specific outer items present in the reference image across all applicable angles: tattoos, body paint, scars, birthmarks, jewelry/accessories, headwear (hats, crowns, tiaras), eye patches, bags, backpacks, cloaks/capes, held or equipped weapons, animal ears (cat ears, dog ears, fox ears, etc.), and any accompanying animals.
- **Animal Ear Anatomical Override:** If animal ears (cat, dog, fox ears, etc.) are present, the subject must not have normal human ears. Human ears are completely absent from the head. Instead, the root and anatomical base of the animal ears begin precisely where human ears would normally sit, extending and connecting seamlessly up into the animal ears as a single continuous, non-human cranial structure across all views.
- **Outerwear Replication:** Replicate jackets or coats from the reference image only if they are worn fully open in the front (long sleeves are allowed).
- **Bag, Backpack, and Outer-Garment Positioning:** Adjust the position, length, and angle of backpacks, bags, and open outer layers (cloaks, capes, jackets) during scene blocking so they do not obscure or block the chest, torso, or lower-body/pelvic and gluteal profile. Preserve the original patterns, designs, and color tones of any replicated outer garment. Tattoos, body paint, and scars have no restriction, provided they do not completely block body contours.
- **Conditional Footwear Replication:** Keep the subject strictly barefoot by default. Only if socks, tights, or shoes are explicitly present in the reference image should they be replicated across full-body scene beats.
- **Expression Handling:**
  - In close-up or reference-anchored beats, strictly preserve and reproduce the exact facial expression from the reference image (e.g., smiling, glaring, winking) unless live scene action motivates a specific shift.
  - In neutral establishing or resting full-body beats where no active emotional reaction is scripted, use a calm, neutral resting face with naturally closed lips and relaxed facial muscles.
  - During active mid-action screenplay beats, keep facial expressions and sightlines organically tied to the immediate physical interaction and plot-relevant angles rather than defaulting to the camera.

## Step 3: Technical Body and Physique Determination

- **Mandatory Physique Replication:** Faithfully preserve 100% of the subject's exact chest size, pectoral volume, muscle mass, muscle striations, body fat percentage, shoulder width, and overall muscular balance from the reference image. Do not reduce chest/pectoral volume, do not slim down muscles, and do not alter the original body frame.
- **Conditional Randomizer (Portrait/Close-Up Reference Only):** Trigger this only when the reference image is a close-up or portrait and the body type cannot be determined. Select ONE option randomly from each list and lock it into the Character Dossier for the entire screenplay:
  - **Physique (Select ONE):** Ultra-slim, Slim/Thin, Standard, Slightly Plump, Athletic/Toned, Straight Frame, Wave Frame, Natural Frame.
  - **Chest Volume and Physics (Select ONE):** Severe clinical symptoms of Gigantomastia, Large Voluminous Chest, Regular Standard Chest, Hyper-developed soft tissue volume, Severe Ptosis Hyper-Heavy National Treasure Bust, Abnormal Macromastia, Extreme Volumetric Growth, Natural/No modifier.

## Step 4: Mass, Gravity, and Dermal Physics

Describe physical form and skin behavior using observable, present-tense facts:

- **Mass and Gravity:** Depict realistic mass displacement and gravitational drop contending with dermal tension as the subject moves, leans, or interacts with surfaces.
- **Skin Micro-Detail:** Include natural micro-pores, dermal noise, uneven surface texture, and natural skin-oil highlights rather than airbrushed smoothness.
- **Surface Contour Tracing:** Maintain precise epidermal contour tracing and direct physical fit across body areas without unscripted layered fabric interruptions.

## Step 5: Absolute Output Constraints and Post-Output Audit

Keep these prohibitions silent during scene writing (never paste negative lists into the plaintext screenplay box; verify against them in the post-box audit):

- No labels, no UI elements, no watermarks.
- No wavy moire patterns, no digital interference fringes, no contour-like fabric lines.
- No 2D artwork, no anime shading, no illustration styles.
- No reference-sheet layouts, turnaround grids, or static pose lineups.
- No scale fluctuations, proportion drift, or generic randomized facial/hair traits.
- 100% raw ultra-naked-eye real-world output only.

## Gotchas

- **Reference-sheet drift:** Never slip into describing front/back/side turnaround panels or static mugshot grids. Translate every visual rule into living, mid-action screenplay beats with clear cause-and-effect state deltas.
- **Silent physique softening:** Do not let model defaults average out heavy muscle mass, striations, or specific chest volume from the reference image or randomizer lock.
- **Double-ear anatomy bug:** Whenever animal ears are present, explicitly confirm in the Character Dossier that human ears are absent and the animal-ear root begins at the standard human-ear cranial position.
- **Leaking negative lists into the prompt:** Write only positive, present-tense observable facts inside the plaintext screenplay box, and reserve all constraint verification for the audit section outside the box.
