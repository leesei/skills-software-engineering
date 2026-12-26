---
name: svg-diagrams
description: >-
  Create or update technical SVG diagrams. Use for new SVG generators,
  hierarchical DOM or z-order refactors, and layout or copy updates.
---

# SVG Diagram Generators

Build technical SVG diagrams as self-contained Python stdlib scripts (`argparse`, `html`, `pathlib.Path`). This keeps generators dependency-free and easy to inspect, reproduce, and update with source changes. A hierarchical DOM and shared geometry tokens make diagrams easier to maintain and verify.

Consult [`references/reference-template.md`](./references/reference-template.md) for starter spacing tokens, color palette, `group()` XML builder, CLI boilerplate, and the DOM assertion script.

## Steps

1. **Ground facts in code.** Read the source modules, CLI entry points, artifact schemas, and probe/config constants before writing diagram copy. Use exact file paths, symbol names, flag names, and numeric parameter ranges (such as payload or padding byte ranges).
   - *Done when*: every label, symbol, and range in the diagram matches an inspected source file.

2. **Build a hierarchical SVG DOM.** Model every visual region (`header`, `legend`, panels, sections, `step-card`, `artifact-badge`, `wire-callout`, `server-subpanel`, `ref-row`, `pill`) as a semantic `<g id="..." class="..." transform="translate(x, y)">` parent containing its background `<rect>`/`<path>`, icons, `<text>` nodes, and child containers in local `(0, 0)` coordinates with 2-space indentation.
   - Apply `filter="url(#shadow-...)"` directly on background `<rect>` shapes rather than `<g>` containers so vector text stays sharp.
   - Escape all dynamic strings and attributes with `html.escape(text, quote=True)`.
   - *Done when*: zero `<text>` elements sit directly under `<svg>` and zero `<g>` elements carry `filter`.

3. **Enforce paint order (z-order).** Emit background panels and flow/content columns first, then artifact/badge columns, then cross-panel bridges and DAG bus rails last so emission stems, connector forks, and arrowheads render cleanly above section borders, card shadows, and card edges. Stop incoming arrows `1–2 px` outside target card borders so arrowhead tips meet edges cleanly.
   - *Done when*: all arrow stems and arrowheads sit visually on top of borders and shadows without colliding with badge bodies.

4. **Derive geometry from shared tokens.** Centralize canvas margins, panel/section/card/callout paddings, badge/pill heights, gaps, line steps, and corner radii as named constants, and match canvas width across companion diagrams in the same series.
   - Compute card vertical padding symmetrically around `(header + body)` content.
   - Return `(svg_group, box_height)` from `wire_callout()` and compute exchange-lane arrow and return-box Y offsets directly from `req_h + GAP_ARROW_BOX` and `GAP_ARROW_PAIR` so arrows and boxes maintain explicit clearance.
   - Route bus rails outside badge bounds (tapping above or below badges) with white crossing halos where rails intersect, and indent compact stacked card lines past leading icons.
   - Keep line widths conservative to accommodate wider system fallback fonts (`Liberation` / `DejaVu`) used by `rsvg-convert`.
   - *Done when*: all peer panels, cards, badges, and exchange lanes share uniform padding and symmetric margins.

5. **Expose the standard CLI contract.** Default `OUTPUT_SVG` to `Path("./<diagram-name>.svg")` in the current working directory. Accept `-o` / `--output` (`Path`): when given an existing directory, write `<dir>/<default-name>`; otherwise write to the specified file path, creating parent directories automatically. Print both:
   - `Wrote <output> (<N> bytes)`
   - `PNG: rsvg-convert -w <W> <output> -o <output.with_suffix('.png')>`
   - *Done when*: running with no flags writes to CWD and `-o` writes to the requested file or directory.

6. **Verify CLI, DOM, and rendered PNG.**
   - Run `--help`, `-o <target>.svg`, and default CWD execution (e.g., from `/tmp`, removing the temp file afterward).
   - Run the XML/DOM assertion check from [`references/reference-template.md`](./references/reference-template.md) to verify valid XML, hierarchical `<g>` containment, zero `filter` on `<g>`, and expected paint order.
   - Render via `rsvg-convert -w <W>` to a scratch PNG and inspect the image directly to verify zero text clipping, zero overlaps, crisp arrowheads, and symmetric padding; iterate and re-verify if any flaw appears.
   - *Done when*: CLI tests pass, DOM assertions pass, and visual inspection of the rendered PNG shows no layout or typography defects.
