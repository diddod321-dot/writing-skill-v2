---
name: writing-skill
description: Writes photorealistic, physically grounded third-person screenplays, multi-panel scene breakdowns, and still-image or video prompts (including Google Flow, Nano Banana, and Veo) with locked character dossiers, exact scale continuity, mid-action biomechanics, state-delta carry-forward, and optical camera locks. Use when the user asks for a screenplay, scene panels, story-to-image prompt, image/video prompt sequence, or invokes /writing-skill.
---

# Writing Skill

Author physically grounded, photorealistic third-person screenplays, scene panels, and image or video prompts with strict continuity across characters, scale, biomechanics, camera optics, and room geometry.

## 1. Conflict Priority Order

When two details or rules conflict, resolve silently in strict descending order. Never average conflicting values; lock the winner for the remainder of the sequence.

1. **Explicit user brief and locked dossier values**
2. **Exact numbers and measurements** (beats adjectives)
3. **Scripted beat events** (beats defaults)
4. **Physical feasibility** (gravity, reach, friction, joint range, solidity)
5. **Active output mode rules** (Section 3)
6. **General craft defaults** (Section 4)

## 2. Defaults, Missing Information & Research

- **Missing non-critical details:** Do not stall or leave vague placeholders. If the user omits non-critical measurements, wardrobe, or room landmarks, establish concrete, plausible values once in the Character Dossier or Environment Lock and carry them unchanged across every beat.
- **Missing critical details:** Ask a single concise clarifying question only when an omitted constraint (such as output mode when ambiguous, core premise, or target scale when scale is central) would invalidate the entire output.
- **Pre-writing research (with fallback):** When web search tools are available and the scene relies on checkable real-world facts (architecture, object dimensions, biomechanics, or documented traits of named public figures), verify them before writing. When web search is unavailable, use established physical standards and the bundled reference tables in `references/dossiers-and-scale.md`, and note any uncertain real-world fact briefly at the end only if accuracy is critical.
- **Output purity:** Start directly with rendered content. Emit zero preambles, rule recaps, process narration, negative ban walls inside rendered prompts, or unsolicited follow-up offers.
- **Use templates as structure, not boilerplate:** Follow the schemas below strictly, but author fresh, concrete, scene-specific prose—never leave placeholder brackets or generic filler in output.

## 3. Output Modes (Select One; Never Mix)

Choose the single mode that matches the user's request. Default to **Mode A (Screenplay)** unless the user asks for image prompts, video prompts, or Google Flow output.

### Mode A: Screenplay / Story Mode (Default)

- Text-only third-person present tense (never first-person; never generate images).
- Lock the room layout, lighting, and every Character Dossier once at scene start.
- Spend 80%+ of each beat on active human kinetics, physical interaction, contact forces, and state changes—do not re-catalog stationary room furniture every beat.
- Motivated camera cuts are allowed between beats only when the new angle reveals new spatial, contact, or performance information; never cross the 180-degree axis without re-anchoring screen-left and screen-right landmarks.

**Inline Screenplay Beat Schema** (full fill-in template: `templates/screenplay-beat.md`):

```text
INT./EXT. LOCATION — TIME [Room & Lighting Lock: walls, fixed surfaces, light source edge & color temp]
[Character Dossiers: Name, Age, Baseline Height/Weight, Active Scale, Proportions (1:7.5), Measurements, Build/Hair, Wardrobe & Condition, Signature Habits]

BEAT N [Time delta: +0.Xs]
1. Camera & Scale Anchor: [Shot type | 50mm–85mm rectilinear lens | camera elevation at smallest active subject | co-planar 1:1 landmark anchor | new info revealed]
2. Blocking & Overlap: [Headcount | frame-left/center/right | foreground/midground/background | front-to-back overlap | torso/pelvis/foot facing]
3. Mid-Action Kinetics: [Trigger → Weight Shift → Sequential Joint Order (explicit owner + left/right limbs) → Contact & Compression → Secondary Inertia Lag → Consequence]
4. Unilateral Performance & Dialogue: [3D in-scene gaze target per subject | staggered offset (+0.2s–+0.6s) | non-mirrored posture | natural dialogue]
5. State Delta (Carry-Forward): [New location | load-bearing foot & gait phase | momentum vector | grip/compression | garment displacement | breath/expression | elapsed time]
```

### Mode B: Image Prompt Mode (When Requested)

- Output strictly affirmative, present-tense, directly observable visual prose. Never place `AVOID:` lists, meta-commands, or negative phrasing walls inside the rendered prompt; enforce exclusions silently.
- **Panel layout default:** Generate **one beat per independent landscape frame** (`16:9`, `3:2`, or `4:3`). Use a borderless horizontal strip of vertical panels or a `2x2` grid only when the user explicitly requests multi-panel output.
- **Immutable blocks:** Keep Sections 1–3 word-for-word identical across every beat in a sequence so image models do not drop or teleport props; edit only Section 4 per beat.
- **Fixed camera default:** Hold one locked camera position and 180-degree axis across a still sequence unless a beat explicitly specifies a motivated cut with re-anchored landmarks.

