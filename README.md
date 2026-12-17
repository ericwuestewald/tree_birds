# Declining Bird Populations and Forest Loss in the American South

*Capstone project for the YSE Environmental Data Science Certificate.*

*Author: Eric Wuestewald*
*Last Updated: Nov 2026*

## **Overview**
North America has lost approximately one-third of its total bird population (nearly 3 billion birds) since the 1970s. Though there are numerous reasons for the decline of these populations, one of the largest is habitat destruction and fragmentation caused by agriculture, urban development, logging, and forest management. From 2000 to 2025, the American South experienced a significant population and development boom, adding over 7.5 million people at a 6% growth rate (nearly double the national average). During that time, Southern states were responsible for 75% of permanent deforestation across America to fuel their growth.

This project seeks to better understand the potential connection between habitat loss and breeding bird populations, so that developing population centers can make more informed decisions about how and where to develop while protecting local wildlife and managing conservation goals.

## **Research Questions**
Specifically, this project seeks to investigate the following questions:

1) How closely are forest habitat loss and loss of breeding bird populations correlated? 
2) Which birds are most affected by forest habitat loss?
3) Is temporary forest loss also correlated to declines in bird populations?
4) Which locations are most negatively affected by forest habitat loss and loss of breeding bird populations?

## **Data Sets**
To answer these questions, this research heavily utilizes the [United States Geological Survey's Breeding Bird Survey](https://www.usgs.gov/data/north-american-breeding-bird-survey-analysis-results-1966-2025), which has tracked over 420 bird populations along 4,100 survey routes across North America from 1966 to 2025. Each survey route is conducted in June by participants skilled in avian identification along a 24.5 miles long route with stops half a mile apart. At each step, participants count every bird they can hear or see with a .25 mile radius. Once analyzed, USGS provides raw data and an index of population abundance that can be used to estimate population trends and relative abundance at various geographic scales. These are yearly indexes of abundance estimated using a hierarchical model analysis for regions corresponding to the long-term ratio trend estimates, representing the expected average birds seen on a route in that region by an average BBS observer.

This research also uses [Global Nature Watch's annual tree cover loss](https://www.globalforestwatch.org/dashboards/country/USA/) and [drivers of tree cover loss](https://datasets.wri.org/datasets/dominant-drivers-of-tree-cover-loss-at-1km_) (2001-2025) datasets. This data from University of Maryland's GLAD lab captures any disturbances to tree cover (defined as woody vegetation at least five meters tall) at 30-meter resolution. Information from Global Nature Watch is then divided by human and natural causes and permanent or temporary causes. 

This project also plans to use GIS and eBird data to better understand and illustrate changing forest makeup and shifting trends in bird populations.

## Repository structure
```
tree_birds/
├── README.md ← you are here
├── raw_data/ ← original data, never edited
│ ├── bbs_regions.csv
│ └── bird_families.csv
│ └── USA.xlsx
│ └── bbs_data
│ │ └── 2026_dataset
│ │ │ └── SpeciesList.csv
│ │ │ └── 2026_analysis
│ │ │ │ └── BBS_Core_Indices_1996-2025.csv
├── clean_data/ ← output of 1_bbs_data_cleaning.ipynb and 2_tc_loss_data_cleaning.ipynb
│ └── amended_specieslist.csv
│ └── north_american_bird_abundance_1966-2025_clean.csv
│ └── tree_loss_data_2001-2025.csv
│ └── us_state_bird_abundance_by_forest_loss_2001-2025.csv
├── figures/ ← plots and tables
│ └── 3_southern_states_tc_loss_stats_2001-2025_table.png
│ └── 3_top_15_states_perm_tc_loss_2001-2025.png
│ └── 3_top_15_states_perm_tc_loss_2001-2025_table.png
│ └── 3_top_15_states_total_tc_loss_2001-2025.png
│ └── 3_top_15_states_total_tc_loss_2001-2025_table.png
└── scripts/ ← notebooks, numbered in the order they run
│ └── 0_project_setup.ipynb
│ └── 1_bbs_data_cleaning.ipynb
│ └── 2_tc_loss_data_cleaning.ipynb
│ └── 3_tree_cover_loss_analysis.ipynb
│ └── 4_bird_abundance_analysis.ipynb
│ └── 5_birds_vs_tc_loss_exploratory_analysis.ipynb
```

## How to run the code
All scripts are Google Colab notebooks written in R. Run them in number order:
1. `scripts/0_project_setup.ipynb` creates the project folder and subfolders in Google Drive.
2. `1_bbs_data_cleaning.ipynb` reads, joins, binds, preprocesses, and cleans raw files from the bbs_data folder, as well as bbs_regions.csv, bird_families.csv, and SpeciesList.csv, and writes amended_specieslist.csv and north_american_bird_abundance_1966-2025_clean.csv.
3. `2_tc_loss_data_cleaning.ipynb` reads, joins, binds, reshapes, preprocesses, and cleans information from Global Nature Watch's tree cover loss and drivers spreadsheets (USA.xlsx) and writes tree_loss_data_2001-2025.csv and us_state_bird_abundance_by_forest_loss_2001-2025.csv.
4. `3_tree_cover_loss_analysis.ipynb` loads in the tree cover loss csv from `2_tc_loss_data_cleaning.ipynb` and examines it for broad trends across the U.S., the southern United States, and individual states.
5. `4_bird_abundance_analysis.ipynb` loads in the bbs data csv from `2_tc_loss_data_cleaning.ipynb` and uses it to graph overall changes in relative bird populations across the southern United States.
6. `5_birds_vs_tc_loss_exploratory_analysis.ipynb` loads in both csvs from `2_tc_loss_data_cleaning.ipynb` and uses them to look for broad correlations, trends, and connections between tree cover loss and changes in relative abundances of bird populations throughout the southern United States.
7. Each notebook must first mount to Google Drive through Python, then switches to R runtime. 

## Data cleaning steps
`1_bbs_data_cleaning`
1. **Created data frame and used `rbind` to amend SpeciesList.csv with missing AOU values** AOU values are numbers representing specific bird species. Some number values for common bird species occurred in the BBS_Core_Indices_1996-2025.csv, but did not match up to values in the original SpeciesList.csv.
2. **Dropped french_comnmon_name, renamed english_common_name to common_name** to remove bloat and match with other data sets.
3. **Created data frames reflecting common names for bird families and orders and combined them with species list using `left_join` by AOU** to ensure easy filtering by common names for hawks, woodpeckers, perching birds, and etc.
4. **Used `rename` on BBS_Core_Indices_1996-2025.csv columns to match with amended_specieslist.csv, common order, and bird_families.csv data sets, then used `left_join` by AOU** to combine the four data sets.
5. **Read in bbs_regions data set and combined it with `left_join` by region** to translate geographical regions, states, and country codes for easy filtering and contextual understanding.
6. **Used `relocate` on columns** to arrange them in a more visually understandable order.
7. **Removed duplicates**.
8. **Used `filter` to remove NA values** from relative_abundance (index) and common_name columns and create a clean data set.

`2_tc_loss_data_cleaning.ipynb`
1. **Pulled U.S. and U.S. state tree cover loss databases from Global Nature Watch excel spreadsheet, renamed columns to match, and combined them with `rbind`**.
2. **Filtered data by 30 percent threshold tree canopy density** to match driver data set and commonly used thresholds for measuring tree cover loss.
3. **Removed remaining threshold information and extent_2010_ha column**, the latter of which represented a different measure of tree density that doesn't match up with the remaining methods or measurements.
4. **Reshaped columns with `pivot_long`** to combine years into one column and yearly loss values into another.
5. **Converted hectares to square kilometers** for easier graphing and to utilize a more commonly understood unit of measurement.
6. **Pulled US and US state tree cover loss driver databases from Global Nature Watch excel spreadsheet, renamed columns to match, and combined them with `rbind`**.
7. **Converted hectares to square kilometers**
8. **Reshaped columns with `pivot_wide`** to separate six individual reasons for tree cover loss and their respective loss amounts by state and year.
9. **Used `mutate` to add three new columns combining temporary, permanent, and unknown tree cover loss drivers by state by year**.
10. **Used `relocate` to move columns for easier visual grouping**.
11. **Used is.na to convert NAs in newly created columns into 0s** so unreported values don't disturb other reported data.
12. **Nulled unnecessary threshold and country columns of the tree cover loss driver data set**.
13. **Used `left_join` by location and year to combine tree cover loss data with tree cover loss driver data**.
14. **Renamed and standardized columns**.
15. **Used `mutate` to create unknown_loss_sqkm column** from yearly_loss_sqkm - (temp_loss_sqkm + perm_loss_sqkm)). 
16. **Used `group_by` and `cum_sum` to create cumulative columns for yearly tree cover loss, permanent tree cover loss, temporary tree cover loss, unknown tree cover loss, and specific driver data by location and year.** Now the data reflects the individual yearly loss for these categories as well as the cumulative total loss for multiple points of analysis.
17. **Used `mutate` to created new column showing remaining forest cover** from 2000 tree cover data - cum_perm_loss_sqkm
18. **Used `left_join` by location and year to combine the tree cover loss data from step 13 with the final product from `1_bbs_data_cleaning`**.
19. **Removed duplicates**.
20. **Used `filter` to remove NA values** from yearly_loss_sqkm, perm_tc_loss_sqkm, and temp_tc_loss_sqkm and create clean .csv file.

`3_tree_cover_loss_analysis.ipynb`
1. **Loaded in tree cover loss data** from `2_tc_loss_data_cleaning.ipynb`.
2. **Calculated percentages of all variables** relative to total US tree cover loss data with `mutate` and `pct`.
3. **Refined dataset to look  at total cumulative tree cover loss statistics from 2001-2025** by using `rename`, `relocate`, `select`, and `filter`**.
4. **Created a shareable table and graph organizing top 15 states responsible for largest total tree cover loss and the percentage of total US tree cover loss** by selecting location, total_loss_sqkm, and pct_total_loss, filtering US data into its own variable, using `slice_max` and `order_by` to select the top 15 states, and binding the US data variable back to the bottom. I also rounded the numbers for ease, used `tableGrob` to convert the table to a png and saved the figure.
5. **Created a shareable table and graph organizing top 15 states responsible for largest permanent tree cover loss and the percentage of total US permanent cover loss** by selecting location, total_loss_sqkm, and pct_total_loss, filtering U.S. data into its own variable, using `slice_max` and `order_by` to select the top 15 states, and binding the U.S. data variable back to the bottom. I also rounded the numbers for ease, used `tableGrob` to convert the table to a png and saved the figure.
6. **Created a large, table of statistics from census-designated US southern states** by filtering each state, using `arrange` and `desc` to sort, creating a new variable titled south_total that uses `bind_rows` and `summarise` `across` all columns that calculates total southern state percentages, filtering U.S. data into its own variable and using `bind_rows` to add US data to the end, and selecting *only* the total cumulative columns from 2001 to 2025. I also rounded the numbers for ease, used `tableGrob` to convert the table to a png and saved the figure.

`4_bird_abundance_analysis.ipynb`
1. **Loaded in bbs bird abundance data** from `2_tc_loss_data_cleaning.ipynb`.
2. **Used `filter` to select only census-designated U.S. southern states and remove all unnecessary birds for this analysis**, including water birds (waterfowl, shorebirds, wood storks, cranes/rails/allies, pelicans/herons/ibises/allies, grebes, and frigates/cormorants/allies) and any additional marsh, desert, non-forest, and etc. birds (including the "Bank Swallow", "Barn Swallow", "Black-chinned Sparrow", "Black-tailed Gnatcatcher", "Black-throated Sparrow", "Boat-tailed Grackle", "Bobolink", "Burrowing Owl", "Cave Swallow", "Cactus Wren", "Canyon Towhee", "Canyon Wren", "Cassin's Sparrow", "Chihuahuan Raven", "Cliff Swallow", "Common Grackle", "Crissal Thrasher", "Curve-billed Thrasher", "Dickcissel", "Ferruginous Hawk", "European Starling", "Gambel's Quail", "Grasshopper Sparrow", "Greater Prairie-Chicken", "Greater Roadrunner", "Horned Lark", "House Sparrow", "Lark Bunting", "Lesser Nighthawk", "Marsh Wren", "Northern Harrier", "Northern Rough-winged Swallow", "Red-winged Blackbird", "Ring-necked Pheasant", "Rock Wren", "Rufous-crowned Sparrow", "Savannah Sparrow", "Scaled Quail", "Seaside Sparrow", "Swamp Sparrow", "Verdin", "Vesper Sparrow", "White-throated Swift", and "Yellow-headed Blackbird").
3. **Used `ggplot` to create a graph looking at all remaining birds from 2001-2025 in the southern U.S. and `facet_wrap` to organize them by order**
4. **Used `ggplot` to create an individual graph for each of these bird orders, facet wrapped by either location or common_family** (in the case of perching birds, which has a large number of individual families and species).

`5_birds_vs_tc_loss_exploratory_analysis.ipynb`
1. **Loaded in full bbs bird abundance and tree cover loss data** from `2_tc_loss_data_cleaning.ipynb`.
2. **Used `filter` to select only census-designated U.S. southern states and remove all unnecessary birds for this analysis**, including water birds (waterfowl, shorebirds, wood storks, cranes/rails/allies, pelicans/herons/ibises/allies, grebes, and frigates/cormorants/allies) and any additional marsh, desert, non-forest, and etc. birds (including the "Bank Swallow", "Barn Swallow", "Black-chinned Sparrow", "Black-tailed Gnatcatcher", "Black-throated Sparrow", "Boat-tailed Grackle", "Bobolink", "Burrowing Owl", "Cave Swallow", "Cactus Wren", "Canyon Towhee", "Canyon Wren", "Cassin's Sparrow", "Chihuahuan Raven", "Cliff Swallow", "Common Grackle", "Crissal Thrasher", "Curve-billed Thrasher", "Dickcissel", "Ferruginous Hawk", "European Starling", "Gambel's Quail", "Grasshopper Sparrow", "Greater Prairie-Chicken", "Greater Roadrunner", "Horned Lark", "House Sparrow", "Lark Bunting", "Lesser Nighthawk", "Marsh Wren", "Northern Harrier", "Northern Rough-winged Swallow", "Red-winged Blackbird", "Ring-necked Pheasant", "Rock Wren", "Rufous-crowned Sparrow", "Savannah Sparrow", "Scaled Quail", "Seaside Sparrow", "Swamp Sparrow", "Verdin", "Vesper Sparrow", "White-throated Swift", and "Yellow-headed Blackbird").
3. **Used `n_distinct` and `unique` to calculate the total remaining 184 bird species and organize them alphabetically**
4. **Used `select` to graph only common_name, location, year, relative abundance, and cumulative tree cover loss variables**
5. **Used `ggplot` to create a rough `geom_point` graph looking at total tree cover loss vs relative abundance**. This graph showed a rough inverse correlation, but had too many points to know for sure.
6. **`Used pivot_wide to convert common_name column into individual columns with `values_from` relative_abundance column** for easier correlation analysis.
7. **Alphabetized columns** by creating a new bird_cols variable that used `select` and `names` to gather all bird species columns and using `relocate(all_of(sort(bird_cols)))`.
8. **Moved bird species columns to the front of the data frame and tree cover loss columns to the end for easier visual analysis in `ggcorr`** with `relocate`.
9. **Used `filter` and `cor` to create correlation matrices for each state examining correlation for all 184 total bird species**
10. **Used `filter` and `cor` to create a correlation matrix for the total of all southern states examining correlation for all 184 total bird species across 16 states**
11. **Created a graph to chart the relative abundance of individual bird species vs tree loss over time**. The code converts sqkm to sqmi through `mutate(cum_perm_loss_sqmi = (cum_perm_loss_sqkm / 2.589988) / 10)`, plots one y variable based on relative_abundance and another based on tree cover loss / a scale factor (roughly the max value of tree cover loss / max value of the relative abundance), uses a `facet_wrap` by location, creates a `sec.axis` * the scale factor for permanent tree cover loss, uses `labs` to create a title and change title and color of legend, changes the color of the left and right y axis, and moves the legend to the bottom of the chart.
   
## **Known data issues:**
-BBS indices are representative of whole integers but have been processed to average survey results across multiple routes, as well as adjustments for different types of bird behavior, expertise of the surveyor, and other expressions of uncertainty, making some numbers fractional and hard to immediately understand. 
-2020 data is missing from the USGS BBS indices due to lack of collection during the COVID-19 Pandemic. 
-Global Nature Watch's breakdowns of permanent and temporary data do not perfectly add up to total yearly losses. That small gap comes from tree cover loss that their model did not classify. The model is only run on areas where loss makes up at least .5% of a 1 kilometer cell, as very small loss areas are hard to classify accurately. This leaves some small, scattered areas of loss that are not assigned to any driver category. That area is best classified as an 'unknown' driver.

## Status and next steps
- [x] Set up the project folder and GitHub repository
- [x] Clean and combine the raw data
- [ ] Exploratory plots (started, but needs more work to establish trends)
- [ ] Correlation plots of tree cover loss and bird indices
- [ ] Maps of common sites with shifting bird indices 
      
## AI Disclosure
I used Google's Gemini models to search names of functions and refine formatting. AI was also used occasionally to debug error messages.
