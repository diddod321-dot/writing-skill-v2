# Character Dossiers & Scale Reference

Every output must use lifelike, raw, unedited naked-eye reality as defined at the top of [SKILL.md](../SKILL.md).

For character dossiers, canonical `1:7.5` adult proportions, or anchoring `6.0 in`–`12.0 in` subjects against `1:1` real-world landmarks: load this file.

## 1. Character Dossier Requirements

Lock one dossier per `Character Subject` before Beat 1. Carry every locked value unchanged across the entire sequence unless an explicit scripted event alters it.

- **Identity & Headcount:** Full name, exact age, and exact headcount per scene. Pairwise distinct builds, faces, silhouettes, hair, and speech rhythms—never clone defaults or reuse prior-chat names when new characters are requested.
- **Canonical Adult Proportions (`1:7.5`):** All adult subjects at every scale maintain 7.5-heads-tall adult proportions (head = `H / 7.5`, eye level = `0.933 H`, shoulder = `0.82 H`, hip midpoint = `0.50 H`, knee = `0.28 H`, outer shoulder breadth ≈ `0.24 H`, foot length ≈ `0.15 H`). Never compress altered-scale adults into stumpy, chibi, or childlike proportions.
- **Numbered Measurements:** Use tailor-style numbers. Record baseline height (`x'xx"`), baseline weight (lb), and every tailoring measurement in Section 7, with baseline values first and active-scale values second. For real public figures, follow Section 8.
- **Wardrobe & Persistence:** Specify exact garment cut, fabric weave/weight, fit, fasteners, wear state, and footwear/barefoot status under Section 9. A character's own wardrobe scales uniformly with the wearer and stays permanently at that exact scale in one fixed drop spot if removed. For improvised clothing, see [makeshift clothing](makeshift-clothing.md).
- **Subject-Relative Handedness:** Always track left vs. right from the subject's own body orientation (never flip left/right across camera cuts).

## 2. Scale Integrity & World Anchoring

- **1:1 World Constant:** One international inch equals `25.4 mm` (`2.54 cm`). All architecture, furniture, tools, debris, inanimate objects, and unaltered humans stay strictly `1:1`.
- **Height Notation:**
  - Unaltered `1:1` humans: feet and inches (`x'xx"`, e.g., `5'7"`).
  - Altered-scale adults: inches only (`X.X in`, e.g., `8.0 in`).
- **Baseline Weight Before Scaled Weight:** Always record full-size baseline weight first, then derive volumetric scaled weight (`baseline_weight × (scale_ratio)³`).
- **Shared Altered-Scale Factor:** When multiple humans in a scene are scale-altered, apply the same scale factor to each unless the script specifies different factors—preserving each person's relative height and build ratios instead of equalizing everyone to the same height.
- **Co-Planar 1:1 Landmark Anchor:** In every beat, place altered-scale subjects on the same Z-depth focal plane directly beside a known `1:1` object, pinning their feet, hips, and crown to concrete edges of that landmark.
- **Rigid Bone-Length Invariance:** Grips, lifts, reaches, and occlusion compress soft tissue and fabric only—never stretch or shorten bones, wrists, necks, or fingers to bridge a gap.

## 3. Anatomical & Mass Matrix by Singular Inch (6.0"–12.0")

Canonical `1:7.5` adult geometry scaled uniformly across `6.0 in` to `12.0 in` (baseline references: `5'6"` / `5'10"` adult):

