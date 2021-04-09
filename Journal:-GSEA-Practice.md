**Objective**
* Practice to use GSEA to conduct a preranked gene set enrichment analysis.
* Explore the result generated form g:profiler.

**Estimate duration**
10h

**Record**

1. Read the example for running GSEA in R [Enrichment Map Analysis Pipeline](https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html).

2. Download GSEA command line fro here [GSEA download](https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html)
3. Try to copy the code from example and run in Rstudio.

* ERROR: Cannot find params
* So I pull the repository to my own work place and try to knit the rmd.
* Get stucked. Stop the knit process and run the code chunck one by one in the rmd to debug.
* It seems that the code get stucked in this part:

```
if(run_gsea && java_version == "11"){
  command <- paste("",gsea_jar,  "GSEAPreRanked -gmx", dest_gmt_file, "-rnk" ,file.path(working_dir,rnk_file), "-collapse false -nperm 1000 -scoring_scheme weighted -rpt_label ",analysis_name,"  -plot_top_x 20 -rnd_seed 12345  -set_max 200 -set_min 15 -zip_report false -out" ,working_dir, " > gsea_output.txt",sep=" ")
  system(command)
} else if (run_gsea) {
  command <- paste("java  -Xmx1G -cp",gsea_jar,  "xtools.gsea.GseaPreranked -gmx", dest_gmt_file, "-rnk" ,file.path(working_dir,rnk_file), "-collapse false -nperm 1000 -permute gene_set -scoring_scheme weighted -rpt_label ",analysis_name,"  -num 100 -plot_top_x 20 -rnd_seed 12345  -set_max 200 -set_min 15 -zip_report false -out" ,working_dir, "-gui false > gsea_output.txt",sep=" ")
  system(command)
}
```

The command has succesullfy generated from first condition and probably passed into the GSEA pipeline but it stucks for so long time to get the result.

I choose to use GSEA software for analysis.

4. The rank file that I used [mesenchymal vs immuno](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk).

5. The geneset that I choose for running GSEA: [Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt ](http://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt)

6. Parameters:

![Parameters for running preranked GSEA](https://github.com/bcb420-2021/Zijin_He/blob/main/Journal/Images/paramshm.png)

* maximum geneset size of 200/ minimum geneset size of 15 -> To make the geneset range to becomes more specific and not too small.

* gene set permutation - 1000 -> more sample permutation for  multiple hypotheses testing purpose.

* No collapse to gene symbols -> the rank file has gene symbols.


**Result**

The reuslt report of running GSEA:

![](https://github.com/bcb420-2021/Zijin_He/blob/main/Journal/Images/result.png)


The top gene set returned for the Mesenchymal sub type:

![](https://github.com/bcb420-2021/Zijin_He/blob/main/Journal/Images/pos_result.png)

* Top hit gene set: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
* Enrichment score: 0.86
* NES: 2.54
* FDR q-value: 0.00
* Genes associated with it: FBN1, COL16A1, SPARC, COL1A2


The top gene set returned for the Immunoreactive subtype:

![](https://github.com/bcb420-2021/Zijin_He/blob/main/Journal/Images/neg.png)

* Top hit gene set: HALLMARK_INTERFERON_ALPHA_RESPONSE
* Enrichment score: -0.86
* NES: -2.86
* FDR q-value: 0.00
* Genes associated with it: PROCR, C1S, IFITM2, CNP


**Reference**

1. Gene Set Enrichment Analysis (GSEA) User Guide https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html
2. Enrichment Map Analysis Pipeline https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html