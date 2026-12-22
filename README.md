# ECO346-LAB-FA24-BED-096

ECO346 Lab Exam (Fall 2026), Data Visualization Techniques for Economists, Section B.
**Student:** FA24-BED-096 (N = 96)
**World change:** W2 (N even), another projection: Robinson
**District change:** D3 (N mod 3 = 0), no weights
**Focus country (k = 96):** Italy (`ITA`) | **Focus district (k = 96):** Tharparkar (code 327)

## Repository structure

* `code/lab.py`: Python script (reads every file from the course repository, makes all numbers and figures)
* `figures/`: `w2_equal_earth_vs_robinson.svg`, `d3_weighted_vs_unweighted.svg`
* `README.md`: numbers and written answers

---

## Q13. W2: Robinson projection

Equal Earth is EPSG:8857, Robinson is ESRI:54030. Both maps use the same palette and the same color-scale limits (0 to 38% of GDP). Gray = no data. Antarctica is excluded.

![Equal Earth vs Robinson](figures/w2_equal_earth_vs_robinson.svg)

### Continent share of area (%), Antarctica excluded

| Continent | Equal Earth | Robinson |
| --- | ---: | ---: |
| Africa | 22.2 | **19.2** |
| Asia | 23.1 | 21.9 |
| Europe | 17.1 | **20.7** |
| North America | 18.1 | 20.9 |
| Oceania | 6.3 | 5.7 |
| Seven seas (open ocean) | 0.0 | 0.0 |
| South America | 13.2 | 11.5 |

### Focus country: Italy

* Area in Equal Earth: 315,096 km2. Area in Robinson: 314,192 km2.
* **Ratio of Robinson area to Equal Earth area: 1.00**
* (For reference, Pakistan's ratio would be 0.91.)

### Result compared with my prediction (max 100 words)

Half right. Africa's share fell from 22.2% to 19.2% in Robinson, as predicted, and Europe rose from 17.1% to 20.7%. I was wrong about Italy: its Robinson/Equal Earth area ratio is 1.00, not larger. I missed that Robinson's area distortion is close to zero near 40-45 degrees north and grows towards the poles, while the tropics are squeezed. Chapter 7 idea: no flat map preserves everything, so compromise projections trade distortions, and the size of the area distortion depends on latitude.

---

## Q14. D3: No weights

District shares of households with `hh_inc_remit_for > 0`, computed as a simple count (no `hhweight`), mapped with five Fisher-Jenks classes beside the weighted Assignment 4 map. Projection: Albers equal-area conic (lat1 24, lat2 36, lon0 70). Gray = not surveyed (Gilgit-Baltistan, Azad Jammu and Kashmir, five Balochistan districts). Black dot = fewer than 50 households.

![Weighted vs unweighted](figures/d3_weighted_vs_unweighted.svg)

### Numbers

* Focus district: **Tharparkar**, 131 households
* **Unweighted share: 0.0%** (weighted share: 0.0%)
* **Unweighted Fisher-Jenks class: 1** (1 = lowest), same as the weighted class
* Unweighted Fisher-Jenks upper bounds: 3.3, 8.5, 17.3, 28.8, 42.5 (weighted: 2.7, 8.4, 15.8, 25.9, 37.7)
* Districts with a share of exactly zero: 43 (weighted: 43)
* Districts per class: unweighted 76, 23, 17, 7, 3; weighted 71, 28, 16, 6, 5
* Districts that change class: 12. Correlation between weighted and unweighted shares: 0.994

### Result compared with my prediction (max 100 words)

Right. Tharparkar's unweighted share is 0.0%, the same as its weighted share, and its class stays 1. Weights are positive, so a weighted share of zero means every sampled household reports nothing, and the unweighted share must be zero too. Elsewhere weights matter little: 12 districts change class and the top break moves from 37.7 to 42.5. Chapter 7 idea: weights and sample size move estimates and class breaks, but cannot turn a zero into a positive share.