| Height (in / cm) | Scale Ratio (5'6" / 5'10") | Head Height | Eye Level | Shoulder | Hip Midpoint | Knee | Shoulder Width | Foot Length | Walking Step | Overhead Reach | Volumetric Mass (5'6" / 5'10") | Mass Gain vs. Prev. Inch |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **6.0 in** (15.24 cm) | 1:11.00 / 1:11.67 | 0.80 in | 5.60 in | 4.92 in | 3.00 in | 1.68 in | 1.44 in | 0.90 in | 2.52 in | 7.74 in | 1.68 oz (48 g) / 1.76 oz (50 g) | — |
| **7.0 in** (17.78 cm) | 1:9.43 / 1:10.00 | 0.93 in | 6.53 in | 5.74 in | 3.50 in | 1.96 in | 1.68 in | 1.05 in | 2.94 in | 9.03 in | 2.67 oz (76 g) / 2.80 oz (79 g) | +58.8% |
| **8.0 in** (20.32 cm) | 1:8.25 / 1:8.75 | 1.07 in | 7.47 in | 6.56 in | 4.00 in | 2.24 in | 1.92 in | 1.20 in | 3.36 in | 10.32 in | 3.99 oz (113 g) / 4.18 oz (119 g) | +49.3% |
| **9.0 in** (22.86 cm) | 1:7.33 / 1:7.78 | 1.20 in | 8.40 in | 7.38 in | 4.50 in | 2.52 in | 2.16 in | 1.35 in | 3.78 in | 11.61 in | 5.68 oz (161 g) / 5.95 oz (169 g) | +42.4% |
| **10.0 in** (25.40 cm) | 1:6.60 / 1:7.00 | 1.33 in | 9.33 in | 8.20 in | 5.00 in | 2.80 in | 2.40 in | 1.50 in | 4.20 in | 12.90 in | 7.79 oz (221 g) / 8.16 oz (231 g) | +37.2% |
| **11.0 in** (27.94 cm) | 1:6.00 / 1:6.36 | 1.47 in | 10.27 in | 9.02 in | 5.50 in | 3.08 in | 2.64 in | 1.65 in | 4.62 in | 14.19 in | 10.37 oz (294 g) / 10.87 oz (308 g) | +33.1% |
| **12.0 in** (30.48 cm) | 1:5.50 / 1:5.83 | 1.60 in | 11.20 in | 9.84 in | 6.00 in | 3.36 in | 2.88 in | 1.80 in | 5.04 in | 15.48 in | 13.46 oz (382 g) / 14.11 oz (400 g) | +29.8% |

## 4. Fixed 1:1 Inanimate Landmark Elevation Map

Use these co-planar height comparisons to anchor altered-scale subjects visually without guessing:

| 1:1 Inanimate Object (Fixed Height) | At 6.0" | At 7.0" | At 8.0" | At 9.0" | At 10.0" | At 11.0" | At 12.0" |
|---|---|---|---|---|---|---|---|
| **2×4 Lumber, Flat** (1.50 in) | Just below knee | Upper shin | Mid-shin | Mid-shin | Lower shin | Lower shin | Ankle / lower calf |
| **Standard Baseboard** (3.25 in) | Just above hip | Upper thigh | Mid-thigh | Mid-thigh | Upper knee | Just above knee | Knee center |
| **11 oz Ceramic Mug** (~3.75 in) | Waist | Just above hip | Upper thigh | Mid-thigh | Lower-mid thigh | Just above knee | Just above knee |
| **12 oz Aluminum Can** (4.83 in) | Clavicle / shoulder | Mid-torso | Natural waist | Just above hip | Just below hip | Upper thigh | Mid-upper thigh |
| **Tall Baseboard** (5.25 in) | Chin / lower face | Upper chest | Lower chest | Mid-torso | Just above hip | Just below hip | Upper thigh |
| **US Dollar Bill, Vertical** (6.14 in) | +0.14" above crown | Lower face | Upper chest | Mid-chest | Natural waist | Upper hip | Just above hip |
| **Max Code Stair Riser** (7.75 in) | +1.75" above crown | +0.75" above crown | Forehead / hairline | Chin | Mid-upper chest | Lower chest | Natural waist |
| **US Letter Paper, Short Edge** (8.50 in) | +2.50" above crown | +1.50" above crown | +0.50" above crown | Forehead | Upper shoulder | Lower chest | Mid-chest |
| **US Letter Paper, Long Edge** (11.00 in) | 1.83× height | 1.57× height | 1.38× height | +2.00" above crown | +1.00" above crown | Flush with crown | Eye level |
| **Dining Chair Seat** (~18.00 in) | 3.00× height | 2.57× height | 2.25× height | 2.00× height | 1.80× height | 1.64× height | 1.50× height |
| **Office Desk Top** (~30.00 in) | 5.00× height | 4.29× height | 3.75× height | 3.33× height | 3.00× height | 2.73× height | 2.50× height |

## 5. Additional Dossier Fields (from the extension)

Add every field below to each fictional character's dossier, marking assumed values `(assumed)`. For public figures, fill identity fields and scene fields separately under Section 8. Carry all fields unchanged.

- **Identity marks:** moles, freckles, dimples, and scars, each with the anatomical side and spot. They stay on that same side across angles and beats.
- **Face lock:** cheekbone prominence, brow ridge, nose bridge, jawline angle, eyebrow density, hairline contour, ear shape (animal ears under Section 9), lip thickness, and tooth-arch proportions.
- **Hair lock:** part side, crown-whorl direction, and cut-length endpoint, consistent from front, side, and rear views. Hair ties and claw clips cinch the hair at the band.
- **Handedness:** left- or right-handed, kept for writing, signing, and tool use.
- **Wardrobe specificity:** named silhouette, collar type, sleeve end pinned to an anatomical landmark, fabric, knit or weave, color hue plus value or finish, hem endpoint pinned to an anatomical landmark, and, when footwear is present under Section 9, footwear style, sole profile, and lace or strap closure state.
- **Accessories:** itemized list with material, size, and left-or-right wearing side. If wrists, ears, neck, or feet are bare, say so explicitly so extra items are not added.
- **Reference image:** Record and apply both locks in Section 9.
- **Public figures:** see Section 8.

## 6. Units, Proportions & Identity Persistence

- **Unit lock:** 1 international inch = 25.4 mm exactly. Use sub-inch decimals. Do not round fractional inches away, and do not swap a nominal trade label for the actual finished size.
- **Head and neck:** keep the `1:7.5` adult head-to-body ratio at every scale. Chin-to-crown height, cranial breadth, and shoulder-to-head width stay stable across angles. Neck width tapers naturally below the jaw and ears.
- **Limbs:** keep upper-arm to forearm and thigh to shin ratios fixed. Limb circumference matches the build. Wrists, ankles, hands, and feet scale with torso height and taper toward the wrist and ankle bones. Do not inflate, slim, or bloat a body mid-scene.
- **Reach:** adult eye level is about 4.3–4.5 in below the crown. At `1:1`, adult hand length is about 6.8–7.6 in and palm breadth about 3.1–3.5 in. A reach beyond the arm needs a torso lean or a step. Hands do not resize to fit an object.
- **Canon adult proportions:** adult limb-to-torso ratios, joint spacing, and shoulder-to-hip geometry stay the same at every scale. Completed target scale stays fixed from the first beat unless the user explicitly asks for a growth or shrink beat.
- **Identity persistence:** facial bone landmarks, age-matched skin texture, and identity marks do not smooth, wander, or flip sides between panels. Distinct people keep distinct builds; do not average them toward a stock silhouette.
- **Uniqueness:** one named person appears once in a frame. Exactly two arms, two hands, two legs, and five digits per hand. Each person has their own expression, posture, weight, and gesture timing. No cloned bystanders.
- **Scale contrast:** prove a large size difference with shared-plane contact and geometry. When the smaller subject looks up, set the camera at that subject's true eye height and tilt it upward, showing the larger form's overhead shadow falling across them. Keep both scales in one shared room atmosphere, light temperature, and focus. Do not fake size with forced perspective, optical overlap, or a tilt-shift miniature look.
- **Requested details stay intact:** keep every requested height, size ratio, scale contrast, build, and measurement as given. Do not average builds or shrink a stated height contrast toward ordinary dimensions. Finish foreground, midground, and background as a complete real room, not a blank or unfinished backdrop.
- **Pocket-object anchors:** coins, cards, batteries, and cans keep their real size beside fingertips. A coin or card resting on a table casts a razor-thin contact shadow, not a floating gap. Upright cans keep cylindrical perspective, not a flat top-down lid.

## 7. Tailoring Measurements

Record fitting measurements for every fictional character (for public figures, see Section 8), standing relaxed, with the tape level and flat against the body. Write each value in inches and centimeters (`cm = in × 2.54`), using numbers only.

| Measurement | How to measure |
|---|---|
| **Bust / chest** | Horizontal circumference around the fullest part of the chest. |
| **Underbust** | Horizontal circumference around the lower ribcage, directly below the chest line. |
| **Waist** | Horizontal circumference at the natural waist, between the lowest rib and the top of the hip bone. |
| **Hip** | Horizontal hip circumference at the fullest point of the hips. |
| **Seat depth** | Front-to-back distance across the hips, measured horizontally at hip level. |
| **Rise** | Crotch seam to natural waist, measured at the front and at the back. |
| **Shoulder width** | Across the back from one shoulder point to the other. |
| **Inseam** | Inner leg from crotch to ankle bone. |
| **Neck circumference** | Around the base of the neck. |
| **Sleeve length** | From shoulder point over a slightly bent elbow to the wrist bone. |

- **Locked:** Keep every measurement unchanged across beats, scenes, clips, and Scene Handoffs.
- **Scaling:** All linear measurements scale proportionally whenever a character's scale changes: `altered = baseline × altered height ÷ baseline height`. Use the same units for both heights. Apply the formula to the original baseline value each time; do not chain rounded values.
- **Worked values:** Lena Ortiz, baseline height 66.0 in, altered height 8.0 in, waist 28.0 in → `28.0 × 8.0 ÷ 66.0 = 3.39 in (8.61 cm)`.
- **Weight:** Body weight remains a volume calculation: derived weight = baseline weight × (altered height ÷ baseline height)³.

## 8. Public Figures

When a real public figure is named, research that person before writing the dossier. With web search: search the web.

- **Fixed physical identity only:** Research and use only verified, publicly documented details of the person's fixed physical identity: official or reliably reported height, face, hair color, eye color, and distinctive marks.
- **Name and likeness:** Use the full given and family name. Keep true facial likeness based on those sources.
- **Sources:** Use primary sources; without primary sources, use reputable reporting. If sources disagree, use the most reliable one and note the reported range in the dossier, for example: height 5'9" (reported range 5'9"–5'10").
- **Missing physical details:** Never invent or estimate physical details that are not reliably published, such as private body measurements, weight, or undocumented facial details. Write the field as (unverified) or leave it out. This section takes precedence over filling missing physical details with (assumed) values and over deriving individual body measurements from canonical ratios.
- **No web search:** Use only well-established facts about fixed physical identity. Mark anything uncertain as (unverified).
- **No signature defaults:** Never apply any generic or signature default associated with the public figure: known outfits, costumes, uniforms, hairstyles, makeup, accessories, props, poses, settings, catchphrases, mannerisms, gestures, or persona. Use each such element only when the user's prompt specifies that element or the user-provided reference image shows it among the elements in Section 9.
- **Scene details:** Take clothing, styling, setting, and actions only from the user's prompt. For every scene detail the user did not specify, use this skill's normal neutral defaults and mark it (assumed); never use the person's typical look for any era or event. Use plain everyday clothing with full ordinary coverage and footwear under Section 9, including any reference-locked cloaks/capes, plain natural hair in their verified color (hair color and cut from a user-provided reference under Section 9), no added makeup or accessories beyond Section 9 reference elements, empty hands unless the scripted action or Section 9 requires an object, a plain ordinary setting, neutral posture, and neutral speech consistent with the user's scene. Keep these details ordinary and distinct from the person's known signature elements.
- **References:** Use user-provided reference images under Section 9. Never copy clothing, makeup, poses, or settings from them, and never add signature elements from the person's known appearance.
- **Lock and scale:** Lock the verified physical details and the scene details in the dossier and carry them across scenes and Scene Handoffs like any other character. Scale documented measurements and qualities locked from the user-provided reference under Section 9; leave unpublished numerical measurements as (unverified) or omitted. Change hair, clothing, setting, or actions only through the user's explicit instructions or an on-screen action following the user's prompt; establish initial hair and reference elements under Section 9.
- **Audit:** Before output, compare every element of each public figure against the dossier. Remove every signature or generic public-figure element that neither the user's prompt nor the listed elements in the user-provided reference under Section 9 specify, replace it with a neutral default, and re-check. Verify both Section 9 locks.

