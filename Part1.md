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

**Create Project in Existing Directory**.  

<img width="532" height="384" alt="image" src="https://github.com/user-attachments/assets/aafc784e-a61b-43b5-bdcc-0721ab5ccbe3" />

<img width="530" height="376" alt="image" src="https://github.com/user-attachments/assets/78fb31f6-42de-4777-85e8-77ff54f814f0" />

You will now see an .Rproj file appear in the directory explorer. By default, the .RProj file will have the same name as the directory. 

<img width="496" height="294" alt="image" src="https://github.com/user-attachments/assets/246993cb-f8ea-45d7-86d6-49106aaa784b" />


Let's check where our working directory is set using the `getwd()` command in the console:

<img width="514" height="448" alt="image" src="https://github.com/user-attachments/assets/bb5db9ad-9d6f-4b38-bf7d-e33c130fe0e4" />

The output of this command is `/workspaces/CAN-ASC-RNA-Seq`. This is my working directory, so if I need to refer to any files I don't need to include this prefix in my file paths. 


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

You should already see two folders here: `docs` and `inputs`, and a few other files. Have a look around and see if you can navigate inside folders. Inside the `inputs` folder are two files that we will use later in the workshop. 

Try opening the file `samples.csv`. This is a metadata file listing all the samples and their associated genotypes. You can close this when you're done. 

<img width="612" height="344" alt="image" src="https://github.com/user-attachments/assets/9b6acb6c-be1f-4f02-b739-e9fdffb9d560" />

To move back up a level, you can click the two .. next to the green up arrow, OR you can directly click on a folder in the path written above (these are clickable links). 

Since we already have a folder for our input data, let's create an *analysis* directory and a *figures* directory. In the directory explorer, click the button that says **Folder** or **New Folder** and enter a name. Note that the folder will be created where you are currently.

<img width="532" height="200" alt="image" src="https://github.com/user-attachments/assets/c71b5c9e-1ec4-463d-87f1-54d1352ab3f8" />

<img width="515" height="243" alt="image" src="https://github.com/user-attachments/assets/e115d2cc-da39-4f2b-9eea-afb829c57d04" />

Let's also add a README file. **File**, **New File**, **Text File**.

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/bea70614-ca17-4206-aefb-d80d9b116a6e" />

Add some notes such as "This is my practice data analysis project from CAN-ASC workshop Feb 15, 2027." and save the file.

<img width="535" height="444" alt="image" src="https://github.com/user-attachments/assets/3bd3810e-bc19-4016-a014-067176a016ce" />

Enter the path as follows: 

<img width="340" height="150" alt="image" src="https://github.com/user-attachments/assets/aef77e1b-3747-4911-b18a-5f8767abe8a8" />


---

## How to Close a Project

If you need to stop at any point, you can close (and open) projects from the drop down menu at the top right. 

<img width="361" height="243" alt="image" src="https://github.com/user-attachments/assets/8ce76051-6a9f-467a-a467-a857cddfdad9" />

You can also shut down RStudio with the red power button at the top right. 

If you're using a Codespace, you will also need to go back and stop the Codespace. See the [Setup](Setup.html) page for detailed instructions.  

---

## File naming

While we're here talking about best practices, I highly recommend reading these slides: [How to name files by Jenny Bryan](https://speakerdeck.com/jennybc/how-to-name-files)

---

**Next:** [Part 2. Introduction to R markdown](Part2.html)
