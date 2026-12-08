# Engineering Math Atlas

Interactive, zoomable concept map of the math in a first-year-plus EE sequence: Calc 1 through Calc 3 (MAC 2313, Stewart *Essential Calculus* 2e), Engineering Analysis (EGN 3420), Differential Equations, and Electrical Systems I. Each concept is linked to the algebra, trigonometry, and calculus it is built on and to where it is applied in circuits, electromagnetics, and mechanics.

**Live version:** [buttonoperator.github.io/engineering-math-atlas](https://buttonoperator.github.io/engineering-math-atlas/)

Also published on claude.ai: [Engineering Math Atlas](https://claude.ai/artifact/VzBxcBUXuER4jH1LrYGRJf) (visible only to accounts it is shared with).

## Contents

- 159 concept nodes and 280 labeled edges in 16 topic families: algebra, trigonometry, Calc 1 foundations, integration techniques, applications of integration, sequences and series, parametric and polar, vectors and space geometry, partial derivatives, multiple integrals and vector calculus, complex numbers and linear algebra, differential equations, Electrical Systems I, electromagnetics, mechanics, and topics beyond the core sequence.
- Course filter: All, Calc 1, Calc 2, Calc 3, Calc 3 final (13.2 to 13.4), EGN 3420, Diff Eq, Electrical Systems I. Selecting a course highlights its nodes, zooms to them, and filters the cue table.
- Detail panel per node: course and section tags, description, usage cue, key formula (KaTeX), worked example where applicable, and linked neighbors with the reason for each link.
- Checklists for choosing an integration method and an ODE solution method, plus a cue table generated from the node data.

Calc 3 nodes carry Stewart section numbers. EGN 3420 nodes carry the syllabus unit. Electrical Systems I and Diff Eq nodes follow the standard course outlines rather than a specific syllabus.

## Usage

Open `index.html` in a browser. No build step. KaTeX and Google Fonts load from CDNs; without them formulas display as raw LaTeX.

- Drag: pan. Scroll or pinch: zoom. `+` / `-` / `0`: zoom in, out, fit. Arrow keys: pan. `Esc`: clear selection.
- Click a node to highlight its connections and open its details.
- Search filters nodes; Enter jumps to the first match.

## Editing

All content is in the `N` (nodes) and `E` (edges) arrays in the script at the bottom of `index.html`.

- Node: `{id, l (label), g (topic family), k (space-separated course tags: c1 c2 c3 fin ea de es), s (section), d (description), f (LaTeX formula), cue?, ex?}`
- Edge: `[fromId, toId, label]`
- Layout is automatic: `LAY` lists each row of topic families with a column count. Nodes fill each family's grid in array order.
