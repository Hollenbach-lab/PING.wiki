# PING Tutorial 

## Introduction

PING is an R-based bioinformatic pipeline to determine killer-cell immunoglobulin-like receptor (KIR) copy number and high-resolution genotypes from short-read sequencing data.

## Download and install system dependencies 

In your Linux terminal (Ubuntu, CentOS), run the following commands if you do not already have these dependencies and RStudio.

System dependencies: 

`sudo apt install bowtie2 gzip samtools bcftools r-base gdebi-core wget libssl-dev libcurl4-openssl-dev`


Download RStudio:

`wget https://download1.rstudio.org/desktop/bionic/amd64/rstudio-1.3.1093-amd64.deb`


Install RStudio:

`sudo gdebi rstudio-1.3.1093-amd64.deb`



Install R packages: 

`install.packages(c("data.table","plotly","stringr","pryr","gtools","R.utils"),dependencies = T)`


Downloading PING:

Open a terminal window and use GitHub to download PING. Run the following command from the directory in which you would like to store PING: 

`git clone https://github.com/wesleymarin/PING.git`



## Run Script Overview

From the downloaded PING folder, open PING_run.R. Begin by setting the parameters in lines 34-38. 

**rawFastqDirectory** - a path to raw sequences or extracted sequences if the PING2 extractor step (line 77) has been previously completed succesfully. 

**fastqPattern** -  '_KIR_' to find already extracted files, or 'fastq' or other suffix that matches the data.

**threads** - set based on your computing capacity. 

**resultsDirectory** - a path to a folder (create this folder in advance) where you would like to store all pipeline output

**shortNameDelim** - if sample IDs are very long, you can set a delimiter to shorten them (ID will be characters before delim, ID's must be unique or else there will be an error)

Now you can run the script from beginning to end. The first function that you can expect to require some processing time will be the extractor (line 77). After this step, it can be helpful to check the sizes of your extracted files in your results directory. Extracted files that are larger than 1GB or smaller than 20MB are likely to fail, so you may want to consider trimming the larger files and discarding the smaller ones.