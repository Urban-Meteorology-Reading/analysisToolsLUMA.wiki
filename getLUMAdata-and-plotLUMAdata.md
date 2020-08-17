If data, of an instrument, is suspect it can be useful to see how it has developed over time. Simply extracting data from files on the RACC in itself can be very useful. That is what the functions getLUMAdata and plotLUMAdata can achieve.

```r
?getLUMAdata
?plotLUMAdata
?plotTimeSeries
```

provide supplementary information to this.

## getLUMAdata

Extract data from files the RACC to R.

### Example 1: getting processed EC data

Here we get IMU eddy covariance data. Note that this is the ECpack data as ECpack is specified as TRUE in instrument. For other instruments ECpack *doesn't* need to be included in instrument.

```r
instrument <- list(id = 'LI7500A', site = 'IMU', ECpack = TRUE) #define the id and site as it's listed on the metadata site. omit EC pack to plot non-ECpack data 
level <- 1 # as an integer
startDate <- as.Date('2020-03-06') #start and end date must be class 'Date'
endDate <- as.Date('2020-03-09')
variables <- c('C_CO2', 'Q_E') 
fileTimeRes = '30min' # for processed data the file time resolution must be manually defined as there's often several options.
lOneLicorData <- analysisToolsLUMA::getLUMAdata(instrument, level, startDate, endDate, variables, fileTimeRes) 
```

This gives us a list. The list contains all the data and metadata, that can be useful when plotting. 

```r
lapply(lOneLicorData, head)
```
```
## $data
##                  TIME     C_CO2_kg       Q_E
## 1 2020-03-06 00:30:00 0.0005453699 13.327059
## 2 2020-03-06 01:00:00 0.0005455576 12.021266
## 3 2020-03-06 01:30:00 0.0005457265 10.278804
## 4 2020-03-06 02:00:00 0.0005467439  9.497451
## 5 2020-03-06 02:30:00 0.0005474362  9.080501
## 6 2020-03-06 03:00:00 0.0005484081  9.928359
## 
## $metadata
## $metadata$instrument
## $metadata$instrument$id
## [1] "LI7500A"
## 
## $metadata$instrument$site
## [1] "IMU"
## 
## $metadata$instrument$ECpack
## [1] TRUE
## 
## 
## $metadata$level
## [1] 1
## 
## $metadata$fileTimeRes
## [1] "30min"
## 
## $metadata$units
##   variables  units
## 1  C_CO2_kg kg.m-3
## 2       Q_E  W.m-2
```

### Example 2: getting raw data

Take the simple example of plotting one day of SWT metdata data from /storage/basic/micromet/Tier_raw/RAW/2020/London/SWT/MetData/02


```r
readLines('man/data/20200227_SWT_MetData.dat', n = 5)
```

```
## [1] "\"2020-02-27 00:00:00\",4.454,4.452,0.005,3.192,3.215,0.279,257.6,240.9,69.32,0"
## [2] "\"2020-02-27 00:01:00\",4.431,4.443,0.006,3.14,2.985,0.319,253.1,238.1,69.29,0" 
## [3] "\"2020-02-27 00:02:00\",4.441,4.435,0.004,2.909,3.046,0.562,242.4,230.3,69.3,0" 
## [4] "\"2020-02-27 00:03:00\",4.452,4.45,0.007,2.136,2.057,0.23,239.9,234.1,69.35,0"  
## [5] "\"2020-02-27 00:04:00\",4.457,4.448,0.004,2.883,3.177,0.511,227.2,231.5,69.17,0"
```
To plot this we need to define several variables


```r
instrument <- list(id = 'SWTWXSTATION', site = 'SWT') #define the id and site as it's listed on the metadata site
level <- 'RAW' # as a character
startDate <- as.Date('2020-02-27') 
endDate <- as.Date('2020-02-27')
variables <- c('Tair', 'RH', 'dir', 'WS') # these must also be consistent with the metadata system
sep <- ',' #the separator for the file
variableColNos = c(2, 10, 8, 5) # what column is each variable represented by
timeColFormat = '%Y-%m-%d %H:%M:%S' # format of the time column
```

Now extract the data:

```r
rawWXTData <- analysisToolsLUMA::getLUMAdata(instrument, level, startDate, endDate, variables, sep = sep, variableColNos = variableColNos, timeColFormat = timeColFormat) 
```


```r
lapply(rawWXTData, head)
```

```
## $data
##                  TIME  Tair    RH   dir    WS
## 1 2020-02-27 00:00:00 4.454 69.32 257.6 3.192
## 2 2020-02-27 00:01:00 4.431 69.29 253.1 3.140
## 3 2020-02-27 00:02:00 4.441 69.30 242.4 2.909
## 4 2020-02-27 00:03:00 4.452 69.35 239.9 2.136
## 5 2020-02-27 00:04:00 4.457 69.17 227.2 2.883
## 6 2020-02-27 00:05:00 4.473 69.25 234.4 2.291
## 
## $metadata
## $metadata$instrument
## $metadata$instrument$id
## [1] "SWTWXSTATION"
## 
## $metadata$instrument$site
## [1] "SWT"
## 
## 
## $metadata$level
## [1] "RAW"
## 
## $metadata$fileTimeRes
## [1] "1min"
## 
## $metadata$units
##   variables   units
## 1      Tair Celsius
## 2        RH       %
## 3       dir  degree
## 4        WS   m.s-1
```

### Example 2: getting raw data

This time take the slightly more difficult example of this Microlite data from /storage/basic/micromet/Tier_raw/RAW/2020/London/microlite/02

```r
readLines('man/data/9178815_2020-02-27.txt', n = 20)
```

