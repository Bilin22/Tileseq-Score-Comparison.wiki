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
enrichment ratios (log(φ)) relative to marginal frequency 
reveals an acceptable separation between the two at a frequency 
of $10^{-4}$. Given the sequencing depth of 1.5M reads per sample, this suggests an 
ideal cutoff of 150 reads. After setting filters accordingly, approximately 
one in three variants were filtered out by the frequency filter and bottleneck filters.
![logphi](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/logphi_bias.png)
> The log(φ) bias plot illustrates how the log(φ) values of synonymous(green) and nonsense(red) variants changing as the read frequency cutoff increasing.

![filtering breakdown](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/filtering.png)
> The filtering breakdown plot show the number of SUMO1 variants in region 1 that were subjected to individual filters, including the frequency filter (excludes variants that have low marginal frequencies); the bottleneck:rep filter excludes variants 
> have low correlation with their replicates; 
> and the bottleneck:select filter excludes variants that have frequency drop-out in the selection condition.


The library shows an extrapolated average number of 3.09 amino acid changes per clone. 
Accordingly, the overall coverage appears decent, despite a small band with reduced coverage near amino acid position 28.
![coverage](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/SUMO_coverage.png)
> The heatmap shows marginal frequencies for each amino acid change along all amino acid positions.


![extrapolation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/Extrapolation_R1.png)
> An extrapolation of the number of variants per clone for Region 1 for the re-calculated SUMO1 map, λ refers to the mean of the best fitting Poisson distribution of the number of variants observed per read.

After filter application, there is a clear separation between the enrichment values of the nonsense and synonymous variants, indicating a reliable selection assay.
The missense variants enrichment values show a bimodal distribution, two modes are located at around -1.474 and  -0.3, 
which are slightly smaller than the nonsense and synonymous modes, which are around -1.212 and -0.025 respectively. 
In the case of the upper mode, this could indicate that most non-syononymous SUMO1 variants have at least a small fitness effect. For the lower mode 
however, it is unlikely that many variants are more deleterious than nonsense, so the shift may instead be an artifact of the harsher filtering approach.
![separation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/BCE.png)



## Comparison between TileSeqPro and the Legacy pipeline
A comparison of the maps created by TileSeqPro and the Legacy pipeline as 
visualized via Mavevis is shown in the figure below.
The first twenty amino acid are insensitive to missense mutaions in both version of variant effect maps as expected, 
since this region of SUMO1 is intrinsically disordered.
The Legacy version of the map shows more available amino acid changes compared to our new version, 
especially near amino acid position 28, due to differences in filtering.
![mavevis TileseqPro](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/new_final_map.png)
![mavevis legacy](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/old_final_map.png)
>A comparison of TileseqPro(above) and Legacy(bottom) version of SUMO1 heatmaps. 

> The x-axis represents the amino acid position in protein, and the y-axis includes all possible amino acid changes. Colors used in the heatmap stand for the fitness score, where blue describes the variants which are as deleterious as full deletion; white represents synonymous-like variants, 
> red stands for increased fitness than the wildtype residue at the given position; 
> and yellow represents the wildtype amino acid.



Missense and synonymous mutations, were assigned larger estimates of standard error by TileseqPro compared to Legacy. 
The reason for this change might be due to the introduction of bootstrapping and more pessimistic error regularization methods.
![SE comparison](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/standard_error.png)
> The distribution of standard error of fitness scores produced by the Legacy (2019) Tileseq pipelines and the TileseqPro (2023) pipelines.



Overall, the correlation between the fitness scores produced by the two pipelines is high with Spearman's $\rho = 0.95$. 
![correlation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/comparison_overall.png)
![correlation mutations](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/comparison_mutation.png)
> Scatter plots for the two versions of fitness scores of SUMO1 with missense variants in gray, nonsense variants in red and synonymous variants in green



Interestingly, a moving window analysis of the correlation also indicates slightly less agreement between two in the N-terminal disordered region.
![moving window analysis](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/spearman_score.png)
> Moving window analysis of Spearman’s ρ between new and old scores 3 along amino acid position.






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
