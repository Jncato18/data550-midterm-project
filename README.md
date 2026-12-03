# COVID-19 Cases in Mexico: Descriptive Analysis

## Project Overview

This project generates an automated HTML report summarizing characteristics of COVID-19 patients in Mexico. The report includes a descriptive table summarizing the prevalence of various comorbidities and a boxplot comparing age distributions between hospitalized patients and those who returned home.

The report can be customized to analyze either male or female patients and is generated using GNU Make.

## Repository Structure

| File/Directory | Description |
|---|---|
| `data/` | Contains the raw COVID-19 dataset |
| `code/01_descriptive_table.R` | Generates the descriptive table |
| `code/02_figure.R` | Generates the figure |
| `code/03_render_report.R` | Renders the final HTML report |
| `output/` | Stores generated tables and figures as RDS files |
| `config.yml` | Contains the customization parameter |
| `Makefile` | Defines the workflow for generating the report |
| `report.Rmd` | R Markdown source file for the report |
| `renv.lock` | Records R package dependencies |

## Building the Report

**Requirements:** R and GNU Make. R package dependencies are managed using `renv`.

1. Clone the GitHub repository to your computer.

2. Open the associated `.Rproj` file in RStudio to load the project environment.

2. Open the Terminal table and run `make install` to restore the R package environment using the versions specified in `renv.lock`.

3. Run `make` to generate the report.

The Makefile automatically executes the descriptive table and figure scripts, then renders the final HTML report.

The completed report will be saved as `report.html` in the main project directory.

To remove generated outputs and rebuild the report from scratch, run `make clean` followed by `make`.

## Customizing the Report

The report can be customized by modifying the `sex` parameter in `config.yml` to either "female" or "male".

After changing the configuration, run `make` again to regenerate the report.

Both analysis scripts use the selected sex to filter the dataset, and the rendering script passes the same parameter to `report.Rmd`.
