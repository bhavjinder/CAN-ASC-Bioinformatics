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


I've provided a smaller count matrix we can use in this workshop that includes 500 genes out of the entire dataset. 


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
