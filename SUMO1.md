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

The coverage heatmaps for the 2023 version of the SUMO1 map is shown below:
![coverage map](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_2023-05-09-16-17-21_QC/coverage.png)
The marginal frequencies for all amino acid changes in all tiles are demonstrated in the heatmap. And we can see the 
distribution of variants observed in each tile. Additionally, the lambda -- the mean
of the best fit Poisson distribution model for the distribution of the number of 
variants observed in each read, is shown alongside the barplot: The lambda is 1.37, 0.815, and 0.907 for tile 1, 2, and 3, respectively.
The lambda values are all close to 1, as expected. Therefore, we can conclude that the coverage rate of the 2023 ver of the map is good.


The filtering breakdown for the 2023 version of the SUMO1 map is shown below:
![filtering breakdown](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_2023-05-09-16-17-21_QC/filtering%20breakdown.png)
We observed that 70% of the variants were able to pass all filters, whereas around 20% of the variants were filtered out sue to the 
frequency filter, and the rest 10% were subjected to bottleneck filters. Therefore, the majority of the variants were well-measured.



![running avg](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_2023-05-09-16-17-21_QC/running%20avg.png)

![separation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_2023-05-09-16-17-21_QC/separation.png)


## Comparison
### Comparison of the Standard Error
The comparison of the standard error of both scores is shown in the below:
![se_boxplot](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/Score_comparison/output/se_boxplot.png)
The box plot clearly displays the distribution of standard error of both maps
separated by mutation types, where
the box width represents the sample size -- the missense mutations takes up the
largest portion of GDI1 mutations, while
the nonsense and synonymous mutations takes up the least portion, and the box height represents the
Inter Quantile Range (IQR), which is
the difference between the 75th and 25th percentile of the standard error. Since
the **IQR of the 2019 map is narrower** than the updated version
of the map, and 2019 map standard error has a **relatively smaller median**, we can
conclude that the **2019 scores are more accurate than 2023 scores**.


### Comparison of the Fitness Score
Here shows the overall comparison of the fitness score of both maps:
![overall](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/Score_comparison/output/comparison_overall.png)
The spearman correlation coefficient of the overall comparison is 0.94, despite a few scatter points,
most of the points are lying of the diagonal line (y = x), indicates that the fitness scores of 
both versions of the map are highly consistent.


Below is another version of the score comparison, separated by mutation types:
![comparison_mut](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/Score_comparison/output/comparison_mutation.png)
In this 3-panel plot, some points are labelled when the difference between the two scores is larger than 0.4. By comparing the 
spearman correlation coefficient of each panel, we can observe that the correlation coefficient of 
the missense variants is the highest (0.94), compared to which of nonsense variants (0.69) and synonymous variants (0.87); indicating the 
fitness scores of the missense variants of SUMO1 are the most consistent between the two versions of the map.


Here is the comparison of the fitness score of both maps, separated by reference amino acid types:
![comparison_aa](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/Score_comparison/output/comparison_aa.png)
One thing worth notice is that the fitness scores of the 
reference amino acid type Tryptophan in the newer version of the map 
is missing since scores related to it were subjected to the filter.


### Moving Window Analysis
![fitness score](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/moving_window/output/scores.png)

![spearman](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/moving_window/output/spearman.png)

![V2019](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/moving_window/output/spearman_VARITY_2019.png)

![V2023](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/moving_window/output/spearman_VARITY_2023.png)

![Vall](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/moving_window/output/scores_VARITY_year.png)
