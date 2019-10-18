## A simple example demonstrated
For simplicity, we automatically generate an example when you load the PRSfinetuning package. However, you can generate your own input file in any format to pass in for PRSfinetuning to analyze. In our tutorial, we combine all our commands into a single file called 'submit.R', we will give a introduction of each lines in this file to demonstrate how to use PRSfinetuning.

***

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

The input line should be in /Your-Wokring-directory/pumas/input

First, we load the entire dataframe and discard null value by passing in the first parameter

```
"/Your-wokring-directory/pumas/input/T0030_pruned.txt"
```

Then, we need beta value, MAF value, se value and sample size:
```
"Beta","EAF","SE",766345
```


Then, we need to select a p-value. In our approach, we first order all the p-value in ascending order and select those p-values that is less than **0.0001**

Finally, we can call `FunI.plot` to plot the graph for our result
```
TRUE
```
![Test Image 4](https://github.com/qlu-lab/PRS-Fine-tuning/blob/master/PRS-Fine-tuning/result/T0030_pruned.png)
