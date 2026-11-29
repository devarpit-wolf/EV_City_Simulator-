# EV City Simulator

A browser-based **digital twin for electric two-wheelers** and battery swapping. Change a city's assumptions, run the simulation, see where swap demand outruns station capacity, then place stations virtually and compare the result against the baseline.

It is a single self-contained HTML file with no build step, no framework and no backend.

![EV City Simulator dashboard](screenshots/01-dashboard.png)

> **Data disclaimer:** All zones, weights and station locations are **synthetic and illustrative**. They are not Battery Smart (or any operator's) operational data. Every output is an estimate based on the stated assumptions.

---

## Table of contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Walkthrough with screenshots](#walkthrough-with-screenshots)
- [Inputs](#inputs)
- [How the simulation works](#how-the-simulation-works)
- [Project structure](#project-structure)
- [Tech notes](#tech-notes)
- [Known limitations](#known-limitations)
- [Ideas for next steps](#ideas-for-next-steps)

---

## What it does

| Feature | Description |
|---|---|
| **Scenario controls** | Seven inputs: fleet size, number of stations, daily distance, battery range, peak multiplier, adoption growth and station capacity. |
| **KPI strip** | Estimated swaps/day, network capacity/day, utilisation, unmet demand/day and overloaded stations. |
| **Schematic Delhi map** | 14 demand zones shaded by demand density, with each station coloured by load. |
| **Hourly demand vs capacity** | A 24-hour demand profile with morning and evening peaks against average hourly capacity. |
| **Station recommendations** | Ranks the 3 best new locations by re-running the simulation for every candidate cell. |
| **Virtual stations** | Add recommended stations with one click and compare against the baseline. |
| **Pressure points by zone** | Zones sorted by demand ÷ capacity, flagged OK, Tight or Shortage. |
| **Responsive and themed** | Works on phones, and follows the system light or dark theme. |

---

## Quick start

No installation is needed.

**Option 1: open the file**

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

**Option 2: serve it locally**

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

The page loads two fonts (Bricolage Grotesque and IBM Plex Sans) from Google Fonts. Offline, it falls back to system fonts and everything else works unchanged.

---

## Walkthrough with screenshots

### 1. Set the scenario and run

The left panel holds the assumptions. The defaults model 50,000 EVs, 100 stations, 45 km/day, an 80 km usable range, a 1.5× peak, 20% growth and 350 swaps per station per day. Press **Run simulation** to recompute everything.

![Dashboard with default scenario](screenshots/01-dashboard.png)

With the defaults the network is at **96% utilisation**, with **3,360 unmet swaps/day** and **40 of 100 stations overloaded**.

### 2. Stress the network

Raise the fleet to 80,000 EVs, growth to 40% and the peak multiplier to 2.2× to see the system saturate. Demand reaches 180% of capacity and almost every station turns red.

![Stress scenario](screenshots/02-stress-scenario.png)

### 3. Read the map

Each dot is a station: **green** is under 80% load, **amber** is 80–100%, **red** is overloaded. Large translucent circles are demand zones. Their opacity tracks demand density, and their colour turns amber or red when zone demand approaches or exceeds local capacity. Hover a station for its exact load.

![Map with virtual stations](screenshots/04-map.png)

The **blue** dots are virtual stations added by the user. In this shot, three were added at the top recommended spots (Noida border, Mayur Vihar and Rohini).

### 4. Add virtual stations and compare

The **Recommended station locations** table lists the three best candidates and how many unmet swaps/day each would remove. Click **Add virtually** to drop one on the map. The KPIs, charts and comparison update immediately.

![Recommendations table](screenshots/06-recommendations.png)

After adding three stations in the default scenario:

![Before and after with virtual stations](screenshots/03-virtual-stations.png)

| Metric | Baseline | With 3 virtual stations | Change |
|---|---:|---:|---:|
| Stations | 100 | 103 | +3 |
| Capacity/day | 35,000 | 36,050 | +1,050 |
| Unmet demand/day | 3,360 | 2,566 | **−794** |
| Overloaded stations | 40 | 37 | **−3** |
| Unmet share | 10.0% | 7.6% | −2.4 pts |

Improvements are shown in green. Use **Remove virtual stations** to reset.

### 5. Check the hourly profile

Bars show estimated swaps per hour. They turn red when demand in that hour exceeds average hourly capacity (the dashed green line). The morning peak around 9:00 and the evening peak around 18:30 scale with the peak multiplier.

![Hourly chart and scenario comparison](screenshots/05-hourly-and-comparison.png)

### 6. Find pressure points by zone

Zones are ranked by demand ÷ capacity. The table below is from the stress scenario, where four zones are in **Shortage** and two are **Tight**.

![Zone pressure table](screenshots/07-zone-pressure.png)

### 7. Dark mode and mobile

The UI follows the system colour scheme and collapses to a single column on narrow screens.

| Dark mode | Mobile (390 px) |
|---|---|
| ![Dark mode](screenshots/08-dark-mode.png) | ![Mobile layout](screenshots/09-mobile.png) |

---

## Inputs

| Input | Default | Meaning |
|---|---:|---|
| Total electric vehicles | 50,000 | Fleet size in the city today. |
| Swapping stations | 100 | Number of stations (5–400). Changing this regenerates station positions. |
| Average daily distance (km) | 45 | Distance an average EV covers per day. |
| Usable battery range (km) | 80 | Distance per full battery. |
| Peak-demand multiplier (×) | 1.5 | How much sharper the morning and evening peaks are. |
| EV adoption growth (%) | 20 | Growth applied to the fleet before computing demand. |
| Swaps per station per day | 350 | Daily capacity of one station. |

---

## How the simulation works

All logic lives in the `<script>` block of `index.html`.

1. **Demand.**
   `swaps per EV per day = daily distance ÷ usable range`
   `total swaps/day = EVs × (1 + growth%) × swaps per EV`
   With the defaults: 50,000 × 1.2 × (45 ÷ 80) = **33,750**.
2. **Zones.** Total demand is split across 14 Delhi zones in proportion to a synthetic weight per zone (for example Shahdara 1.5 and Najafgarh 0.7).
3. **Stations.** Stations are generated deterministically (seeded random generator). They cluster around zones in proportion to zone weight^1.6, with some jitter, so results are reproducible.
4. **Reach.** A station serves a zone if it lies within a radius of 17 map units. Demand is shared among reachable stations using inverse-distance weights, `1 / (distance + 3)`.
5. **Uncovered zones.** If no station is in reach, the nearest station serves a reduced share (`min(1, R ÷ distance) × 0.5`). The rest counts as unmet.
6. **Unmet demand.** The sum of load above capacity at each station, plus demand from uncovered zones.
7. **Hourly profile.** A base curve (low overnight, higher by day) plus two Gaussian peaks at 9:00 and 18:30, scaled by the peak multiplier and normalised so it sums to the day's total.
8. **Recommendations.** The map is scanned on a grid of about 400 candidate cells. For each one, the simulation is re-run with a station placed there, and the drop in unmet demand is its score. The top three are shown, at least 10 map units apart.

---

## Project structure

```
ev-city-simulator/
├── index.html        # the whole app: HTML, CSS and JS
├── README.md
└── screenshots/      # images used in this README
```

---

## Tech notes

- Vanilla JavaScript, with SVG rendering for the map and chart. No dependencies.
- Theming uses CSS custom properties, with a `prefers-color-scheme: dark` override and optional `data-theme="light|dark"` on `<html>`.
- Layout uses CSS grid and respects iOS safe-area insets.
- Core functions: `genStations(n)`, `sim(params, extraStations)`, `hourly(params, total)`, `render()`.
- Clicking **Run simulation** re-reads all inputs and clears any virtual stations.

---

## Known limitations

These are properties of the current model, worth knowing before reading too much into the numbers.

- **Synthetic data.** Zone positions and weights, and station placement, are invented for illustration.
- **Schematic map.** Coordinates are on a 100×80 canvas. They do not represent real geography or distances.
- **Demand ÷ capacity by zone** counts every station in reach at full capacity, even when a station is shared with neighbouring zones. Zone ratios can therefore look healthier than station-level loads.
- **Saturated networks.** When almost every station is already overloaded (as in the stress scenario), a new station absorbs demand but is itself overloaded. The unmet figure still drops, but the *overloaded stations* count can go up, for example 97 of 100 becoming 100 of 103.
- **Average-capacity hourly chart.** The capacity line is daily capacity ÷ 24, so it ignores that stations cannot bank unused capacity from quiet hours.
- **Siting is geometric only.** Recommendations ignore road access, land use, grid connection and battery inventory.

---

## Ideas for next steps

- Replace synthetic zones and stations with real data (CSV or GeoJSON import).
- Add a real map layer (for example Leaflet or MapLibre).
- Model battery inventory and charging time per station, not just swap counts.
- Allow dragging virtual stations to custom positions.
- Export scenarios and comparisons as CSV or PDF.
- Save and load scenarios from the URL hash for easy sharing.
