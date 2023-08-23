## Maps

### Variant Effect Map (Legacy)

Link to the reference paper: [Proactive Variant Effect Mapping to Accelerate Genetic Diagnosis for Pediatric Cardiac Arrest](https://www.preprints.org/manuscript/202201.0177/v2)

Link to fitness score folder: [Score_2019](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/CALM1/Score_comparison/data)

### Variant Effect Map (TileseqPro)
Link to parameters: [Parameters](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/CALM1/parameters)

Link to the fitness score files: [Score_2023](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/CALM1/CALM1_2023-05-11-15-58-48_scores)

Link to the QC results: [QC](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/CALM1/CALM1_2023-05-11-15-58-48_QC)


## Observations from QC Results
The library shows an extrapolated average number of 2 amino acid changes per clone. 
The overall coverage appears low, with many low-frequency variants (white in the figure) or outright missing ones (gray in the figure).
![coverage heatmap](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/coverage.png)
> The heatmap shows marginal frequencies for each amino acid change for the re-calculated CALM1 map (Region 1).

![extrapolation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/extrapolation_CALM1.png)
> The extrapolation of the number of variants per clone for Region 1 for the re-calculated CALM1 map, 
> Lambda refers to the mean of the best fitting Poisson distribution of the number of variants observed per read.


Examining the distribution of synonymous and nonsense variant enrichment ratios 
(log(φ)) relative to marginal frequency reveals that separation between log(φ) improves noticeably at a frequency of ${10}^{3.85}$. 
Given the sequencing depth of 1.4M reads per sample, we chose a minimum read count threshold of 200. 
After setting filters accordingly, around two third of variants were filtered out by frequency filter and bottleneck filters.

![logphi bias](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/logphi_bias.png)
> The log(φ) bias plot illustrates how the log(φ) values of synonymous(green) and nonsense(red) variants changing as the read frequency cutoff increasing.

![filtering breakdown](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/filtering.png)
> The filtering breakdown plot show the number of CALM1 variants in region 1 that were subjected to individual filters.



Following these filter settings, there is a clear separation between the enrichment values of the nonsense and synonymous variants, 
with modes located at -1.230 and 0.001 respectively, whereas the missense variants have only one mode near 0.001 with an extended shoulder towards the low end. 
This agrees with previous observations that most missense variants of CALM1 are not very damaging in terms of fitness [weile_framework_2017](https://www.embopress.org/doi/full/10.15252/msb.20177908).

![Enrichment](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/BCE.png)
> The enrichment ratio distributions of CALM1 shows the overall distribution of missense(grey), synonymous(green), and nonsense(red) variants' enrichment values in region 1 of CALM1 gene.


## Comparison between TileSeqPro and the Legacy pipeline
A comparison between the maps calculated via TileSeqPro and the Legacy pipeline is shown in the below figure. The impact of harsh filtering in the new map is clearly visible, 
as almost 2/3 of variants were removed. This updated version CALM1 map could be a perfect candidate for machine learning imputation.

![new heatmap](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/new_heatmap.png)
> Mavevis heatmap for CALM1 fitness scores calculated by the TileseqPro pipeline.

![old heatmap](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/old_heatmap.png)
> Mavevis heatmap for CALM1 fitness scores calculated by the Legacy pipeline.

## Precision-recall Curve and Log-likelihood Ratio of Pathogenicity
![PRC](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/update_PRC.png)
> Precision-recall Curve for the 2023 and 2019 version of CALM1 maps. The black line represents the curve for 2023 map, and the red line represents the curve for 2019 map. Reference sets this PRC is a combined reference of CALM1, CALM2, and CALM3 (three identical copies of Calmodulin gene) from ClinVar and gnomAD.

From the precision-recall curve (PRC) for both versions of the CALM1 map, 
we observed that our updated TileseqPro version of CALM1 map outperformed the Legacy version, 
with area under PRC 0.85 compared to 0.78, and a recall of 55% at 90% precision compared to 38% for the Legacy map.
## Moving Window Correlation between Fitness Scores and VARITY Scores

## Conclusion
