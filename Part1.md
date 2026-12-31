---
title: Part 1. Project Management
description: Learn project management using RStudio
layout: default
parent: Workshop
nav_order: 1
---

One of the best pieces of advice a bioinformatics post-doc ever gave me was to organize my directory structure before looking at any data files. 

Create a standardized directory structure that works for you. There won't be a one-size-fits-all solution, and you'll quickly learn what works for your particular needs. And it's okay if you need to go back and come up with another solution if it turns out you don't really need to separate files into folders by date (or maybe you do...).  

Make a habit of creating a similar directory structure for every project and this will help you save time trying to find information. 

Here's an example project folder structure we discussed:

```text:
project-name
├─ project-name.Rproj               # Sets root working directory
├─ README                           # Project overview, instructions, etc.
├─ analysis/                        # Data analysis scripts or reports
    └─ 00_PCA_variance.Rmd
    └─ 01_DE_analysis.Rmd
├─ inputs/                          # Cleaned datasets 
    └─ clinical_metadata.csv 
    └─ rna_counts/
        └─ rnaseq_count_matrix.csv
        └─ ...
    └─ flow_B_cell_panel
        └─ ...
    └─ sample_sheet.csv             # Sample sheet 
├─ outputs/                         # Figures, tables, exports
├─ scripts/                         # Data pre-processing scripts
    └─ Run_workflow.sh 
    └─ 00_compile_all_data.R
    └─ 01_data_QC.R
    └─ ...
├─ documents/                       # Manuscripts, slides
└─ ...
```

