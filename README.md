# Integration Atlas

Interactive, zoomable concept map of integration methods for Calc 1 through vector calculus (MAC 2313) and beyond, with links into linear algebra, mechanics, and electromagnetics. It connects each technique to the algebra, trigonometry, and Calc 1 results it relies on.

## Contents

- 82 concept nodes and 134 labeled edges in ten groups: Algebra, Trigonometry, Calc 1 foundations, single-variable techniques, applications, multivariable/vector calculus, topics beyond the core sequence, linear algebra, mechanics, and electromagnetics.
- Detail panel per node: description, usage cue, key formula (KaTeX), worked example where applicable, and linked neighbors.
- Method-selection checklist and a cue table generated from the node data.

## Usage

Open `index.html` in a browser. No build step. KaTeX and Google Fonts load from CDNs; the page still works without them, showing formulas as raw LaTeX.

- Drag: pan. Scroll or pinch: zoom. `+` / `-` / `0`: zoom in, out, fit. Arrow keys: pan. `Esc`: clear selection.
- Click a node to highlight its connections and open its details.
- Search box filters nodes; Enter jumps to the first match.
- Group chips toggle each topic family.

## Editing

All content is in the `N` (nodes) and `E` (edges) arrays in the script at the bottom of `index.html`. A node is `{id, l (label), c (group), x, y, d (description), f (LaTeX formula), cue?, ex?}`. An edge is `[fromId, toId, label]`.
