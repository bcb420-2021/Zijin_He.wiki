**Objective**
* Practice to use g:profiler to conduct a over-expression analysis.
* Explore the result generated form g:profiler.

**Estimate duration**
4h

**Record**

1. Browse the web server for g:profiler: https://biit.cs.ut.ee/gprofiler/gost
2. Copy the sample gene list to the input box
![Input box for g:profiler](https://github.com/bcb420-2021/Zijin_He/blob/main/Journal/Images/inputbox.png)

3. Set parameter:
Significance threshold: BH (filter out false positive result)

Threshold: 0.05

Data sources: GO:BP, reactome, wikipathway.
Versions:
GO:BP – annotations: BioMart
classes: releases/2020-12-08
REAC – annotations: BioMart
classes: 2020-12-15
WP – 20201210

4. Click run query

**Result**
![The result after run g:profiler](https://github.com/bcb420-2021/Zijin_He/blob/main/Journal/Images/resultg.png)

![GO:BP result](https://github.com/bcb420-2021/Zijin_He/blob/main/Journal/Images/gobp.png)

Top term for GO:BP:

* Immune response
* Immune system process
* Regulation of Immune system process

Top term for Wikipathway:
* Allograft Rejection
* TYRPBP causal network
* Microglia pathogen phagocytosis pathway

Top term for REAC:

* Immune system
* Adaptive immune system
* Innate Immune system

Number of genes in genesets:

GO:BP:

* Immune response (2326)
* Immune system process(3322)
* Regulation of Immune system process (1625)

Wikipathway:
* Allograft Rejection (89)
* TYRPBP causal network (60)
* Microglia pathogen phagocytosis pathway (40)

REAC:

* Immune system (2116)
* Adaptive immune system (800)
* Innate Immune system (1073)

 Genes from the query found in the above genesets:

GO:BP:

* Immune response (283)
* Immune system process(311)
* Regulation of Immune system process (201)

Wikipathway:
* Allograft Rejection (33)
* TYRPBP causal network (27)
* Microglia pathogen phagocytosis pathway (18)

REAC:

* Immune system (222)
* Adaptive immune system (111)
* Innate Immune system (111)

Change the term size to 5-200, and the listed terms are changed in the result of GO:BP and REAC, but not for Wikipathway (since wikipathway terms have a small number of genes between 5-200 term size):

GO:BP:
* cellular response to interferon-gamma
* interferon-gamma-mediated signaling pathway
* regulation of T cell proliferation

REAC:

* Immunoregulatory interactions between a Lymphoid 
* Interferon gamma signaling
* Antigen processing-Cross presentation

Wikipathway:

* Allograft Rejection
* TYROBP Causal Network
* Microglia Pathogen Phagocytosis Pathway

Ovarian cancer expression subtype: Immune system and its regulation pathways, interferon gamma signaling pathway.

Geneset that found TFEC:

GO:BP:

* response to stimulus
* cellular response to stimulus
* response to stress