## 9. Identity & Element Lock and Physique Lock

Both locks are mandatory. Apply both locks exactly whenever the user provides a reference image. Record the locked features in the character's dossier and carry them unchanged across scenes and Scene Handoffs.

Use these locks inside each screenplay character dossier, and carry that dossier into every scene, image prompt, and video prompt.

### Realism Conversion

- Convert every illustration, anime, or 2D-art reference into a fully realistic, high-detail real-human photographic subject with adult proportions. Preserve the core identity: face structure, eyes, hair color and cut, and distinctive features.
- **Skin and tissue:** Describe micro-pores, natural skin texture, and natural skin-oil highlights. Show realistic weight and gravity acting on soft tissue.
- **Image output:** Never include labels, text overlays, UI, watermarks, moiré, digital fringing, or 2D/anime shading in generated images or video. In prompts, describe a clean, unmarked photographic image with smooth natural colors and real-world light.

### Identity & Element Lock

- **Face and hair:** Replicate the exact facial structure, eyes, nose, lips, jaw, hair color, and hair cut from the reference. Take identity only from the reference and dossier; never add random facial traits, hair-color variations, or eyebrow modifiers.
- **Elements:** In every applicable view, replicate tattoos, body paint, scars, birthmarks, jewelry/accessories, headwear (hats, crowns, tiaras), eye patches, bags, backpacks, cloaks/capes, held or equipped weapons, animal ears, and accompanying animals. Keep each element on the same anatomical side and in the same position as the reference.
- **Animal ears:** Where the reference shows animal ears, the character has no human ears at all. In every view, the ear base starts exactly where human ears would be and continues seamlessly up into the animal ears as one continuous structure. Render the fur, skin, and attachment with realistic texture and light.
- **Animals:** Replicate every animal present in the reference, including its species, size, coloring, and markings.
- **Expression:** Close-up shots reproduce the reference expression exactly. Full-body shots use a flat neutral resting face (真顔): closed lips, relaxed face. Set expression by shot type.
- **Clothing:** Clothing follows the user's prompt under the existing clothing rules. Replicate cloaks/capes from the reference under the element lock; the user's explicit clothing instructions take priority.
- **Footwear:** Replicate socks, tights, or shoes only when present in the reference or the user's prompt; the user's prompt takes priority. With neither, the character is barefoot. Record footwear in the dossier and carry it forward across continuations until the user's prompt or a scripted action changes it.

