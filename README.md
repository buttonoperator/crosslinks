# Crosslinks

*An atlas of engineering and science.*

Interactive, zoomable concept map of the math across an EE, chemical engineering, and physical sciences sequence: Calc 1 through Calc 3 (MAC 2313, Stewart *Essential Calculus* 2e), Engineering Analysis (EGN 3420), EE Science I: Electronic Materials (EEE 3394, Kasap 4e), Modeling & Analysis (Smith, Campbell & Toomey 3e), Electrical Systems I, Material & Energy Balances (Felder, Rousseau & Bullard 4e), Thermodynamics I (Elliott & Lira 2e), Transport Phenomena I (ECH 3266, Hershey & Brodkey), Physical Chemistry (McQuarrie & Simon), Organic Chemistry I and II (Klein 4e), Modern Physics (Taylor, Zafiratos & Dubson 2e), Intermediate Physics Lab (uncertainty analysis per Taylor, *An Introduction to Error Analysis*), and Astrophysics Lab. Each concept is linked to the math it is built on and to where it is applied.

**Live version:** [buttonoperator.github.io/crosslinks](https://buttonoperator.github.io/crosslinks/)

Also published on claude.ai: [Crosslinks](https://claude.ai/artifact/VzBxcBUXuER4jH1LrYGRJf) (visible only to accounts it is shared with).

## Contents

- 267 concept nodes and 598 labeled edges in 26 topic families, laid out as a spider web: the most-connected topics sit at the center and less-connected ones move outward ring by ring. Each topic family owns a wedge of the web; each wedge's color fades inward to the color of the center topic.
- Course tabs styled as manila folder tabs in a scrolling carousel: All, Calc 1, Calc 2, Calc 3, Calc 3 final (13.2 to 13.4), EGN 3420, Modeling & Analysis, Electrical Systems I, Material & Energy Balances, Thermo I, Transport I, Modern Physics, Physical Chem, Astrophysics Lab, Organic Chem I, Organic Chem II, Intermediate Physics Lab, EE Science I (EEE 3394). Selecting a course highlights its topics and shows its textbook or syllabus source.
- Layout setting: **Web** (default) or **Boxes**, the original layout with one box per topic family in rows. Both remember your choice.
- 2D and 3D modes. In 3D the web becomes a tent with the hubs highest; drag to rotate, shift-drag to pan, scroll to zoom, click to select.
- Detail panel per topic: course and section tags, description, usage cue, key formula (KaTeX), worked example, and connections split into **Builds on** and **Used in**, each sorted by topic color.
- Expandable connection tree below the map with the same Builds on / Used in split, nested to any depth.

Direction (builds on vs. used in) comes from a course-level rank per topic family, then from edge order within the same level.

## Usage

Open `index.html` in a browser. No build step. KaTeX and Google Fonts load from CDNs; without them formulas display as raw LaTeX.

- 2D: drag to pan, scroll or pinch to zoom; `+` / `-` / `0` zoom in, out, fit; arrow keys pan. 3D: drag to rotate, shift-drag to pan, scroll to zoom; arrow keys rotate. `Esc` clears the selection.
- Click a node to highlight its connections and open its details.
- Search filters nodes; Enter jumps to the first match.

## Editing

All content is in the `N` (nodes) and `E` (edges) arrays in the script at the bottom of `index.html`.

- Node: `{id, l (label), g (topic family), k (space-separated course tags: c1 c2 c3 fin ea de (Modeling & Analysis) es meb thm trn mph pch ast oc1 oc2 ipl eem), s (section), d (description), f (LaTeX formula), cue?, ex?}`
- Edge: `[fromId, toId, label]`
- Layout is automatic: `GO` sets the order of topic-family wedges around the web, and `RANK` sets each family's level for the Builds on / Used in split.
