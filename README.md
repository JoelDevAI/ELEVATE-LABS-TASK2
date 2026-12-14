# ELEVATE-LABS-TASK2
Task 2 of the internship in elevate labs
# Task 2: Exploratory Data Analysis (EDA)
Did basic exploratory data analysis on the Palmer Penguins dataset using Pandas, Matplotlib, and Seaborn.
## What I Checked
- Inspected dataset shape, missing values, and summary stats (`.describe()`).
- Plotted histograms (`histograms.png`) to see feature distributions and check for skew or multimodality.
- Plotted boxplots by species (`boxplots_by_species.png`) to compare medians, spread, and potential outliers.
- Generated a pairplot (`pairplot_species.png`) and correlation heatmap (`correlation_heatmap.png`) to check relationships between body measurements.
## Quick Takeaways
- Flipper length and body mass move strongly together, and Gentoo penguins tend to be larger and heavier than Adelie and Chinstrap.
- Bill length and bill depth separate species fairly well when looked at together rather than one column at a time.
- A few missing rows exist in numeric columns and `sex`, which should be handled cleanly before training any model.
