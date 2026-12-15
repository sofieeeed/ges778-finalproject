# EDA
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
# deeptime reccommended for geologic time, not sure if will need but whatevs
library(deeptime)
```

    Warning: package 'deeptime' was built under R version 4.5.3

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
# This is the original basin database I used from Goudge et al. (2016). It is 425 ancient lake basins on the surface of Mars
# prob wont use but just for your reference
basins_base <- readxl::read_excel(here::here("data", "basins_base_table.xls"))

# This is the data after I did a bunch of scoring that I don't wanna get into rn (not sorted)
ranked_basins <- read.csv(here::here("data", "ranked_basins.csv"))
# sort ranked_basins from lowest to highest score
ranked_basins <- ranked_basins %>% 
  arrange(score)
```

# How do all the basins compare according to my scoring criteria?

Idea: chart that shows the number of basins that scoring a certain way

``` r
summary(ranked_basins)
```

           X            FID           Lat               Lon         
     Min.   :  1   Min.   :  0   Min.   :-63.200   Min.   :-177.90  
     1st Qu.:107   1st Qu.:106   1st Qu.:-23.100   1st Qu.: -19.00  
     Median :213   Median :212   Median :-10.000   Median :  31.70  
     Mean   :213   Mean   :212   Mean   : -7.397   Mean   :  27.72  
     3rd Qu.:319   3rd Qu.:318   3rd Qu.:  7.000   3rd Qu.:  85.00  
     Max.   :425   Max.   :424   Max.   : 55.000   Max.   : 179.10  
         Type                Num           Inlet                Degr     
     Length:425         Min.   :  1.0   Length:425         Min.   :0.00  
     Class :character   1st Qu.: 54.0   Class :character   1st Qu.:1.00  
     Mode  :character   Median :108.0   Mode  :character   Median :1.00  
                        Mean   :107.9                      Mean   :1.12  
                        3rd Qu.:161.0                      3rd Qu.:1.00  
                        Max.   :226.0                      Max.   :4.00  
       DegrNote            Strahler      StrahNote           StrahRef        
     Length:425         Min.   :0.000   Length:425         Length:425        
     Class :character   1st Qu.:1.000   Class :character   Class :character  
     Mode  :character   Median :2.000   Mode  :character   Mode  :character  
                        Mean   :1.953                                        
                        3rd Qu.:3.000                                        
                        Max.   :7.000                                        
        Ejecta            basin_id         score_preserve    score_inlet    
     Length:425         Length:425         Min.   :0.2500   Min.   :0.5000  
     Class :character   Class :character   1st Qu.:0.2500   1st Qu.:0.5000  
     Mode  :character   Mode  :character   Median :0.2500   Median :1.0000  
                                           Mean   :0.3182   Mean   :0.7953  
                                           3rd Qu.:0.2500   3rd Qu.:1.0000  
                                           Max.   :1.0000   Max.   :1.0000  
      score_order       score_type         score             rank      
     Min.   :0.0000   Min.   :0.7500   Min.   :0.3360   Min.   :  1.0  
     1st Qu.:0.0000   1st Qu.:0.7500   1st Qu.:0.4320   1st Qu.: 89.0  
     Median :0.2500   Median :0.7500   Median :0.4660   Median :208.0  
     Mean   :0.2353   Mean   :0.8706   Mean   :0.4638   Mean   :183.6  
     3rd Qu.:0.5000   3rd Qu.:1.0000   3rd Qu.:0.5010   3rd Qu.:296.0  
     Max.   :1.0000   Max.   :1.0000   Max.   :0.7950   Max.   :325.0  

``` r
# all basins compared by final score
ggplot(ranked_basins, aes(score)) +
  geom_histogram(
    color="white", 
    fill = "pink", 
    linewidth = 0.5
    ) +
  labs(
    x = "Total score", 
    y = "Number of basins"
    )
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](01_eda_files/figure-commonmark/comparing-scores-1.png)

``` r
# basins compared by Strahler order (basically how many streams/rivers once flowed into them)
ggplot(ranked_basins, aes(factor(Strahler))) +
  geom_bar(
    color = "white",
    fill = "lightblue"
    ) +
  labs(
    x = "Strahler order", 
    y = "Number of basins"
    )
```

![](01_eda_files/figure-commonmark/comparing-scores-2.png)

``` r
# I know dist of basin type already: 205 closed, 220 open

# basins by inlet type: valley fed or isolated inlet
ranked_basins %>% 
  count(Inlet)
