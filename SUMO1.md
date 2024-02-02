
### Legacy Variant Effect Map
reference paper: [A framework for exhaustively mapping functional missense variants](https://www.embopress.org/doi/full/10.15252/msb.20177908)

location of FASTQ files: `/home/rothlab/common/seq_data/tileseq/SUMO1/SUMO1_FASTQ_joint`

fitness score files: [Scores_2019](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/Score_comparison/data)

* location on the 'galen' cluster :`/home/rothlab/bnong/tileseq/SUMO1/SUMO1_2023-05-09-15-42-18/urn_mavedb_00000001-b-2_scores.csv`

location of mavevis heatmap(on the 'galen' cluster): `/home/rothlab/bnong/tileseq/SUMO1/SUMO1_2023-05-09-15-42-18/old_data.pdf`

location of nonsense-synonymous separation histogram(on 'galen'): `/home/rothlab/bnong/tileseq/SUMO1/SUMO1_2023-05-09-15-42-18/separation/SUMO_old_separation.pdf`

location of biochemistry consistency check(on 'galen'): `/home/rothlab/bnong/tileseq/SUMO1/SUMO1_2023-05-09-15-42-18/biochemistry/SUMO1_biochemistry.pdf`

### Updated Variant Effect Map (TileseqPro)
location of FASTQ files: `/home/rothlab/bnong/tileseq/SUMO1/SUMO1_FASTQ_joint`

location of the mut_counts folder: `/home/rothlab/bnong/tileseq/SUMO1/SUMO1_2023-05-09-15-42-18/SUMO1_2023-05-09-16-17-21_mut_count`

parameter sheet: [Parameters](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/Parameters)


* location on galen: `/home/rothlab/bnong/tileseq/SUMO1/SUMO1_2023-05-09-15-42-18/parameters.json`

QC results: [QC](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/SUMO1_QC)

* location on galen:`/home/rothlab/bnong/tileseq/SUMO1/SUMO1_2023-05-09-15-42-18/SUMO1_QC`

fitness score files: [Score_2023](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/SUMO1/SUMO1_2023-05-09-16-17-21_scores)

* location on galen:`/home/rothlab/bnong/tileseq/SUMO1/SUMO1_2023-05-09-15-42-18/SUMO1_2023-05-09-16-17-21_scores`

location of mavevis heatmap(galen):`/home/rothlab/bnong/tileseq/SUMO1/SUMO1_2023-05-09-15-42-18/SUMO1_2023-05-09-16-17-21_scores/select_t1_simple_aa.pdf`



## Observations from QC Results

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
The goodness of nonsense-synonymous separation is also quantified by Cohen's d score -- the difference between the means of the nonsense and synonymous distributions divided by the pooled standard deviation.
The Cohen's d score for this map is 5.65, indicates a decent separation between the nonsense and synonymous variants.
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

The comparison of the nonsense-synonymous separation between TileseqPro and the legacy pipeline
is shown below. The newer version of the map shows a better separation since it has a greater cohen's d score(5.65)
compared to the legacy version(2.8281).
![separation new](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/BCE.png)
> TileseqPro version

![separation legacy](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/SUMO_old_sep.png)
> Legacy version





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




## Moving Window Correlation between Fitness Scores and VARITY Scores
Since SUMO1 is not a disease gene, no reference set for precision-recall analysis in terms of pathogenicity exists. 
As an alternative evaluation approach, we analysed the correlation of fitness scores with the computational predictor 
[VARITY](https://linkinghub.elsevier.com/retrieve/pii/S0002929721003207).  As expected, there is substantial anti-correlation between the VARITY probability of pathogenicity and fitness scores (they are scaled oppositely). 
Disregarding the disordered region (the first 20 amino acids), 
from position 25 to 70, the Legacy fitness scores are more anti-correlated with VARITY_R and VARITY_ER scores; 
whereas from position 70 to the end, the new fitness scores have better anti-correlation 
. The overall value of $\rho$ in these regions fluctuates around approximately $-0.5$.

![VARITY R](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/spearman_VARITY_R.png)
> Correlation between VARITY_R Scores and Fitness Scores



![VARITY ER](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/spearman_VARITY_ER.png)
> Correlation between VARITY_ER Scores and Fitness Scores

> Moving window correlation between VARITY Scores and Fitness Scores. 
> Blue line represents scores calculated by the Legacy pipeline, while red line represents updated scores calculated by the TileseqPro pipelines.

## Biochemistry Consistency Check
![Sumo](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/sumo_struc.png)
This beeswarm plot shows the distribution of fitness scores for SUMO1 variants in the context of the SUMO1 structure, the median 
of scores are marked by the black bar. The fitness score of mutants near the hydrophobic core of SUMO1 are the most damaging,
which significantly lower than the hydrophilic mutants on the surface. The mutants in the burial of RBP2 also have significantly 
lower fitness scores than the surface residues; while the fitness scores of mutants in the burial of UBC9 are not significantly 
lower than which of the surface. These observations are consistent with the known biochemistry of SUMO1, 
where the hydrophobic core is essential for the stability of the protein, and the surface residues are more tolerant to mutations.



## Conclusion
Both version of SUMO1 maps performed similarly in terms of correlation between VARITY scores. Our updated TileseqPro pipelines used more information on generating the error estimates, whereas the harsher filtering steps in the TileseqPro pipelines caused measurement error we revealed in the variant enrichment value distribution. 
Additionally, amino acid changes with low marginal frequencies were filtered out in the updated map while they presented in the previous version of SUMO1 map.
