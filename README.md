# AI-Based Glacial Lake Detection, Monitoring & Change Analysis in the Kashmir Himalaya

**Live 3D Interactive Atlas:** [Launch the Kashmir Himalaya 3D Cryosphere Atlas](https://owais-geo.github.io/kashmir-glacial-lakes/)

A collaborative GeoAI cryosphere research project combining **10 m multi-sensor satellite fusion (Sentinel-2 + Sentinel-1 SAR + Copernicus GLO-30 DEM)**, **strict 5-fold watershed Spatial Cross-Validation**, **automated 2019–2026 annual monitoring**, **GlabTop subglacial overdeepening physics**, **editorial 300-DPI cartography**, and a **keyless 3D MapLibre GL JS research dashboard**.

**Authors:** Mohammad Owais & Dawar Raza

## Reference Data & Acknowledgement
All manually delineated glacial lake boundaries (155 lakes mapped at 1:10,000 scale across 1992–2024) and 10-factor GLOF susceptibility records are used and full attribution to **Dr. Irfan Rashid** (Head, Department of Geoinformatics, University of Kashmir) and S. D. R. Kashani:

> Rashid, I., & Kashani, S. D. R. (2025/2026). *Glacial lake dynamics (1992–2024) and GLOF susceptibility in the Kashmir Himalaya*. Zenodo Dataset: [https://doi.org/10.5281/zenodo.15051825](https://doi.org/10.5281/zenodo.15051825)

---

## Key Scientific Findings

### 1. Strict 5-Fold Watershed Spatial Cross-Validation (Zero Spatial Leakage)
All 155 lakes and 50 hard-negative mountain-shadow chips were grouped into 5 hydrologically separate watershed folds so every model was evaluated strictly on unseen Kashmir valleys.

| Tier | Model / Method | OOF IoU | F1 (Dice) | Precision | Recall | Hard-Neg Chips Triggered |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | Physics Baseline (NDWI + DEM Slope + Filter) | 0.8217 | 0.9021 | 0.9429 | 0.8647 | 13 / 50 |
| 2 | LightGBM (10-Band Optical + SAR + DEM) | 0.8469 | 0.9171 | 0.9301 | 0.9045 | 14 / 50 |
| 3 | SegFormer (`MiT-B2`, Vision Transformer) | 0.8531 | 0.9207 | 0.9141 | 0.9274 | 5 / 50 |
| 4 | CNN + Transformer Ensemble | 0.8679 | 0.9293 | 0.9150 | 0.9441 | 6 / 50 |
| **5** | **U-Net++ (`ResNet34`, 10-Band Champion)** | **0.8703** | **0.9307** | **0.9069** | **0.9557** | **6 / 50** |

* **Radar ranks #2 in Kashmir terrain:** Feature-gain analysis showed **Sentinel-1 SAR VV (15.6%)** was the second strongest predictor behind **MNDWI (17.7%)**, ahead of all individual optical bands.
* **Near-human area fidelity:** Across all 155 unseen lakes, U-Net++ achieved **Area R² = 0.9966** (`1,711.8 ha` AI vs. `1,690.2 ha` manual; **`+1.28%`** total difference).
* **100% detection on priority lakes:** The model detected **6/6 (100%) Ice-Contact Proglacial lakes** and **65/65 (100%) lakes >5 ha** (median IoU `0.9459`, median area error `3.0%` on lakes >20 ha).
* **Hard-negative audit:** Visual verification of the 6 triggered "empty" mountain chips revealed that 78% of false-positive area sat across the Sind and Rembiara divides on real glacial lakes outside the Jhelum-basin inventory boundary rather than topographic shadow noise.

### 2. Automated Post-2020 Monitoring (2019–2026)
Running the 5-fold U-Net++ ensemble across annual July–October composites showed `<1.1%` 8-year jitter on stable benchmark lakes (Gangabal, Nund Kol, Bhag Sar) while tracking continued ice-contact expansion beyond 2024:
* **Katar Nag (`KH_049`, Lidder):** `9.23 ha (2020)` to **`10.05 ha (2026)`** (`+8.9%` since 2020; crossing 10 ha).
* **Bramsar (`KH_151`, Vishav):** `4.43 ha (2020)` to **`5.47 ha (2026)`** (`+23.5%` since 2020).
* **Kundsar PGL (`KH_133`, Arin):** `2.13 ha (2020)` to **`2.34–2.60 ha (2025–2026)`**.
* *Methodological note:* 2019 anomalies reflect delayed seasonal lake-ice melt rather than physical drainage.

### 3. Future Expansion Physics & Downstream Exposure
* **GlabTop Shallow-Ice Bed Inversion:** Reconstructing ice-free beds from Copernicus GLO-30 DEM and GLIMS outlines identifies broad gentle-slope glacier tongues (`<12°`) and potential subglacial overdeepenings upstream of **Katar Nag (`257.9 ha` gentle tongue)**, **Chirsar/Bramsar (`~199 ha` shared Vishav catchment)**, and **Harnag (`187.3 ha`)**, whereas **Chiamar Sar (`5.8 ha`)** has minimal upstream room to expand—matching its recent stabilization. *(GlabTop thickness estimates carry ~±30% screening uncertainty.)*
* **Elevation-Gated Downstream Exposure (JRC GHSL 2025):** Within the local 10 km downstream zone below lake elevation, **Chiamar Sar (`36,507`)**, **Bramsar (`9,710`)**, **Chirsar (`6,867`)**, and **Katar Nag (`4,600`)** represent the highest immediate human exposure among ice-contact lakes. *(Radial elevation-gated buffers provide exposure screening, not hydraulic flood-routing inundation.)*

---

## Featured Visuals

### Regional Obsidian Glacial Lake Atlas
![Kashmir Dark Glacial Atlas](posters/01_kashmir_dark_glacial_atlas.png)

### GeoAI Scientific Validation Suite
![GeoAI Validation Board](posters/03_geoai_scientific_validation_board.png)

### Glacial Lake Fingerprints (650 × 650 m Metric Scale)
![Glacial Lake Fingerprints](figures/kashmir_lake_fingerprints_4x4.png)

### 3D Cirque Dioramas (Nund Kol & Gangabal · Katar Nag)
![Nund Kol 3D Cirque](figures/hero_3d_KH003_nundkol_sind.png)
![Katar Nag 3D Cirque](figures/hero_3d_KH049_katar_nag.png)

## Repository Structure

    index.html          # Unified 3D MapLibre GL JS + Chart.js Research Dashboard
    README.md           # Scientific methodology, metrics & visual showcase
    data/               # Validated GeoJSONs, 2019–2026 shorelines, physics & metrics JSON
    posters/            # 4 GeoAI & validation posters (300 DPI)
    figures/            # 650 m lake fingerprints poster + 4 fixed 3D basin dioramas
