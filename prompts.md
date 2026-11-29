# Prompt log

Every prompt given to the agent, in order. The Figma file is
`https://www.figma.com/design/NXhHM4hLhBctVmUqiWSH12` (node links below).

> The work in this repo was produced through the remote Figma MCP server
> (`https://mcp.figma.com/mcp`). To get the "MCP setup and use" points, re-run Prompts 1, 3 and 5
> in **VS Code + GitHub Copilot Chat (Agent mode)** with the Figma MCP server connected, and
> screenshot the tool calls (`#get_design_context`, `#get_variable_defs`, `#get_screenshot`).

---

## Prompt 0 — check the connection (VS Code)

```
#get_design_context
```
Expected: Copilot lists the Figma MCP tools. If nothing is listed, restart VS Code and sign in to Figma again.

---

## Prompt 1 — generate code from the unstructured design (v1)

```
Implement this Figma frame as a single static page in plain HTML + CSS (no frameworks, no Tailwind):
https://www.figma.com/design/NXhHM4hLhBctVmUqiWSH12?node-id=2-2

Use get_design_context and get_screenshot for the frame. Put the result in v1/index.html and
v1/styles.css. Match the design at 1440px wide. Do not invent content that is not in the design.
```

Tool calls made: `get_design_context(nodeId 2:2)` → 118 absolutely positioned nodes, raw hex values,
no components. Result: [`v1/`](v1/index.html).

---

## Prompt 2 — build the design system in Figma (design improvement, iteration 1)

```
In the same Figma file, rebuild the landing page as a proper design system:
1. Variable collections: Primitives (hidden), Color (semantic aliases), Spacing, Radius, Typography.
   Give every variable a scope and WEB code syntax var(--name).
2. Text styles bound to the typography variables, one effect style for the card shadow.
3. Components with variants: Button (Variant × State), Badge, NavLink, FeatureListItem,
   FeatureCard (Icon tone), PricingCard (Style), MemberRow, SectionHeader — all Auto Layout,
   all fills/padding/gaps/radii bound to variables, text exposed as component properties.
4. Compose the page on "v2 — After" from instances only, Auto Layout everywhere, semantic layer names.
```

Result: page `v2 — Design system` (components) and `v2 — After` (node `7:2`).

---

## Prompt 3 — generate code from the structured design (v2)

```
Implement this Figma frame as a static page in plain HTML + CSS:
https://www.figma.com/design/NXhHM4hLhBctVmUqiWSH12?node-id=7-2

Use get_design_context, get_variable_defs and get_screenshot.
- Put every Figma variable into v2/tokens.css as CSS custom properties with the exact names from
  their code syntax; never hard-code a color, size or spacing value in styles.css.
- One CSS class per Figma component (Button, Badge, NavLink, SectionHeader, FeatureCard,
  PricingCard, FeatureListItem, MemberRow); variants become modifier classes; State=Hover → :hover.
- Use semantic HTML (header, nav, main, section, h1–h3, ul/li, a).
- Auto Layout → flexbox/grid. Make it responsive down to 390px.
```

---

## Prompt 4 — fix what still confused the agent (iteration 2)

Issues found in Prompt 3's output, fixed in Figma before the final generation:

```
In the Figma file:
- Replace the Avatar and Check dot ellipses with frames using radius/full — they are exported as SVG
  image assets instead of CSS circles.
- Set Button main components to hug their label (they were fixed 160px wide → w-[160px] in code).
- FeatureCard: hug height instead of fixed 264px; in the page, Feature grid and Plans fill the
  content width and their cards are FILL.
- Keep Button instances inside PricingCard at FILL width.
Then call get_design_context on node 7:2 again and update v2/ only where the output changed.
```

Result: [`v2/`](v2/index.html) — 0 image assets, no fixed widths on buttons or cards.

---

## Prompt 5 — reverse direction (bonus): code → Figma

```
Send the coded page v2/index.html back to Figma as editable layers on the page
"v3 — From code (reverse)". Keep the DOM structure: one Auto Layout frame per flex/grid container,
layer names from the CSS class names. Then audit the result: Auto Layout coverage, components,
variable bindings, text styles, generic layer names.
```

The connector used here had no `generate_figma_design`/`html_to_figma` tool, so the agent captured
the rendered DOM (computed styles + flex/grid data) in a browser and rebuilt it with `use_figma`.
In VS Code, Copilot can use the Figma server's "send UI to Figma" capture instead — try that first.
Result: node `10:2`.
