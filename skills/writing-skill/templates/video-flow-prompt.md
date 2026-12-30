# Template: Video / Google Flow Prompt (Mode C)

For every real public figure, use researched details only for fixed physical identity. Never use their known outfits, costumes, uniforms, hairstyles, makeup, accessories, props, poses, settings, catchphrases, or persona; use each only when the user's prompt specifies it or the user's reference image shows it among the reference-lock elements. Take clothing, styling, setting, and actions only from the user's prompt; fill unspecified scene details with neutral defaults.

Filled example: `../examples/video-flow-example.md`.

Use the Mode A screenplay dossier as the source for every character. Every output must use lifelike, raw, unedited naked-eye reality as defined at the top of SKILL.md.

Convert every illustrated, anime, or 2D-art reference into a fully realistic, high-detail real-human photographic subject with adult proportions, preserving face structure, eyes, hair color and cut, and distinctive features. Take identity only from the reference or dossier; never add random facial traits, hair-color variations, or eyebrow modifiers. Show micro-pores, natural skin texture, natural skin-oil highlights, and realistic weight and gravity on soft tissue. Never include labels, text overlays, UI, watermarks, moiré, digital fringing, or 2D/anime shading; describe the clean photographic image affirmatively in prompts.

Output the setup block separately from the generation prompt. Only the generation prompt is pasted into the tool. For a continuation, the next clip starts from the previous [Scene Handoff](scene-handoff.md).

**Identity & Element Lock and Physique Lock (mandatory with a reference image):** Write affirmative descriptions replicating the exact facial structure, eyes, nose, lips, jaw, hair color and cut; tattoos, body paint, scars, birthmarks, jewelry/accessories, headwear (hats, crowns, tiaras), eye patches, bags, backpacks, cloaks/capes, held or equipped weapons, animal ears, and accompanying animals. Repeat every element in every applicable view, on the same side and in the same position as the reference. With animal ears, show no human ears; in every view, the ear base starts exactly where human ears would be and continues seamlessly up into the animal ears as one continuous structure. Close-up shots reproduce the reference expression exactly; full-body shots use a flat neutral resting face (真顔: closed lips, relaxed face). Match shoulder width, overall frame, body fat, muscle mass and definition exactly, including visible pectoral mass and muscle striations; never slim, idealize, or beautify. Chest/bust matches the reference or locked dossier measurement; portrait-only reference: use the dossier or user's prompt, and with neither, a plain average adult build for the stated age, sex, and height. Clothing follows the user's prompt, with the user's explicit instructions taking priority. Replicate socks, tights, or shoes only when present in the reference or user's prompt; otherwise the character is barefoot; carry forward locked footwear in continuations. For public figures, use the user-provided reference only for these listed visible elements and never add their known defaults; see [Section 9](../references/dossiers-and-scale.md#9-identity--element-lock-and-physique-lock).

```text
=== FLOW CONTINUITY SETUP — Clip [N], [4–8] seconds, aspect ratio [ratio] ===
- Character references: reuse [same saved character reference names] as in every clip.
- Start: [first clip: create Start Frame / continuation: save previous clip's final frame with Save frame and use Flow Video → Frames → + Add start frame; or use Extend].
- One change: [single main change in this clip]. Keep [aspect ratio], camera position, lens, and direction.
- Text-only fallback: paste the unchanged Locked Continuity line and exact starting pose with the action.
=== END FLOW CONTINUITY SETUP ===
```

```text
[REFERENCES / @INGREDIENTS BINDING]
- Reference 1 (Start Frame / Continuation): Carry forward exact room, lighting, contact points, garment creases, and locked scale; advance directly into the motion below.
- Reference 2 (Appearance only; include when the prompt uses a second reference): Use the exact face, eyes, nose, lips, jaw, hair color and cut, identity elements on the same sides, animal features, animals, and physique, as a fully realistic real human with adult proportions. Keep [user-specified clothing]. Use the new pose, framing, lighting, and background described below.

[CINEMATOGRAPHY]
[Clean, unmarked unedited naked-eye reality with real materials, natural skin with micro-pores and natural oil highlights, realistic body weight and gravity, smooth natural colors, and natural in-scene light; camera elevation & shot type, e.g., eye-level medium close-up at smallest subject height], [50mm / 70mm rectilinear lens, f/11 deep focus], [static locked camera OR slow motivated lateral tracking move].

[LOCKED CONTINUITY — COPY WORD FOR WORD EVERY CLIP]
[Characters with scale, exact reference-locked identity/elements/animals/physique if a reference is provided, and current clothing/hair, footwear or barefoot | room and fixed props | lighting.]

[SUBJECT & CONTINUITY]
[Named subject(s) in current starting position from Start Frame; with a reference image: close-ups keep the reference expression, full-body views show a flat neutral expression with closed lips and a relaxed face].

[ACTION — ONE PRIMARY KINETIC ARC OR TIMESTAMPS]
- 0:00–0:03: [Trigger → weight shift onto owner's left/right foot → sequential joint motion → physical contact & compression].
- 0:03–0:06: [Secondary inertia lag in hair/fabric → gaze shift to named 3D target → staggered reaction from second subject (+0.3s) → resulting resting/continuing momentum].

[CONTEXT & LIGHTING]
[Brief lock on unchanged room surfaces and named in-scene key light edge + cast shadows—no phantom overhead fill].

[AUDIO]
- SFX: [Grounded contact sounds timed to physical impacts, footsteps, fabric rustle, surface friction].
- Ambient: [Subtle room tone matching the locked interior].
- Dialogue: [Character Name] says: "[Exact short quoted line.]"
```

After each clip, add a filled [Scene Handoff](scene-handoff.md).
