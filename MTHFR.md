# MTHFR in A222V background

We also re-processed maps for [MTHFR](https://www.embopress.org/doi/full/10.15252/msb.20177908).
The original maps were measured in two different genetic backgrounds (WT and A222V) and at four different concentrations of folinic acid (12 μg/ml (f12AV), 25 μg/ml (f25AV), 
100 μg/ml (f100AV) to 200 μg/ml (f200AV)). Here we completed reprocessing of the four maps in the A222V background. 
The MTHFR variant effect maps currently deposited on MaveDB were first calculated in 2019, and last updated by 2020.

### Variant Effect Map for MTHFR in A222V background (TileseqPro)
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

Following the filtering steps, there is a relatively clear separation between the enrichment values of nonsense and synonymous MTHFR variants 
at four folate concentrations, with the 200 μg/ml folinate condition showing the best separation. The mode of nonsense variants is located around log(φ) = −0.8, and the mode for synonymous variants is located around -0.03 for region all. However, the modes vary a lot by regions: log(φ) = −0.85 for nonsense variants and log(φ) = −0.023 for synonymous variants in Region 1; log(φ) = −1.17 for nonsense variants and log(φ) = 0.084 for syn- onymous variants in Region 2; log(φ) = −1.2 for nonsense variants and log(φ) = −0.23 for synonymous variants in Region 3; and log(φ) = −0.542 and log(φ) = −0.04 for non- sense and synonymous variants in Region 4, respectively. 
The missense variants have only one mode near 0, indicating most missense variants of MTHFR have relatively mild fitness effects.
![BCE](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/BCE_all.png)
> Enrichment value distribution of MTHFR variants in A222V background, separated by different folate concentrations.

[//]: # (mavevis heatmap)
A comparison between the MTHFR variant effect maps calculated by 
TileseqPro and the Legacy pipelines is shown in figures below. 
The comparison is complicated by the fact that the maps for f12AV, f25AV, and f100AV available on MaveDB were previously 
”flipped and floored”, i.e. any variants with scores above 1 were inverted by a f(x) = 1/x operation and 
scores below zero were set to exactly zero. This is visible especially in the serine-rich region and regulatory domain, 
where the maps calculated by TileseqPro pipelines show hypercomplementing variants which are not visible in the MaveDB map.

> variant effect maps for MTHFR in A222V background calculated by TileseqPro pipelines

f12AV:
![f12AV new](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/f12AV_new.png)
f25AV:
![f25AV new](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/f25AV_new.png)
f100AV:
![f100AV new](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/f100AV_new.png)
f200AV:
![f200AV new](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/f200AV_new.png)

> variant effect maps for MTHFR in A222V background calculated by Legacy pipelines

f12AV:
![f12AV old](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/MAVE_f12AV.png)
f25AV:
![f25AV old](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/MAVE_f25AV.png)
f100AV:
![f100AV old](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/MAVE_f100AV.png)
f200AV:
![f200AV old](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/MAVE_f200AV.png)

## Precision-recall Curve and Log-likelihood Ratio of Pathogenicity

[//]: # (PRC)

Comparing the performance of our updated TileseqPro version MTHFR maps and the Legacy version by the Precision-recall Curve, 
the TileseqPro version outperformed the Legacy version, 
with greater area under PRC and better recall at 90% precision. 
Inspecting the TileseqPro version PRC, and comparing between MTHFR maps at different folate concentrations, 
the map at 25 μg/ml (f25AV) performed the best with area under PRC of 0.93, and a recall of 75% at 90% precision.

![PRC new](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/new_PRC.png)

![PRC old](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/old_PRC.png)
> RC for 2023 and 2021 version of MTHFR maps in A222V background, compared between different folate concentrations(f12AV, f25AV, f100AV, f200AV) 
> using the manually curated reference sets from [Weile et al.](https://www.sciencedirect.com/science/article/pii/S0002929721001932?via%3Dihub)

[//]: # (LLR)

The transformation to log-likelihood ratio for TileseqPro MTHFR maps at different folate concentrations are compared in figures below.
The overall shapes of these LLR curves are similar despite some minor differences, 
where LLR is positive when the fitness scores range from -0.5 to 0.5, indicate a tendency towards pathogenicity. 
Whereas LLR is negative when the fitness score is approximately between 0.8 to 1.5. There is still issues with the transformation function, 
since in the f200AV map the negative LLR spikes at fitness scores above 1.5 with no real reference data.

![LLR](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/MTHFR/MTHFR_Figures/LLR_all.png)






## Conclusion

The TileseqPro version of MTHFR maps outperformed our Legacy version in terms of getting more precision in classifying variants. However, the fitness scores calculated by the Legacy and TileseqPro pipelines need to be compared again after finding the non-flipped and floored scores.

# MTHFR in WT background

We also completed reprocessing of four MTHFR maps in the WT background. 

### Variant Effect Map for MTHFR in A222V background (TileseqPro)
Link to parameters: [Parameters](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/MTHFR/Parameters)

Link to QC Results: [QC](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/MTHFR/WT_split/MTHFR_WT_split_2023-08-28-14-15-40_QC)

Link to fitness scores: [Scores](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/MTHFR/WT_split/MTHFR_WT_split_2023-08-28-14-15-40_scores)

Link to reference sets: [Reference Sets](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/MTHFR/ReferenceSets)

## Observations from QC Results
d
