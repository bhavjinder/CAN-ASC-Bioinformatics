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

Before moving on, make sure you have both `samples` and `cts` objects in your environment. 

---

## Quality Control (QC) 

Now that we've read in our input files, it's important to perform some quality control (QC) checks on our data. This can be really helpful in catching any errors and ensuring that our data meet our expectations before analysis. 

I'll provide a few basic checks, but you'll likely want to develop your own QC checks based on your specific dataset. 

In this section I'm introducing some new syntax. `%>%` is called a pipe (can also use `|>` in newer versions of R) which essentially passes the left-hand side into the right-hand side function. 

I'm also using some dplyr functions like `group_by()` and `summarise()` to calculate these basic measurements. 

```r
# How many samples are in my sample sheet? 
samples %>% 
  summarise(n())

# How many samples are in my count matrix? 
ncol(cts)

# Do all the samples in my sample sheet have data in the count matrix? 
all(samples$sampleID == colnames(cts))

# Are all the samples in my count matrix in my sample sheet? 
all(colnames(cts) == samples$sampleID)

# How many samples of each genotype are in my dataset? 
samples %>% group_by(genotype) %>%
  summarise(n())

```

You should see that there are 21 samples in the sample sheet and the count matrix and all of the IDs match. However, when we check how many samples there are per genotype, there's an extra category called `HeathyControl` (likely a typing error)! 

We'll have to fix this before moving on. We could open the `samples.csv` file and edit this typo. However, that would also leave no record of you changing the input file. We can instead fix this error in our code and document that we found this error. We then maintain a record of such changes. In this case, this isn't a major problem, but hopefully you can appreciate that making changes to input files can be lost, overwritten, and forgotten as you get deep into an analysis. Having a record in your .Rmd and code can easily help you keep track of such changes. 

One way to fix this error is to go back to where you read your input file and update the code: 

```r
# Read in sample sheet
samples <- read.csv("../inputs/samples.csv") %>%
  # One of the genotypes had a typo so I'm updating to fix it  
  mutate(genotype = case_when(genotype=="HeathyControl" ~ "HealthyControl",
                              .default = genotype))
                             
```

`case_when()` function evaluates sequential `condition ~ value` pairs inside `mutate()` to create or modify columns based on multiple logical rules, returning the value of the first matching condition. In this, if the genotype matches the typo, I'm assigning the correct value. By default, I don't want to change anything. 

I also want to go one step further and `factor` this variable. A `factor` is a way of storing categorical variables that have a fixed set of known groups (in this case, HealthyControl or SLE). This is important for statistical modeling as methods like DESeq2 need to assign a "reference" category. 


```r
# Factor genotype
samples$genotype <- factor(samples$genotype)
```

You won't see any changes to the object directly, but you can check the levels that are assigned in the console to confirm this worked: 

<img width="612" height="199" alt="image" src="https://github.com/user-attachments/assets/2c5869b1-31a3-4aa3-8380-610670c2164f" />

Re-run your code, including QC checks, and you should now only see two genotype groups, **HealthyControl** (10 samples) and **SLE** (11 samples). 

One last thing I want to do is check the range of counts in my count matrix. 

```r
# What are the minimum, maximum, and mean of my count data? 
min(cts)
max(cts)
mean(cts)
```

You've done some basic QC and you're ready to move on! 

---

## Building a DESeq2 object

Building a DESeq2 object entails combining both the RNA-seq count matrix and the sample sheet with information about genotypes. We've already checked that the order of sample IDs is the same between the two objects and we've factored our genotype variable. Since there's only two groups, we don't really care which group is used as the reference.

Insert a new code chunk (maybe call it `deseq_object`) and enter the following code: 

```r
# Build a DESeq object with count matrix + sample sheet
dds <- DESeqDataSetFromMatrix(countData = cts,
                              colData = samples,
                              design = ~ genotype)
```

You can read in more depth and detail in the [DESeq2 vignette](https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#the-deseqdataset). 

The `design` formula is used to specify the variables that you want to use for modeling differential gene expression. The theory behind DESeq2 modeling is not discussed here, but you can find more details again on the [vignette](https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#theory-behind-deseq2). If you're not sure about how you should be modeling your dataset, I'd suggest getting some feedback from a statistician! They're great! 😊

Now that our DESeq2 object is set up, let's do a quick check on the size. Use the `dim()` function to check the dimensions (# rows and columns). 

```r
# Check dimensions of my deseq object
dim(dds)
```

You should see the dimensions are 500 rows (# genes) and 21 columns (# samples). 


---

## Principal Component Analysis (PCA) and ggplot

Finally, let's make a visualization! 

How can we present this transcriptomic data in a way that we can start to visualize it and learn from the data? 

One first step in visualizing high-throughput data is to reduce the dimensionality and evaluate it in 2-dimensions. A principal component analysis (PCA) can do just that. 

But we can't use our raw counts for PCA. Thave have to be normalized in order to account for differences in sequencing depth between samples, and read lengths. There are many different methods for normalization, and we're going to use the variance stabilizing transformation (vst) to normalize our raw counts. 

Insert a new code chunk (call it `pca`) and try the following code: 

```r
# Let's use varianceStabilizingTransformation to normalize our counts
vst.cts <- varianceStabilizingTransformation(dds, blind=TRUE)

# Let's run PCA on the vst-transformed counts 
# I want to save the data so I can manipulate it and customize the plot
pcaData <- plotPCA(vst.cts, intgroup=c("genotype"), ntop=500, returnData=TRUE)

# Round the percent variance
percentVar <- round(100 * attr(pcaData, "percentVar"))

```

I have my data ready for visualization in the variable `pcaData`. 

I'm going to use `ggplot` to visualize these data. `ggplot` is a popular data visualization package to build publication quality images by mapping data variables to visual elements. You can add layers to a plot using `+` to customize it to your liking. 

In this case, I want to plot the first two principal components (PC1, PC2) on the x- and y-axes, with my data colored by genotype so I can compare Healthy Controls and SLE. I want to add points for each sample with a size of 5. 


```r
ggplot(pcaData, aes(x=PC1, y=PC2, color=genotype)) +   # Plot PC1 vs PC2, and color by genotype
  geom_point(size=5) +                                 # Add points of size 5
  scale_color_manual(values=c("#6E6A9A", "#729585"))+  # Manually assign two colours
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +   # Label for the x-axis
  ylab(paste0("PC2: ",percentVar[2],"% variance")) +   # Label for the y-axis
  theme_classic(base_size=20)                          # Use the classic theme, with base font size 20
```

Hopefully you're able to see a visualization of your data that looks similar to this: 

<img width="420" height="300" alt="image" src="https://github.com/user-attachments/assets/179214e3-c6e8-4508-828d-a7c8b8c88f6e" />

---

## Putting it altogether

If you **knit** your entire .Rmd file now, you will have the full analysis saved with all output in the .html file, and you should see your PCA plots saved under `figures/`. 

So... what exactly did we find in this example? 

Well, based on PCA, it looks like gene expression of neutrophils collected from SLE patients clusters distinctly away from the healthy controls! The next steps would be to look in detail using DESeq2 to model the gene expression differences that are significantly associated with SLE compared to the controls to start digging into regulatory mechanisms that may be at play. 

---


Phew! You made it to the end! Just think about how much fun it'll be to keep going. 😅 

