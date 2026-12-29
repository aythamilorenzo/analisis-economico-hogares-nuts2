**Language:** [English](README.md) | [Español](README.es.md)

# 📊 Visual and Exploratory Analysis of Economic Factors (NUTS 2) (Spain | EU)

> **Final Project - Exploratory Data Analysis and Visualization (AEDV)**
> 
[![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)](https://www.r-project.org/)
[![Methodology](https://img.shields.io/badge/Methodology-CRISP--DM-orange?style=flat-square)]()
[![Data](https://img.shields.io/badge/Source-Eurostat-blue?style=flat-square)](https://ec.europa.eu/eurostat)
[![Technologies](https://skillicons.dev/icons?i=r,github,windows&perline=4)](https://skillicons.dev)
## 📝 Description
This project carries out an in-depth analysis of household income across European regions, with Spain as one of the central focuses (**NUTS 2**).
It has been structured following the **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*) standard to guarantee a reproducible workflow oriented towards both technical and business results.

## 🚀 Shortcuts
* 📄 **[View Project Report (Web)](https://aythamilorenzo.github.io/Analisis-ingresos-de-los-hogares-NUTS2/ModeloMemoriaProyectoPersonalAEDV.html)**
* 🌍 **[View Project Dashboard (Web)](https://aythamilorenzo.shinyapps.io/dashboardproyectopersonal/)**

## 🔄 Project Lifecycle

### 1. Business Understanding
The main goal is to identify and quantify regional economic disparities within the European Union. It aims to answer:
* What are the income gaps between the most and least favoured regions?
* Is there a clear geographic pattern (North-South / East-West)?

### 2. Data Understanding
Use of official **Eurostat** microdata, specifically the `nama_10r_2hhinc` dataset. Gross income, tax and social transfer variables are analysed to compute real disposable income per capita. A secondary
population dataset is also used to convert the figures to **per capita** values.

### 3. Data Preparation
* **Filtering:** Cleanup of the hierarchical NUTS 0 and 1 levels to isolate the analysis at the regional level (NUTS 2).
* **Merging:** Joining economic data with population censuses to obtain per capita metrics.
* **Wrangling:** Handling of missing values (NAs) and currency normalisation.

### 4. Modeling
* **Exploratory Analysis (EDA):** Generation of robust descriptive statistics.
* **Geospatial Analysis:** Creation of choropleth maps using the `sf` library to visualise the spatial distribution of wealth.

### 5. Evaluation
Findings are contrasted against the European Commission's cohesion reports. The results confirm the persistence of structural gaps despite the convergence funds.

### 6. Deployment
Deployment of the results through a dynamic **R Markdown** report, designed to be exported to PDF or HTML, and a **dashboard** built with the shiny library, allowing a simultaneous technical and executive reading.

---


## 📂 Project Structure
* `utilidades.R`: Support scripts with functions used across the different charts.
* `ModeloMemoriaProyectoPersonalAEDV.Rmd`: Raw code for the project development.
* `ModeloMemoriaProyectoPersonalAEDV.html`: Master notebook with the development of the 6 phases.
* `poblacion.csv` / `nama_10r_2hhinc.csv`: Datasets used in the analysis.
* `portada.jpg`: Image used as the cover of the project HTML.
* `ODS.xlsx`: Excel sheet with the sustainable development goals shown in the introduction phase of the project.
* `DashboardProyectoPersonal.Rmd`: Raw code for the dashboard development.

---

## ✅ Dependencies

* **IDE**: `RStudio`
* **Libraries used**: `DT`, `googlesheets4`, `kableExtra`, `flexdashboard`, `highcharter`, `fpp3`, `openxlsx`, `leaflet`, `geojsonio`, `plotly`, `ggplot2`, `gganimate`, `tidyverse`, `eurostat`, `knitr`
* **Other documents**: `utilidades.R`