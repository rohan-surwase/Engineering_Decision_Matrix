# Engineer's Decision Assistant

A single-file, offline-friendly tool for comparing engineering components (motors, PLCs, sensors, cables, bearings, or any custom category) side by side using a weighted decision matrix — and getting a clear, defensible recommendation out the other end.

Everything lives in one HTML file. No build step, no server, no account. Open it in a browser and it works; data is saved to `localStorage` so your work persists between visits.

## Quick start

1. Open `decision-assistant.html` in any modern browser.
2. Pick a **Category** in the left sidebar (Motors, PLC, Sensors, Cables, Bearings, or Custom).
3. Name your **Components** (the options you're comparing) — 2 or more.
4. Fill in **Specifications** for reference (voltage, power, price, etc. — varies by category).
5. In the **Decision Matrix**, set a **Weight** for each criterion (how much it matters) and a **1–10 rating** for each component on that criterion. 10 = excellent.
6. Everything below updates live: score bars, a recommended winner with reasons, radar/weight charts, pros & cons per component, and quick insights.

## Sections

| # | Section | What it does |
|---|---------|---------------|
| 01 | Components | Add/rename/remove the options you're comparing; ⭐ to pin a favorite |
| 02 | Specifications | Reference spec sheet, fields change based on category |
| 03 | Weigh & Rate | The core decision matrix — set weight (%) and rating (1–10) per criterion |
| 04 | Live Score | Weighted total score per component, sorted |
| 05 | Recommendation | The winner, its score, and why it won |
| 06 | Visual Comparison | Radar chart (weighted contribution) + weight distribution pie |
| 07 | Pros & Cons | Auto-generated per component based on where it leads/lags |
| 08 | Smart Insights | Fast callouts — best price, highest efficiency, etc. |
| 09 | Notes | Free text, autosaves as you type |

**Note on ratings:** a rating is always "how well it performs," 10 = best — regardless of what the criterion measures. A 9 on "Power Consumption" means it does *well* on that criterion (i.e. low draw), not that it consumes the most.

## History

Every time you start a **New Comparison**, the current one is saved to history (searchable, filterable by category, favoritable, deletable). Reopen any past comparison with **Open Again**.

## Import / Export

Available from the **☰** menu in the header (desktop shows these inline):

- **Import JSON** — load a previously exported comparison
- **Export JSON** — save the current comparison to re-import later or share
- **Export CSV** — matrix + scores, spreadsheet-friendly
- **Export PDF** — formatted report with matrix, recommendation, and pros/cons

### JSON import format

```json
{
  "category": "Motors",
  "components": [
    {
      "id": "mot_a",
      "name": "Siemens 1LE1",
      "favorite": true,
      "specs": { "Voltage": "400V", "Power": "7.5 kW" },
      "ratings": { "Price": 6, "Performance": 8 }
    }
  ],
  "criteria": [
    { "name": "Price", "weight": 20, "locked": false }
  ],
  "notes": "optional free text"
}
```

`components` and `criteria` are required; everything else has sensible fallbacks. `category` must match a known category name or it falls back to `Custom`.

Sample files to test with (also useful as templates for your own data):

- `sample-motors-comparison.json` — 3 motors, full 10-criteria set
- `sample-plc-comparison.json` — 3 PLCs, includes a locked criterion weight
- `sample-sensors-edgecase.json` — 2 components / 4 criteria, tests a minimal setup
- `sample-invalid-import.json` — deliberately missing required fields, tests the error message

## Data & privacy

All data is stored locally in your browser (`localStorage`). Nothing is sent anywhere. If your browser blocks local storage (e.g. some sandboxed previews), the app falls back to in-memory storage for that session — it'll say so under Notes.

## Browser support

Works in any modern evergreen browser (Chrome, Firefox, Safari, Edge). Responsive down to phone widths — the header actions collapse into a ☰ menu and tables switch to a card layout on small screens.

## Tech

Vanilla HTML/CSS/JS, no framework. Charts are hand-drawn on `<canvas>`. PDF export uses [jsPDF](https://github.com/parallax/jsPDF) loaded from CDN (`Export PDF` needs an internet connection; everything else works fully offline).
