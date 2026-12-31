---
title: Part 1. Project Management
description: Learn project management using RStudio
layout: default
parent: Workshop
nav_order: 1
---

# Part 1. Project Management

Using RStudio and a consistent directory structure to manage bioinformatics data, analysis and outputs. 

---

## Create a consistent directory structure 


One of the best pieces of advice a bioinformatics post-doc ever gave me was to organize my directory structure before looking at any data files. 

Create a standardized directory structure that works for you. There won't be a one-size-fits-all solution, and you'll quickly learn what works for your particular needs. And it's okay if you need to go back and come up with another solution if it turns out you don't really need to separate files into folders by date (or maybe you do...).  

Make a habit of creating a similar directory structure for every project and this will help you save time trying to find information. 


#### Example project directory structure

```text:
project-name
├─ project-name.Rproj               # Sets root working directory
├─ README                           # Project overview, instructions, etc.
├─ analysis/                        # Data analysis scripts or reports
    └─ 00_PCA_variance.Rmd
    └─ 01_DE_analysis.Rmd
    └─ 01_DE_analysis.html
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

---

## Use RStudio Projects to organize file paths

I would also highly recommend setting up an RStudio Project at the same time you create your project directories. 

What happens when I create an .Rproj? The working directory is set to project directory. 

The primary reason this is important is so that you can use relative file paths (relative to your working directory). If you are using  absolute file paths in your code, which likely be long and contain a username (e.g. `C:/Bhav/Documents/myfile.txt`), your code won't work on any other computer. Using an Rproj will set the working directory to be inside the project directory, so you can secify file paths based on where you are in the project folder. 

## Practice 

Open up RStudio (go back to [Setup](Setup.html) if you don't have RStudio running).
File, New Project, Create Project from Existing Directory. Select your project directory. By default, the .RProj file will have the same name as the directory. 


By default, RStudio also saves your workspace environment so that when you re-open a project, it picks up where you left off. However, and I would recommend turning this setting off. 

One of the reasons is that it can slow down RStudio when you're trying to open a project because there may be too many large objects taking up a lot of memory. This happens quicker than you would think with high-throughput datasets and with manuscript-quality figures. 

If there are important objects/variables in your evironment that you'd like to save, a better way is to use RDS objects, which can be written to disk. You can import/export RDS objects (try `saveRDS()` or `readRDS()`) in your environment as needed. RDS objects can improve code readability and traceability, while saving .RData can leave workspaces messy with a lot of outdated or intermediate objects. 



## File naming

While we're here talking about best practices for project management, we also need to address file naming conventions. I highly recommend reading these slides: [How to name files by Jenny Bryan](https://speakerdeck.com/jennybc/how-to-name-files)



---

**Next:** [Part 2. Introduction to R markdown](Part2.html)
