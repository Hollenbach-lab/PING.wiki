## Manual Threshold Setting

Line 85 is the ping_copy.manual_threshold function, which will require you to manually set copy thresholds based on automatically generated plots for each gene. You can toggle between plots in the bottom right corner pane of RStudio, or open the plots in a separate tab from the copyPlots folder of your results directory. The console will prompt you evaluate the plot and enter the total copy number, and the thresholds for separation of samples with different copy numbers. These manual entries populate the '[resultsDirectory]/manualCopyThresholds.csv' file, which you can adjust if you make a mistake while responding in the console. Additionally, if you have to rerun the script, you can set `use.threshFile = T` to avoid having to set the thresholds again.  

In the examples below, the colorful horizontal lines appear after all the thresholds have been set. 


![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.39.00+PM.png) 

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.39.18+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.39.35+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.39.49+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.40.06+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.40.21+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.40.37+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.40.49+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.41.00+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.41.10+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.41.19+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.41.44+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.41.53+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.42.14+PM.png)

![](https://pingcopyplots.s3.us-east-2.amazonaws.com/Screen+Shot+2021-09-01+at+12.42.26+PM.png)
