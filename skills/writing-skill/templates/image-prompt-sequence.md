# Template: Still-Image Prompt Sequence (Mode B)

For every real public figure, use researched details only for fixed physical identity. Never use their known outfits, costumes, uniforms, hairstyles, makeup, accessories, props, poses, settings, catchphrases, or persona; use each only when the user's prompt specifies it or the user's reference image shows it among the reference-lock elements. Take clothing, styling, setting, and actions only from the user's prompt; fill unspecified scene details with neutral defaults.

Filled example: `../examples/image-prompt-example.md`.

Every output must use lifelike, raw, unedited naked-eye reality as defined at the top of SKILL.md.

**Layout:** Use one independent landscape frame per beat, or, when panels in one image are requested, a single borderless horizontal row of side-by-side panels, left to right, with the exact count. Never use grids (2x2, 3x3, 2x3, or any other grid) or stacked, vertically stacked, or top-to-bottom panels.

Keep Sections 1–3 word-for-word identical across every beat in the sequence. Edit only Section 4 per beat. Output affirmative observable details only—never include negative ban walls.

**Identity & Element Lock and Physique Lock (mandatory with a reference image):** Write affirmative descriptions replicating the exact facial structure, eyes, nose, lips, jaw, hair color and cut; tattoos, scars, jewelry, headwear, eye patches, weapons, bags; animal ears, with the animal ear base replacing human ears at the same position; and any animals present. Close-ups keep the reference expression; full-body views use a flat neutral expression (真顔: closed lips, relaxed face). Match shoulder width, overall frame, body fat, muscle mass and definition exactly, including visible pectoral mass and muscle striations; never slim, idealize, or beautify. Chest/bust matches the reference or locked dossier measurement; portrait-only reference: use the dossier or user's prompt, and with neither, a plain average adult build for the stated age, sex, and height. Clothing follows the user's prompt. For public figures, use the user-provided reference only for these listed visible elements and never add their known defaults; see [Section 9](../references/dossiers-and-scale.md#9-identity--element-lock-and-physique-lock).

```text
[1. OPTICS & CAMERA LOCK — IDENTICAL ACROSS ALL BEATS]
Unedited candid naked-eye photograph of real materials, real human anatomy, and natural in-scene light, shot on a [50mm / 70mm / 85mm] rectilinear prime lens at [f/11 / f/16] deep focus, with crisp, uniform edge-to-edge sharpness across foreground surface grain, subjects, 1:1 objects, and background architecture.
Fixed camera position: Positioned at [exact height/location] looking [exact viewing direction], maintaining the exact same 180-degree camera axis across every beat.
Lighting: [Exact in-scene light sources, frame edge, color temperature, bounced spill, and uniform contact-shadow direction across all surfaces].

[2. PERSISTENT ENVIRONMENT & PROP MANIFEST — IDENTICAL ACROSS ALL BEATS]
[With a reference image: every animal present, described exactly.]
Fixed spatial map from left to right:
- Screen-Left: [Fixed landmark / target object, exact 1:1 dimensions, orientation, and angle].
- Center: [Surface material/texture + complete list of all visible 1:1 props with exact dimensions, fixed distances from one another, and orientations].
- Screen-Right: [Fixed 1:1 subject or landmark, seated/standing position, facing direction].
- Background: [In-focus room architecture and furnishings rendered sharply at f/11–f/16].

[3. CO-PLANAR SCALE & SUBJECT ANCHORS — IDENTICAL ACROSS ALL BEATS]
Shared Z-depth focal plane: All altered-scale subjects stand/move along the exact same Z-depth line [exact distance from camera] directly alongside [Shared 1:1 Anchor Object of X.X inches].
- Subject A ([X.X in] — exactly [ratio]x the [dimension] of [Shared 1:1 Anchor Object]; baseline [x'xx", weight]): [Fixed age, distinct adult 1:7.5 build, hair, exact reference-locked identity/elements/physique if a reference is provided, exact wardrobe cut/fabric/fit, footwear/barefoot].
- Subject B ([X.X in] — same scale factor as Subject A on the exact same Z-depth plane; baseline [x'xx", weight]): [Fixed age, distinct adult 1:7.5 build, hair, exact reference-locked identity/elements/physique if a reference is provided, exact wardrobe, footwear/barefoot].
- 1:1 Subject ([x'xx", weight]): [Fixed age, build, hair, exact reference-locked identity/elements/physique if a reference is provided, exact wardrobe, anchor position].

[4. BEAT X ACTION, CONTACT & SIGHTLINE VECTORS — UPDATE PER BEAT ONLY]
- Subject A: Positioned [exact inches/direction] from [Anchor Object] on the shared Z-depth plane. Viewed in [strict side profile / three-quarter rear / front three-quarter] facing [screen-left / screen-right]. Torso, shoulders, head, and eyes locked directly onto [Named Target] located on [screen-left / center / screen-right]. Weight distributed onto [left/right foot, stance phase], [explicit left/right arms and hands] mid-action with visible contact shadows and surface/fabric compression. Facial expression: [concrete physical micro-expression; with a reference image: reference expression for close-ups, flat neutral closed lips and relaxed face for full-body views].
- Subject B: Positioned [exact inches] beside Subject A on the same focal plane. Viewed in [angle] facing [screen-space direction], gaze locked on [named target], executing [grounded mid-action pose] with [weight-bearing contact points].
- 1:1 Subject: Anchored at [fixed position], torso and gaze oriented [screen-space direction], [explicit left/right hands/body] performing [continuous action], showing [natural real-time expression; with a reference image: reference expression for close-ups, flat neutral closed lips and relaxed face for full-body views].
```

After the last frame or the single strip prompt, add a filled [Scene Handoff](scene-handoff.md) for the final image state. Before the sequence, add a short separate **Flow Continuity Setup** following [scene continuation](../references/scene-continuation.md).
