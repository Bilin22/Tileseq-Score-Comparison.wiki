## Maps

We also re-processed maps for MTHFR ([weile_shifting_2021](https://www.embopress.org/doi/full/10.15252/msb.20177908)).
The original maps were measured in two different genetic backgrounds (WT and A222V) and at four different concentrations of folinic acid (12 μg/ml (f12AV), 25 μg/ml (f25AV), 
100 μg/ml (f100AV) to 200 μg/ml (f200AV)). Here we completed reprocessing of the four maps in the A222V background. 
The MTHFR variant effect maps currently deposited on MaveDB were first calculated in 2019, and last updated by 2020.

### Variant Effect Map (TileseqPro)
Link to parameters: [Parameters](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/MTHFR/Parameters)

Link to QC Results: [QC](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/MTHFR/MTHFR_A222V_split_freq_50_QC)

Link to fitness scores: [Scores](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/MTHFR/score_comparison/data)

Link to reference sets: [Reference Sets](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/MTHFR/ReferenceSets)

## Observations from QC Results

The MTHFR map was subdivided into four separate mutagenesis regions, which show an extrapolated average number of 0.941, 0.769, 0.864, and 0.791 amino acid changes per clone, respectively. 
Accordingly, the overall coverage presented by the coverage heatmap appears low, with lots of low-frequency variants, especially in Tiles 10, 18, and 19.

![coverage](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/coverage_heatmap_nsNew.png)
![coverage 2](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/coverage_heatmap_nsNew_2.png)
> Coverage heatmap for MTHFR in A222V background.

![extrapolation for all regions](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/extrapolation_all.png)
> The extrapolation of the number of variants per clone (λ) for Region 1 to 4 for the re-calculated MTHFR in A222V background.



Inspecting the distribution of nonsense and synonymous variant enrichment ratios (log(φ)) relative to marginal 
frequency thresholds at different folate concentrations, 
we observed that the separation between enrichment values improved at a frequency of ${10}^{−4.6}$. 
Given the sequencing depth of 2M reads per sample, we chose a count threshold at 50 corresponding to this observation. 
After setting filters using this setting, around half of variants were filtered out by the frequency and bottleneck filter.

![log_phi bias all](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/logphi_all.png)
> The distribution of nonsense and synonymous MTHFR variants enrichment ratio (log(φ)) relative to marginal frequency thresholds at different folate concentrations



![filtering breakdown all](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/filtering_all.png)
> The filtering breakdown for MTHFR variants in A222V background at different folate concentrations.

## Precision-recall Curve and Log-likelihood Ratio of Pathogenicity



## Conclusion
