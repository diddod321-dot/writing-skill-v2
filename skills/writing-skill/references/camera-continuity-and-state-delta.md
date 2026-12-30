# Camera, Continuity & State-Delta Reference

Load this file when planning multi-beat camera progressions, 180-degree axis cuts, 3D sightline vectors, or multi-scene continuity ledgers.

## 1. Plain Screen-Space Blocking

Eliminate vague staging words ("nearby," "looks over," "new angle") and raw mathematical coordinates (`x/y/z`). Anchor every subject and landmark with:

- **Horizontal zone:** `frame-left`, `frame-center`, `frame-right`.
- **Depth plane:** `foreground`, `midground`, `background` on one continuous floor/surface plane with a single horizon line and single vanishing point.
- **Explicit Front-to-Back Overlap:** State which body part or object sits in front of and cleanly occludes another.

## 2. Camera Grammar & Optics

- **Camera as Invisible Observer:** The camera observes an event already happening; subjects never acknowledge, pose for, or glance at the lens.
- **Subject-Height Proximity:** Position the lens at the smallest active subject's eye or body height (never a pulled-back high overview that turns subjects into tiny dots), filling ~80–90% of vertical frame height when framing full body while `1:1` architecture crops naturally at frame edges.
- **Rectilinear Lens Defaults:**
  - **Default:** `50mm–85mm` standard/short-telephoto rectilinear prime (compression-neutral; preserves true relative scale across focal planes).
  - **Opt-in close wide:** `24mm–35mm` rectilinear only when explicitly needed for tight oblique depth with zero foreground warping.
  - **Tight detail:** `85mm–135mm` rectilinear for close physical inserts.
  - **Banned:** `<24mm` ultra-wide, fisheye, macro lenses, tilt-shift, Dutch tilts, and artificial shallow-DOF bokeh.
- **Deep-Focus Optical Spec:** Lock `f/11–f/16` deep focus with crisp edge-to-edge sharpness across foreground surface grain, subjects, `1:1` landmarks, and background room architecture.
- **Axis & Motivated Cuts:**
  - **Image Prompt Mode:** Hold one fixed camera position and 180-degree axis across sequential beats unless a beat explicitly declares a motivated cut and re-anchors screen-left/screen-right landmarks.
  - **Screenplay Mode:** Change angles only when a cut reveals new spatial, contact, or performance information (e.g., `eye-level three-quarter`, `tight side profile`, `rear three-quarter`, `over-the-shoulder`, `low subject-height oblique`, `lateral tracking`, `close physical insert`). Never cross the 180-degree line without re-anchoring every landmark.

## 3. Four-Vector 3D Sightline Lock

Image and video models default to turning faces toward the camera or frame center. Lock all four geometric vectors in screen-space terms for every subject:

1. **Camera-to-Subject Angle:** `strict side profile facing screen-left`, `three-quarter rear view facing screen-left`, `front three-quarter view facing screen-right`.
2. **Torso & Shoulder Orientation:** Exact direction chest, hips, and shoulders face relative to frame edges.
3. **Head, Chin & Eye-Gaze Vector:** Head rotation + chin angle + eyes locked directly onto a **named in-scene target** and its screen-space zone (never empty air, never the lens).
4. **Gesture & Limb Vector:** Directional path of raised arms, leaning weight, and pointing fingers in screen space.

Use positive geometry (e.g., "three-quarter rear view facing screen-left") rather than negative phrases ("not looking at the camera").

## 4. Immutable Room & Motivated Lighting

- Lock walls, doors, windows, fixtures, stationary objects, and light sources once per scene.
- Name the physical in-scene light source, its frame edge, quality (hard/soft), color temperature, bounced surface spill, and uniform cast-shadow direction.
- Ground every subject with crisp contact shadows directly under load-bearing feet, hands, and compressed surfaces so subjects integrate into one optical plane rather than looking pasted on.
- Default to unedited naked-eye optics; apply film-stock emulation (e.g., Kodak Portra 800) only if explicitly requested.

## 5. Beat-to-Beat State-Delta Carry-Forward Ledger

Update this ledger silently after every beat before drafting Beat `N+1`. Separate permanent project canon (locked dossiers, room geometry) from beat-by-beat state deltas so canon facts never drift.

| Locked Dimension | Carried Forward Verbatim From Beat `N` to Beat `N+1` |
|---|---|
| **Identity & Count** | Exact subject roster, headcount, and owning shoulder/hip trace for every visible limb and digit. |
| **Scale & Proportions** | Locked heights (`x'xx"` vs. `X.X in`), baseline/derived weights, `1:7.5` proportions, and co-planar `1:1` anchor. |
| **Wardrobe State** | Exact garment cut, displacement, strap tension, joint bunching, and locked spot/scale of any removed items. |
| **Kinetics & Momentum** | Exact elapsed delta (`+0.Xs`), load-bearing foot/surface, active gait phase, unfinished momentum vector, grip compression, contact residue, hair/fabric lag, and breath/exertion state. |
| **Sightlines & Offsets** | Each subject's locked 3D gaze target, occlusion/blind-spot logic, and fractional reaction offset. |
| **Room & Lighting** | Fixed room geometry, stationary object positions, light source edge, color temperature, and cast-shadow angles. |

Never reset a character to a neutral stance, swap load-bearing feet without a step, or erase unfinished momentum between beats.
