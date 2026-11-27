---
name: drawio-diagrams-windows
description: "Generate clean, human-readable draw.io diagrams with proper orthogonal line routing, auto-avoidance of shapes, and text that fits inside boundaries. Use when creating or editing diagrams in draw.io / diagrams.net."
type: knowledge
lifecycle: active
---

# Draw.io Diagram Generation Rules

Instructions for AI on how to generate human-readable draw.io diagrams. Focus on clean layout, orthogonal routing, and text that does not overflow shapes.

## Core Rules (Always Apply)

1. **Connectors**
   - Use `edgeStyle=orthogonalEdgeStyle;rounded=1;`
   - Enable auto-routing around shapes (libavoid / auto-route around shapes)
   - Avoid line crossings; use waypoints only when necessary
   - Minimum spacing between parallel connectors: 20–30 px

2. **Text & Labels**
   - Always set `whiteSpace=wrap;html=1;` on vertices
   - Prefer autosize or sufficient shape size so text does not overflow
   - Font size ≥14 pt (preferably 14–16)
   - Use consistent font (Helvetica / Arial)
   - Keep labels concise

3. **Layout**
   - Minimum gap between shapes: 40–60 px
   - Align shapes to grid
   - Use consistent sizing for same type of nodes
   - Group related elements visually (containers / swimlanes when appropriate)

4. **Style Consistency**
   - Solid lines for primary flow
   - Dashed lines for secondary / optional
   - Clear arrow heads
   - Sufficient contrast (avoid pure black text on dark fills)

## Recommended Style Strings

**Vertex (shape):**
```
rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=14;
```

**Edge (connector):**
```
edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;strokeWidth=2;endArrow=classic;
```

## Prompt Template for Generation

When asked to create a diagram, structure the output (or the internal generation) as follows:

```
Create a draw.io diagram of [description].

Requirements:
- Orthogonal connectors that automatically route around shapes
- Word wrap enabled on all nodes (whiteSpace=wrap;html=1)
- Text must fit inside shapes without overflowing
- Minimum 50 px spacing between nodes
- Clean alignment, no overlapping lines
- Font size 14–16 pt
```

## Post-Generation Checks

After generating XML or the diagram:

1. Verify all vertices have `whiteSpace=wrap;html=1`
2. Confirm edges use `orthogonalEdgeStyle`
3. Check that no text is longer than its shape width (increase width or enable autosize)
4. Ensure no connectors cross shapes unnecessarily

## Common Fixes

| Problem | Fix |
|---------|-----|
| Text overflows shape | Increase shape width/height or add `autosize=1` |
| Lines cross shapes | Force orthogonal + enable auto-route around shapes |
| Cluttered layout | Increase spacing, use Align / Distribute |
| Inconsistent look | Apply the same style string to all nodes of the same type |

## References

- Official draw.io MCP: https://www.drawio.com/mcp/
- Full guide: https://github.com/cuthbertnogood/drawio-diagrams-guide
