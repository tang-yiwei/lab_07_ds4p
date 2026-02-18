Lab 07 - Conveying the right message through visualisation
================
Yiwei Tang
2/18/2026

### Load packages and data

``` r
library(tidyverse) 
```

### Exercise 1

The two lines are plotted under different y-axis scales. Therefore,
making it hard to compare the two conditions side-by-side without the
bias from the different y scales. When fixing the visualization, I will
plot the two lines under the same y scale so it would make more sense to
compare the trend and magnitude of the values.

``` r
df <- tribble(
  ~date, ~type, ~count,
  "7/12/2020", "Mask", 25.2,
  "7/12/2020", "No Mask", 9.9,
  "7/13/2020", "Mask", 19.7,
  "7/13/2020", "No Mask", 9.2,
  "7/14/2020", "Mask", 19.6,
  "7/14/2020", "No Mask", 10.5,
  "7/15/2020", "Mask", 20.5,
  "7/15/2020", "No Mask", 10.9,
  "7/16/2020", "Mask", 19.8,
  "7/16/2020", "No Mask", 10.95,
  "7/17/2020", "Mask", 19.7,
  "7/17/2020", "No Mask", 9.5,
  "7/18/2020", "Mask", 20.5,
  "7/18/2020", "No Mask", 9.5,
  "7/19/2020", "Mask", 20.0,
  "7/19/2020", "No Mask", 9.1,
  "7/20/2020", "Mask", 20.7,
  "7/20/2020", "No Mask", 8.5,
  "7/21/2020", "Mask", 21.4,
  "7/21/2020", "No Mask", 8.5,
  "7/22/2020", "Mask", 19.9,
  "7/22/2020", "No Mask", 8.8,
  "7/23/2020",  "Mask", 19.9,
  "7/23/2020",  "No Mask", 8.7,
  "7/24/2020",  "Mask", 20.5,
  "7/24/2020",  "No Mask", 9.8,
  "7/25/2020",  "Mask", 19.0,
  "7/25/2020",  "No Mask", 9.9,
  "7/26/2020",  "Mask", 19.6,
  "7/26/2020",  "No Mask", 10.1,
  "7/27/2020",  "Mask", 17.0,
  "7/27/2020",  "No Mask", 9.6,
  "7/28/2020",  "Mask", 16.2,
  "7/28/2020",  "No Mask", 9.6,
  "7/29/2020",  "Mask", 16.4,
  "7/29/2020",  "No Mask", 9.7,
  "7/30/2020",  "Mask", 16.5,
  "7/30/2020",  "No Mask", 10.0,
  "7/31/2020",  "Mask", 16.0,
  "7/31/2020",  "No Mask", 9.0,
  "8/01/2020",  "Mask", 16.1,
  "8/01/2020",  "No Mask", 9.2,
  "8/02/2020",  "Mask", 15.8,
  "8/02/2020",  "No Mask", 9.0,
  "8/03/2020",  "Mask", 15.9,
  "8/03/2020",  "No Mask", 9.2
)

df <- df %>% 
  mutate(date = as.Date(date, format = "%m/%d/%Y"))
```

### Exercise 2

``` r
df %>% 
  ggplot(
    aes(x = date,
        y = count,
        color = type
        )
  ) +
  geom_line(size = 1) +
  theme_minimal() +
  scale_color_viridis_d() +
  scale_x_date(
    limits = c(as.Date("2020-07-12"), as.Date("2020-08-03")),
    date_breaks = "3 day",
    date_labels = "%m/%d/%Y"
  ) +
  labs(
    title = "Kansas COVID-19 7-Day Rolling Average of Daily Cases/Per 100K Population",
    subtitle = "Mask Counties Vs. No-Mask Mandate Counties",
    x = "",
    y = "",
    color = ""
  ) +
  theme(plot.title.position = "plot",
        axis.text.x = element_text(
          angle = 45,
          hjust = 1,
          size = 8
        )) +
  options(
    repr.plot.width = 30,
   repr.plot.height = 6
  )
```

    ## Warning: Using `size` aesthetic for lines was deprecated in ggplot2 3.4.0.
    ## ℹ Please use `linewidth` instead.
    ## This warning is displayed once per session.
    ## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
    ## generated.

![](lab-07_files/figure-gfm/visualizaiton-1.png)<!-- -->

Add exercise headings as needed.
