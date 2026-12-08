# COVID-19 Cases in Mexico: Descriptive Analysis

## Project Overview

This project generates an automated HTML report summarizing characteristics of COVID-19 patients in Mexico. The report includes a descriptive table summarizing the prevalence of various comorbidities and a boxplot comparing age distributions between hospitalized patients and those who returned home.

The report can be customized to analyze either male or female patients.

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

**Requirements:** R, GNU Make, and pandoc (bundled with RStudio). R package dependencies are managed using `renv`.

1. Clone the GitHub repository to your local computer.

2. Navigate to the repository directory using `cd` in the terminal, or open the associated `.Rproj` file in RStudio to load the project environment.

3. In the terminal from the repository's root directory, run `make install` to restore the R package environment using the versions specified in `renv.lock`.

4. Run `make` to execute the analyses and generate the final report.

**Note:** `make install` downloads prebuilt package binaries from CRAN when they are available. If a package has to be built from source, you will need build tools: Xcode Command Line Tools on macOS (`xcode-select --install`) or Rtools on Windows.

The Makefile automatically executes the descriptive table and figure scripts, then renders the final HTML report.

The completed report will be saved as `report.html` in the main project directory.

To remove generated outputs and rebuild the report from scratch, run `make clean` followed by `make`.

## Customizing the Report

The report can be customized by modifying the `sex` parameter in `config.yml` to either "female" or "male".

After changing the configuration, save the `config.yml` file and run `make` again to regenerate the report.

Both analysis scripts use the selected sex to filter the dataset, and the rendering script passes the same parameter to `report.Rmd`.
