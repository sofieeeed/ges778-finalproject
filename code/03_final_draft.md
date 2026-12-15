# Final draft
Sofia Dominesey

``` r
library(dplyr)
```

    Warning: package 'dplyr' was built under R version 4.5.3

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.5.3

``` r
library(sf)
```

    Warning: package 'sf' was built under R version 4.5.3

    Linking to GEOS 3.14.1, GDAL 3.12.1, PROJ 9.7.1; sf_use_s2() is TRUE

``` r
library(tidyterra)
```

    Warning: package 'tidyterra' was built under R version 4.5.3

    Attaching package: 'tidyterra'

    The following object is masked from 'package:stats':

        filter

``` r
library(ggrepel)
```

    Warning: package 'ggrepel' was built under R version 4.5.3

``` r
library(terra)
```

    Warning: package 'terra' was built under R version 4.5.3

    terra 1.9.50

``` r
ranked_basins <- read.csv(here::here("data", "ranked_basins.csv")) 
```

``` r
robin <- "+proj=robin +lon_0=0 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs"

basemap <- rast(here::here("data", "Mars_Viking_ClrMosaic_global_925m.tif"))
basemap <- spatSample(basemap, size = 1e6, method = "regular", as.raster = TRUE)
ext(basemap) <- c(-180, 180, -90, 90)
crs(basemap) <- "EPSG:4326"
basemap_robin <- project(basemap, robin)

grat <- st_graticule(
  lon = seq(-180, 180, 60),
  lat = seq(-60, 60, 30),
  crs = robin
)
```

``` r
basins_sf <- ranked_basins |>
  mutate(
    name = case_when(
      basin_id == "OBL_45" ~ "Jezero crater",
      basin_id == "CBL_97" ~ "Gale crater",
      basin_id == "OBL_50" ~ "Gusev crater",
      basin_id == "CBL_204" ~ "Holden crater",
      .default = NA_character_
    )
  ) |>
  st_as_sf(coords = c("Lon", "Lat"), crs = "EPSG:4326") |>
  st_transform(robin)

sites_sf <- basins_sf |> filter(!is.na(name))

global_basins_map <-
  ggplot() +
  geom_spatraster_rgb(
    data = basemap_robin, 
    maxcell = 1e6
    ) +
  geom_sf(
    data = basins_sf, 
    aes(fill = score), 
    shape = 21,
    color = "grey75", 
    stroke = 0.2, 
    size = 2.5,
    alpha = 0.75
    ) +
  geom_sf(
    data = sites_sf, 
    aes(fill = score), 
    shape = 21,
    color = "grey75", 
    stroke = 0.8, 
    size = 4.5,
    alpha = 0.75
    ) +
  geom_sf(
    data = grat, 
    color = "white", 
    alpha = 0.4, 
    linewidth = 0.2
    ) +
  geom_label_repel(
    data = sites_sf,
    aes(label = name, geometry = geometry),
    stat = "sf_coordinates",
    size = 3.5, 
    fill = alpha("white", 0.85),
    min.segment.length = 0, 
    box.padding = 0.6, 
    seed = 2
  ) +
  scale_fill_viridis_c(option = "plasma") +
  coord_sf(
    datum = st_crs(4326),
    label_graticule = "W"
    ) +
  scale_x_continuous(breaks = seq(-180, 180, 60)) +
  scale_y_continuous(breaks = seq(-60, 60, 30)) +
  labs(
    title = "Paleolake Basin Screening Results on Mars for Microfossil Preservation", 
    subtitle = "Basins are colored by a preliminary screening score that based on degredation status, Strahler order, inlet type, and basin type. \nThe labeled basins were selected for site-specific mapping.", 
    caption = "Basemap: USGS Viking color mosaic, 925m",
    x = NULL,
    y = NULL,
    fill = "Score"
    ) +
  theme_minimal() +
  theme(
    panel.grid = element_blank(),
    panel.background = element_blank(),
    legend.position = "bottom",
    legend.title.position = "top",
    legend.title = element_text(hjust = 0.5), 
    legend.key.width = unit(1.5, "cm"),
    plot.title = element_text(size = 12),
    plot.title.position = "plot",
    plot.subtitle = element_text(size = 8),
    plot.caption = element_text(hjust = 1, size = 6)
  )
```

    <SpatRaster> resampled to 1001052 cells.

