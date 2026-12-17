# Morton Millworks CNC toolbox

Free browser tools for CNC and woodworking shops, built at Morton Millworks for our own use and polished enough to share.

Open `morton-millworks-toolbox.html` to see the tools and pick one. Nothing to install, no account, and nothing is uploaded. Each tool is one self-contained file, so you can save any of them on its own:

| File | What it does |
|---|---|
| `bit-profile-lab.html` | Stack cutters, see the profile they leave, get centerlines and depths. |
| `vcarve-inlay-fit.html` | Pocket and plug numbers for a tight V-carve inlay. |
| `dovetail-joint-vectors.html` | Matched tab and notch vectors for dovetail drawer boxes. |
| `shelf-layout-builder.html` | Shelf unit layout, 3D view, sheet nesting, DXF and SVG parts. |
| `gear-train-builder.html` | Spoked spur gear trains for plywood, live simulator, DXF and SVG gears. |
| `twist-and-turning-designer.html` | 4th axis turned profiles with multi-start twists, 3D view, unwrapped DXF and STL. |

## Project codes
Each tool shows a short project code at the bottom of the page that updates as you work. Copy it to save a project and paste it back later to restore everything you set. Codes carry settings only, and each starts with the tool it belongs to.

## Using it in the shop or online
Put the folder anywhere: a USB stick, a shared drive, a shop server, or a web host. The page links to the tools by file name, so keep them in the same folder. To use a hosted copy, put each tool's web address in the list at the top of the page's script.

## Adding a tool
Drop its file in the folder and add one line to `TOOLS` at the top of the script in `morton-millworks-toolbox.html`. To show an optional support note, set `DONATE_URL` in the same place.

## Notes
These tools check nothing about strength, span or load. Cut a scrap test before you trust any fit. Tool and part numbers are labels only, and nothing here is affiliated with any tool maker.

PolyForm Perimeter License 1.0.0. Free to use, change and share, but not to sell or repackage as a competing product. See `LICENSE`.
