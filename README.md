# Middle-Age-Paleogeography
This package reconstructs 1.8-0.8 Ga anorthosites, A-type granites and HT-UHT metamorphic rocks to their formation-age positions and quantifies their distance to subduction zones in Zhu et al., Earth-Science Reviews, 2026 ([10.1016/j.earscirev.2026.105800](https://doi.org/ 10.1016/j.earscirev.2026.105800)). 

This folder contains three scripts that reconstruct the samples in all_data_compiled.xlsx to their positions at the time they formed, using the Cao et al. (2024) plate model, and then 
(1) export the reconstructed positions and related quantities to Excel (export_paleo.py), and 
(2) plot them on paleogeographic maps (Fig6_8_paleo_map.py and FigS_individual.py)

All three use shared functions in config_paleomap.py and folder paths in paths.py, so these two files must be in the same folder as the scripts.

--------
# 1. Setup
--------

Python 3.11 with these packages (versions used for the figures in brackets):
  gplately (2.0.0), pygplates (1.0.0), plate-model-manager (1.3.2), cartopy (0.25.0),
  matplotlib (3.11.1), pandas (3.0.5), numpy (2.4.6), scikit-learn (1.9.1), openpyxl (3.1.5)

Steps:
  1. Put all_data_compiled.xlsx in a folder called Data/ next to the scripts.
  2. Create a folder called Figures/ next to the scripts (for saved figures).
  3. Edit paths.py so that proj_path points to the folder holding the scripts
     (data_path = proj_path + 'Data/', fig_path = proj_path + 'Figures/').
  4. Run a script from that folder, e.g. export_paleo.py

Plate model: "Cao2024" (Cao et al., 2024, 1.8 Ga - present). Some figure scripts can also be
switched to "Muller2025" with the model_name setting.

------------------------------------
# 2. Input Data
------------------------------------

The data used for plotting are in all_data_compiled.xlsx.
Three sheets, one per rock type. 
Columns used by the scripts:

|Sheet         |Rows| Columns used | 
|--------------|----|------------------------------------------|
|anorthosite   | 81 | name, age_ma, latitude, longitude, area |
|atype       |   116 | name, age_ma, latitude, longitude, area|
|HT-UHT      |    58 | name, age_ma, latitude, longitude, t_p, cato|

| Field | Description |
|-------|-------------|
| `name` | Sample number, used as the label on maps and plots. |
| `age_ma` | Formation age (Ma). |
| `latitude` | Present-day latitude (decimal degrees). Samples without a location are skipped. |
| `longitude` | Present-day longitude (decimal degrees). |
| `area` | Outcrop area (km²) of anorthosites / A-type granites; determines symbol size (< 1,000, 1,000–5,000, or > 5,000 km²). Blank values are plotted as open symbols. |
| `t_p` | Thermal gradient T/P (°C/GPa), calculated as T (°C) / P (GPa); determines the colours of HT-UHT symbols. |
| `cato` | HT-UHT category: `HUHT` = ultrahigh-temperature (plotted as a star); `HAG` = high-T/P amphibolite-granulite facies (plotted as a circle). |

--------------------------------
# 3. How Samples Are Reconstructed
--------------------------------

Plate ID: each sample is assigned to the plate whose static polygon contains its present-day
location (gplately.Points).

Position at time of formation: each sample is rotated with its plate's rotations from the present
to its own age (age_ma, rounded to 1 Myr).

Oldest rotation of each plate (plate_max_rotation_ma): the oldest time in any rotation sequence
in which that plate is the moving plate, read from the model's rotation files.
Some samples are older than their plate's oldest rotation. When the map scripts read the data
with get_clean_data (config_paleomap.py):
  - older than the plate's oldest rotation by more than 100 Myr -> sample removed from the maps
  - older by up to 100 Myr -> plotted at its position at the plate's oldest rotation, and placed
    in the map panel for that time
  - otherwise -> plotted at its own age (recon_time = age_ma)
(The capping only matters when samples are plotted at their own age, as in
new_FigS_indi_combine.py; new_Fig6_8_paleo_map.py normally reconstructs all samples to one
map time.)
The removed and capped samples are listed (by name) in the console when a map script runs.
export_paleo.py does not remove anything; it reports the check in rotation_exceeds_age.

----------------------
# 4. export_paleo.py
----------------------

Purpose: one table per rock type with reconstructed positions and distances.

Output: Data/exported_file.xlsx, sheets "Anorthosites", "A-type granites",
"HT-UHT rocks". All input columns are kept and these are added:

| Field | Description |
|-------|-------------|
| `plate_id` | Tectonic plate on which the sample is located (blank if no location is available). |
| `plate_max_rotation_ma` | Oldest rotation time available for that plate (Ma). |
| `rotation_exceeds_age` | `True` if the plate's rotation model extends back to `age_ma`; `False` if the sample is older than the plate's oldest available rotation, or if no location is available. |
| `reconstructed_lon` | Reconstructed longitude at `age_ma` (decimal degrees). |
| `reconstructed_lat` | Reconstructed latitude at `age_ma` (decimal degrees). |
| `dist_subduction_km` | Distance to the nearest subduction zone at `age_ma` (km). |

-------------------------
# 5. Fig6_8_paleo_map.py
-------------------------

Purpose: main-text maps (Figures 6-8): paleomaps of the samples of one age range reconstructed to a single time,
and a present-day overview of all samples (Figure S1).

Choose the map with  set = set1 ... set5  near the bottom of the script:

 | Set | Map time | Samples shown | Projection |
|-----|----------|---------------|------------|
| `set1` | 0 Ma | 800–1800 Ma | Mollweide, centred on 140°E (present-day overview) |
| `set2` | 1000 Ma | 900–1100 Ma | Orthographic, centred on 140°E, 0°N |
| `set3` | 1350 Ma | 1300–1400 Ma | Orthographic, centred on 125°W, 15°N |
| `set4` | 1500 Ma | 1400–1600 Ma | Orthographic, centred on 125°W, 15°N |
| `set5` | 1650 Ma | 1600–1700 Ma | Orthographic, centred on 125°W, 15°N |

A sample is included when (lower age) < age_ma <= (upper age).

### Options of `plot_paleo_map`

The following options can be adjusted in the function call at the bottom of the script.

| Option | Value | Description |
|--------|-------|-------------|
| `if3plot` | `1` | Three panels: (A) anorthosites, (B) A-type granites, and (C) HT-UHT rocks, with one combined legend. Use with `set1`. All samples are read directly from `all_data_compiled.xlsx`, without checking plate-rotation coverage. |
| `if3plot` | `0` | Four panels (2 × 2) for a paleomap: top-left shows the plate reconstruction only (continents, coastlines, plate boundaries, and subduction zones at the map time); the remaining panels show anorthosites, A-type granites, and HT-UHT rocks, each with its own legend. Samples are read using `get_clean_data`; samples more than 100 Myr older than their plate's oldest available rotation are excluded (Section 3). |
| `own_age` | `0` | Reconstruct every sample to the map time (used for Figures 6–8). |
| `own_age` | `1` | Reconstruct every sample to its own formation age. |
| `plot_label` | `1` | Display sample numbers next to the symbols. |
| `iflegend` | `1` | Display legends and the T/P colour bar. |
| `ifsavefig` | `1` | Save the figure to `Figures/new_Fig6_paleo_map_<map time>.png` at 300 dpi. |
| `ifshow` | `1` | Display the figure on screen. |

The number of samples of each rock type in the chosen age range is printed in the console.
Symbols are the same as in new_FigS_indi_combine.py (section 6).
The plume stars of Figures 6-8 are not drawn by this script; their positions are listed in
section 4 (plumes_loc in config_paleomap.py).

---------------------------
# 6. FigS_individual.py
---------------------------

Purpose: paleogeographic maps through time, with ALL THREE rock types in every panel.

Layout: 5 rows x 2 columns, 50-Myr windows (panel A = first window, ... J = last). 
Mollweide projection centred on 140 E. 
Each sample is plotted at its
position at its own age (section 3). 
Choose the half with:
-   period = 'old'    -> 1800-1300 Ma
-   period = 'young'  -> 1300-800 Ma

Other settings: 
- model_name     "Cao2024" (default) or "Muller2025"
- export_counts  True -> also write the number of samples of each rock type in each window to
                 Data/counts_indi_combine_<start>_<end>.xlsx (columns: window, map time,
                 Anorthosites, A-type granites, HT-UHT rocks, of which UHT (HUHT), Total).
                 Samples are counted exactly as on the maps (by the time they are plotted at,
                 with a location).

- Symbols: anorthosites = blue squares, A-type granites = violet diamonds (both sized by area; open
symbol = no area data); HT-UHT = circles (HAG) and stars (HUHT), coloured by T/P (0-2500 deg C/GPa,
blue-white-red). Sample numbers are shown next to the symbols.

---------------
# 7. References
---------------

Plate model: 
Cao, X., Collins, A.S., Pisarevsky, S., Flament, N., Li, S., Hasterok, D. and
Müller, R.D. (2024), Earth's tectonic and plate boundary evolution over 1.8 billion years,
Geoscience Frontiers, 15, 101922 ("Cao2024" in plate-model-manager / GPlately).

Software: GPlately and pyGPlates (EarthByte group); plate-model-manager.
