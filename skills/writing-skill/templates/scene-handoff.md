# Template: Scene Handoff (All Modes)

For every real public figure, use researched details only for fixed physical identity. Never use their known outfits, costumes, uniforms, hairstyles, makeup, accessories, props, poses, settings, catchphrases, or persona; use each only when the user's prompt specifies it or the user's reference image shows it among the reference-lock elements. Take clothing, styling, setting, and actions only from the user's prompt; fill unspecified scene details with neutral defaults. Carry forward only the locked dossier details.

Every output must use lifelike, raw, unedited naked-eye reality as defined at the top of SKILL.md. Carry this same visual reality into every continuation.

Output one filled block at the end of every scene, every video clip, and every image-prompt sequence, in Modes A, B, and C. Put it outside the generation prompt, between the two marker lines, so the user can copy it. Remove brackets and fill every line. Write `none` only when a field really has nothing. Never write `same as above`: a pasted handoff must work by itself in a new chat.

See [the continuity reference](../references/scene-continuation.md) and [a filled continuation](../examples/scene-handoff-example.md).

```text
=== SCENE HANDOFF — Scene [N], end of [Beat / Frame / Clip N], mode [A / B / C] ===
LOCKED DOSSIERS: [For each character, one short line copied unchanged: full name, age, baseline height and weight, active scale and derived weight or 1:1, locked tailoring measurements at baseline and active scale, 1:7.5 adult proportions, face/skin marks with side, handedness, base hair, base wardrobe with cut and color, base accessories with wearing side, all reference-locked identity elements on their original sides, animals, physique, footwear or barefoot, and expressions by shot type. Keep (assumed) and (unverified) marks. Also list characters who left the scene, marked off-screen.]
LOCKED ROOM: [Location, dimensions, fixed landmarks and anchor objects with sizes and room positions.]
CHARACTERS:
- [Name] | Scale: [current height, ratio] | Position: [support surface, distance and direction from a fixed landmark, screen zone] | Pose: [torso, limbs, load-bearing foot or grip support, gaze target] | Facing: [torso and head direction] | Left hand: [held object or contact, or empty and where] | Right hand: [held object or contact, or empty and where] | Clothing: [piece count, current garments, fastenings, displacement, creases, dampness] | Hair: [current style and displacement] | Accessories: [current items and wearing side, or none]
CHANGES THIS SCENE: [Net totals from the first beat to the last: distances moved per character, props moved or used, object transfers, clothing and hair changes, scale changes; or none.]
EARLIER CHANGES STILL IN EFFECT: [Persistent changes from previous scenes; omit this line for the first scene.]
PROPS: [Each prop: position relative to a fixed landmark, orientation, condition, contents or level, and who holds it.]
ROOM STATE & TIME: [Each door, drawer, cabinet: open angle or closed; each light: on or off; time of day; clock reading; total elapsed scene time.]
CAMERA & FORMAT: [Camera position; lens and aperture; height above the supporting surface; direction and 180-degree side; screen-left and screen-right landmarks; aspect ratio and layout.]
LIGHTING: [Sources, frame edge, color temperature in Kelvin, quality, shadow direction.]
REFERENCES: [Names of saved character reference images or the previous frame to reuse; omit for text-only screenplay if none.]
LAST ACTION IN PROGRESS: [Who is doing what, which limbs, direction and momentum, and the exact point where it stopped.]
=== END SCENE HANDOFF ===
```

## Placement by mode

- **Mode A:** After the final `CUT TO:` of each scene.
- **Mode B:** Once after the last frame, or after the single strip prompt. Record the final frame or final panel.
- **Mode C:** After each clip, before the next clip's setup. Record the instant at the clip's end.

Keep the block compact: one line per field, compressed phrases, only established props. Do not add commentary after the end marker.
