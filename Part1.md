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

If this is your first time using RStudio, let's familiarize ourselves with the layout of the interface. 

<img width="960" height="540" alt="Rstudio" src="https://github.com/user-attachments/assets/e4296666-8039-414e-8e4e-53214e2b3363" />


## RStudio Projects 

I highly recommend setting up an RStudio Project for any project you will need to manage both data and analysis code. 

What happens when I create an R project? The working directory is set to project directory. 

The primary reason this is so important is so that you can use relative file paths (relative to your working directory). If you are using  absolute file paths in your code, which likely are long and contain a username (e.g. `C:/Bhav/Documents/myfile.txt`), your code won't work on any other computer. Using an R project will set the working directory to be inside your project directory, so you can specify file paths based on where you are in the project folder. We'll get some practice with this later. 

### Create a new project

Open up RStudio (go back to [Setup](Setup.html) if you don't have RStudio running).

<SLIDES?>File, New Project, Create Project in New Directory. Pick a name for your project.

By default, the .RProj file will have the same name as the directory. 

By default, RStudio also saves your workspace environment so that when you re-open a project, it picks up where you left off. However, and I would recommend turning this setting off. 

One of the reasons is that it can slow down RStudio when you're trying to open a project because there may be too many large objects taking up a lot of memory. This happens quicker than you would think with high-throughput datasets and with manuscript-quality figures. 

If there are important objects/variables in your evironment that you'd like to save, a better way is to use RDS objects, which can be written to disk. You can import/export RDS objects in your environment as needed (try these on your own later: `saveRDS()` or `readRDS()`). RDS objects can improve code readability and traceability, while saving .RData can leave workspaces messy with a lot of outdated or intermediate objects. 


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

### Set up your project directory structure

Let's create some directories inside our project. 


---

## File naming

While we're here talking about best practices, I highly recommend reading these slides: [How to name files by Jenny Bryan](https://speakerdeck.com/jennybc/how-to-name-files)



---

**Next:** [Part 2. Introduction to R markdown](Part2.html)
