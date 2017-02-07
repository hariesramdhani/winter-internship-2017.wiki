# Day 13 - February 3, 2017

I started the day reading the DESeq2 documentation, tried to understand what's in the result [(differential expression) data](ftp://ftp.ncbi.nlm.nih.gov/geo/series/GSE68nnn/GSE68719/suppl/GSE68719_mlpd_DESeq2_diffexp_pmi_age_rin_default.txt.gz) and tried to compare it with the data containing [normalized counts of reads](ftp://ftp.ncbi.nlm.nih.gov/geo/series/GSE68nnn/GSE68719/suppl/GSE68719_mlpd_PCG_DESeq2_norm_counts.txt.gz) to get a grip what will I do next.
<p align="center">
<b>Differential Expression Data</b>
</p>
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%2013/day13-0.png" width="500" alt="-h Ubuntu terminal"/>
</p>

<p align="center">
<b>Normalized Counts Data</b>
</p>
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%2013/day13-4.png" width="500" alt="-h Ubuntu terminal"/>
</p>

I found that the differential expression data has eight columns, two of them are the same as the ones in the normalized data (`EnsemblID` and `symbol`) and the other six have to be calculated using statistical methods. To calculate these values I decided to code on [Jupyter Notebook](jupyter.org/). The code for this analysis is saved to /src folder titled parkinsonDE.ipynb (the [code](https://github.com/hariesramdhani/winter-internship-2017/blob/master/src/parkinsonDE.ipynb) will always be updated).

Since the real data is big, I decided to create a copy of the data called test.txt which contains only three different genes, thus I don't have to test it on all of the data unless the code is fully written. Using Python `pandas` and `scipy` library I could calculate several values like the `base mean`, `fold change` and `log 2 fold change` but the values are very different from the DESeq2 results and as far as I know, this was caused by the fact that the values from DESeq2 results were shrunk for more precision.

<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%2013/day13-5.png" width="700" alt="-h Ubuntu terminal"/>
</p>

I then decided to just analyze the differential expressed gene data because I can come up with more complicated mathematical equations.