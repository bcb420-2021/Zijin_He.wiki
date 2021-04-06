**Objective**
* Perform non-thresholded pathway analysis using ranked data.
* Interprete the result from the analysis.

**Estimate duration**

20h




## Learn to add child documents to A3 notebook

* Use the chunck option child to add child document to the end of another document.

```
{r test-main, child = 'child.Rmd'}
```

* Cannot add a document twice to one document if the r code has a label (causes duplicate labels)
Error message when has two {r test-main, child = 'child.Rmd'} in the code:

```
processing file: ./child.Rmd
Quitting from lines NA-7 (./child.Rmd) 
Error in parse_block(g[-1], g[1], params.src, markdown_mode) : 
  Duplicate chunk label 'test-child', which has been used for the chunk:
plot(trees)
Calls: <Anonymous> ... process_file -> split_file -> lapply -> FUN -> parse_block
```

## Installing GSAE
Download GSEA from here:
[GSEA Download](https://www.gsea-msigdb.org/gsea/downloads.jsp)

![GSEA download](https://github.com/bcb420-2021/Zijin_He/blob/main/Journal/Images/GSEA.png)

## Installing packages
* The package that I used for A3:
* Note that RCy3 needs to use BioManager to install:

```
 if (! requireNamespace("RCy3", quietly = TRUE)) {
     install.packages("RCy3")
 }
```

Error:

```
Warning in install.packages :
  package ‘RCy3’ is not available for this version of R

A version of this package for your version of R might be available elsewhere,
see the ideas at
https://cran.r-project.org/doc/manuals/r-patched/R-admin.html#Installing-packages
```