``` r
global_basins_map
```

<img src="03_final_draft_files/figure-commonmark/final-all-basins-1.png"
data-fig-alt="Global map of Mars in a Robinson projection over a true color image taken by NASA&#39;s Viking, showing 425 paleolake basins as points, colored a preliminary screening score ranging from about 0.35 (dark blue) to 0.8 (yellow). Basins are mainly clusted around the southern highlands and along the equatorial belt. Four sites are labeled specifically: Gale and Holden Craters (scores of around 0.7), Gusev Crater (score around 0.6), and Jezero Crater (score around 0.5)." />

``` r
ggsave(
  here::here("plots", "dominesey-global-basins-map.png"),
  global_basins_map, 
  width = 6.5, 
  height = 6,
  dpi = 300
  )
```

``` r
site_ids <- c(
  "CBL_204" = "Holden crater",
  "CBL_97"  = "Gale crater",
  "OBL_50"  = "Gusev crater",
  "OBL_45"  = "Jezero crater"
)

weights <- c(
  score_preserve = 0.546,
  score_inlet    = 0.232,
  score_order    = 0.138,
  score_type     = 0.084
)

criterion_labels <- c(
  "Preservation status", 
  "Inlet type", 
  "Strahler order", 
  "Basin type"
  )

weight_colors <- setNames(
  c(
    "#5aafb8", 
    "#1f6673", 
    "#8a3f1c", 
    "#d9824a"
    ),
  criterion_labels
)

breakdown <- ranked_basins |>
  filter(basin_id %in% names(site_ids)) |>
  mutate(name = unname(site_ids[basin_id])) |>
  select(name, score, all_of(names(weights))) |>
  pivot_longer(
    all_of(names(weights)),
    names_to = "criterion", 
    values_to = "subscore"
  ) |>
  mutate(
    contribution = subscore * weights[criterion],
    criterion = factor(criterion,
    levels = names(weights),
    labels = criterion_labels
    )
  )

totals <- breakdown |>
  summarise(total = sum(contribution), score = first(score), .by = name)

score_breakdown_chart <-
  ggplot(
    breakdown, 
    aes(x = contribution, y = reorder(name, score), fill = criterion)
  ) + 
  geom_col(
    position = position_stack(reverse = TRUE),
    width = 0.5,
    color = "white",
    linewidth = 0.5
  ) +
   geom_text(
    data = breakdown |> filter(contribution > 0),
    aes(label = sprintf("%.3f", contribution)),
    position = position_stack(vjust = 0.5, reverse = TRUE),
    color = "white",
    size = 3,
    show.legend = FALSE
  ) +
   geom_text(
    data = totals,
    aes(x = total, y = reorder(name, score), label = sprintf("%.3f", total)),
    inherit.aes = FALSE,
    hjust = -0.25,
    size = 3.2,
    fontface = "bold"
  ) +
  scale_fill_manual(values = weight_colors) +
  scale_x_continuous(
    limits = c(0, 0.8),
    breaks = seq(0, 0.8, 0.2),
    expand = expansion(mult = c(0, 0.02))
  ) +
  labs(
    title = "Microfossil Preservation Potential Score Breakdown of Selected Paleolake Basins",
    subtitle = "Each segment is a criterion's subscore multiplied by its weight.",
    x = "Weighted Score Contribution",
    y = NULL,
    fill = NULL
  ) +
  coord_cartesian(clip = "off") +
  theme_minimal() +
  theme(
    legend.position = "top",
    panel.grid.major.y = element_blank(),
    panel.grid.minor = element_blank(),
    plot.title.position = "plot",
    plot.title = element_text(size = 12),
    plot.subtitle = element_text(size = 8)
  )

score_breakdown_chart
```

