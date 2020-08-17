## Adding functions
The R project is located in the $MM_HOME/Urban-Meteorology-Reading directory on the RACC. The easiest way to contribute to the repository is to first open Rstudio and then click File -> Open Project. Navigate to the Programs/analysisToolsLUMA directory and select analysisToolsLUMA.Rproj. 

Alternatively, clone the repository to your device with `git clone https://github.com/Urban-Meteorology-Reading/analysisToolsLUMA.git`.

All scripts are stored in the "R" directory. Write your code and and store the function(s) you want the user to use in it's own file (e.g. plotLUMAdata.R). To export a function you must first make sure roxygen2 is imported i.e. `library(roxygen2)`. With the script for function you want to export open, press shift-ctrl-alt-r. This will add template roxygen comments that look like this:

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

## Github

When you open the analysisToolsLUMA.Rproj file, you will see a 'Git' tab in the window in the top left of RStudio. When you make a change to, or add, a function you must click 'commit' button in the 'Git' tab. Tick the 'Staged' box next to the change(s) you want to commit, write a commit message, and then click 'commit'. Then add the changes to the remote repository by clicking 'push'. You will then need to enter your personal github username and password. 

I'm not sure but it may be the case that you need to be an admin to push to it. If you can't push to it, ask me (kit) to make you admin.