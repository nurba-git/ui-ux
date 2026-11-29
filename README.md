# Studyloop — design-to-code with the Figma MCP server

UI/UX assignment: design a landing page in Figma, generate HTML/CSS from it through the
Figma MCP server, compare, improve the design, regenerate, and send the code back to Figma.

**Figma file:** https://www.figma.com/design/NXhHM4hLhBctVmUqiWSH12

| Figma page | What it is |
|---|---|
| `v1 — Before (unstructured)` | Frame `Desktop - 1` (2:2): absolute positions, raw hex colors, default layer names, no components |
| `v2 — Design system (tokens + components)` | 5 variable collections (96 variables), 17 text styles, 1 effect style, 8 component sets |
| `v2 — After (landing page)` | Frame `Landing page` (7:2): instances only, Auto Layout, every fill bound to a variable |
| `v3 — From code (reverse)` | Frame `page (from code)` (10:2): the coded v2 page brought back as editable layers |

## Repository

```
v1/            code generated from the unstructured frame (absolute positioning, raw hex)
v2/            code generated from the design-system frame
  tokens.css   all Figma variables as CSS custom properties (same names as the Figma code syntax)
  styles.css   one class per Figma component; hover = State=Hover variant; responsive breakpoints
screenshots/   design-*.png (Figma renders) and code-*.png (headless Chrome, 1440px and 390px)
prompts.md     every prompt, in order
report.html    the report: before/after screenshots, difference tables, iteration log, conclusions
```

Open `v1/index.html` or `v2/index.html` directly in a browser — no build step.

To re-render the screenshots:

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --hide-scrollbars --window-size=1440,2425 --screenshot="$PWD\screenshots\code-v2-desktop.png" "file:///$($PWD -replace '\\','/')/v2/index.html"
```