```
##  [1] "Comment,,510MJ3mWin.5mH,,510MJ3mWin.5mH,,,,"                                                  
##  [2] "S/N,,9178815,,9178815,,,,"                                                                    
##  [3] "Sensor,,Internal Digital Temperature,,Internal RH,,,,"                                        
##  [4] "Low,,,,,,,,"                                                                                  
##  [5] "Pre-low,,,,,,,,"                                                                              
##  [6] "Pre-high,,,,,,,,"                                                                             
##  [7] "High,,,,,,,,"                                                                                 
##  [8] ",,,,,,,,"                                                                                     
##  [9] "Date,Time,Internal Digital Temperature,Alarm Type,Internal RH,Alarm Type,Time Stamp Comment,,"
## [10] "27/02/2020,00:00:51,22.81,,26.20,,,,"                                                         
## [11] "27/02/2020,00:01:51,22.81,,26.20,,,,"                                                         
## [12] "27/02/2020,00:02:51,22.81,,26.20,,,,"                                                         
## [13] "27/02/2020,00:03:51,22.81,,26.20,,,,"                                                         
## [14] "27/02/2020,00:04:51,22.81,,26.16,,,,"                                                         
## [15] "27/02/2020,00:05:51,22.81,,26.16,,,,"                                                         
## [16] "27/02/2020,00:06:51,22.81,,26.16,,,,"                                                         
## [17] "27/02/2020,00:07:51,22.81,,26.16,,,,"                                                         
## [18] "27/02/2020,00:08:51,22.81,,26.16,,,,"                                                         
## [19] "27/02/2020,00:09:51,22.81,,26.16,,,,"                                                         
## [20] "27/02/2020,00:10:51,22.81,,26.16,,,,"
```

In this case notice how the first 9 rows are headers and that the date and time is split over two columns. In addition, since there are multiple sensors at BMH at the current time the serial number of the one we want must be specified. The serial number can be specified by itself or it can be added in addition to the id and site.  

```r
instrument <- list(serial = '9178815') # use the serial number as there's multiple microlites at its site. Equally valid is instrument <- list(id = 'MICROLITE', site = 'BMH', serial = '9178815')
level <- 'RAW' 
startDate <- as.Date('2020-02-20') # plot a few days 
endDate <- as.Date('2020-02-27')
variables <- c('Tair_indoor', 'RH_indoor') 
sep <- ',' 
variableColNos = c(3, 5) 
timeColFormat = c('%d/%m/%Y', '%H:%M:%S') #time is now over 2 columns so timeColFormat must be a vector
skipRows <- 9 # the first 9 rows are headers
```

```r
rawMicroData <- analysisToolsLUMA::getLUMAdata(instrument, level, startDate, endDate, variables, sep = sep, variableColNos = variableColNos, timeColFormat = timeColFormat, skipRows = skipRows) 
```

## plotTimeSeries

plotTimeSeries allow you to easily plot a time series of data of this form.

### Example 4: plot time series of microlite data.

Easily make a time series of this data:

```r
microlitePlot1 <- plotTimeSeries(rawMicroData)
```

Which gives you this plot:

![microlitePlot1](https://github.com/kitbenjamin/analysisToolsLUMA/blob/master/man/plots/microlitePlot1.png)

### Example 5: personalise and save plot

There are several other args that you can personalise and save your plot with.

```r
tickBreaks <- '12 hours' 
dateLabelFormat <- '%j %H:%M'
title <- 'My microlite plot' # manually define title this time
SAVEplot <- TRUE
SAVEname <- 'MicrolitePlot2.png' # dont forget to add the device (.png)
SAVEpath <- 'man/plots' # directory to save to
SAVEsize <- c(h = 8, w = 5, unit = 'in') # vector for height, width and unit. 
```

```r
rawMicroPlot <- analysisToolsLUMA::plotTimeSeries(rawMicroData, tickBreaks, dateLabelFormat, 
                                                  title, SAVEplot, SAVEname, SAVEpath, SAVEsize)
```

will give the plot below and save it in man/plots directory. 

![microlitePlot2](https://github.com/kitbenjamin/analysisToolsLUMA/blob/master/man/plots/MicrolitePlot2.png)

## plotLUMAdata

### Example 6: get and plot data with one command

Getting and plotting the data can be done with one command; plotLUMAdata. For example, to get the plot above:

 ```r
rawMicroPlot <- analysisToolsLUMA::plotLUMAdata(instrument, level, startDate, endDate, variables, fileTimeRes = NA, 

sep, variableColNos, timeColFormat, skipRows, tickBreaks, dateLabelFormat, title, SAVEplot, SAVEname, SAVEpath, 

SAVEsize) 
```

## Use on Windows with drive mapped to /storage/basic/micromet

To use these functions on a Windows device with a drive mapped to /storage/basic/micromet, set `DRIVE = <mapped drive letter>`. E.g. E.g. if it was mapped to the Z: drive the case above would be:

```r
rawMicroPlot <- analysisToolsLUMA::plotLUMAdata(instrument, level, startDate, endDate, variables, fileTimeRes = NA, 

sep, variableColNos, timeColFormat, skipRows, DRIVE = 'Z', tickBreaks, dateLabelFormat, title, SAVEplot, SAVEname, SAVEpath, 

SAVEsize) 
```

## Notes
* Doesn't deal with changes in site and fileTimeRes between startDate and endDate. It will only use the information valid at startDate.
* Instrument can just be a serial number, or can be site, id and serial. It is faster to define site and ID.
* For level RAW, fileTimeRes can either be defined manually or it will be obtained from the metadata system.
* I recommend clearing workspace before extracting high resolution data or data over a long time frame as otherwise R can crash when reading in data.