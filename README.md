# Crime Analysis Pipeline

## Overview

This repository contains a Python data pipeline for preparing a Power BI-ready crime reporting dataset.

The pipeline uses official Police.uk crime data, processes monthly crime files, applies data quality checks, joins population and deprivation enrichment data, aggregates the records to a clear reporting grain, and exports one final CSV for reporting.

The focus is data engineering and handoff readiness, not full crime trend analysis inside Python.

## Final Reporting Grain

**police force × reporting month × crime category × LSOA**

Each final row represents the number of recorded crimes for one police force, in one month, for one crime category, in one LSOA.

## Data Not Included

The raw data, enrichment data and output CSV are not included in this repository because the files are large and can be downloaded from public sources.

To reproduce the pipeline, create these folders in the main project folder:

**raw_data**  
**enrichment_data**  
**outputs**

Then download the required files and place them in the correct folders.

## Data Setup

### 1. Police.uk crime data

Go to the Police.uk data download page:

https://data.police.uk/data/

Use the custom download option and select:

**Date range:** January 2024 to December 2025  
**Data type:** Street-level crime data  
**Police forces:** Metropolitan Police Service, West Midlands Police, Merseyside Police, West Yorkshire Police  

Download the files and place the monthly CSV folders/files inside:

**raw_data**

The notebook expects the Police.uk CSV files to be somewhere inside **raw_data**. It searches through subfolders automatically.

### 2. ONS police-force population data

Download the ONS police-force population estimates file:

https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/adhocs/3194populationestimatesforpoliceforceareasinenglandandwalesbysingleyearofageandsexmid1991tomid2024

Place the Excel file inside:

**enrichment_data**

Expected file name used by the notebook:

**policeforceareas1991to2024.xlsx**

### 3. Index of Deprivation data

Download the English Indices of Deprivation 2025 file from GOV.UK:

https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025

Use:

**File 7: All ranks, scores, deciles and population denominators**

Place the CSV file inside:

**enrichment_data**

Expected file name used by the notebook:

**File_7_IoD2025_All_Ranks_Scores_Deciles_Population_Denominators.csv**

## Main Files and Folders

**crime_analysis_pipeline_dc.ipynb**  
Main Jupyter Notebook containing the full pipeline from raw data loading to final CSV export.

**raw_data**  
Local folder for Police.uk monthly crime CSV files. This folder is not tracked in GitHub.

**enrichment_data**  
Local folder for population and deprivation enrichment datasets. This folder is not tracked in GitHub.

**outputs**  
Local folder where the final exported reporting dataset is saved. This folder is not tracked in GitHub.

**statement_of_work_crime_analysis.pdf**  
Explains the scope, pipeline approach, validation plan and deliverables.

**data_dictionary_crime_analysis.pdf**  
Defines the final CSV columns, data types, sources, calculations and assumptions.

**workflow_diagram_crime_analysis.pdf**  
Shows the pipeline flow from ingestion to final output.

## How to Run

Open **crime_analysis_pipeline_dc.ipynb** from the main project folder.

Run the notebook from top to bottom using the Anaconda Python environment.

The notebook uses relative folder paths, so the folder names must stay as:

**raw_data**  
**enrichment_data**  
**outputs**

The final CSV is exported into the **outputs** folder.

## Final Output

The final reporting dataset is:

**final_lsoa_powerbi_reporting_dataset.csv**

This file is designed for Power BI and includes cleaned, enriched and aggregated crime data.

## Validation Summary

The pipeline includes checks for file loading coverage, missing values, duplicate rows, lookup key uniqueness, join row counts, final reporting grain duplicates, required final fields, crime count reconciliation and export quality.

The final dataset is checked to confirm that the aggregated **crime_count** reconciles back to the cleaned source row count.

## Key Notes

The dataset represents recorded crime, not all crime that occurred.

Police.uk coordinates are anonymised and should only be used for approximate map visuals.

Population fields are included as denominators and should not be summed directly.

The main Power BI measure is **crime_count**.

For force-level rates, use a measure such as:

**SUM crime_count divided by MAX force_population_mid2024, multiplied by 1000**
