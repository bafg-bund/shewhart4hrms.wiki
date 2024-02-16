
1. Install R and RStudio and Rtools
1. Download zip file
1. Install ProteoWizard
2. Unpack

Start R and Install the following files (an Internet connection is required):
```
install.packages(c(
  "Rcpp",
  "RcppArmadillo",
  "shiny",
  "tidyverse",
  "cowplot",
  "BiocManager"
))
BiocManager::install("xcms")
```

On Windows, the compiled package archive shewhart4hrms_0.1.zip can then be installed through the R-GUI menu "Packages" => "Install packages from local files..." or through the RStudio menu "Tools" => "Install Packages..." => "Install from" => "Package archive file". The compiled archive can be found on the BfG FTP server: ftp.bafg.de/pub/REFERATE/g2/quality-control-shewhart4hrms/

I don`t know, my lib Path is wrong and now I`m annoyed 