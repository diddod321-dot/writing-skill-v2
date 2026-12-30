# Example: Video / Google Flow Prompt Mode (Mode C)

**Request this answers:** "Make a Flow video prompt where Lena (8.0 in, on the counter) pulls the mug toward herself while Marcus sets the kettle down."

Workflow: build the Start Frame as a still first (Step 1), check it, then animate it with Frames to Video (Step 2). Every clip repeats one compact Locked Continuity line word for word; the rest describes the motion.

---

## Step 1: Start Frame (still image)

```text
Eye-level three-quarter view at 7.5 in above a butcher-block kitchen counter, shot on a 70mm rectilinear prime lens at f/11 deep focus, crisp uniform sharpness across the counter and backsplash. Lena Ortiz, 8.0 in tall (1:8.25 of her 5'6" baseline), adult 1:7.5 proportions, dark brown hair in a low bun, heather-gray cotton crew-neck T-shirt, black cotton leggings, barefoot, stands 5.4 in screen-right of an upright 12 oz aluminum can (4.83 in tall) on the same counter surface, facing screen-right. Her right fingertips touch the handle of an 11 oz ceramic mug (3.75 in tall) and her left hand is open beside it. On screen-right, Marcus Hale, 6'0", navy henley, holds a white electric kettle tilted over a teapot. Soft daylight from the window on frame-left, shadows falling toward frame-right, lit solely by that window.
```

## Step 2: Flow Frames (6-second clip)

```text
=== FLOW CONTINUITY SETUP — Clip 1, 6 seconds, aspect ratio 16:9 ===
- Character references: save the character images used for Lena Ortiz and Marcus Hale, and reuse those same images in every following clip (Flow Ingredients, or as references with Extend).
- Start: use the Step 1 image in Flow Video → Frames → + Add start frame.
- One change: Lena pulls the mug toward herself. Keep 16:9 and the static 70mm camera.
- Text-only fallback: paste the unchanged Locked Continuity line and the starting pose from Step 1 with the action.
=== END FLOW CONTINUITY SETUP ===
```

```text
[REFERENCES]
- Start Frame: keep the room, window light, counter props, both subjects' appearance, wardrobe, and scale exactly as shown; animate forward from this pose.

[CINEMATOGRAPHY]
Eye-level three-quarter view at Lena's eye height, 70mm rectilinear lens, locked static camera.

[LOCKED CONTINUITY]
Lena Ortiz, 8.0 in, dark brown hair in a low bun, heather-gray cotton crew-neck T-shirt, black cotton leggings, barefoot; Marcus Hale, 6'0", short black hair, trimmed beard, navy henley; butcher-block kitchen counter, tiled backsplash, upright 12 oz can; soft daylight from frame-left window.

[SUBJECT & CONTINUITY]
Lena at the mug; Marcus at the kettle on screen-right.

[ACTION]
- 0:00–0:03: Lena's right fingers curl around the mug handle from index to little finger while her left palm presses flat against the mug's side; her weight settles onto her right foot; the mug slides 0.2 in toward her, its base dragging on the wood.
- 0:03–0:06: Lena's shoulders draw back as she takes the mug's weight. About 0.4 seconds later, Marcus sets the kettle down on its base, his right wrist rotating outward, and turns his head screen-left toward Lena's hands.

[CONTEXT & LIGHTING]
Counter, can, and backsplash stay fixed; daylight from the frame-left window, shadows toward frame-right.

[AUDIO]
- SFX: ceramic base scraping lightly on wood; kettle base clicking onto the counter.
- Ambient: quiet kitchen room tone, faint steam hiss fading.
- Dialogue: Lena says, "Still warm."
```

## If there is no Start Frame (text-to-video)

Describe the full scene once, front-loaded: `[Cinematography] → [Subject] → [Action] → [Context] → [Lighting & Audio]`. Keep one primary action for the clip.
