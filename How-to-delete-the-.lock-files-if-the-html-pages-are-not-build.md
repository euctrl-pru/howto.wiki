It happened that the html pages were not produced when the Rmd file was updated. The problem was that Rmd.lock files were blocking the process. In order to make hugo run again smoothly just delete all the Rmd.lick files with the following line:


find . -name "*.Rmd.lock~" -type f -print -delete