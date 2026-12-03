# Stier Lab Coding Sessions: Coding Session Two

R basics and the tidyverse, for undergraduates in the Ocean Recoveries Lab (Stier Lab) at UC Santa Barbara.

## What you will learn

Open `scripts/01_r_basics_tidyverse.qmd` in RStudio and work through it from top to bottom. Using the same reef tank data as Coding Session One, you will learn:

1. **R basics:** objects, types of data, vectors, comparisons, and functions
2. **The tidyverse:** tidy data, the `%>%` pipe, and the main dplyr verbs (`select()`, `filter()`, `mutate()`, `arrange()`, `group_by()`, and `summarize()`)
3. **ggplot2:** the grammar of graphics, mapping columns to color, and facets

When you finish, click **Render** to turn it into a web page.

## Get your own copy

This repository is a **template**. Each person makes their own copy, so you can save your work without changing anyone else's.

1. Click the green **Use this template** button near the top of this page, then **Create a new repository**.
2. Set **Owner** to your GitHub account and name it `stier-coding-session-two`.
3. Choose **Public**, then click **Create repository**.
4. On your new repository's page, click the green **Code** button and copy the link that starts with `https://`.
5. In RStudio, go to **File**, then **New Project**, then **Version Control**, then **Git**. Paste the link into **Repository URL** and click **Create Project**.
6. Open `scripts/01_r_basics_tidyverse.qmd` from the **Files** tab and start working.

When you commit and push, your work goes to **your** copy on GitHub.

## What is in this repository

| Folder or file | What it holds |
|---|---|
| `scripts/01_r_basics_tidyverse.qmd` | The activity you work through |
| `slides/01_r_basics_tidyverse_slides.qmd` | The slides from the session |
| `data/tank_data.csv` | The tank data (the same as Coding Session One) |
| `assets/` | The colors and fonts for your rendered pages. You do not need to edit these. |

## The data

`data/tank_data.csv` holds 2,123 readings recorded every 10 minutes from October 9 to October 23, 2026 by the tank's Neptune Apex controller. Each row is one moment in time.

| Column | What it measures | Units |
|---|---|---|
| `datetime` | Date and time of the reading (Pacific time) | Year-month-day hour:minute:second |
| `date` | Date only | Year-month-day |
| `hour` | Hour of the day | 0 (midnight) to 23 (11 p.m.) |
| `temperature` | Water temperature | Degrees Fahrenheit |
| `ph` | pH (acidity) | pH units |
| `orp` | Oxidation reduction potential, a measure of water quality | Millivolts |
| `salinity` | Salinity, measured by conductivity | Parts per thousand |
| `alkalinity` | Carbonate alkalinity, tested every 6 hours | Degrees of carbonate hardness |
| `calcium` | Calcium, tested every 6 hours | Parts per million |
| `magnesium` | Magnesium, tested every 6 hours | Parts per million |
| `light_watts` | Power used by the light | Watts |
| `heater_watts` | Power used by the heater | Watts |
| `return_pump_watts` | Power used by the return pump (moves water from the sump to the display) | Watts |
| `skimmer_watts` | Power used by the protein skimmer | Watts |
| `uv_sterilizer_watts` | Power used by the ultraviolet sterilizer | Watts |

## Learn more

| Resource | What it is |
|---|---|
| [R for Data Science (2nd edition)](https://r4ds.hadley.nz/) | The standard introduction to the tidyverse |
| [ggplot2: Elegant Graphics for Data Analysis](https://ggplot2-book.org/) | The full guide to ggplot2 |
| [Posit cheat sheets](https://posit.co/resources/cheatsheets/) | One-page summaries of dplyr, ggplot2, and more |