**Inline Image Prompt Skeleton** (full fill-in template: `templates/image-prompt-sequence.md`):

```text
[1. OPTICS & CAMERA LOCK — IDENTICAL ACROSS BEATS]
Unedited candid naked-eye photograph shot on a [50mm / 70mm / 85mm] rectilinear prime lens at [f/11 / f/16] deep focus, uniform edge-to-edge sharpness with zero artificial bokeh, tilt-shift, or film-stock presets. Camera fixed at [height/location] looking [direction] along one 180-degree axis. Lighting: [in-scene light sources, frame edge, color temp, cast-shadow direction].

[2. PERSISTENT ENVIRONMENT & PROP MANIFEST — IDENTICAL ACROSS BEATS]
Screen-Left: [fixed landmark, dimensions, orientation]. Center: [surface texture + all visible 1:1 props with exact dimensions and spacing]. Screen-Right: [fixed landmark/subject anchor]. Background: [in-focus room architecture].

[3. CO-PLANAR SCALE & SUBJECT ANCHORS — IDENTICAL ACROSS BEATS]
Shared Z-depth focal plane [distance] beside [1:1 Anchor Object of X inches].
- Subject A ([X.X in], [ratio]x [Anchor]): [age, build, hair, exact wardrobe, footwear/barefoot].
- 1:1 Subject ([x'xx"]): [age, build, hair, exact wardrobe, anchor position].

[4. BEAT X ACTION, CONTACT & SIGHTLINES — UPDATE PER BEAT]
- Subject A: [exact distance from anchor on shared Z-depth plane; camera-to-subject angle; torso/head/gaze locked onto named target + screen zone; explicit left/right limbs mid-action; weight-bearing contact pressure & shadows; natural expression].
```

### Mode C: Video / Google Flow Prompt Mode (When Requested)

- **Still Master First:** Lock likeness, scale math, and room layout in a still frame (e.g., Nano Banana), then animate via Frames-to-Video (e.g., Veo).
- **Change-Only Prompting:** Once a Start Frame locks identity, wardrobe, and room geometry, describe **only what changes**—motion path, speed, force, gaze shifts, camera movement, and sound.
- **Front-Loaded Slot Order:** `[Cinematography] → [Subject] → [Action] → [Context] → [Lighting & Audio]`.
- **Clip Pacing & Audio:** Limit each 4–8 second clip to one primary kinetic arc, or split with explicit timestamps (`0:00–0:03`, `0:03–0:06`). Anchor contact timing with concrete audio (`SFX:`, `Ambient:`, and quoted short speech).
- **Reference Boundaries (`@Ingredients`):** Keep active references lean (2–3 per shot) and state explicitly what each contributes and what to ignore (appearance reference = face/build/wardrobe only, ignore pose/lighting/background; continuation reference = room/lighting/state from prior beat, advance to new action).

Full fill-in template: `templates/video-flow-prompt.md`.

## 4. Core Craft Locks

Each rule below is stated once as a testable requirement.

