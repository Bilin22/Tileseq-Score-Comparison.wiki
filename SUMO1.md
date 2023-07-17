[//]: # (## Gene Function)

## Variant Effect Map (2019 ver.)
Link to the reference paper: [MaveDB: an open-source platform to distribute and interpret data 
from multiplexed assays of variant effect](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1845-6)


Link to fitness score files: [Scores_2019](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/Score_comparison/data)


## Variant Effect Map (2023 ver.)
Link to the parameters: [Parameters](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/Parameters)

Link to fitness score files: [Score_2023](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/SUMO1_2023-05-09-16-17-21_scores)

Link to the QC result: [QC](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/SUMO1_2023-05-09-16-17-21_QC)


### Analysis of the QC result



## Comparison
### Comparison of the Standard Error

![se_boxplot](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/Score_comparison/output/se_boxplot.png)



### Comparison of the Fitness Score
The comparison of the standard error of both scores is shown in the below
image:![overall](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/Score_comparison/output/comparison_overall.png)

The box plot clearly displays the distribution of standard error of both maps
separated by mutation types, where
the box width represents the sample size -- the missense mutations takes up the
largest portion of GDI1 mutations, while
the nonsense and synonymous mutations takes up the least portion, and the box height represents the
Inter Quantile Range (IQR), which is
the difference between the 75th and 25th percentile of the standard error. Since
the **IQR of the 2019 map is narrower** than the updated version
of the map, and 2021 map standard error has a **relatively smaller median**, we can
conclude that the **2021 scores are more accurate than 2023 scores**.


![comparison_mut](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/Score_comparison/output/comparison_mutation.png)


![comparison_aa](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/Score_comparison/output/comparison_aa.png)
