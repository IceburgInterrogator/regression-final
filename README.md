# Final Assignment

This repository contains a reproducible R/Quarto project 
- **Track:** Multiple linear regression (initial project plan)
- **Language:** R
- **Data:** Own thesis dataset, stored at `data/regression_final_project.csv`
- **Report:** `Final_Proj.Rmd`

## Render

Install [Quarto](https://quarto.org/) and R. In R, install the one required package:

```r
install.packages("readxl")
```

From this directory run:

```bash
quarto render Final_Proj.Rmd --to html
```