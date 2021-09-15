## Common Errors
**Fastq pattern incorrect**

`Attempting automatic fastq pairing in test_sequence/ using fq 
Error in min(sapply(strList, nchar)) : invalid 'type' (list) of argument`

- Check that line 35 specifies the fastq file suffix that matches your data.




**Incorrect delimitor or uneven number of files**

`Attempting automatic fastq pairing in test_sequence/ using fastq
Error in general.paired_sample_objects(rawFastqDirectory, fastqPattern,  : 
  Was not able to pair fastq file names, please check that fastqPattern and sampleDirectory are set correctly.` 

- Check that the delimitor set in line 38 is not cutting of the files names such that each sample does have a unique ID.
- PING requires paired-end reads. Check that each sample has two fastq files, and the only difference in labeling one sample is a "1"/"2". 


**Samples too small or large**

`Error: cannot allocate vector of size 2.2 Gb`
`