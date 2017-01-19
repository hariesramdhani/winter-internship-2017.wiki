#Day 1 - January 18th 2017

Today, I continued writing the [code](https://github.com/hariesramdhani/winter-internship-2017/blob/master/codes/geoES.py) and added two more implementations, eSummary and FTP. eSummary had been implemented to the code so instead of only printing out the `UIDs` as the output, it will also print out the title of the UIDs. FTP implementations hadn't been 100%ly done because I'm still trying to understand it by reading the [readme](ftp://ftp.ncbi.nlm.nih.gov/geo/README.txt). Also I spent like 30% of the time configuring [the repository](https://github.com/hariesramdhani/winter-internship-2017).

###New Implementation
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%201/day1-1.png" width="500" alt="-h Ubuntu terminal"/>
</p>
If the query returns any result the `UIDs` together with the titles will be printed out as the output and a question whether the user wants to download the data sets or not will pop out, if the query returns no result the program ends.
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%201/day1-2.png" width="500" alt="-h Ubuntu terminal"/>
</p>
Answering `yes` or `YES` or `Yes` will then ask the user the desired `UIDs` and after inputting the desired `UIDs` the user will be asked about the format that user intended.
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%201/day1-3.png" width="500" alt="-h Ubuntu terminal"/>
</p>
At the moment the code has not been finished yet and also I'm still thinking to come up with a faster algorithm because I believe the execution time can be a lot faster

###Minor Changes and Addition of FTP Download
<p align="center">
  <img src="https://github.com/hariesramdhani/winter-internship-2017/blob/master/wikiImages/day%201/day1-4.png" width="500" alt="-h Ubuntu terminal"/>
</p>
Now the FTP works and some bugs are fixed, it will download the file to the specified directory or to the folder where the code is executed if the directory is not specified.