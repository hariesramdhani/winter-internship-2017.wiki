# Day 14 - February 6, 2017

Today I mostly worked with what I have been working on since Sunday. Continued writing the [Dirty Codes](https://github.com/hariesramdhani/winter-internship-2017/blob/master/src/parkinsonDE.ipynb).

For the purpose of reproducing the study (the first one is [Distrubution of Log Fold Change](https://github.com/hariesramdhani/winter-internship-2017/blob/master/src/Distribution%20of%20Log%20Fold%20Change.ipynb)) I use Python, because Python has IPython Notebook thus it will be easier to present the results of the analysis. The analysis can also be done in R (actually the author of the study mostly did the analysis in R).

There are several modules that I use for the analysis (I explained it in the [notebook](https://github.com/hariesramdhani/winter-internship-2017/blob/master/src/Distribution%20of%20Log%20Fold%20Change.ipynb)). What I did in the first notebook is:
- Created the distribution of the log<sub>2</sub> fold changes for both the RNA-seq and MS3 proteomics data
- Calculated the number of the up regulated and down regulated genes for each data
- Analyzed the intersection of the log<sub>2</sub> fold changes distribution between the MS3 Proteomics and RNA-Seq data
- Generated the venn diagram to see the genes that are found in both of RNA-seq and MS3 proteomics data set
- Analyzed the genes with significant p-value and top ten genes with the highest p-value and with the highest fold changes
- Compare the fold changes value between the intersection of the RNA-seq and MS3 proteomics data set.

Today I also tried to learn how to generate `heatmaps` using `python-seaborn`. Took a look at the TOPGo and how can we visualize the results (which then I found that we cannot use TOPGo to visualize the data but we can use other R libraries). 
