# The Six Geometries Lab

![The Six Geometries Lab](docs/preview.png)

An interactive orthodontic biomechanics app built on the two-bracket geometry framework of Burstone and Choy, with a cinematic, realistic rendering. Residents and clinicians can tilt brackets, step them or bend the wire, and watch the force system update live. They can also check whether an appliance is statically determinate, draw valid force diagrams, and read the first-order geometry of a real cast from an occlusal photo.

**Created by Dr. Ajay Kubavat & Dr. Ravikumar Anthony · OrthIntel**

## What's inside

| Tool | What you do |
|---|---|
| **Geometry lab** (`index.html`) | Set the interbracket distance, vertical step and slot tip, or place a V-bend. You see the engaged wire, the forces and moments on the teeth (deactivation) or on the wire (activation), the class (I–VI), MA/MB, M/F at each bracket, and the full system solved from one measured force or moment. |
| **The continuum** | MA/MB = (2k+1)/(k+2) plotted against θA/θB, with your current set-up marked. |
| **1-couple vs 2-couple** | Cantilever (statically determinate, M = F × d) set beside a wire in two brackets (indeterminate until the geometry is known). |
| **Draw the force diagram** | The book's four-step equilibrium method on its 2 × 4 intrusion-arch example, plus seven rules for valid diagrams. |
| **Clinical playbook** | How each geometry is used in the book's clinical cases. Tap a case to load it into the lab. |
| **Practice** | Name the geometry from two slot axes, then see the force system. |
| **Occlusal cast reader** (`occlusal.html`) | Upload an occlusal photo, tap the midline, bracket centres and slot directions. Every neighbouring pair is classified, and its buccolingual forces and mesial-in/out rotations are checked for consistency against your goal. |

## Mechanics model

Straight wire between two ideal brackets, small deflections, no friction or bracket play, initial force system only:

```
F  = 6EI(θA + θB) / L²
MA = 2EI(2θA + θB) / L
MB = 2EI(θA + 2θB) / L
```

EI cancels out of every ratio, so the class, MA/MB and M/F depend on geometry alone. Validation against the book:

- Six reference ratios: θA/θB = 1, 0.5, 0, −0.5, −0.75, −1 give MA/MB = 1, 0.8, 0.5, 0, −0.4, −1.
- The book's Class I example: 100 g at 10 mm gives 500 gmm on each bracket.
- The book's V-bend table: V-bend positions VB/L = 0, 0.1, 0.2, 0.33, 0.43, 0.5 give MB/MA = 0.50, 0.41, 0.29, 0.00, −0.40, −1.00.
- The equilibrium chapter's example: 40 g, 30 mm, 300 gmm gives a 900 gmm molar moment.

Class names for in-between set-ups use cut-offs midway between the book's six reference moment ratios. In the occlusal reader, the passive wire is by default a smooth arch form fitted through the marked brackets. That fit is an estimate, not an ideal arch.

## Run it

It's a static site with no build step. Open `index.html`, or serve the folder:

```
python3 -m http.server 8000
```

**Install as an app:** when it's served over HTTPS (for example GitHub Pages), browsers offer "Install" or "Add to Home Screen". The service worker caches the app for offline use.

## Source and attribution

Concepts, formulas, ratios and clinical examples are from Burstone CJ, Choy K. *The Biomechanical Foundation of Clinical Orthodontics*. Quintessence Publishing; 2015. All explanations are original paraphrase; no text passages or figures are reproduced.

This is a teaching aid and not a substitute for clinical judgement.

© 2026 OrthIntel™. All rights reserved.
