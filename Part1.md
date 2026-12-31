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

1. **Console** - this is where you can type and execute R commands. When you open a file, the top of this panel becomes file editor and console will move down. You can run command directly from the file editor.
2. **Environment** - this is where you will see any saved objects, variables. There's also an indicator of memory usage. The broom icon can be used to clear objects out of the evironment to free up memory. 
4. **Directory explorer** - this is where you will see your directories and files. 


## RStudio Projects 

I highly recommend setting up an RStudio Project for any project you will need to manage both data and analysis code. 

What happens when I create an R project? The working directory is set to project directory. 

The primary reason this is so important is so that you can use relative file paths (relative to your working directory). If you are using  absolute file paths in your code, which likely are long and contain a username (e.g. `C:/Bhav/Documents/myfile.txt`), your code won't work on any other computer. Using an R project will set the working directory to be inside your project directory, so you can specify file paths based on where you are in the project folder. We'll get some practice with this later. 

### Create a new project

Open up RStudio (go back to [Setup](Setup.html) if you don't have RStudio running) and click **File**, **New Project**. 

<img width="472" height="394" alt="image" src="https://github.com/user-attachments/assets/4a9a0bb1-a7d6-484e-967e-fc049be3b420" />

**Create Project in New Directory**. Pick a name for your project (I've just used project). 

<img width="543" height="388" alt="image" src="https://github.com/user-attachments/assets/c8ffaf5a-c943-4489-92a4-d733970e184e" />

<img width="532" height="381" alt="image" src="https://github.com/user-attachments/assets/5b2249cf-5ed2-4fb8-aee2-2914ad402af7" />

<img width="534" height="383" alt="image" src="https://github.com/user-attachments/assets/0025f053-9d85-4c35-8edb-527070caaa37" />

You will now see an .Rproj file appear in the directory explorer. By default, the .RProj file will have the same name as the directory. 

Let's check where our working directory is set using the `getwd()` command in the console:

<img width="612" height="354" alt="image" src="https://github.com/user-attachments/assets/6529bc4e-ba9a-4827-90ce-59201235b02e" />

It has printed out "/home/rstudio/project/". This is my working directory, so if I need to refer to any files I don't need to include this prefix in my file paths. 

You can open/close projects from the drop down menu at the top right. 

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/5f09d95c-7f94-4164-92c3-e1d9f826e7c6" />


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

Let's create some directories inside our project. In the directory explorer, click the button that says **Folder**. 

<img width="532" height="200" alt="image" src="https://github.com/user-attachments/assets/c71b5c9e-1ec4-463d-87f1-54d1352ab3f8" />

Let's create folders called *analysis*, *inputs*, and *figures*. 

<img width="515" height="243" alt="image" src="https://github.com/user-attachments/assets/e115d2cc-da39-4f2b-9eea-afb829c57d04" />

Let's also add a README file. **File**, **New File**, **Text File**.

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/bea70614-ca17-4206-aefb-d80d9b116a6e" />

Add some notes such as "This is my practice data analysis project from CAN-ASC workshop Feb 15, 2027." and save the file.

<img width="535" height="444" alt="image" src="https://github.com/user-attachments/assets/3bd3810e-bc19-4016-a014-067176a016ce" />


---

## File naming

While we're here talking about best practices, I highly recommend reading these slides: [How to name files by Jenny Bryan](https://speakerdeck.com/jennybc/how-to-name-files)

---

## Expand your RStudio skills (optional) 

If there are important objects/variables in your evironment that you'd like to save and re-use in different parts of your code, use RDS objects, which can be written to disk. RDS objects can improve code readability and traceability, while relying on objects in your environment can leave workspaces messy with a lot of outdated or intermediate objects. You can import/export RDS objects in your environment as needed.

Try these commands on your own later: `saveRDS()` or `readRDS()`. 

---

**Next:** [Part 2. Introduction to R markdown](Part2.html)