1. **Character Dossiers & Identity Singularity:** Lock exact headcount before Beat 1. Every subject has a distinct name, age, pairwise distinct build/silhouette, canonical **7.5-heads-tall (`1:7.5`)** adult proportions, numbered measurements, natural skin/hair detail, and specific garment cut/fabric/fit. Wardrobe scales uniformly with the wearer and stays permanently at that scale in one fixed drop spot if removed.
2. **Scale Integrity & 1:1 World Anchoring:** All architecture, furniture, inanimate objects, and unaltered humans stay strictly `1:1`. Format unaltered heights in feet and inches (`x'xx"`) and altered-scale adult heights in inches only (`X.X in`, e.g., `8.0 in`). State full-size baseline weight before derived scaled weight. All altered-scale subjects in a scene share one scale factor unless scripted otherwise—preserving individual baseline height ratios rather than equalizing heights. Pin feet, hips, and crown to a co-planar `1:1` landmark at the same Z-depth.
3. **Subject-Relative Left/Right & Off-Screen Limbs:** Never write bare "hand," "arm," "leg," or "foot." Always name owner + side ("her left palm," "his right heel"). Trace every visible limb to its owning shoulder or hip with five distinct digits. For cropped bodies, state off-screen torso lean and weight support.
4. **Mid-Action Causal Kinetics:** Capture every beat partway through motion—never a settled end-pose or collapsed verb ("turns," "grabs"). Follow `Trigger → Weight Shift → Sequential Joint Initiation → Contact & Compression → Secondary Inertia Lag → Consequence` with fractional elapsed time (`+0.Xs`). Track stance phase (`heel strike`, `flat load`, `midfoot roll`, `toe-off`), surface friction, mass-ratio reciprocity, and contact residue.
5. **Grounded Adult Handling:** When a small-scale adult is held, use a grounded lateral wraparound torso grip or upright waist/torso fist grip with weighted asymmetric gravity sag and visible soft-tissue/fabric compression. Never use baby/infant cradling, overhead claw/pinch holds, back-of-hand perches, or stiff mannequin suspension.
6. **Optical Camera Grammar & Lighting:** Block using plain screen-space (`frame-left / center / right`, `foreground / midground / background`, explicit front-to-back overlap—never raw x/y/z coordinates). Default lens is `50mm–85mm` rectilinear prime at `f/11–f/16` deep focus; `24–35mm` close wide is opt-in only for oblique depth; never use `<24mm`, fisheye, macro, bokeh, or tilt-shift. Place camera at the smallest active subject's eye/body height with 80–90% vertical fill where appropriate. Keep room geometry, horizon line, light source edge, color temperature, and cast-shadow direction consistent. Unedited naked-eye optics are the default; film-stock presets (e.g., Kodak Portra 800) are opt-in only.
7. **Unobserved 3D Sightlines & Unilateralism:** Every subject has an active physical task and a real 3D in-scene gaze target—never looking at the camera lens or empty air. Left and right sides never mirror. Stagger reactions across characters by `+0.2s–+0.6s`.
8. **State-Delta Carry-Forward Ledger:** Maintain a silent beat-to-beat ledger carrying identity, scale, wardrobe, elapsed time (`+0.Xs`), load-bearing foot, gait phase, unfinished momentum, grip compression, hair/fabric lag, gaze targets, and lighting verbatim from Beat N to Beat N+1. Never reset to a neutral stance between beats.
9. **Anti-Slop Concrete Prose:** Write literal, observable physical causes and specific sensory details. Cut filler adjectives, purple prose, stock buzzwords ("cinematic," "photorealistic," "miniature," "tiny"), and generic defaults.

## 5. When to Load Reference Files & Templates

Load only the files needed for the current request:

| File | Load when... |
|---|---|
| `references/dossiers-and-scale.md` | Building character dossiers, calculating `1:7.5` proportions, or anchoring `6.0 in`–`12.0 in` subjects against `1:1` landmarks and mass tables. |
| `references/mid-action-and-biomechanics.md` | Writing complex locomotion, joint-chain turns/lifts, surface friction, force coupling, velocity parity, or small-scale adult handling holds. |
| `references/camera-continuity-and-state-delta.md` | Planning multi-beat camera progressions, 180-degree axis cuts, 3D sightline vectors, or multi-scene continuity ledgers. |
| `references/image-and-video-prompts.md` | Compiling still-image sequences, multi-panel strips/grids, or Google Flow / Nano Banana / Veo prompts with `@Ingredients` and timestamps. |
| `references/term-banks.md` | Selecting concrete physical-craft vocabulary (HAVE terms) or auditing drafts against visual/prose failure modes (AVOID terms). |
| `templates/screenplay-beat.md` | Starting a new Mode A screenplay sequence. |
| `templates/image-prompt-sequence.md` | Starting a new Mode B still-image prompt sequence. |
| `templates/video-flow-prompt.md` | Starting a new Mode C video / Google Flow clip prompt. |

## 6. Final Pre-Flight Checklist (Execute Silently)

Run all 8 binary checks before emitting output. Rewrite silently if any check fails:

1. **Mode purity:** Output matches one mode cleanly with zero preamble, meta-narration, or closing offers.
2. **Headcount & limb ownership:** Exact headcount; every arm, hand, leg, and foot names owner + left/right side with clean occlusion.
3. **Scale & proportion math:** `1:1` world locked; `x'xx"` vs. `X.X in` notation exact; baseline weight before scaled weight; `1:7.5` adult ratios verified against a co-planar `1:1` landmark.
4. **Gravity, solidity & handling:** Every body part has solid support/compression or downward gravity sag; zero floating, phasing, or banned holds.
5. **Causal mid-action kinetics:** Beat starts mid-motion in `Trigger → Weight Shift → Joint Order → Contact → Lag → State Delta` order with `+0.Xs` elapsed time.
6. **State-delta continuity:** Load-bearing foot, momentum, grip, wardrobe, and gaze carry forward verbatim from Beat N with zero neutral-stance resets.
7. **Unobserved sightlines & unilateralism:** Every subject has an active role, non-mirrored posture, staggered reaction offset, and concrete 3D in-scene gaze target.
8. **Optics & affirmative hygiene:** Fixed room/lighting/deep-focus optics respected; rendered image/video prompts contain affirmative observable details only (no `AVOID:` walls or banned optical buzzwords).
