# Sketches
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

# global map of all 425 basins, by score

``` r
# debugged with Gemini 
# i COULD NOT get the basemap to load in any way but this

robin <- "+proj=robin +lon_0=0 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs"

# load basemap and force its known global extent (-180..180, -90..90)
# source: https://astrogeology.usgs.gov/search/map/mars_viking_global_color_mosaic_925m
basemap_full <- rast(here::here("data", "Mars_Viking_ClrMosaic_global_925m.tif"))
basemap_full <- spatSample(basemap_full, size = 1e6, method = "regular", as.raster = TRUE)
ext(basemap_full) <- c(-180, 180, -90, 90)
crs(basemap_full) <- "EPSG:4326"

# project raster to robinson cuz i like the look better
basemap_robin <- project(basemap_full, robin)

# add basins as pts
basins_sf <- ranked_basins |>
  mutate(Lon = if_else(Lon > 180, Lon - 360, Lon)) |>
  st_as_sf(coords = c("Lon", "Lat"), crs = "EPSG:4326")

basins_robin <- basins_sf |>
    st_transform(robin)

# actual map (finally)
ggplot() +
  geom_spatraster_rgb(
    data = basemap_robin, 
    maxcell = 1e6
    ) +
  geom_sf(
    data = basins_robin, 
    aes(fill = score), 
    shape = 21,
    color = "grey75", 
    stroke = 0.2, 
    size = 2.5
    ) +
  scale_fill_viridis_c(option = "plasma") +
  coord_sf(datum = NA) +
  theme_minimal() +
  theme_void()
```

    <SpatRaster> resampled to 1001052 cells.

![](02_sketches_files/figure-commonmark/map-1.png)

So I know that Gale and Gusev (two of my final chosen basins) are in the
same quadrange (Aeolis). I wanna zoom in and look at the stuff within
that quadrange.

``` r
# bbox around aeolis quadrange
aeolis <- st_bbox(c(xmin = 135, xmax = 180, ymin = -30, ymax = 0),
                  crs = st_crs(4326)) |>
  st_as_sfc()

# basins w/in aeolis
aeolis_basins <- st_filter(basins_sf, aeolis)

# crop basemap
aeolis_base <- crop(basemap_full, ext(135, 180, -30, 0))

# aeolis map
ggplot() +
  geom_spatraster_rgb(
    data = aeolis_base,
    maxcell = 2e6
    ) +
  geom_sf(
    data = aeolis_basins, 
    aes(fill = score), 
    shape = 21,
    color = "grey75", 
    stroke = 0.3, 
    size = 3
    ) +
  scale_fill_viridis_c(option = "plasma") +
  coord_sf(expand = FALSE) +
  theme_minimal()
```

![](02_sketches_files/figure-commonmark/aeolis-quadrange-1.png)

``` r
summary(aeolis_basins)
```

           X              FID            Type                Num        
     Min.   : 15.0   Min.   : 14.0   Length:42          Min.   :  2.00  
     1st Qu.:149.2   1st Qu.:148.2   Class :character   1st Qu.: 55.25  
     Median :255.5   Median :254.5   Mode  :character   Median : 94.00  
     Mean   :233.6   Mean   :232.6                      Mean   : 98.07  
     3rd Qu.:294.8   3rd Qu.:293.8                      3rd Qu.:146.75  
     Max.   :410.0   Max.   :409.0                      Max.   :208.00  
        Inlet                Degr         DegrNote            Strahler    
     Length:42          Min.   :0.000   Length:42          Min.   :1.000  
     Class :character   1st Qu.:1.000   Class :character   1st Qu.:1.000  
     Mode  :character   Median :1.000   Mode  :character   Median :2.000  
                        Mean   :1.024                      Mean   :1.952  
                        3rd Qu.:1.000                      3rd Qu.:2.000  
                        Max.   :3.000                      Max.   :5.000  
      StrahNote           StrahRef            Ejecta            basin_id        
     Length:42          Length:42          Length:42          Length:42         
     Class :character   Class :character   Class :character   Class :character  
     Mode  :character   Mode  :character   Mode  :character   Mode  :character  
                                                                                
                                                                                
                                                                                
     score_preserve    score_inlet     score_order       score_type    
     Min.   :0.2500   Min.   :0.500   Min.   :0.0000   Min.   :0.7500  
     1st Qu.:0.2500   1st Qu.:1.000   1st Qu.:0.0000   1st Qu.:0.7500  
     Median :0.2500   Median :1.000   Median :0.2500   Median :0.7500  
     Mean   :0.2917   Mean   :0.881   Mean   :0.2381   Mean   :0.8333  
     3rd Qu.:0.2500   3rd Qu.:1.000   3rd Qu.:0.2500   3rd Qu.:1.0000  
     Max.   :0.7500   Max.   :1.000   Max.   :1.0000   Max.   :1.0000  
         score             rank                geometry 
     Min.   :0.3360   Min.   :  6.0   POINT        :42  
     1st Qu.:0.4320   1st Qu.:101.5   epsg:4326    : 0  
     Median :0.4660   Median :208.0   +proj=long...: 0  
     Mean   :0.4666   Mean   :190.9                     
     3rd Qu.:0.4975   3rd Qu.:296.0                     
     Max.   :0.6920   Max.   :325.0                     

