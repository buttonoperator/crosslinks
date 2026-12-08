# Crosslinks

*An atlas of engineering and science.*

Interactive, zoomable concept map of the USF BSEE flowchart and its technical tracks, plus the math across an EE, chemical engineering, and physical sciences sequence: Calc 1 through Calc 3 (MAC 2313, Stewart *Essential Calculus* 2e), Engineering Analysis (EGN 3420), EE Science I: Electronic Materials (EEE 3394, Kasap 4e), Modeling & Analysis (Smith, Campbell & Toomey 3e), Electrical Systems I, Material & Energy Balances (Felder, Rousseau & Bullard 4e), Thermodynamics I (Elliott & Lira 2e), Transport Phenomena I (ECH 3266, Hershey & Brodkey), Physical Chemistry (McQuarrie & Simon), Organic Chemistry I and II (Klein 4e), Modern Physics (Taylor, Zafiratos & Dubson 2e), Intermediate Physics Lab (uncertainty analysis per Taylor, *An Introduction to Error Analysis*), and Astrophysics Lab. Each concept is linked to the math it is built on and to where it is applied.

**Live version:** [buttonoperator.github.io/crosslinks](https://buttonoperator.github.io/crosslinks/)

Also published on claude.ai: [Crosslinks](https://claude.ai/artifact/VzBxcBUXuER4jH1LrYGRJf) (visible only to accounts it is shared with).

## Contents

- 361 concept nodes and 816 labeled edges in 41 topic families, grouped into 15 fields. The map now covers the full USF BSEE flowchart and the EE technical tracks in addition to completed coursework.
- **Field clusters.** Each field is its own web with the field name at the nucleus. Topic families orbit the field, and topics orbit their family, with the most-connected topics closest in. Fields attract each other in proportion to the number of edges between them, and a bridge line between two field nuclei is drawn wider as that count grows.
- **Level of detail by zoom.** Far: fields and bridges only. Mid: family labels appear; topics show as colored chips. Near: every topic label; field and family labels fade back.
- **Course carousel** grouped Taking now / Next semester / Completed / Not yet taken. Multi-select: each course adds its topics to the map; **All courses** shows every branch.
- **Progress editing.** *Edit progress* cycles a course through completed, taking now, next semester, and not yet taken. A topic is unlocked when any course that uses it is completed or in progress. Locked topics draw with a dotted outline, next-semester topics with a dashed outline. Status is saved in the browser; *Reset* restores the defaults in the file.
- **Field folders.** Tabs in the site theme with a field-color accent. Opening a folder zooms to that field and shows its briefing in the folder body: description, families, unlocked count, and each course with its status and source note.
- Layout setting: **Web** (default) or **Boxes**, one box per topic family in rows. 2D and 3D modes; in 3D each field cluster becomes a tent with its hubs highest.
- Detail panel per topic: field and family, lock status and what unlocks it, course tags, description, usage cue, key formula (KaTeX), worked example, and connections split into **Builds on** and **Used in**, sorted by topic color.
- Expandable connection tree below the map, grouped by field and family, nested to any depth.

Direction (builds on vs. used in) comes from a course-level rank per topic family, then from edge order within the same level. Topics for courses not yet taken follow the standard course outlines, not a specific syllabus.

## Usage

Open `index.html` in a browser. No build step. KaTeX and Google Fonts load from CDNs; without them formulas display as raw LaTeX.

- 2D: drag to pan, scroll or pinch to zoom; `+` / `-` / `0` zoom in, out, fit; arrow keys pan. 3D: drag to rotate, shift-drag to pan, scroll to zoom; arrow keys rotate. `Esc` clears the selection.
- Click a node to highlight its connections and open its details.
- Search filters nodes; Enter jumps to the first match.

## Editing

All content is in the script at the bottom of `index.html`.

- Node (`N`): `{id, l (label), g (topic family), k (space-separated course tags), s (section), d (description), f (LaTeX formula), cue?, ex?}`. `ADDK` appends course tags to existing nodes.
- Edge (`E`): `[fromId, toId, label]`
- Courses (`COURSES`): `[tag, code, name, default status]` with status `done`, `now`, `next`, or `future`. Change the default here when a semester ends.
- Fields (`FIELDS`): name, color family, member families, and briefing text. `RANK` sets each family's level for the Builds on / Used in split.
