## A simple example demonstrated
For simplicity, we automatically generate an example when you load the PRSfinetuning package. However, you can generate your own input file in any format to pass in for PRSfinetuning to analyze. In our tutorial, we combine all our commands into a single file called 'submit.R', we will give a introduction of each lines in this file to demonstrate how to use PRSfinetuning.

***

`Submit.R`
This is the file that user needs to implement their own information, if you don't want to call the entire file, you can type in commands line by line.
### Loading data
Our data loads from a single file called "T0030_pruned.txt". Here is a screenshot about how it looks like
![Test Image 4](https://github.com/qlu-lab/PRS-Fine-tuning/blob/master/PRS-Fine-tuning/img/input.png)
It seems like a lot, we only retrieve information 4 information directly from the data.

## Input Data
We requires an input file in a form of csv including those values. The file name is T0030_pruned.txt in our case.

| Parameter                   | Parameter Usage | Description                                                                  |
|----------------------------|----------------|------------------------------------------------------------------------------|
| Beta            |  data.real$Beta     |  Beta value retrieved from GWAS|
| MAF         | data.real$EAF          |    Minor allele frequency retrieved from GWAS      |
| Se              | data.real$SE        |       Standard Error  retrieved from GWAS             |                                         
| Sample          |N.sample=766345 | Sample size that we are interested in |
| Res_TildeRL         |FunII.TildeRL | results by FunII.TildeR  |
| P-value        |--p_val | The cutoff value |

The input line should be in /Your-Wokring-directory/PRS-Fine-tuning/input

First, we load the entire dataframe and discard null value:

```
data.real <- read.table(paste0("/PRS-Fine-tuning/PRS-Fine-tuning/input/T0030_pruned.txt"), header=T,na.strings=c("na","NA",""))
data.real=na.omit(data.real)
```

Then, we need beta value, MAF value, se value and sample size:
```
beta=data.real$Beta
MAF=data.real$EAF
se=data.real$SE
N.sample=766345
```
Furthermore, we calculate sigma value by: 

```
X_VAR=2*MAF*(1-MAF)
```
Then, we will call the Function `FunII.TildeRL` by calling arugment of `beta`, `se`,`sigma`and `sample size`

```
Res_TildeRL <- FunII.TildeRL(FunII.beta=beta,FunII.SE=se,FunII.sigma=X_VAR,FunII.N.samplesize=N.sample,FunII.Nv=0.25*N.sample,FunII.rep=4, FunII.Corr=F)
```
Finally, we need to select a p-value. In our approach, we first order all the p-value in ascending order and select those p-values that is less than **0.0001**
```
p.value=data.real$Pval
p.value=p.value[order(p.value,decreasing=F)]
index.cons = which(p.value<0.0001)
p.value=p.value[-index.cons]
Res_TildeRL=Res_TildeRL[-index.cons]
```
Finally, we can call `FunI.plot` to plot the graph for our result
```
FunI.plot(Res_TildeRL=Res_TildeRL,p.value=p.value)
```
![Test Image 4](https://github.com/qlu-lab/PRS-Fine-tuning/blob/master/PRS-Fine-tuning/result/T0030_pruned.png)
