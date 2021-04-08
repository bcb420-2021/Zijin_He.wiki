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
Download GSEA for Windows from here:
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

## Run GSEA in R
* Stucked, no error messge, waiting time > 1h
* Uninstall the GSEA application, install GSEA command line from [GSEA Download](https://www.gsea-msigdb.org/gsea/downloads.jsp)
* Still get stucked in R.

## Run GSEA directly in app
* Install GSEA app back.
* Load data to the GSEA.
ERRROR: ParseException

```
<Error Details>

---- Full Error Message ----
There were errors: ERROR(S) #:1
Parsing trouble
edu.mit.broad.genome.parsers.Par ...

---- Stack Trace ----
# of exceptions: 1
------Bad rnk file format exception - expected 2 fields but got: 1 line>-6.7518774033375<------
edu.mit.broad.genome.parsers.ParserException: Bad rnk file format exception - expected 2 fields but got: 1 line>-6.7518774033375<
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.RankedListParser._parse(RankedListParser.java:77)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.RankedListParser.parse(RankedListParser.java:57)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.readRankedList(ParserFactory.java:556)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.read(ParserFactory.java:756)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.read(ParserFactory.java:725)
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserWorker.doInBackground(ParserWorker.java:51)
	at java.desktop/javax.swing.SwingWorker$1.call(Unknown Source)
	at java.base/java.util.concurrent.FutureTask.run(Unknown Source)
	at java.desktop/javax.swing.SwingWorker.run(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(Unknown Source)
	at java.base/java.lang.Thread.run(Unknown Source)
```

According to the error message, there are rows that only have one field, by checking file which has rank value "-6.7518774033375", this row has a empty string as the GeneName.

Remove the rows that has empty string before write data into rnk file.

```
#ranked_gene_list <- ranked_gene_list[which(ranked_gene_list$GeneName != ""),]
```

## Visualize GSEA result in Cytoscape.

### Load data

I use Cytoscape 3.8.2 for Windows for analyzing GSEA. EnrichmentMap, GeneMania and AutoAnnotate apps are installed within the Cytoscape.

1. Open Cytoscape, click App > EnrichmentMap.
2. Click Scan a folder for Enrichment Map.
3. Load the file:

Enrichment pos > gsea_report_for_na_pos_1617822744025.tsv
Enrichment neg > gsea_report_for_na_neg_1617822744025.tsv
gmt > Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt
ranks > ranked_gene_list_na_pos_versus_na_neg_1617822744025.tsv

(We can also select the output folder from GSEA to upload the file to cytoscape)

4. Set FDR q-value cutoff to 0.01 so the genes in gene set definition file but not in expression file will be filtered out. [@em_threshold]
5. Other paramters remains default.
6. Click Build to build the network.
### Add annotation

I use AutoAnnotate app for annotation of the map.
1. Select > Select all nodes and edges
2. Apps > AutoAnnotate > New Annotate Set
3. Click check box for Layout network to prevent overlap.
4. Other parameters remains default.

## Interpretation

According to the network of GSEA, we find out that they are many over-expressed themes that cannot be explained by the model. The common feature of these novel pathways is that they are very general and could be included in many different biological process like glucose metabolism. Therefore we cannot infer the specific role of the these pathways in the model. 
We also some pathways related to junctional adhesion, like integrin signalling pathways and cadherin signalling pathways. This supports the idea in the original paper that inducing miR-330-3p could increase the junctional adhesion in ovarian cells. Some publications also show that the ovarian cell lines has explicit preference for integrin-mediated adhesion, which also explains the appearance of integrin signalling pathways in GSEA network. 
expressions > ca125_ranked_list.rnk

