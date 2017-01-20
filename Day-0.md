# Day 0 - January 17th 2017

I started with reading the '[Entrez Programming Utilities Help](https://www.ncbi.nlm.nih.gov/books/NBK25501/)' which I downloaded from the [GEO Programming Access page](https://www.ncbi.nlm.nih.gov/geo/info/geo_paccess.html) that Prof. Tunahan gave the other day, to get a grasp of what I'm going to do next. I started designing the program in a piece of paper and implemented it on Python3, using three different libraries; _**re**_ for the regular expression job, _**argparse**_ for the argument parsing job and _**urllib**_ for requesting the xml from the NCBI GEO Database. Explanation of each line of the codes are written on the [code](https://github.com/hariesramdhani/winter-internship-2017/blob/master/src/geoES.py).

<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%200/day0-1.png" width="500" alt="-h Ubuntu terminal"/>
</p>

On the 0th-Day, I created a simple 'GDS-ID returning' program which contains of one positional argument and four positional arguments. **(See picture above)**

For example, I want to search GEO Data Sets of keyword 'cancer', so I type `python3 geoES.py cancer` and the first 20 GDS ID of the results will appear (default `--retmax` is 20);
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%200/day0-2.png" width="500" alt="-h Ubuntu terminal"/>
</p>
To obtain more files, `--retmax` value can be changed to the desired number for example `30`
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%200/day0-3.png" width="500" alt="-h Ubuntu terminal"/>
</p>

Using the program I can also search for more specific and complicated query, for example; I want to search for the first 5 `prostate cancer` data sets that were uploaded within the last `60 days` and only the ones which have the term on its `title`
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%200/day0-4.png" width="500" alt="-h Ubuntu terminal"/>
</p>
It is also possible that the query will return no result because such data sets don't exist in the GEO database.
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%200/day0-5.png" width="500" alt="-h Ubuntu terminal"/>
</p>

**Features to be implemented on Day 1:** Give a short summary of each IDs and feature to download data sets through FTP directly from the terminal