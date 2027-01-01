---
title: Part 3. Starting an analysis
description: Starting an analysis
layout: default
parent: Workshop
nav_order: 3
---

# Part 3. Starting an analysis

Learn to import datasets into RStudio and perform basic quality control (QC) checks.

---

## Study background

For the practice dataset used this workshop, you can refer back to the published [study by Filbertine et al.](https://doi.org/10.1093/jleuko/qiag100) for more details.

The goals of this study were to study differences in neutrophil gene expression in females with systemic lupus erythematosus (SLE) compared to healthy controls. Excess neutrophil apoptosis and release of neutrophil extracellular traps (NETs) are a hallmark feature that causes the production of auto-antibodies in patients with SLE, however, it's not known what genes are invovled in regulating this neutrophil phenotype. 

We will focus on part of the study, specifically on the experiment wherein mRNA was isolated from ultra-pure blood neutrophils. 

In short, mRNA was sequenced using the Illumina NovaSeq X Plus platform. Short reads were aligned to the human reference genome (hg38) using HISAT2 (v2.2.1) and counts were generated using featureCounts with default parameters. 

We will not be learning how to perform these pre-processing steps, instead, we'll learn how to import this experimental data into RStudio and start an analysis to make sense of these data. 


---

## Importing data

We will be importing two data files into our .Rmd: 

- `samples.csv` - a metadata file containing all samples and their associated genotypes (SLE, or Healthy Control)
- `toy_count_matrix.csv` - a smaller count matrix (only 500 genes)

These files can be found under the `inputs/` folder. 

Insert a new code chunk. Let's call it `input_files`. 

Use the `read.csv()` function to read the data file. You'll need to specify the path to the file (will be relative to where your .Rmd file is saved).

To save everything in an object called `samples`, we can use `<-` to assign the output of the function to `samples`. 

```r
# Read in sample sheet
samples <- read.csv("../inputs/samples.csv")
```

If you look in the environment panel, you'll see an new object. You can click on it to see what data is saved in this object. 

<img width="856" height="271" alt="image" src="https://github.com/user-attachments/assets/5665a500-34d4-4472-87ad-e3447d18335c" />

Reading in the count matrix is similar, but a little bit more complex to get it in a format that is readable by the DESeq2 package (see the [vignette](https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html) for more details). 

In this case, I'm assigning the first column of data to be saved as rownames (these are the gene names). 

The entire object is saved as a matrix (by default, it's saved as a dataframe, but DESeq2 expects a matrix). 

The `check.names = FALSE` parameter keeps column names exactly as they are written. Because the IDs are numbers, the function tries to convert them to numeric. 🙃 

```r
# Read in count matrix
cts <- as.matrix(read.csv(file="../inputs/toy_count_matrix.csv",
                          row.names=1, check.names = FALSE))
```

Try examining the `cts` object and you'll notice gene names are saved as row names and each column has an ID that should match up with the sample IDs in my sample sheet. 

It's useful to read in all of your input files at the beginning of your document so it's clear which data you're evaluating and it's easy to update and re-run your code if you need to use newer versions of input files. 


---

## Quality Control (QC) and unit testing


---

## Building a DESeq2 object

---

## Count data QC

---

## Principal Component Analysis

---

## PCA plot using ggplot



---

**Next:** [Part 4. Optional Differential Gene Expression](Part4.html)
