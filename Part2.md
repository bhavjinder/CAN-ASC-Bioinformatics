---
title: Part 2. Introduction to R markdown
description: Introduction to R markdown
layout: default
parent: Workshop
nav_order: 2
---


# Part 2. Introduction to R markdown

Best practices for data reproducibility using R Markdown

---

## R markdown

R markdown is a file format (.Rmd) for creating dynamic, reproducible documents in R that combine written plain text (can be formatted!), executable "code chunks" and their output. 

It's a great tool to use like a lab notebook to compile your documentation + code + results altogether in one place. 

An .Rmd file has three main parts: 

- YAML header: metadata at the top (between --- lines), such as title, author, date, output format
- Markdown text: narrative text that can be formatted
- Code chunks: executable blocks of code (R, or other languages), wrapped in triple backticks 

To create an R markdown file in RStudio, go to **File**, **New File**, **R Markdown**. 

<img width="612" height="530" alt="image" src="https://github.com/user-attachments/assets/74af0efe-0bb1-401b-bcd6-cd1746595001" />

You can specify a title, author and date, as well as output formats. When you render an R markdown file, it will save the output as HTML, PDF, or Word document. This makes it really easy to share your reports with others. Let's keep the default HTML output setting and click **OK**. 

<img width="538" height="480" alt="image" src="https://github.com/user-attachments/assets/81bd888a-9c3c-49c7-aecb-59733c9045a3" />

Before we go any further, let's save this file in our `analysis` folder (I'm calling it My_Analysis.Rmd).

<img width="528" height="434" alt="image" src="https://github.com/user-attachments/assets/f9b04e25-eb38-4eef-b00a-114d12bc2e6a" />

As mentioned earlier, you can see the three main parts of the R markdown file

