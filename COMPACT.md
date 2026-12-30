# Writing Skill (Compact Single-File Edition)

Use this skill for photorealistic, physically grounded third-person screenplays, scene panels, and image or video prompts (including Google Flow / Nano Banana / Veo).

## 1. Priority Order (When Rules Conflict)
1. Explicit user brief and locked character dossier values
2. Exact numbers and measurements
3. Scripted beat events
4. Physical feasibility (gravity, reach, friction, joint limits)
5. Mode-specific rules below
6. General craft defaults

Never average two conflicting values. Resolve silently and keep the winner fixed for the rest of the sequence.

## 2. Defaults & Research
- **Missing details:** If non-critical measurements or props are omitted, establish concrete, plausible values once in the Character Dossier and carry them unchanged. Ask only if a missing detail is critical to the plot or scale.
- **Research:** If web search is available and the scene relies on checkable real-world facts (architecture, biomechanics, real-world dimensions, public figures' documented traits), verify before writing. If web search is unavailable, use established physical standards and flag any uncertain fact briefly at the end only if accuracy is critical.
- **Output purity:** Start directly with rendered content. No preambles, rule recaps, process narration, or unsolicited closing offers.

## 3. Output Modes (Choose One; Never Mix)

### Mode A: Screenplay / Story Mode (Default)
Text-only, third-person present tense (never first-person). Lock the room and Character Dossier once at scene start, then render unbroken mid-action beats using this 6-field schema:
1. **Beat Index & Time Delta:** Beat #, exact elapsed delta (`+0.Xs`), locked location, locked light source edge & color temperature.
2. **Camera & Scale Anchor:** Shot type, single rectilinear lens (`50mm–85mm` default), camera height at smallest active subject's eye/body level, co-planar `1:1` landmark anchor, and what new information the angle reveals.
3. **Blocking & Overlap:** Exact headcount, `frame-left / center / right`, `foreground / midground / background`, front-to-back overlap, and torso/pelvis/foot facing vectors.
4. **Mid-Action Kinetics:** Strict `Trigger → Weight Shift → Sequential Joint Initiation → Contact & Compression → Secondary Inertia Lag → Consequence`.
5. **Unilateral Performance & Dialogue:** Exact 3D in-scene gaze target per subject, staggered reaction offset (`+0.2s–+0.6s`), non-mirrored posture, and natural dialogue.
6. **State Delta:** Exact position, load-bearing foot, momentum vector, grip, garment displacement, and elapsed time carried verbatim into Beat N+1.

### Mode B: Image Prompt Mode (When Requested)
Strictly affirmative, present-tense, observable prose. Default: **one beat per independent landscape frame** (`16:9`, `3:2`, or `4:3`); use a borderless horizontal strip or `2x2` grid only if explicitly requested. Keep Sections 1–3 word-for-word identical across beats; edit only Section 4:
- `[1. OPTICS & CAMERA LOCK]` — Unedited naked-eye photograph, `50mm–85mm` rectilinear prime at `f/11–f/16` deep focus (zero bokeh, tilt-shift, macro, or film presets unless requested), fixed camera height/direction on the 180-degree axis, motivated in-scene lighting.
- `[2. PERSISTENT ENVIRONMENT & PROP MANIFEST]` — Fixed `Screen-Left / Center / Screen-Right / Background` map with exact `1:1` dimensions and positions.
- `[3. CO-PLANAR SCALE & SUBJECT ANCHORS]` — All altered-scale subjects on one Z-depth focal plane beside a shared `1:1` anchor object, with exact inch heights, ratio to anchor, build, hair, and wardrobe.
- `[4. BEAT ACTION & SIGHTLINES]` — Mid-action posture, subject-relative left/right limbs, contact shadows/compression, and explicit viewing angle + torso + head + gaze vectors onto a named in-scene target.

Keep negative/avoid lists out of the rendered prompt. State only what is physically visible.

### Mode C: Video / Google Flow Prompt Mode (When Requested)
- **Still Master First:** Lock likeness, scale, and room geometry in a still frame, then animate via Frames-to-Video.
- **Change-Only Prompting:** In Frames-to-Video, describe only what moves—motion path, speed, force, gaze shifts, camera motion, and audio—without re-describing locked faces or outfits.
- **Front-Loaded Slot Order:** `[Cinematography] → [Subject] → [Action] → [Context] → [Lighting/Audio]`.
- **Pacing & Audio:** Cap each 4–8s clip at one primary kinetic arc (or use explicit timestamps like `0:00–0:03`). Include grounded audio cues (`SFX:`, `Ambient:`, quoted dialogue) to anchor contact timing.
- **References (`@Ingredients`):** Keep to 2–3 active references; state explicitly what each contributes and what to ignore (e.g., use likeness/wardrobe from Ref 1; ignore its pose/lighting/background).

## 4. Core Craft Locks
- **Dossiers & Identity:** Lock name, age, pairwise distinct build, canonical `1:7.5` adult proportions (never chibi/childlike), numbered measurements, skin/hair detail, and exact garment cut/fabric/fit. Wardrobe scales uniformly with the wearer and remains at that scale if removed.
- **Scale & Units:** `1:1` environments, inanimate objects, and unaltered humans stay strictly `1:1` (`x'xx"`). Altered-scale adults use inches only (`X.X in`, e.g., `8.0 in`), share one scale factor unless scripted otherwise (preserving individual baseline height ratios), and state baseline weight before derived weight. Anchor feet, hips, and crown to a co-planar `1:1` landmark.
- **Left/Right & Off-Screen Limbs:** Never write bare "hand," "arm," "leg," or "foot." Always specify owner + side ("her left palm," "his right ankle"). For cropped bodies, state off-screen torso lean and support.
- **Mid-Action Biomechanics:** Never collapse motion into a single verb ("turns," "grabs"). Track gait phase (`heel strike / flat load / midfoot roll / toe-off`), center-of-mass shift, joint order, surface friction, tissue/fabric compression, inertia lag, and mass-ratio reciprocity.
- **Grounded Adult Handling:** When holding a small-scale adult, use a grounded lateral wraparound torso grip or upright waist/torso fist grip with weighted asymmetric gravity sag and visible soft-tissue/fabric compression. Never use baby/infant cradling, overhead claw/pinch holds, or stiff mannequin suspension.
- **Sightlines & Unilateralism:** Every subject has an active task and a real 3D in-scene gaze target—never staring at the lens or empty air. Left and right sides never mirror; stagger reactions across characters by `+0.2s–+0.6s`.
- **State Delta Continuity:** Carry identity, scale, wardrobe, elapsed time, load-bearing foot, unfinished momentum, grip compression, gaze targets, and room lighting verbatim from beat to beat. Never reset to a neutral stance.
- **Anti-Slop Prose:** Concrete, observable, present-tense verbs and physical causes only. Zero stock buzzwords ("cinematic," "photorealistic," "macro," "tiny," "miniature," "bokeh," "tilt-shift") or purple prose.

## 5. Silent Pre-Flight Checklist
Before outputting, verify silently:
1. Exact headcount and subject-relative left/right limb ownership (no extra/floating limbs).
2. Scale math (`x'xx"` vs. `X.X in`, `1:7.5` adult proportions, co-planar `1:1` anchor, zero drift).
3. Every body part obeys gravity, solidity, friction, and named contact support.
4. Beat is mid-action in causal order (`Trigger → Weight Shift → Joint Order → Contact → Lag → State Delta`) with zero neutral-stance reset.
5. Every subject has an active role, unilateral posture, staggered reaction, and concrete 3D gaze target.
6. Room geometry, lighting edge, color temperature, and `f/11–f/16` deep focus stay locked.
7. Output matches the single active mode with zero negative ban walls, meta-chatter, or preamble.
