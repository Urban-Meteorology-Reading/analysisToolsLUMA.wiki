Create a KML file displaying the locations of the specified instrument.

see `?makeSitePositionKML` for supplementary information.

### Example 

Save a KML of CL31 positions on 2020-03-11 in man/siteKML directory:
```r
instrumentID <- 'CL31' # must be consistent with metadata system
layerName <- 'ceilPositions' # this will be the name of the file
DATE <- as.Date('2020-03-11') # default is todays date
outDir <- 'man/siteKML' # default is current directory
analysisToolsLUMA::makeSitePositionKML(instrumentID, layerName, DATE, outDir)
```

See the KML file in 'man/siteKML'. When loaded into Google Earth this looks like this:
