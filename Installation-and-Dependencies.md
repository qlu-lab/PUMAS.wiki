The following R packages are required

### **Devtools**
### **PRS-Fine-tuning (Our package)**

If you don't have devtools installed, please install as following

**Mac and Linux:**
devtools::install_github("hadley/devtools")

**Windows:**
build_github_devtools()

#### Restart R before continuing ####
install.packages("devtools.zip", repos = NULL)

# Remove the package after installation
unlink("devtools.zip")

If you install successfully, you can load the package with no error
library(devtools)