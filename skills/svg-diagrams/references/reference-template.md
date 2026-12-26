# SVG Generator Reference Template

Starter tokens, helpers, CLI boilerplate, and DOM checks for stdlib Python SVG generators.

## Shared Layout Tokens & Palette

```python
FONT_SANS = (
    "'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', "
    "'Adwaita Sans', 'Liberation Sans', 'DejaVu Sans', sans-serif"
)
FONT_MONO = (
    "'JetBrains Mono', 'SF Mono', Menlo, Consolas, "
    "'Liberation Mono', 'DejaVu Sans Mono', monospace"
)

# Spacing & sizing tokens
PAD_CANVAS = 32
PAD_PANEL = 16
PAD_SECTION = 12
PAD_CARD_X = 16
PAD_CARD_Y = 14
PAD_CALLOUT_X = 12
PAD_CALLOUT_Y = 7
PAD_BADGE_X = 10

BADGE_H = 54
PILL_H = 20
CALLOUT_BADGE_H = 16

GAP_SECTION = 16
GAP_CARD = 12
GAP_SUBPANEL = 10
GAP_ARROW_BOX = 11.0
GAP_ARROW_PAIR = 14.0
GAP_LINE = 17.0
GAP_LINE_SM = 15.5

RADIUS_PANEL = 16
RADIUS_SECTION = 12
RADIUS_CARD = 10
RADIUS_BADGE = 8
RADIUS_PILL = 5
```

## Hierarchical `<g>` Builder & Escaping

```python
import html


def esc(text: str) -> str:
    return html.escape(text, quote=True)


def _indent(block: str, spaces: int = 2) -> str:
    pad = " " * spaces
    return "\n".join(pad + line if line else line for line in block.splitlines())


def group(
    *children: str,
    id: str | None = None,
    cls: str | None = None,
    x: float = 0.0,
    y: float = 0.0,
    extra: str = "",
) -> str:
    """Wrap child SVG fragments in a semantic <g> container."""
    attrs: list[str] = []
    if id:
        attrs.append(f'id="{esc(id)}"')
    if cls:
        attrs.append(f'class="{esc(cls)}"')
    if x or y:
        attrs.append(f'transform="translate({x:.1f}, {y:.1f})"')
    if extra:
        attrs.append(extra.strip())
    attr_str = (" " + " ".join(attrs)) if attrs else ""
    body = "\n".join(_indent(child) for child in children if child)
    if not body:
        return f"<g{attr_str}/>"
    return f"<g{attr_str}>\n{body}\n</g>"
```

## Height-Driven Callout & Arrow Placement

Return `(svg_group, box_height)` from `wire_callout(...)` so callers derive arrow and return-box Y positions from the actual rendered height:

```python
req_box, req_h = wire_callout(f"{id}-request", req_badge, req_lines, callout_w, x=callout_x, y=0, ...)
arr_out_y = req_h + GAP_ARROW_BOX
arr_in_y = arr_out_y + GAP_ARROW_PAIR
ret_y = arr_in_y + GAP_ARROW_BOX
ret_box, _ = wire_callout(f"{id}-return", ret_badge, ret_lines, callout_w, x=callout_x, y=ret_y, ...)
```

## Standard CLI Entry Point

```python
import argparse
from pathlib import Path

OUTPUT_SVG = Path("./diagram-name.svg")


def main() -> None:
    parser = argparse.ArgumentParser(description="Generate diagram SVG.")
    parser.add_argument(
        "-o",
        "--output",
        type=Path,
        default=OUTPUT_SVG,
        help=f"Output SVG file or directory path (default: {OUTPUT_SVG}).",
    )
    args = parser.parse_args()
    output: Path = args.output
    if output.is_dir():
        output = output / OUTPUT_SVG.name
    output.parent.mkdir(parents=True, exist_ok=True)
    svg = build_svg()
    output.write_text(svg, encoding="utf-8")
    print(f"Wrote {output} ({len(svg)} bytes)")
    print(f"PNG: rsvg-convert -w {CANVAS_WIDTH} {output} -o {output.with_suffix('.png')}")
```

## XML & DOM Structure Verification

```python
import xml.etree.ElementTree as ET

ns = "{http://www.w3.org/2000/svg}"
root = ET.parse("docs/diagram.svg").getroot()

assert not [el for el in root if el.tag == ns + "text"], "bare <text> under <svg>"
for g in root.iter(ns + "g"):
    assert "filter" not in g.attrib, f"filter on <g>: {g.attrib}"

for cls_name in ("pill", "artifact-badge", "step-card"):
    els = [el for el in root.iter(ns + "g") if cls_name in (el.attrib.get("class") or "").split()]
    for el in els:
        has_shape = any(el.iter(ns + tag) for tag in ("rect", "path"))
        has_text = any(el.iter(ns + "text"))
        assert has_shape and has_text, f"{cls_name} id={el.attrib.get('id')} missing shape or text"
```