<img
src="03_final_draft_files/figure-commonmark/selected-sites-score-breakdown-1.png"
data-fig-alt="Horizontal stacked bar chart showing how the total screening score was built for four selected paleolake basins, ordered from highest to lowest score. Each bar is divided into four weighted criteria: degradation, inlet type, Strahler order, and basin type. Holden and Gale craters tie for the highest total score at 0.69, with identical contributions of 0.27 from degradation, 0.23 from inlet type, 0.10 from Strahler order, and 0.08 from basin type. Gusev crater scores 0.57 and Jezero crater scores 0.50; both receive only 0.14 from preservation because they are heavily degraded, which accounts for most of the gap ebtween the scores. All four sites receive the same 0.23 contribution from inlet type because all of them were valley-fed networks." />

``` r
ggsave(
  here::here("plots", "dominesey-score-breakdown-chart.png"),
  score_breakdown_chart, 
  width = 6.5, 
  height = 6,
  dpi = 300
  )
```

``` r
aeolis <- c(xmin = 135, xmax = 180, ymin = -30, ymax = 0)

aeolis_basins <- ranked_basins |>
  filter(
    between(Lon, aeolis["xmin"], aeolis["xmax"]),
    between(Lat, aeolis["ymin"], aeolis["ymax"])
  ) |>
  st_as_sf(coords = c("Lon", "Lat"), crs = "EPSG:4326")

gale_gus <- sites_sf |>
  filter(name %in% c("Gale crater", "Gusev crater")) |>
  st_transform("EPSG:4326")

aeolis_bm <- crop(basemap, ext(aeolis))

aeolis_map <-
  ggplot() +
  geom_spatraster_rgb(data = aeolis_bm) +
  geom_sf(
    data = aeolis_basins,
    aes(
      fill = score,
      shape = Type,
      ), 
    color = "grey75",
    size = 3.5,
    alpha = 0.75
  ) +   
   geom_sf(
    data = gale_gus,
    aes(
      fill = score, 
      shape = Type
      ),
    color = "white", 
    stroke = 1,
    size = 5,
    show.legend = FALSE
  ) +
  geom_label_repel(
    data = gale_gus,
    aes(label = name, geometry = geometry),
    stat = "sf_coordinates",
    nudge_y = 3,
    direction = "y",
    size = 3.5, 
    fill = alpha("white", 0.85),
    min.segment.length = 0, 
    box.padding = 0.6, 
    seed = 2
  ) +
  scale_shape_manual(
    values = c("CBL" = 21, "OBL" = 24),
    labels = c("CBL" = "Closed basin", "OBL" = "Open basin")
  ) +
  scale_fill_viridis_c(option = "plasma", limits = range(ranked_basins$score)) +
  labs(
    title = "Paleolake Basin Screening Results in the Aeolis Quadrangle (MC-23)",
    subtitle = "The median score within this quadrangle is 0.5350, slightly higher than the global median of 0.4660.",
    x = NULL,
    y = NULL,
    caption = "Basemap: USGS Viking color mosaic, 925m", 
    fill = "Score",
    shape = "Basin type"
  ) +
  coord_sf(xlim = aeolis[c("xmin", "xmax")], ylim = aeolis[c("ymin", "ymax")], expand = FALSE) +
  guides(shape = guide_legend(override.aes = list(fill = "grey75"))) +
  theme_minimal() + 
  theme(
    panel.grid = element_blank(),
    panel.background = element_blank(),
    plot.title.position = "plot",
    legend.position = "right",
    legend.title.position = "top",
    legend.title = element_text(hjust = 0.5), 
    legend.key.width = unit(0.75, "cm"),
    plot.title = element_text(size = 12),
    plot.subtitle = element_text(size = 8),
    plot.caption = element_text(hjust = 1, size = 6)
  )

aeolis_map
```

    Warning in st_point_on_surface.sfc(sf::st_zm(x)): st_point_on_surface may not
    give correct results for longitude/latitude data

<img src="03_final_draft_files/figure-commonmark/aeolis-map-1.png"
data-fig-alt="Map of the Aeolis quadrangle on Mars, spanning 0 to 30 degrees south and 135 to 180 degrees east, over a Viking color mosaic. Paleolake basins are shown as points colored by screening score, with circles encoding for closed basins and triangles for open basins. Most scores fall between about 0.4 and 0.6, and the lowest-scoring basins are closed basins. Gale crater, near the northwest corner, has the highest score in the quadrangle at about 0.69. Gusev crater, in the east, scores about 0.57. The median score within the quadrangle is 0.535, compared with a global median of 0.466." />