- YAML header (delimited between ---'s)
- Markdown text (any text in white space, outside of the header)
- Code chunks (grey boxes wrapped in triple backticks)

<img width="735" height="472" alt="image" src="https://github.com/user-attachments/assets/fb55662c-4f23-4e22-867f-83c1f93843ff" />

Markdown text can be formatted. You can open up the [RMarkdown cheatsheet](https://rstudio.github.io/cheatsheets/rmarkdown.pdf) in another tab/window if you want to play with some common syntax. E.g. headers can be written starting with a **#** (largest is a single #, second is ##, third is ###). 

Each code chunk starts with a standard line inside curly brackets {} that specifies: 
- coding language (`r`)
- unique name for chunk (no spaces),
- any chunk-specific parameters 
  + `include=FALSE` will run the code silently without displaying any code or output
  + `echo=FALSE` will run the code and display output (but not display code)
  + `eval=FALSE` will not run the code, but it will display the code

It's important that each code chunk has a unique name. You won't be able to **knit** your file if there are any duplicate chunk names. 

If you want to set parameters for every code chunk in your document, rather than typing it out in each chunk, you can set it globally using `knitr::opts_chunk$set()`. We will come back to this later. 


---

## How to run code in .Rmd file

You might notice that code chunks have green buttons to the top right. The triangle *play* button runs the code inside that chunk (so you don't have to go back and forth with the console).

<img width="612" height="58" alt="image" src="https://github.com/user-attachments/assets/a9bfc86f-7448-4a1e-922a-b92c49e424a1" />

Try running one or more of the code chunks that are shown by default. You'll notice the output is shown right below the code chunk. 

<img width="613" height="184" alt="image" src="https://github.com/user-attachments/assets/38e6cc19-f2d8-49b7-b0d8-45873a658465" />

You might notice a button **Run** at the top of the file. You can also use this menu to help run code in your .Rmd file. 

<img width="837" height="504" alt="image" src="https://github.com/user-attachments/assets/23caba74-49da-4224-8ca7-d9109c842863" />


---

## Knit

You may have also noticed a button **Knit**. This calls a backend engine (called knitr) to render the entire .Rmd file into the requested output format (html file in our case). 

Try pressing Knit. It might take a minute to render (your browser might block it from opening a new window, so if you see a Pop-Up blocked error, click **Try Again**).

A new html file should open, which is the final rendered version of your .Rmd file! You can **knit** a file at any point when you're writing your .Rmd file (you probably should do this multiple times as you go). You can even click **Knit on Save** to generate the document every time you save. 

This html file will be automatically saved in the same location as your .Rmd file: 

<img width="492" height="244" alt="image" src="https://github.com/user-attachments/assets/f228b911-b0c2-4891-a103-ac84e5b8ceae" />


---

## Customize our R markdown

Let's take a few minutes now to customize our .Rmd file for our data analysis using some more tips and tricks that will help elevate your reproducible research skills even further. 

Feel free to create a new R markdown file if you want to keep this practice file. 

Delete everything from lines 12 onwards (keep the code chunk named `setup`).

---

### Session Info

The very first customization I recommend is to include your session information at the bottom of your .Rmd. 

What is session info?

R has a built in function called `sessionInfo()` that prints all the details of your current R session, including the R version, operating system, and all attached packages and their versions. Always do this at the start. This is really helpful, especially if you update packages at some point and you're not sure exactly what you used for your code. The versions dare saved alongside your code and documentation. Winning! 

Click **Code**, **Insert Chunk** 

<img width="560" height="237" alt="image" src="https://github.com/user-attachments/assets/9d2809d8-106f-40ea-a18b-d2a782fbe6e0" />

Give this chunk a name (e.g. sessionInfo) and include the following code: 

```r
sessionInfo()
```

Notice what happens when you **knit** your file now. 

<img width="612" height="476" alt="image" src="https://github.com/user-attachments/assets/1da7dbc3-eff8-443d-b3ea-45ed876bb912" />

---

### Load libraries at the start

Another important standard practice is to load your libraries at the start, preferably in the `setup` chunk. This will help you with immediate error detection, managing any conflicts between packages (if functions have the same name), and front-load your start up overhead. 

Let's use the command `library(tidyverse)` in our setup chunk: 

<img width="446" height="254" alt="image" src="https://github.com/user-attachments/assets/e68e5e4e-0e9b-46b4-8c44-d5e2800faf5f" />

If you **knit** your file again now, you will see additional packages included in the session information. 

The tidyverse is a collection of R packages that are useful for "tidying" data, or wrangling with your data to put it into a format that is desirable for understanding patterns and creating useful visualizations. I won't be going into much detail about this, but there are plenty of courses to learn basics of tidyverse and data science in general that can be helpful as part of bioformatics data analysis. See [Resource](Resources.html) for some suggestions. We'll be using some basic functions in the next part of this workshop. 

Also try to load `library(DESeq2)`. 

We will also be using DESeq2 package for working with our RNA-seq count matrix. 


---

### Set global knitr options

Lastly, let's set some global options that will set us up for success. Specifically, I want any output images to be saved in my `figures` folder that I made earlier. This will help me keep all my images organized in one place. While we're at it, let's also learn how to save images in multiple formats (e.g. png and pdf). 

Update your `setup` chunk as follows: 

```r
knitr::opts_chunk$set(echo = TRUE,
                      fig.path = "../figures/",
                      dev = c("png", "pdf"),
                      dpi = 300)
```

Keep in mind that image file names will be the same as the code chunk's name. So make sure you provide detail in your code chunk names. For example, if I'm putting together a manuscript, I might name my code chunk `Figure_1_PCA_plot`. With that same token, try to organize your code chunks to only output 1 plot per chunk. It's okay if you end up with multiple images per chunk (the names will be appended with numbers). 

---

### Document as you go! 

So far, we haven't done any documentation. Whoops! I want to show you how easy it is to document as you're writing code in your .Rmd files. 

Sometimes you're really in the flow of writing your analysis, keep going! But periodically go back and add comments and information about decisions you make, or what certain parts of the code are doing. The sooner you document, the easier it will be for you and others reading your code. This is something I try to do as part of my thought process as I'm writing code. At the very bare minimum, remind yourself to do it before logging off. You'll thank yourself later. 

Spend a few minutes adding some markdown text (in the white spaces), and in your code chunks (grey spaces). 

***Note.** Comments in code chunks need to start with # and will be ignored on execution. 

Here's what my .Rmd file looks like after I've added some documentation: 

<img width="373" height="480" alt="image" src="https://github.com/user-attachments/assets/f4108712-6fd1-4fed-aa84-f610f2615629" />

---

## Expand your RStudio skills (optional) 

If there are important objects/variables in your evironment that you'd like to save and re-use in different parts of your code, use RDS objects, which can be written to disk. RDS objects can improve code readability and traceability, while relying on objects in your environment can leave workspaces messy with a lot of outdated or intermediate objects. You can import/export RDS objects in your environment as needed.

Try these commands on your own later: `saveRDS()` or `readRDS()`. 


---

### Resources 

[RMarkdown cheatsheet](https://rstudio.github.io/cheatsheets/rmarkdown.pdf)

[DESeq2 Vignette](https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)


---

You're ready to take it another step further and start some data analysis! 

**Next:** [Part 3. Start your own analysis](Part3.html)




