[//]: # (## Gene Function)

## Variant Effect Map (Legacy)
Link to the reference paper: [A framework for exhaustively mapping functional missense variants](https://www.embopress.org/doi/full/10.15252/msb.20177908)


Link to fitness score files: [Scores_2019](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/Score_comparison/data)


## Variant Effect Map (TileseqPro)
Link to the parameters: [Parameters](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/Parameters)

Link to fitness score files: [Score_2023](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/SUMO1_2023-05-09-16-17-21_scores)

Link to the QC result: [QC](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/SUMO1_2023-05-09-16-17-21_QC)


### Observations from QC results

Examining the distributions of synonymous and nonsense variant 
enrichment ratios (log($\phi$)) relative to marginal frequency 
reveals an acceptable separation between the two at a frequency 
of $10^{-4}$. Given the sequencing depth of 1.5M reads per sample, this suggests an 
ideal cutoff of 150 reads. After setting filters accordingly, approximately 
one in three variants were filtered out by the frequency filter and bottleneck filters.
![logphi](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/logphi_bias.png)
![filtering breakdown](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/filtering.png)


The library shows an extrapolated average number of 3.09 amino acid changes per clone. 
Accordingly, the overall coverage appears decent, despite a small band with reduced coverage near amino acid position 28.
![coverage](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/SUMO_coverage.png)
![extrapolation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/Extrapolation_R1.png)

After filter application, there is a clear separation between the enrichment values of the nonsense and synonymous variants, indicating a reliable selection assay.
The missense variants enrichment values show a bimodal distribution, two modes are located at around -1.474 and  -0.3, 
which are slightly smaller than the nonsense and synonymous modes, which are around -1.212 and -0.025 respectively. 
In the case of the upper mode, this could indicate that most non-syononymous SUMO1 variants have at least a small fitness effect. For the lower mode 
however, it is unlikely that many variants are more deleterious than nonsense, so the shift may instead be an artifact of the harsher filtering approach.
![separation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/BCE.png)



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
