# AI-Based Glacial Lake Detection, Monitoring & Change Analysis in the Kashmir Himalaya (1992–2024)

**Track B — Cartography, 3D Terrain Visualization & Interactive Web-GIS Dashboard**

> **Live Interactive 3D Dashboard:** [Launch the Kashmir Himalaya 3D GLOF Monitor](https://owais-geo.github.io/kashmir-glacial-lakes/)  
> *(Free & open-source: MapLibre GL JS + AWS Terrarium 3D DEM + Chart.js on GitHub Pages)*

---

## Project Overview

This repository hosts the Track B scientific visualization, cartography, 3D terrain renders, and interactive 3D web dashboard for a 2-person research study monitoring **155 glacial lakes** across the Kashmir Himalaya from 1992 to 2024 (6 ice-contact proglacial, 17 unconnected proglacial, and 132 distant glacial-origin lakes, plus 10 GLOF susceptibility parameters).

### Shared Technical & Visual Standards (Track A ↔ Track B)
* **Coordinate Systems:** `EPSG:32643` (UTM Zone 43N) for metric Python analysis & static cartography; `EPSG:4326` (WGS 84) for web GeoJSON layers.
* **Universal Join Key:** All lakes link on standardized `lake_id` (`KH_001` – `KH_155`).
* **Obsidian Editorial Palette:** Background `#0B0F19` · Baseline / Low–Med Risk `#38BDF8` (Ice Cyan) · Expansion / High–Very High Risk `#FF2A85` (Electric Coral) · AI Model Overlay `#FACC15` (Solar Gold) · Glacier Outlines `#E2E8F0` (25% opacity).

---

## Static Editorial Cartography (300 DPI)

### 1. Regional Kashmir Himalaya GLOF Risk Overview
All 155 mapped glacial lakes scaled by 2024 surface area over dark Himalayan hillshade (`EPSG:32643`).

![Kashmir Himalaya GLOF Risk Overview](./figures/kashmir_glof_overview_map.png)

### 2. Glacial Lake Fingerprints (Top 16 Fastest-Expanding Lakes)
Small-multiples 4×4 comparison ranked by 32-year percentage growth, locked to an identical **650 m × 650 m** metric frame so true physical scale is preserved across every lake.

![Glacial Lake Fingerprints 4x4 Poster](./figures/kashmir_lake_fingerprints_4x4.png)

---

## 3D High-Hazard Basin Hero Renders (300 DPI)

Rendered in Python (`EPSG:32643`) using AWS Terrarium DEM tiles with 1.45× relief exaggeration and draped vector shorelines.

| Katar Nag (`KH_049`) — Lidder Basin | Chirsar (`KH_149`) — Vishav Basin |
| :---: | :---: |
| ![Katar Nag 3D Render](./figures/hero_3d_KH049_katar_nag.png) | ![Chirsar 3D Render](./figures/hero_3d_KH149_chirsar.png) |
| **Bramsar (`KH_151`) — Vishav Basin** | **Nund Kol & Gangabal (`KH_003`) — Sind Basin** |
| ![Bramsar 3D Render](./figures/hero_3d_KH151_bramsar.png) | ![Nund Kol 3D Render](./figures/hero_3d_KH003_nundkol_sind.png) |

---

## Repository Structure

```text
├── index.html                           # Live 3D Web-GIS Dashboard (MapLibre GL JS + Chart.js)
├── data/
│   └── kashmir_lakes_master_web.geojson # Standardized 155-lake inventory (EPSG:4326)
└── figures/                             # Publication-ready 300 DPI posters & 3D hero renders
