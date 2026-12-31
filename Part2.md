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


---

##

---

## Expand your RStudio skills (optional) 

If there are important objects/variables in your evironment that you'd like to save and re-use in different parts of your code, use RDS objects, which can be written to disk. RDS objects can improve code readability and traceability, while relying on objects in your environment can leave workspaces messy with a lot of outdated or intermediate objects. You can import/export RDS objects in your environment as needed.

Try these commands on your own later: `saveRDS()` or `readRDS()`. 

---

**Next:** [Part 3. Start your own analysis](Part3.html)
