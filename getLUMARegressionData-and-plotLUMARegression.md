Extract data from the RACC of one variable from two different instruments and/or processing levels. Then, several regression statistics are calculated. This can be used to check whether two instruments are giving reasonably similar values, or to see whether different level of processing significantly affect values, for example.

```r
?getLUMARegressionData
?plotLUMARegression
?createRegressionPlot
```

Provide supplementary information to this wiki page. 

## getLUMARegressionData 

This function works by extracting the data for each instrument using `getLUMAdata()`, merging the two into one dataframe and then doing a bit of regression analysis. 

Here we are comparing Tair between RAW data at SWT and processed data at IMU. A big difference between parameters for this and `getLUMAdata` is that instrument inputs require much more information, especially for RAW data. A significant one is that *level must be input in the instrument list.*

See [getLUMAdata and plotLUMAdata](https://github.com/kitbenjamin/analysisToolsLUMA/wiki/getLUMAdata-and-plotLUMAdata) and `?getLUMARegressionData` for further explanation of what each argument means 

*level must be input in the instrument list*

```r 
# processed data: notice level is a list element
instrument1 <- list(id = 'DAVIS', site = 'IMU', level = 1)
```

The raw file requires more parameters: sep, variableColNos, timeColFormat (and optionally skipRows).
These must be within the instrument list, within the rawFileParams element. The raw SWT WX data looks like this:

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

Therefore, the rawFileParams will be this:
```r 
inst2rawFileParams <- list(sep = ',', variableColNos = 2, timeColFormat = '%Y-%m-%d %H:%M:%S')
```
And instrument2:
```r
instrument2 <- list(id = 'SWTWXSTATION', site = 'SWT', level = 'RAW',
                     rawFileParams = inst2rawFileParams)
```
The remaining args:
```r 
startDate <- as.Date('2020-01-20')
endDate <- as.Date('2020-01-28')
variable <- 'Tair'
fileTimeRes <- '1min'
```
Now get the regression data for these args.
```r
regData <- analysisToolsLUMA::getLUMARegressionData(instrument1, instrument2, startDate, endDate,
                                  variable, fileTimeRes)
```

regData looks like this:

```r
lapply(regData, head)
```

```
## $data
##                  TIME DAVIS_IMU_1 SWTWXSTATION_SWT_RAW
## 1 2020-01-20 00:01:00    4.700000                3.039
## 2 2020-01-20 00:02:00    4.700000                3.090
## 3 2020-01-20 00:03:00    4.700000                3.076
## 4 2020-01-20 00:04:00    4.700000                3.060
## 5 2020-01-20 00:05:00    4.753333                3.063
## 6 2020-01-20 00:06:00    4.770000                3.049
## 
## $units
##   variables   units
## 1      Tair Celsius
## 
## $analysis
## $analysis$int
## [1] -1.7
## 
## $analysis$grad
## [1] 1.22
## 
## $analysis$cor
## [1] 0.95
## 
## $analysis$n
## [1] 12959
## 
## $analysis$max_min_rounded
##       max min
## inst1  10   2
## inst2  11   0
## 
## $analysis$dateSpan
## [1] "20-01-2020 - 28-01-2020"
```
## createRegressionPlot 

The output from `getLUMARegressionData` can be used to create nice comparison plots.

```r
 regPlot <- analysisToolsLUMA::createRegressionPlot(regData)
```

Which looks like this:

![regressionPlot](https://github.com/kitbenjamin/analysisToolsLUMA/blob/master/man/plots/regressionPlot.png)

Other arguments can be used to edit and save the plots. These are consistent with those in `plotTimeSeries()`
## plotLUMARegression

This plot above can be generated with a single command

```r 
regPlot <- analysisToolsLUMA::plotLUMARegression(instrument1, instrument2, startDate, endDate, variable, fileTimeRes)
```

## Use on Windows with drive mapped to /storage/basic/micromet

To use these functions on a Windows device with a drive mapped to /storage/basic/micromet, set `DRIVE = <mapped drive letter>`. E.g. if it was mapped to the Z: drive the case above would be:

```r
rawMicroPlot <- analysisToolsLUMA::plotLUMAdata(instrument, level, startDate, endDate, variables, fileTimeRes = NA, 

sep, variableColNos, timeColFormat, skipRows, DRIVE = 'Z', tickBreaks, dateLabelFormat, title, SAVEplot, SAVEname, SAVEpath, 

SAVEsize) 
```