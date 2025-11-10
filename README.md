## Description


This project deals with spatio-temporal modelling the weekly COVID-19 cases in Middle Layer Super Output Areas (MSOAs) in Greater London area, UK.


We have applied the daily movement/activity data from Mapbox, which is calculated by aggregating anonymized location data from mobile devices by day by geographic tiles of approximately 100-meter resolution. It provides measures of relative human activity (walking, driving, etc) over both space and time, presented as an activity index. More details of the datasets can be seen [here](https://docs.mapbox.com/data/movement/guides/)


# Spatiotemporal Analysis of COVID-19 Spread and Human Mobility in London

## Overview

This repository contains the R code for analyzing the relationship between human mobility patterns and COVID-19 incidence rates in London during 2020. The analysis uses the endemic-epidemic approach of @heldandMeyer .

## Project Structure

```

├── R               # Core modeling scripts
│   ├── create_graph.R          # Create spatial neighborhood graphs
├── data/                      # Data directory 
│   ├──Boundary: are the boudaries of 983 MSOAs in Greater London Area. 
│   ├──processed_data: Preprocessed covid-19 datasets, mobility and activity datasets
│   
└── model_run.Rmd              # Main model implementation
```


## Dependencies

### Required R Packages

```r
# Core packages
library(sf)          # Spatial data handling
library(sp)          # Spatial data handling
library(dplyr)       # Data manipulation
library(tidyr)       # Data tidying
library(arrow)       # Parquet file support
library(lubridate)   # Date handling

library(surveillance)# Epidemiological analysis



# Spatial analysis
library(spdep)       # Spatial dependence

# Visualization
library(ggplot2)     # Plotting
library(viridis)     # Color scales
library(patchwork)   # Combine plots

# Additional
library(fuzzyjoin)   # Fuzzy matching for time periods
library(Matrix)      # Sparse matrices
library(classInt)    # Classification intervals
```

<!-- ## Data Requirements

### Input Data

1. **Mobility Data**: Activity indices from Mapbox Movement dataset
   - Format: CSV with columns: `XLON`, `XLAT`, `AGG_DAY_PERIOD`, `ACTIVITY_INDEX_TOTAL`
   - Temporal coverage: January-December 2020
   - Spatial coverage: Greater London

2. **COVID-19 Data**: Weekly case counts by MSOA
   - Sources: UK Health Security Agency

3. **Boundary Data**: MSOA and LAD shapefiles
   - MSOA 2011 boundaries for London
   - Local Authority District boundaries

4. **Origin-Destination Matrices**: Travel patterns during COVID-19
   - Source: ONS travel-to-work estimates

5. **Population Data**: Mid-year population estimates 2020
   - Source: ONS population estimates by MSOA -->


Execute the main model in [RMarkdown](/model_run.Rmd):

```r
rmarkdown::render("model_run.Rmd")
```

## Reproducibility

To ensure reproducibility:

1. Use R version 4.0+ with specified package versions



## Citation

<!-- If you use this code, please cite:

```
[Your Paper Citation Here]
``` -->


## Acknowledgments

- Mapbox for mobility data
- UK Health Security Agency for COVID-19 surveillance data
- Office for National Statistics for population and boundary data
- Surveillance Package developers