How do the basins I selected look against each other?

``` r
# selected sites
site_ids <- c(
  "CBL_204" = "Holden crater",
  "CBL_97"  = "Gale crater",
  "OBL_50"  = "Gusev crater",
  "OBL_45"  = "Jezero crater"
)

# weights of each criterion
weights <- c(
  score_preserve = 0.546,
  score_inlet    = 0.232,
  score_order    = 0.138,
  score_type     = 0.084
)

# shenanigans with the table so it'll match my vision
breakdown <- ranked_basins |>
  filter(basin_id %in% names(site_ids)) |>
  mutate(name = site_ids[basin_id]) |>
  select(name, score, all_of(names(weights))) |>
  pivot_longer(all_of(names(weights)),
               names_to = "criterion", values_to = "subscore") |>
  mutate(
    contribution = subscore * weights[criterion],
    criterion = factor(criterion,
      levels = names(weights),
      labels = c("Degredation", "Inlet type",
                 "Strahler order", "Basin type")
    )
  )

ggplot(
  breakdown, 
  aes(x = contribution, y = reorder(name, score), fill = criterion)
  ) +
  geom_col(
    width = 0.5, 
    color = "white",
    linewidth = 0.3
    ) +
  geom_text(
    data = distinct(breakdown, name, score),
    aes(x = score, y = name, label = round(score, 2)),
    inherit.aes = FALSE, 
    hjust = -0.2,
    size = 3.5
  ) +
  scale_fill_brewer(palette = "Pastel1") +
  scale_x_continuous(limits = c(0, 1), expand = c(0, 0)) +
  theme_minimal() 
```

![](02_sketches_files/figure-commonmark/selected-sites-breakdown-1.png)

``` r
# pull out top 10 again like I did in EDA
top_10 <- ranked_basins |>
  filter(min_rank(desc(score)) <= 10)

# be able to show my selected 4 and if they overlap with the top 10 or not -> 3 shapes
highlight <- basins_robin |>
  mutate(
    score_rank = min_rank(desc(score)),
    name = unname(site_ids[basin_id])
  ) |>
  filter(basin_id %in% top_10$basin_id | !is.na(name)) |>
  mutate(
    group = case_when(
      basin_id %in% top_10$basin_id & !is.na(name) ~ "Top 10 + selected",
      basin_id %in% top_10$basin_id                ~ "Top 10 only",
      .default                                     = "Selected only"
    ),
    label = if_else(is.na(name), basin_id, name)
  )

# mappy
ggplot() +
  geom_spatraster_rgb(data = basemap_robin, maxcell = 1e6) +
  geom_sf(
    data = basins_robin, 
    color = "grey85", 
    size = 0.8, 
    alpha = 0.5
    ) +
  geom_sf(
    data = highlight,
    aes(fill = group, shape = group),
    color = "grey75", 
    size = 3.5
  ) +
  geom_label_repel(
    data = highlight,
    aes(label = label, geometry = geometry),
    stat = "sf_coordinates",
    seed = 2,
    alpha = 0.75
  ) +
  scale_shape_manual(values = c(21, 22, 23)) +
  coord_sf(datum = NA) +
  theme_void()
```

    <SpatRaster> resampled to 1001052 cells.

![](02_sketches_files/figure-commonmark/top-10-sketch-1.png)