``` r
ggsave(
  here::here("plots", "dominesey-aeolis-map.png"),
  aeolis_map, 
  width = 6.5, 
  height = 4.5,
  dpi = 300
  )
```

    Warning in st_point_on_surface.sfc(sf::st_zm(x)): st_point_on_surface may not
    give correct results for longitude/latitude data

``` r
top_10 <- ranked_basins |>
  filter(min_rank(desc(score)) <= 10)

overlap_sf <- basins_sf |>
  filter(basin_id %in% top_10$basin_id | !is.na(name)) |>
  mutate(
    group = case_when(
      basin_id %in% top_10$basin_id & !is.na(name) ~ "Top 10 and selected",
      basin_id %in% top_10$basin_id                ~ "Top 10 only",
      .default                                     = "Selected only"
    ),
    group = factor(group, levels = c("Top 10 and selected", "Top 10 only", "Selected only")),
    label = if_else(is.na(name), basin_id, name)
  )

top10_overlap_map <-
  ggplot() + 
  geom_spatraster_rgb(
    data = basemap_robin, 
    maxcell = 1e6
    ) +  
  geom_sf(
    data = grat, 
    color = "white", 
    alpha = 0.4, 
    linewidth = 0.2
    ) +
  geom_sf(
    data = basins_sf,
    color = "grey85",
    size = 1,
    alpha = 0.5
  ) +   
  geom_sf(
    data = overlap_sf,
    aes(
      fill = score, 
      shape = group
      ),
    alpha = 0.75,
    size = 5
  ) +
  geom_label_repel(
    data = overlap_sf,
    aes(
      label = label, 
      geometry = geometry
      ),
    stat = "sf_coordinates",
    size = 3,
    fill = alpha("white", 0.85),
    point.padding = 0.3,
    min.segment.length = 0,
    point.size = 3,
    box.padding = 0.6,
    max.overlaps = Inf,
    seed = 2
  ) +
  scale_shape_manual(values = c(
    "Top 10 and selected" = 23, 
    "Top 10 only" = 21, 
    "Selected only" = 22)
    ) +  
  scale_fill_viridis_c(option = "plasma", limits = range(ranked_basins$score)) +
  coord_sf(
    datum = st_crs(4326),
    label_graticule = "W"
  ) +
  scale_x_continuous(breaks = seq(-180, 180, 60)) +
  scale_y_continuous(breaks = seq(-60, 60, 30)) +
  labs(
    title = "Top-scoring Paleolake Basins Compared to Selected Sites",
    subtitle = "Two of the four selected sites, Gale and Holden craters, are among the top 10-ranked sites. \nPale grey dots show all 425 screened basins.",
    caption = "Basemap: USGS Viking color mosaic, 925m",
    x = NULL,
    y = NULL,
    fill = "Score",
    shape = NULL
  ) +
  theme_minimal() +
  theme(
    panel.grid = element_blank(),
    panel.background = element_blank(),
    legend.position = "bottom",
    plot.title.position = "plot",
    plot.title = element_text(size = 12),
    plot.subtitle = element_text(size = 8),
    plot.caption = element_text(hjust = 1, size = 6)
  )
```

    <SpatRaster> resampled to 1001052 cells.

``` r
top10_overlap_map
```

<img
src="03_final_draft_files/figure-commonmark/top-10-overlap-map-1.png"
data-fig-alt="Global map of Mars in a Robinson projection over a true color image taken by NASA&#39;s Viking, comparing the ten highest-scoring paleolake basins with the four sites selected for site-specific mapping. All 425 screened basins appear as pale grey points. The top 10 basins are shown as circles colored by screening score, all between about 0.67 and 0.80, and are labeled by basin ID. The selected sites that did not make the top 10 are shown as squares: Jezero crater in the northern hemisphere, with a score of about 0.50, and Gusev crater near the eastern edge of the map, at about 0.57. Gale and Holden craters, shown as diamonds, are the only two basins that are both selected sites and in the top 10, each scoring 0.69." />

``` r
ggsave(
  here::here("plots", "dominesey-top-10-overlap-map.png"),
  top10_overlap_map, 
  width = 6.5, 
  height = 4.5,
  dpi = 300
  )
```
