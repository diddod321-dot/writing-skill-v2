# Image & Video Prompting Reference (Google Flow / Nano Banana / Veo)

Every output must use lifelike, raw, unedited naked-eye reality as defined at the top of [SKILL.md](../SKILL.md). Convert illustrated, anime, and 2D-art references into fully realistic real-human photographic subjects as defined in [dossiers and scale](dossiers-and-scale.md#9-identity--element-lock-and-physique-lock). Never include labels, text overlays, UI, watermarks, moiré, digital fringing, or 2D/anime shading. Describe this look affirmatively in image and video prompts.

For Mode B still-image prompts, requested horizontal multi-panel strips, or Mode C video / Google Flow prompts: load this file.

## 1. Still-Image Architecture (Mode B)

- **Default Layout — One Beat Per Landscape Frame:** Generate each action beat as an independent landscape frame (`16:9`, `3:2`, or `4:3`). Assemble multi-beat strips externally after each frame passes continuity checks.
- **Multi-Panel Layout (Only When Panels in One Image Are Requested):** Use a single borderless horizontal row of side-by-side panels, left to right, with the exact requested count. Keep framing wide enough to preserve horizontal staging room.
- **Banned layouts:** Never use grids (`2x2`, `3x3`, `2x3`, or any other grid) or stacked, vertically stacked, or top-to-bottom panels. For a requested grid or stacked layout, use the single horizontal row with the requested panel count. Describe the layout affirmatively inside image prompts.
- **Immutable Locked Blocks:** Repeat `[1. OPTICS & CAMERA LOCK]`, `[2. PERSISTENT ENVIRONMENT & PROP MANIFEST]`, and `[3. CO-PLANAR SCALE & SUBJECT ANCHORS]` word-for-word across every beat; edit only `[4. BEAT ACTION & SIGHTLINES]`. Never omit an untouched background prop from Beat 2—omitted props vanish or teleport.
- **Photographic Provenance Over Buzzwords:** Name a plausible real-world camera position, lens (`50–85mm`), aperture (`f/11–f/16`), and motivated physical light source instead of empty quality superlatives ("hyperrealistic," "masterpiece," "8k," "cinematic").
- **Affirmative Language Only:** Never paste `AVOID:` walls or long "no X, never Y" lists into the rendered prompt—negations still activate banned tokens in attention. Describe only what is visibly present.

## 2. Natural-Language Token Parsing

Modern image/video engines (Nano Banana, Veo, Flow) parse full grammatical present-tense sentences rather than comma-separated tag soup:

- **Front-Loaded Token Hierarchy:** Early tokens carry the strongest structural priority. Follow `[Cinematography] → [Subject] → [Action] → [Context] → [Lighting & Audio]`.
- **Subject–Action–Object Binding:** Complete clauses bind attributes to the exact owner and limb ("her left palm presses flat against the ceramic mug rim while her right hand steadies on the countertop").
- **Observable Pixels Only:** Translate internal states into visible cues (shoulder tension, narrowed gaze, parted lips) rather than unfilmable backstory ("she remembers yesterday's argument").
- **Quoted Text & Speech:** Put exact short strings for visible signage or spoken dialogue in quotation marks so the model does not invent garbled text.
- **Targeted Short Exclusions:** If an edit requires removing one specific artifact in an image editor, use a single brief targeted removal ("remove the stray cup on frame-right") paired with affirmative replacement of the hidden surface and cast shadow.

## 3. Google Flow / Nano Banana / Veo Workflow (Mode C)

1. **Build Still Masters First, Animate via Frames:** Solve facial likeness, exact scale math, and room geometry in still mode (Nano Banana) first, then pass the verified still as the Start Frame in Flow **Video → Frames → + Add start frame** (previously called Frames to Video). For later clips, use the saved final frame of the previous clip.
2. **Repeat a Compact Lock in Frames-to-Video:** Copy the same compact **Locked Continuity** line (characters, scale, current clothing and hair, room, lighting) word for word into every clip. Do not add new wording for faces or outfits between clips. The remaining video text covers motion path, force/speed, gaze shifts, camera movement, and sound.
3. **Assign Explicit Roles & "Do-Not-Copy" Boundaries to `@Ingredients`:**
   - Keep active references lean (2–3 per shot: e.g., subject + key prop/room) with consistent labels (`Reference 1`, `Reference 2`).
   - *Appearance reference:* Apply the Identity & Element Lock and Physique Lock in [dossiers and scale](dossiers-and-scale.md#9-identity--element-lock-and-physique-lock); take clothing from the user's prompt; ignore the reference's pose, framing, lighting, and background.
   - *Story-continuation reference (prior beat):* Carry forward exact room, lighting, contact points, garment creases, momentum, and elapsed time; advance to a new action/pose.
4. **Prevent Multi-Beat Quality Loss:**
   - Draft and iterate at 1K–2K; branch beat variations in 1–2 hops directly from the sharpest approved master rather than re-feeding generated outputs over long chains. Upscale to 4K only on final selects.
   - Check facial likeness between clips joined in **Scenebuilder**; if it drifts, rebuild a start frame from the original character references while preserving the ending pose.
   - Match camera elevation, lens feel, and lighting closely between Start and End keyframes in Frames-to-Video to avoid rubbery interpolation.
5. **High Thinking & Shadow Masking (Stills):** Use higher reasoning/thinking modes for complex multi-object occlusion or strict scale math. When editing/removing an object on a still, mask both the object and its cast shadow/reflection.
6. **Lock Light Exclusivity:** Pair the named in-scene key light with explicit exclusivity ("lit solely by the warm tungsten desk lamp on frame-left, with natural shadow falloff and no overhead fill") to prevent automatic flattering studio fill.
7. **Clip Action Budget, Timestamps & Audio:**
   - Limit each 4–8 second video clip to one primary kinetic arc, or segment explicitly with timestamps (`0:00–0:03 ...`, `0:03–0:06 ...`).
   - Include concrete audio (`SFX:`, `Ambient:`, quoted dialogue) because joint audio-video parsing anchors physical impact timing (footsteps, fabric rustle, object taps).

## 4. Literal Prompt Execution (Flow and image tools)

- Execute every written clause: exact subject count, left/right limbs, contact points, attire, facing, and placement.
- The written prompt overrides a reference image's pose, framing, lighting, and background. An appearance reference supplies the identity, elements, animals, and physique defined by the reference locks; clothing follows the user's prompt.
- Do not drop, merge, or reinterpret written clauses. Do not add unprompted props, extras, effects, or clutter.
- Keep the exact panel-to-panel action change that was scripted.
- Panel count, when the user asks for panels in one image, matches the requested number exactly, in one borderless left-to-right row. See `camera-continuity-and-state-delta.md`, Section 6.

## 5. Continuing Across Scenes and Clips

Add a **Flow Continuity Setup** before each video clip and each image sequence, and a **Scene Handoff** after each video clip and image sequence. Follow [scene continuation](scene-continuation.md) and [the handoff template](../templates/scene-handoff.md).