```

      Inlet   n
    1    II 174
    2    VN 251

``` r
# basins compared by degradation state (I used this to determine the preservation state of each basin)
ggplot(ranked_basins, aes(Degr)) +
  geom_bar(
    color = "white",
    fill = "violet"
    ) +
  labs(
    x = "Strahler order", 
    y = "Number of basins"
    )
```

![](01_eda_files/figure-commonmark/comparing-scores-3.png)

``` r
ranked_basins %>% 
  count(Degr)
```

      Degr   n
    1    0  65
    2    1 265
    3    2  75
    4    3  19
    5    4   1

# are scores clustered by region?

``` r
ranked_basins <- ranked_basins |>
  mutate(Lon = if_else(Lon > 180, Lon - 360, Lon)) 

ggplot(ranked_basins, aes(x = Lon, y = Lat, color = score)) +
  geom_point(alpha = 0.5) +
  geom_smooth() +
  scale_color_viridis_c(option = "turbo")
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

    Warning: The following aesthetics were dropped during statistical transformation:
    colour.
    ℹ This can happen when ggplot fails to infer the correct grouping structure in
      the data.
    ℹ Did you forget to specify a `group` aesthetic or to convert a numerical
      variable into a factor?

![](01_eda_files/figure-commonmark/score-by-region-1.png)

# not really…

# looking at top 24 (basically top 20 but up to 24 shares the same score with 20)

``` r
top_24 <- ranked_basins |>
  filter(rank <= 89) # these equate to rank 24

summary(top_24)
```

           X              FID             Lat               Lon         
     Min.   :  7.0   Min.   :  6.0   Min.   :-54.700   Min.   :-177.90  
     1st Qu.:206.2   1st Qu.:205.2   1st Qu.:-19.675   1st Qu.: -17.07  
     Median :261.0   Median :260.0   Median : -9.150   Median :  41.75  
     Mean   :254.9   Mean   :253.9   Mean   : -7.393   Mean   :  37.35  
     3rd Qu.:343.8   3rd Qu.:342.8   3rd Qu.:  0.075   3rd Qu.: 110.47  
     Max.   :424.0   Max.   :423.0   Max.   : 55.000   Max.   : 176.60  
         Type                Num            Inlet                Degr      
     Length:138         Min.   :  1.00   Length:138         Min.   :0.000  
     Class :character   1st Qu.: 46.25   Class :character   1st Qu.:1.000  
     Mode  :character   Median : 91.50   Mode  :character   Median :1.000  
                        Mean   :101.78                      Mean   :1.246  
                        3rd Qu.:157.75                      3rd Qu.:2.000  
                        Max.   :225.00                      Max.   :4.000  
       DegrNote            Strahler      StrahNote           StrahRef        
     Length:138         Min.   :1.000   Length:138         Length:138        
     Class :character   1st Qu.:3.000   Class :character   Class :character  
     Mode  :character   Median :3.000   Mode  :character   Mode  :character  
                        Mean   :3.181                                        
                        3rd Qu.:4.000                                        
                        Max.   :7.000                                        
        Ejecta            basin_id         score_preserve    score_inlet    
     Length:138         Length:138         Min.   :0.2500   Min.   :0.5000  
     Class :character   Class :character   1st Qu.:0.2500   1st Qu.:1.0000  
     Mode  :character   Mode  :character   Median :0.2500   Median :1.0000  
                                           Mean   :0.3659   Mean   :0.9275  
                                           3rd Qu.:0.5000   3rd Qu.:1.0000  
                                           Max.   :1.0000   Max.   :1.0000  
      score_order       score_type         score             rank      
     Min.   :0.0000   Min.   :0.7500   Min.   :0.5010   Min.   : 1.00  
     1st Qu.:0.5000   1st Qu.:0.7500   1st Qu.:0.5010   1st Qu.:34.00  
     Median :0.5000   Median :0.7500   Median :0.5350   Median :55.00  
     Mean   :0.5326   Mean   :0.8116   Mean   :0.5568   Mean   :56.78  
     3rd Qu.:0.7500   3rd Qu.:0.7500   3rd Qu.:0.6030   3rd Qu.:89.00  
     Max.   :1.0000   Max.   :1.0000   Max.   :0.7950   Max.   :89.00  

``` r
ggplot(top_24, aes(Degr)) +
  geom_bar(
    color = "white",
    fill = "violet"
    ) +
  labs(
    x = "Strahler order", 
    y = "Number of basins"
    )
```

![](01_eda_files/figure-commonmark/top-24-1.png)

``` r
ggplot(top_24, aes(factor(Strahler))) +
  geom_bar(
    color = "white",
    fill = "lightblue"
    ) +
  labs(
    x = "Strahler order", 
    y = "Number of basins"
    )
```