### Physique Lock

- Replicate the reference's shoulder width, overall frame, body fat, muscle mass, and muscle definition exactly, including pectoral mass and muscle striations where visible.
- Never slim, idealize, or beautify the body.
- Chest/bust size follows the reference or the dossier's locked measurement. If sources differ, use the user's explicit instructions first, then previously locked dossier measurements, then the reference; lock one consistent value.
- **Portrait-only reference:** Use the user's prompt or dossier measurements for the body. With neither, use a plain average adult build for the stated age, sex, and height, and mark it (assumed). For public figures, keep this average build a general visual description and leave unpublished numerical measurements (unverified) or omitted under Section 8.
- Scale the locked physique proportionally whenever the character's scale changes.

### Public Figures With a Reference Image

- Combine verified research on fixed physical identity with the user-provided reference image. Where they differ on the listed reference features, use the user-provided reference image.
- Treat the listed identity elements, footwear, animal features, animals, and physique visible in the user-provided reference as specified by the user for that character.
- Never add any outfit, costume, uniform, hairstyle, makeup, accessory, prop, pose, setting, catchphrase, or persona from the person's known appearance beyond what the user's prompt or user-provided reference specifies.
- Take clothing, setting, and actions only from the user's prompt, retaining the cloaks/capes and footwear specified by the user-provided reference above; the user's explicit instructions take priority. Fill every remaining unspecified scene detail with neutral defaults.
- The written prompt overrides the reference image's pose, framing, lighting, and background.
