# Baseline Snippets from the Original Skill

Short sample phrasings from `diddod321-dot/writing-skill`, kept close to the original wording and cleaned only where needed to fit the resolved defaults. Use them as models for phrasing.

## 1. Mid-action movement in sequence (original SKILL.md, "Real-Time Action")

> A woman hears her name from behind. Her eyes shift toward the sound first. Her right foot remains planted while her left shoulder begins to rotate. Her hips follow, then her upper torso. Her chin turns last as she identifies the speaker. Her hand pauses over the object she was handling.

Why it works: the trigger comes first, then eyes, planted foot, shoulders, hips, torso, and chin in order, and the hand stays with its task.

## 2. Close detail through physical cause (original "Camera & Performance Directives")

> When a Character Subject bends to reach an object, show the corresponding change in torso angle, shoulder position, abdominal compression, fabric folds, and weight distribution. When a hand grips something, specify the fingers' actual placement, the direction of pressure, and the resulting contact mechanics.

## 3. Sightline phrasing (original "Directional Gaze" section)

- "head turned in sharp profile toward screen-left, chin angled up, eyes locked directly onto [Target Object] positioned on screen-left"
- "left arm extended straight toward screen-left pointing directly at the left side of [Target Object]"
- Use a physical angle such as three-quarter rear or side profile that points the gaze at the target, instead of "not looking at the camera".

## 4. Scale anchor phrasing (original "Co-Planar Z-Depth" section)

- "8.0 inches tall—matching 1.6x the length of the adjacent 5-inch [1:1 Object]"

## 5. Deep-focus optical spec (original "Deep-Focus Optics" section)

> Shot on a 50mm–85mm standard prime lens at f/11–f/16 deep focus; crisp, uniform edge-to-edge sharpness across foreground surface grain, small-scale human subjects, adjacent 1:1 objects, 1:1 human subjects, and background architecture with natural real-world lighting.

Also state real contact shadows, weight-bearing foot and hand pressure, and shared room lighting so every subject sits in one optical plane.

## 6. Weaker vs. better prompt phrasing (original Google Flow parsing table)

| Weaker phrasing | Why it fails | Better phrasing |
|---|---|---|
| Subject and action buried after style words | Early words carry the most weight for framing, scale, and placement. | Open with camera/shot framing, then subject, action, setting, and lighting/audio last. |
| "don't look at the camera", "no cluttered background" | Naming a thing can bring it into the image. | Say what is visible: "eyes locked on the mug in her left hand", "bare laminate countertop". |
| Long lists of negatives | Same problem, and they use up attention. | Keep exclusions short and only for cleanup or edits: "no logos, no extra text", "remove the mug". |
| Unquoted sign or speech text | The model may invent filler text. | Quote short exact strings: an 'EXIT' sign; She says, "Put it down." |
| "tight close-up of her face" + "both feet flat on the floor" | The two cannot be true in one frame. | Make shot size, lens, and visible body parts fit one view. |
| "feeling nervous", "walking sadly" | Inner states have no direct picture. | "eyes fixed on the floor, shoulders drawn inward, short uneven steps" |
| "she just argued with him" | Off-screen backstory cannot be shown. | Show the present visible result only if it matters. |
| Comma-separated tags ("8k, photorealistic, masterpiece") | Attributes can drift onto the wrong subject. | Full present-tense sentences: "the left hand grips the rim of the ceramic mug while the right arm hangs slack". |

## 7. Reference and edit phrasing (original Flow section)

- "use Image 1 only for facial identity and proportions; ignore Image 1's studio lighting and backdrop; place the subject inside the room from Image 2"
- "shift only her left forearm upward; keep her facial expression, hair part, lighting direction, and background counter unchanged"
- "lit only by diffused daylight from the frame-left window; overhead ceiling fixtures off"
