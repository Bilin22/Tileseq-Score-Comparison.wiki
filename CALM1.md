
### Legacy Variant Effect Map

reference paper: [Proactive Variant Effect Mapping to Accelerate Genetic Diagnosis for Pediatric Cardiac Arrest](https://www.preprints.org/manuscript/202201.0177/v2)

location of the FASTQ files (on galen): `/home/rothlab/common/seq_data/tileseq/CALM1/FASTQ`

fitness score files: [Score_2019](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/CALM1/Score_comparison/data)

* location on galen: `/home/rothlab/bnong/tileseq/CALM1/CALM1_2023-05-11-15-23-43/urn_mavedb_00000001-c-1_scores.csv`

[//]: # (location of mavevis heatmap&#40;on galen&#41;:)

[//]: # (location of nonsense-synonymous separation plot&#40;on galen&#41;:)

[//]: # (location of biochemistry consistency plot &#40;on galen&#41;:)

### Updated Variant Effect Map (TileseqPro)

location of FASTQ files (on galen): `/home/rothlab/bnong/tileseq/CALM1/FASTQ/CALM1_FASTQ_joint`

location of the mut_counts folder(on galen): `/home/rothlab/bnong/tileseq/CALM1/CALM1_2023-05-11-15-23-43/CALM1_2023-05-11-15-58-48_mut_count`

location of parameters: [Parameters](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/CALM1/parameters)
    
* location on galen: `/home/rothlab/bnong/tileseq/CALM1/CALM1_2023-05-11-15-23-43/parameters.json`

location of QC results: [QC](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/CALM1/CALM1_2023-05-11-15-58-48_QC)

* location on galen: `/home/rothlab/bnong/tileseq/CALM1/CALM1_2023-05-11-15-23-43/CALM1_2023-05-11-15-58-48_QC`

location of score files: [Score_2023](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/CALM1/CALM1_2023-05-11-15-58-48_scores)

* location on galen: `/home/rothlab/bnong/tileseq/CALM1/CALM1_2023-05-11-15-23-43/CALM1_2023-05-11-15-58-48_scores`

location of reference set(on galen): `/home/rothlab/bnong/tileseq/CALM1/CALM1_2023-05-11-15-23-43/combined_reference.csv`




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
> The enrichment ratio distributions of CALM1 shows the overall distribution of missense(grey), 
> synonymous(green), and nonsense(red) variants' enrichment values in region 1 of CALM1 gene.
> The separation between nonsense and synonymous variants is quantified by the Cohen's d score, which is 5.07.

![old sep](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/old_sep.png)
> For the CALM1 scores calculated by the legacy pipelines, 
> the nonsense-synonymous separation is not as good as the TileseqPro, as the Cohen's d score is 1.7887.

## Comparison between TileSeqPro and the Legacy pipeline
A comparison between the maps calculated via TileSeqPro and the Legacy pipeline is shown in the below figure. The impact of harsh filtering in the new map is clearly visible, 
as almost 2/3 of variants were removed. This updated version CALM1 map could be a perfect candidate for machine learning imputation.

[//]: # (mavevis)
![new heatmap](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/new_heatmap.png)
> Mavevis heatmap for CALM1 fitness scores calculated by the TileseqPro pipeline.

![old heatmap](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/old_heatmap.png)
> Mavevis heatmap for CALM1 fitness scores calculated by the Legacy pipeline.

[//]: # (standard error)
Similar to the standard error of SUMO1 fitness scores, the standard error of CALM1 fitness scores generated by TileseqPro pipelines have larger standard error than the Legacy version.
We also observed that the standard error of the nonsense variants' fitness scores is the highest amongst others.
![se boxplot](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/se_boxplot.png)

[//]: # (score comparison)
The fitness score from the two pipeline versions agrees with each other with a correlation of $\rho = 0.92$.
Nonsense variants have lower correlation ($\rho = 0.59$), compared to missense and synonymous variants ($\rho = 0.91$),
likely because nonsense variants have fewer of available amino acid change data and larger standard error.
The moving window correlation graph indicates a good correlation from amino acid position 25 to the end,
while the correlation for the first 20 amino acid are low because few amino acid changes in that region "survived" after the harsh filtering.
![comparison overall](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/comparison_overall.png)
![comparison mutation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/comparison_mutation.png)
> scatter plots of fitness scores for CALM1 generated by TileseqPro and Legacy pipelines.

![moving window correlation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/score_rho.png)
> the change of Spearman’s correlation between fitness scores along amino acid positions.



## Precision-recall Curve and Log-likelihood Ratio of Pathogenicity
![PRC](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/update_PRC.png)
> Precision-recall Curve for the 2023 and 2019 version of CALM1 maps. The black line represents the curve for 2023 map, and the red line represents the curve for 2019 map. Reference sets this PRC is a combined reference of CALM1, CALM2, and CALM3 (three identical copies of Calmodulin gene) from ClinVar and gnomAD.


From the precision-recall curve (PRC) for both versions of the CALM1 map, 
we observed that our updated TileseqPro version of CALM1 map outperformed the Legacy version, 
with area under PRC 0.85 compared to 0.78, and a recall of 55% at 90% precision compared to 38% for the Legacy map.


The transformations to log-likelihood ratio of pathogenicity for both CALM1 maps are compared in the figure below. 
The overall shape of these LLR curves are similar, despite some small differences in fitness score ranges where LLR is positive. 
For the updated LLR, when the fitness scores range from 0.3 to 0.8, the LLR function is positive, indicates a tendency towards pathogenicity; 
while in the old version LLR, LLR function is positive when the fitness scores are between 0.2 and 0.7. 
We could not infer LLRs for scores near 0, due to the absence of reference variants in those regions. 
However, the concentration of negative reference variants in the intermediate fitness 
range might be explained by the dominant-negative inheritance pattern for Calmodulin [floyd_proactive_2023](https://pubmed.ncbi.nlm.nih.gov/36716194/).
One potential problem with the transformation function is the negative LLR spikes at fitness score above 1, 
as there is no supporting reference data. 
The spike is an artifact of the kernel density estimates and will need to be addressed in future iterations of the software.

![LLR new](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/New_LLR.png)
> LLR for the re-calculated CALM1 map.

![LLR old](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/old_LLR.png)
> LLR for the Legacy CALM1 map.

## Moving Window Correlation between Fitness Scores and VARITY Scores
We analyzed the moving window correlation of VARITY scores and fitness scores.
As expected, there is an anti-correlation between these scores. 
Surprisingly however, the trend of the correlation between fitness scores vs. VARITY_R and VARITY_ER are not similar. 
The Anti-correlation between fitness scores and VARITY_R are better than with VARITY_ER. Besides, 
the anti-correlation between TileseqPro score versus VARITY scores and Legacy scores vs. VARITY scores are similar, 
despite the region around the first twenty amino acids.

![VARITY_R](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/spearman_VARITY_R.png)
> Correlation between VARITY_R and fitness scores along all amino acid positions.

![VARITY_ER](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/spearman_VARITY_ER.png)
> Correlation between VARITY_ER and fitness scores along all amino acid positions.


## Biochemistry Consistency
![CALM1_A](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/CALM1_A.png)

![CALM1_b](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/CALM1_B.png)

![CALM1_C](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/CALM1_C.png)

![CALM1_D](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CALM1/CALM1_Figures/CALM1_D.png)



## Conclusion
Though we threw out lots of codon changes with low marginal frequencies when re-calculating the map with TileseqPro, the newer version of CALM1 map performed better in terms of gaining more precision. There is still a high correlation between both versions of CALM1 fitness scores, and the anti-correlation between VARITY scores and both version of fitness scores look similar.
