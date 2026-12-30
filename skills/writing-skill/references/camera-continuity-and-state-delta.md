# Camera, Continuity & State-Delta Reference

For multi-beat camera progressions, 180-degree axis cuts, 3D sightline vectors, or multi-scene continuity ledgers: load this file.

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
  - **Close wide:** Use `24mm–35mm` rectilinear only when the user requests it, for tight oblique depth with zero foreground warping.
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
- Use lifelike, raw, unedited naked-eye reality in every output: real physics, materials, light, and human anatomy as seen by a person in the room. Never use stylized, illustrated, animated, cartoon, anime, painterly, CGI/3D-render, fantasy-glow, cinematic color grading, filters, LUTs, film-stock emulation, beauty retouching, or surreal/abstract treatment.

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

## 6. Panel Layout

- **Scene panels in one image:** when the user asks for scene panels, a panel strip, or an exact panel count in one image, use that exact count `[N]` as one borderless horizontal row of side-by-side vertical panels, left to right, with uniform full height, clean vertical seams, and no borders or gutters. Do not add extra panels, stack rows, split the screen, use a grid, or leave comic frames.
- **Separate image prompts:** when the user asks for image prompts or separate frames and does not ask for panels in one image, use one independent landscape frame per beat.
- **Banned layouts:** Never use grids (`2x2`, `3x3`, `2x3`, or any other grid) or stacked, vertically stacked, or top-to-bottom panels. These are the only layouts: one independent landscape frame per beat, or, when panels in one image are requested, the single horizontal row above with the exact panel count. For a requested grid or stacked layout, use that horizontal row with the requested count. Describe the layout affirmatively inside image prompts.
- Keep each panel edge clean, with no sliver of the neighboring panel and no stray divider line.

## 7. Placement, Time & Room Continuity

- Every person stands, sits, or is held on a reachable load-bearing spot. A change of position has a travel path and enough time. People do not pass through walls, furniture, or fixtures.
- The roster stays the same unless someone visibly leaves through a doorway, hallway, or frame edge, or the script brings someone in.
- Keep co-planar ground contact, fixed landmarks, the 180-degree axis, and screen-space blocking. Do not flip the axis.
- Clocks and digital minutes move forward only, matching elapsed scene time.
- Doors, drawers, and cabinets keep their open, ajar, or closed angle until an on-screen hand moves them.
- Set-down objects stay where hands last left them. Melted ice, crumpled paper, and shifted items stay changed.
- Background pedestrians and traffic advance across elapsed seconds or minutes instead of freezing mid-stride.
- Steam from hot drinks rises briefly and fades.
- Two adults passing in a tight doorway or hallway angle their shoulders. A push or bump moves both bodies. Close contact keeps distinct cloth and skin boundaries. A handoff needs both people to close the distance or lean in. Seated people keep elbow and knee clearance. Speakers look at the other person's real eye height, angled toward them rather than toward the lens. Conversation distance matches the relationship.
- With a reference image, close-up shots reproduce the reference expression exactly and full-body shots use a flat neutral resting face (closed lips, relaxed). Other expressions stay restrained: a slight brow knit, lip part, or jaw set, not a cartoon gasp. Gaze goes to the contact or the other person.
- Surfaces hold a few purposeful objects with room around feet and contact points. Never add clutter piles that hide footing.
- Tile grout, brick courses, and floorboards follow perspective. Wood grain runs lengthwise and breaks at joints. Corners, jambs, and mullions stay plumb. Carpet, tile, and wood meet at a threshold.
- Visible signs, labels, and screens use real-language lettering, follow the surface angle, and soften with distance. Text reverses only inside a real mirror.

## 8. Optics, Kelvin, Falloff, Glass & Mirrors

- Rectilinear geometry, level horizon, plumb verticals, and continuous floor-to-wall perspective. Prove size by shared-plane contact, not forced perspective, slanted floors, or foreground/background depth cheats. Keep one focal length across a sequence.
- **Kelvin:** match the source. About 2700K for a warm lamp, 5600K for daylight, 6500K for overcast, about 7500K cool fill in open shade. Keep mixed practicals mixed. Do not bleach tungsten or fluorescent rooms to pure white, and do not shift color temperature between panels when the fixtures stay the same. No orange-and-teal movie grade.
- **Falloff:** nearby lamps and windows lose brightness with distance. A contact shadow is sharp at the contact and softens as the gap grows. Shadow length and angle match the light's height. Sun shadows are crisp; wide windows make soft edges. Corners far from fixtures stay dim.
- **Glass and wet surfaces:** straight-on glass shows a faint reflection, stronger at a grazing angle. Thick glass and water offset lines slightly. Wet porous wood, stone, and cloth darken. Night windows can reflect the lit room. Thick glass edges show a faint green tint and a double-pane ghost. Submerged straws and spoons shift where they enter the liquid.
- **Mirrors:** reflections reverse left and right and match the live pose, gaze, and attire. The reflected room sits twice as far behind the glass. Flat mirrors keep straight lines. One light sends shadows the same way; a second lamp can add a faint second shadow.
- **Motion:** fast limbs, falling items, and splashes can show directional softness while static landmarks stay sharp. Keep walls plumb. Do not use Dutch tilts in ordinary scenes. Exposure stays steady when the light does not change. Focus shifts only when subject-to-lens distance changes.
- **Outdoors:** sun angle and shadow direction stay steady across short consecutive beats. Wind moves grass, leaves, hair, hems, and rain one way. Overcast light softens shadows. Rain darkens pavement and leaves dry patches under eaves and cars. Snow takes footprints. Distance haze softens only far horizons.
- **Interior fixtures:** open lamp shades throw cones of light on walls and ceilings. Two lamps make overlapping shadows. Screens tint only nearby faces in dim rooms. Blind and mullion shadows stay parallel. Unlit undersides stay dim.
- **Vehicles:** the steering wheel stays on the same side. A three-point belt runs from the upper pillar across the collarbone to the hip without cutting through coats. Cabin headroom matches a real car. Outside scenery matches parked or moving. Mirrors reverse the rear view. Hands meet the wheel and shifter.
- **Candid framing:** place subjects off-center when framing a candid shot. Keep verticals plumb. Highlights roll off without bloom. Leave under-eye shadows, skin-tone patchiness, and flyaway hairs. In image sequences, keep one camera and axis during one continuous moment. Across panels separated by real elapsed minutes, change the angle only to show new information; after any change, restate screen-left and screen-right.
- **Tonal stability:** skin value relative to walls and clothes stays steady. Do not swing contrast or saturation between panels. Keep natural muted saturation.
- **Depth of field:** the default stays `f/11–f/16` deep focus. Limit softness on small foreground objects to natural viewing distance; never use a tilt-shift or miniature blur band.

## 9. Extra State-Delta Fields

Carry every applicable field below forward with the existing ledger:

- Clock or elapsed-time reading
- Door, drawer, and cabinet angles
- Object placement where hands last left items
- Irreversible changes: melted ice, crumpled paper, eaten food, lowered drink levels
- Dampness, creases, hair displacement, and wear
- Attire changes only when an on-screen action caused them
- Locked clothing piece count and, for improvised clothing, fastening and displacement
- Locked tailoring measurements, scaled only when the character's scale changes
- Roster: who is present, and any visible exit or entrance
- Identity marks, hair part, and handedness

## 10. Between Scenes and Clips

The per-beat ledger becomes one compact [Scene Handoff](../templates/scene-handoff.md) at the end of every scene, clip, or prompt sequence. The next scene starts from that handoff; see [scene continuation](scene-continuation.md).
