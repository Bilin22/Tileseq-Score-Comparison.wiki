# Updated Variant Effect Map (TileseqPro)

FASTQ files: `/home/rothlab/bnong/tileseq/CBS/FASTQ`


parameter sheet (pivots): `/home/rothlab/bnong/tileseq/CBS-rerun/CBS-tileseq_2024-02-16-10-52-45/parameters-pivots.json`


mut_count folder: `/home/rothlab/bnong/tileseq/CBS-rerun/CBS-tileseq_2024-02-16-10-52-45/CBS-tileseq_2024-02-16-15-15-15_mut_count`


QC results: `/home/rothlab/bnong/tileseq/CBS-rerun/CBS-tileseq_2024-02-16-10-52-45/CBS-tileseq_2024-02-16-15-15-15_QC`


fitness scores: `/home/rothlab/bnong/tileseq/CBS-rerun/CBS-tileseq_2024-02-16-10-52-45/CBS-tileseq_2024-02-16-15-15-15_scores`

# Observation from the QC Results

## Frequncy Cutoff
Examining the distributions of synonymous and nonsense variant
enrichment ratios (log(φ)) relative to marginal frequency
reveals an acceptable separation between the two at a frequency
of $10^{-4.65}$. Given the sequencing depth of $1.4 \times 10^6$ reads per sample, this suggests an
ideal cutoff of 30 reads. After setting filters accordingly, approximately
one in three variants were filtered out by the frequency filter and bottleneck filters.



![heatmap1](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/ns526-heatmap.png)
![heatmap2](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/ns526-2.png)
> The heatmap shows marginal frequencies for each amino acid change along all amino acid positions for ns526 condition


![heatmap3](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/ns818.png)
![heatmap4](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/ns818-2.png)
> The heatmap shows marginal frequencies for each amino acid change along all amino acid positions for ns818 condition

## Separation of Synonymous and Nonsense Variants

### Low Vitamin B6 Conditions

![separation](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/s0526-separation.png)

![separation2](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/s0b818-separation.png)

![separation3](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/s1b617-separation.png)

![separation4](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/s1b818-separation.png)




### High Vitamin B6 Conditions
![separation5](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/s400b607-separation.png)


![separation6](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/CBS/CBS-figure/s400b818-separation.png)







# Comparison between TileseqPro and the Legacy Pipelines


## Precision and Recall Curves

## Log-likelihood Ration of Pathogenicity

## Moving Window Correlation Between Fitness Scores and VARITY Scores