![](01_eda_files/figure-commonmark/top-24-2.png)

``` r
ggplot(top_24, aes(score)) +
  geom_histogram(
    color="white", 
    fill = "pink", 
    linewidth = 0.5
    ) +
  labs(
    x = "Total score", 
    y = "Number of basins"
    )
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](01_eda_files/figure-commonmark/top-24-3.png)

# what do the top 2 best basins look like?

``` r
best_basins <- top_24 |>
  filter(score == 0.795)

summary(best_basins)
```

           X            FID           Lat              Lon       
     Min.   :142   Min.   :141   Min.   :-25.70   Min.   :53.80  
     1st Qu.:146   1st Qu.:145   1st Qu.:-24.12   1st Qu.:64.72  
     Median :150   Median :149   Median :-22.55   Median :75.65  
     Mean   :150   Mean   :149   Mean   :-22.55   Mean   :75.65  
     3rd Qu.:154   3rd Qu.:153   3rd Qu.:-20.98   3rd Qu.:86.58  
     Max.   :158   Max.   :157   Max.   :-19.40   Max.   :97.50  
         Type                Num         Inlet                Degr  
     Length:2           Min.   :142   Length:2           Min.   :3  
     Class :character   1st Qu.:146   Class :character   1st Qu.:3  
     Mode  :character   Median :150   Mode  :character   Median :3  
                        Mean   :150                      Mean   :3  
                        3rd Qu.:154                      3rd Qu.:3  
                        Max.   :158                      Max.   :3  
       DegrNote            Strahler  StrahNote           StrahRef        
     Length:2           Min.   :3   Length:2           Length:2          
     Class :character   1st Qu.:3   Class :character   Class :character  
     Mode  :character   Median :3   Mode  :character   Mode  :character  
                        Mean   :3                                        
                        3rd Qu.:3                                        
                        Max.   :3                                        
        Ejecta            basin_id         score_preserve  score_inlet
     Length:2           Length:2           Min.   :0.75   Min.   :1   
     Class :character   Class :character   1st Qu.:0.75   1st Qu.:1   
     Mode  :character   Mode  :character   Median :0.75   Median :1   
                                           Mean   :0.75   Mean   :1   
                                           3rd Qu.:0.75   3rd Qu.:1   
                                           Max.   :0.75   Max.   :1   
      score_order    score_type     score            rank  
     Min.   :0.5   Min.   :1    Min.   :0.795   Min.   :1  
     1st Qu.:0.5   1st Qu.:1    1st Qu.:0.795   1st Qu.:1  
     Median :0.5   Median :1    Median :0.795   Median :1  
     Mean   :0.5   Mean   :1    Mean   :0.795   Mean   :1  
     3rd Qu.:0.5   3rd Qu.:1    3rd Qu.:0.795   3rd Qu.:1  
     Max.   :0.5   Max.   :1    Max.   :0.795   Max.   :1  

they are both pretty preserved (0.75) and a Strahler order of 3

# What do the basins I selected look like?

- perhaps a stacked bar showing what contributes to score

``` r
# selected sites
site_ids <- c(
  "CBL_204" = "Holden crater",
  "CBL_97"  = "Gale crater",
  "OBL_50"  = "Gusev crater",
  "OBL_45"  = "Jezero crater"
)

selected_sites <- ranked_basins |>
  filter(basin_id %in% names(site_ids))

