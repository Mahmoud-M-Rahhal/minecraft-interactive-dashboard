# Minecraft Interactive Mob Dashboard

An interactive, browser-based data visualization for exploring and comparing Minecraft mobs. Mob attributes are loaded from a CSV dataset, organized into a hierarchical tree, and compared on a scatter plot, all rendered with D3.js.

## Features

- **Hierarchical mob tree.** Mobs are grouped by behavior type (Peaceful, Hostile, Conditional), then by spawn behavior, then by reproductive requirement. Each branch is laid out with `d3.tree()`, and leaf depth is scaled by each mob's max damage.
- **Encoded mob glyphs.** Each mob is drawn as a circle sized by health points and a star sized by max damage. Circle color reflects behavior type.
- **Compare view.** Clicking a mob in the tree adds it to a scatter plot of health points (x) against max damage (y). Clicking again removes it. The lineage from each selected mob back to the root is highlighted in the tree.
- **Rich tooltips.** Hovering a mob shows its health, damage, reproductive requirement, debut date, and Minecraft version.
- **Data cleaning.** Text fields are trimmed, and numeric fields are coerced with safe defaults before rendering.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Visualization | D3.js v7 (loaded from CDN) |
| Logic | Vanilla JavaScript (ES2015+) |
| Structure | HTML5 |
| Styling | CSS3 with a custom Minecraft font and animations |
| Data | CSV (`Data/Mobs.csv`) |

There is no build step and no package manager. The project is a static site.

## Project Structure

```
.
├── index.html        # Page layout and containers for the tree and scatter plot
├── dashboard.js      # Data loading, tree and scatter rendering, and interactions
├── style.css         # Styling, font, and layout
├── Data/
│   └── Mobs.csv      # Mob dataset (ID, name, behavior, health, damage, version, ...)
├── Images/           # Logo and background images
└── Fonts/            # Minecraft-style font
```

## Getting Started

### Prerequisites

- A modern web browser with internet access (D3 is loaded from `d3js.org`).
- A local static file server. Browsers block `fetch` requests for local CSV files opened directly with `file://`, so serving the folder is required.

### Run Locally

From the project root, start any static server. For example, with Python:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

## Dataset

`Data/Mobs.csv` has the following columns:

| Column | Description |
| --- | --- |
| `ID` | Unique row identifier |
| `name` | Mob name |
| `behaviorTypes` | `Peaceful`, `Hostile`, or `Conditional` |
| `spawnBehavior` | How the mob spawns (for example, `Random`, `On Load`, `Player Summoned`) |
| `healthPoints` | Health points |
| `maxDamage` | Maximum damage the mob can deal |
| `debutDate` | Date the mob was added to the game |
| `minecraftVersion` | Version in which the mob was added |
| `reproductiveRequirement` | Requirement for breeding; blank if none |

To add a mob, append a row with the same columns. The dashboard rebuilds the tree and scatter plot automatically on load.

## How It Works

1. `dashboard.js` loads `Data/Mobs.csv` with `d3.csv`.
2. Records are cleaned and numeric fields are coerced.
3. Records are grouped with `d3.group` into a three-level hierarchy and converted to a tree.
4. `d3.tree()` computes the layout. Leaf nodes are offset horizontally by `maxDamage`.
5. Links, glyphs, and labels are drawn in an SVG. Click and hover handlers manage selection and tooltips.
6. Selected mobs are plotted on a scatter plot with linear axes for health and damage.

## Possible Improvements

- Add filtering by behavior type, version, or spawn behavior.
- Replace the CDN dependency with a locally bundled copy of D3.
- Add automated tests for the data-cleaning and hierarchy-building logic.
