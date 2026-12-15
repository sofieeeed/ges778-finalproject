---
title: Technical notes
author: Sofia Dominesey
date: 2026-12-14
---


## Data
- **Basemap:** Mars Viking Global Color Mosaic, 925 m (USGS Astrogeology) 
  — [https://astrogeology.usgs.gov/search/map/mars_viking_global_color_mosaic_925m]
  - NOT in the GitHub repo. Download it and save it as `data/Mars_Viking_ClrMosaic_global_925m.tif` before running anything.
- **Basin points:** `data/ranked_basins.csv`
  - Derived from Goudge et. al (2016) (https://doi.org/10.1029/2022JE007443)
  - 425 paleolake basins
  - Assessed as a part of my senior capstone project.
  - Includes a few new fields dealing with an initial score based on a screening to assess microfossil preservation potential
    `basin_id`, `score_preserve`, `score_inlet`, `score_order`, `score_type`, `score`, and `rank` were all added by me.
  - Original scoring methodology can be found here:
    https://github.com/sofieeeed/capstone-submission/blob/main/documentation/mars%20site%20selection/Site_Selection.Rmd
- `data/basins_base_table.xls` is the original Goudge table, only in this repository for reference.

## Setup
- Paths use `here::here()`  →  open the .Rproj first.
- Reading order: 01_eda → 02_sketches → 03_final_draft 

## Basemap
- Downsampled the raster with `spatSample(size = 1e6, method = "regular")`: The full 925 m mosaic is ~800 MB and would not 
  render. Basemap loading was debugged with Gemini.
- Forced the extent (-180, 180, -90, 90) and CRS (EPSG:4326) by hand because the original file didn't load with usable 
  georeferencing, so I set the known global extent myself.
- Projected the global maps to Robinson because 1) I like how it looks better than an rectangular projection and 2) is the same
  type of projection I used for a map within my capstone presentation

## Potential improvements / next steps
- Look at Gale's surroundings beyond Aeolis, since several top-10 basins sit just outside it.
