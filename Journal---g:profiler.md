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