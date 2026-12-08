# Crosslinks

*An atlas of engineering and science.*

Interactive, zoomable concept map of the math across an EE, chemical engineering, and physical sciences sequence: Calc 1 through Calc 3 (MAC 2313, Stewart *Essential Calculus* 2e), Engineering Analysis (EGN 3420), EE Science I: Electronic Materials (EEE 3394, Kasap 4e), Modeling & Analysis (Smith, Campbell & Toomey 3e), Electrical Systems I, Material & Energy Balances (Felder, Rousseau & Bullard 4e), Thermodynamics I (Elliott & Lira 2e), Transport Phenomena I (ECH 3266, Hershey & Brodkey), Physical Chemistry (McQuarrie & Simon), Organic Chemistry I and II (Klein 4e), Modern Physics (Taylor, Zafiratos & Dubson 2e), Intermediate Physics Lab (uncertainty analysis per Taylor, *An Introduction to Error Analysis*), and Astrophysics Lab. Each concept is linked to the math it is built on and to where it is applied.

**Live version:** [buttonoperator.github.io/engineering-math-atlas](https://buttonoperator.github.io/engineering-math-atlas/)

Also published on claude.ai: [Crosslinks](https://claude.ai/artifact/VzBxcBUXuER4jH1LrYGRJf) (visible only to accounts it is shared with).

## Contents

- 267 concept nodes and 598 labeled edges in 26 topic families: algebra, trigonometry, Calc 1 foundations, integration techniques, applications of integration, sequences and series, parametric and polar, vectors and space geometry, partial derivatives, multiple integrals and vector calculus, complex numbers and linear algebra, differential equations, Electrical Systems I, electromagnetics, mechanics, topics beyond the core sequence, material and energy balances, thermodynamics, transport phenomena, modern physics, physical chemistry, astrophysics lab, measurement and data analysis, organic chemistry, intermediate physics lab, and electronic materials.
- Course filter: All, Calc 1, Calc 2, Calc 3, Calc 3 final (13.2 to 13.4), EGN 3420, Modeling & Analysis, Electrical Systems I, Material & Energy Balances, Thermo I, Transport I, Modern Physics, Physical Chem, Astrophysics Lab, Organic Chem I, Organic Chem II, Intermediate Physics Lab, EE Science I (EEE 3394). Selecting a course highlights its nodes, zooms to them, and filters the connection tree.
- Detail panel per node: course and section tags, description, usage cue, key formula (KaTeX), worked example where applicable, and linked neighbors with the reason for each link.
- Expandable connection tree below the map: select a node to list every connection with its reason; open any connection to see its formula and its own connections, nested to any depth. With no node selected, the tree lists topic families filtered by the current course.

Calc 3 nodes carry Stewart section numbers, EGN 3420 nodes the syllabus unit, Material & Energy Balances nodes Felder sections, Physical Chemistry nodes McQuarrie & Simon chapters, Thermo nodes Elliott & Lira chapters, and Modern Physics nodes Taylor, Zafiratos & Dubson chapters. Transport follows the ECH 3266 learning outcomes, Organic Chemistry nodes Klein chapters, and Astrophysics Lab nodes carry the lab number. Modeling & Analysis nodes carry the learning module (LM). Electrical Systems I follows standard course content rather than a specific syllabus.

## Usage

Open `index.html` in a browser. No build step. KaTeX and Google Fonts load from CDNs; without them formulas display as raw LaTeX.

- Drag: pan. Scroll or pinch: zoom. `+` / `-` / `0`: zoom in, out, fit. Arrow keys: pan. `Esc`: clear selection.
- Click a node to highlight its connections and open its details.
- Search filters nodes; Enter jumps to the first match.

## Editing

All content is in the `N` (nodes) and `E` (edges) arrays in the script at the bottom of `index.html`.

- Node: `{id, l (label), g (topic family), k (space-separated course tags: c1 c2 c3 fin ea de (Modeling & Analysis) es meb thm trn mph pch ast oc1 oc2 ipl eem), s (section), d (description), f (LaTeX formula), cue?, ex?}`
- Edge: `[fromId, toId, label]`
- Layout is automatic: `LAY` lists each row of topic families with a column count. Nodes fill each family's grid in array order.
