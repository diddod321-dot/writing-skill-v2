# Character Dossiers & Scale Reference

Load this file when establishing character dossiers, verifying canonical `1:7.5` adult proportions, or anchoring `6.0 in`–`12.0 in` subjects against `1:1` real-world landmarks.

## 1. Character Dossier Requirements

Lock one dossier per `Character Subject` before Beat 1. Carry every locked value unchanged across the entire sequence unless an explicit scripted event alters it.

- **Identity & Headcount:** Full name, exact age, and exact headcount per scene. Pairwise distinct builds, faces, silhouettes, hair, and speech rhythms—never clone defaults or reuse prior-chat names when new characters are requested.
- **Canonical Adult Proportions (`1:7.5`):** All adult subjects at every scale maintain 7.5-heads-tall adult proportions (head = `H / 7.5`, eye level = `0.933 H`, shoulder = `0.82 H`, hip midpoint = `0.50 H`, knee = `0.28 H`, outer shoulder breadth ≈ `0.24 H`, foot length ≈ `0.15 H`). Never compress altered-scale adults into stumpy, chibi, or childlike proportions.
- **Numbered Measurements:** State concrete measurements rather than vague adjectives ("curvy," "athletic," "petite"): baseline height (`x'xx"`), baseline weight (lb), chest/bust–waist–hip measurements (in), shoulder breadth, limb taper, and build notes.
- **Wardrobe & Persistence:** Specify exact garment cut, fabric weave/weight, fit, fasteners, wear state, and footwear/barefoot status. Wardrobe scales uniformly with the wearer and stays permanently at that exact scale in one fixed drop spot if removed.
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
