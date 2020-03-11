This repository is designed to provide some useful tools that can be used to aid with fixing and also "general" life. Hopefully, more functions will be added over time as they become needed/created. 

Many of the functions will only work on the RACC. To open RStudio on the RACC type fcRStudio and hit enter.

The functions are designed to be as generic as possible and take as much information from the metdata site as possible.

## Contribution.
The R project is located in /$MM_HOME/Programs/analysisToolsLUMA on the RACC. The easiest way to contribute to the repository is to first open Rstudio and then click File -> Open Project. Navigate to the Programs/analysisToolsLUMA directory and select analysisToolsLUMA.Rproj. 

All scripts are stored in the R directory. Write your code and and store the final function you want the user to use in it's own file (e.g. plotLUMAdata.R). To export a function you must first make sure roxygen2 is imported `library(roxygen2)`. With the script for function you want to export open, press shift-ctrl-alt-r. This will add template roxygen comments that look like this:

```
#' Title
#'
#' @param  
#'
#' @return
#' @export
#'
#' @examples
```
Fill out this template and then run `roxygen2::roxygenise()`. This will export the function with the package and also generates a help file that can be accessed with `?function`. Help files are stored as Rd files in the man directory.

Current functions:
* [getLUMAdata and plotLUMAdata](https://github.com/kitbenjamin/analysisToolsLUMA/wiki/getLUMAdata-and-plotLUMAdata)