summary(selected_sites)
```

           X              FID             Lat             Lon        
     Min.   : 97.0   Min.   : 96.0   Min.   :-26.0   Min.   :-34.00  
     1st Qu.:177.2   1st Qu.:176.2   1st Qu.:-17.3   1st Qu.: 49.77  
     Median :227.0   Median :226.0   Median : -9.8   Median :107.75  
     Mean   :201.5   Mean   :200.5   Mean   : -6.8   Mean   : 89.22  
     3rd Qu.:251.2   3rd Qu.:250.2   3rd Qu.:  0.7   3rd Qu.:147.20  
     Max.   :255.0   Max.   :254.0   Max.   : 18.4   Max.   :175.40  
         Type                Num            Inlet                Degr    
     Length:4           Min.   : 45.00   Length:4           Min.   :1.0  
     Class :character   1st Qu.: 48.75   Class :character   1st Qu.:1.0  
     Mode  :character   Median : 73.50   Mode  :character   Median :1.5  
                        Mean   : 99.00                      Mean   :1.5  
                        3rd Qu.:123.75                      3rd Qu.:2.0  
                        Max.   :204.00                      Max.   :2.0  
       DegrNote            Strahler     StrahNote           StrahRef        
     Length:4           Min.   :3.00   Length:4           Length:4          
     Class :character   1st Qu.:3.75   Class :character   Class :character  
     Mode  :character   Median :4.00   Mode  :character   Mode  :character  
                        Mean   :4.00                                        
                        3rd Qu.:4.25                                        
                        Max.   :5.00                                        
        Ejecta            basin_id         score_preserve   score_inlet
     Length:4           Length:4           Min.   :0.250   Min.   :1   
     Class :character   Class :character   1st Qu.:0.250   1st Qu.:1   
     Mode  :character   Mode  :character   Median :0.375   Median :1   
                                           Mean   :0.375   Mean   :1   
                                           3rd Qu.:0.500   3rd Qu.:1   
                                           Max.   :0.500   Max.   :1   
      score_order       score_type        score             rank      
     Min.   :0.5000   Min.   :0.750   Min.   :0.5010   Min.   : 6.00  
     1st Qu.:0.6875   1st Qu.:0.750   1st Qu.:0.5520   1st Qu.: 6.00  
     Median :0.7500   Median :0.875   Median :0.6305   Median :23.00  
     Mean   :0.7500   Mean   :0.875   Mean   :0.6135   Mean   :35.25  
     3rd Qu.:0.8125   3rd Qu.:1.000   3rd Qu.:0.6920   3rd Qu.:52.25  
     Max.   :1.0000   Max.   :1.000   Max.   :0.6920   Max.   :89.00  

narrowing down to top 10:

``` r
top_10 <- ranked_basins |>
  filter(rank <= 10) # these equate to rank 24

summary(top_10)
```

           X              FID             Lat              Lon         
     Min.   :  7.0   Min.   :  6.0   Min.   :-26.00   Min.   :-161.60  
     1st Qu.:108.2   1st Qu.:107.2   1st Qu.:-17.12   1st Qu.: -43.15  
     Median :181.0   Median :180.0   Median : -3.90   Median :  58.00  
     Mean   :184.6   Mean   :183.6   Mean   : -7.27   Mean   :  29.05  
     3rd Qu.:263.2   3rd Qu.:262.2   3rd Qu.:  1.15   3rd Qu.: 111.60  
     Max.   :370.0   Max.   :369.0   Max.   :  9.60   Max.   : 137.80  
         Type                Num           Inlet                Degr    
     Length:10          Min.   :  5.0   Length:10          Min.   :2.0  
     Class :character   1st Qu.: 79.0   Class :character   1st Qu.:2.0  
     Mode  :character   Median : 94.5   Mode  :character   Median :2.5  
                        Mean   :103.3                      Mean   :2.6  
                        3rd Qu.:154.0                      3rd Qu.:3.0  
                        Max.   :204.0                      Max.   :4.0  
       DegrNote            Strahler     StrahNote           StrahRef        
     Length:10          Min.   :1.00   Length:10          Length:10         
     Class :character   1st Qu.:2.25   Class :character   Class :character  
     Mode  :character   Median :3.50   Mode  :character   Mode  :character  
                        Mean   :3.10                                        
                        3rd Qu.:4.00                                        
                        Max.   :4.00                                        
        Ejecta            basin_id         score_preserve   score_inlet  
     Length:10          Length:10          Min.   :0.500   Min.   :0.50  
     Class :character   Class :character   1st Qu.:0.500   1st Qu.:1.00  
     Mode  :character   Mode  :character   Median :0.625   Median :1.00  
                                           Mean   :0.650   Mean   :0.95  
                                           3rd Qu.:0.750   3rd Qu.:1.00  
                                           Max.   :1.000   Max.   :1.00  
      score_order       score_type       score             rank     
     Min.   :0.0000   Min.   :0.75   Min.   :0.6720   Min.   :1.00  
     1st Qu.:0.3125   1st Qu.:0.75   1st Qu.:0.6770   1st Qu.:3.25  
     Median :0.6250   Median :1.00   Median :0.7155   Median :5.50  
     Mean   :0.5250   Mean   :0.90   Mean   :0.7235   Mean   :5.00  
     3rd Qu.:0.7500   3rd Qu.:1.00   3rd Qu.:0.7565   3rd Qu.:7.50  
     Max.   :0.7500   Max.   :1.00   Max.   :0.7950   Max.   :8.00  

median score for top 10: 0.7155 median for my selected: 0.6305

this is a pretty significant difference b/c the range is only .34-.80
globally

I think only 1 of my picks overlaps with the top 10 but lets check:

``` r
my_sites <- top_10 |>
  filter(basin_id %in% names(site_ids))
```

nvm its 2 –\> Gale and Holden

map 4 -\> top 10 sites
