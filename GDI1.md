[//]: # (## Gene Functions)

[//]: # ()
[//]: # (GDP Dissociation Inhibitor 1 &#40;GDI1&#41; is a gene that regulates the GDP/GTP)

[//]: # (exchange reaction of most Rab proteins by inhibiting the dissociation of GDP)

[//]: # (from them, and the subsequent binding of GTP to them.)

[//]: # (The Intellectual developmental disorder, X-linked 41 &#40;XLID41&#41; is caused by)

[//]: # (mutations in the GDI1 gene.)

## Variant Effect Map (2021 ver.)

Link to the reference
paper: [A systematic genotype-phenotype map for missense variants in the human intellectual disability-associated gene GDI1](https://www.biorxiv.org/content/10.1101/2021.10.06.463360v2)

Link to the floored fitness score file (in MAVEdb
format): [score_db_2021.csv](https://github.com/Bilin22/Tileseq-Score-Comparison/files/12005252/score_db_2021.csv)

## Variant Effect Map (2023 ver.)

The new version of the variant effect map of GDI1 gene is re-processed using the
bioinformatics
pipelines [TileseqMut](https://github.com/RyogaLi/tileseq_mutcount)
and [TileseqMave](https://github.com/rothlab/tileseqMave).
The detailed information of the updated version can be found in the following
links.

Link to the
parameters: [Parameters](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/GDI1/parameters)

Link to the QC
plots: [QC](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/GDI1/GDI1_2023-06-27-12-50-28_QC)

Link to the fitness score file (in MAVEdb
format): [Scores](https://github.com/Bilin22/Tileseq-Score-Comparison/tree/main/GDI1/GDI1_2023-06-27-12-50-28_scores)

### Analysis of QC results
The coverage heatmaps for the 2023 version of the GDI1 map are shown below:
![coverage heatmap1](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/GDI1_2023-06-27-12-50-28_QC/coverage1_4.png)
![coverage heatmap1](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/GDI1_2023-06-27-12-50-28_QC/coverage5_8.png)
![coverage heatmap1](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/GDI1_2023-06-27-12-50-28_QC/coverage9_12.png)
![coverage heatmap1](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/GDI1_2023-06-27-12-50-28_QC/coverage_13.png)
The coverage map show marginal frequencies for all possible amino acid changes across 13 tiles in GDI1 gene. Bar plots above the heatmap 
show the distribution of the number of variants observed per read for each tile, we observed that the variants counts are extremely low here, indicating
a low coverage rate for GDI1. Beside the bar plot, the number of reads for each tile as well as lambda (the mean of the best fitting Poisson model for the distribution of the number variants observed in each read) are labeled.


The well-measuredness plot shows the change in the fraction of possible variants measured as the 
marginal read frequency cutoff is increased:
![well-measuredness plot](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/GDI1_2023-06-27-12-50-28_QC/well_measured.png)
We observed that solid lines are not fit to the dash line in this plot, meaning that 
we measured less variants than expected.


The reason for the low coverage is revealed by the filter breakdown plot:
![filter breakdown](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/GDI1_2023-06-27-12-50-28_QC/filter.png)
This plot shows the number of variants in each region that are filtered out by each filter, including the frequency filter, 
the depth filter, the bottleneck:rep, and the bottleneck:select filter.
* The frequency filter: filtering out variants that are not well-measured (low marginal frequency), or are masked by high WT controls level.
* The depth filter: filtering out variants that have excessive drops in effective sequencing depth.
* The bottleneck:rep filter: filtering out variants that had excessive replicate disagreement.
* The bottleneck:select filter: filtering out variants that subjected to frequency drop-out in the selection condition.

From the plot, we observed that 2/3 of the variants are filtered out by the frequency filter, 
and around 1/6 of the variants are filtered out by the bottleneck filters, only 1/6 of the variants passed all the filters.

From the log(phi) distribution plot and the synonymous-nonsense track plot shows the distribution of missense, synonymous and 
nonsense variants of the GDI1 gene.
![log(phi) distribution](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/GDI1_2023-06-27-12-50-28_QC/logphi_distribution.png)
This bar plot shows the overall distribution of log(phi) values for missense (grey), nonsense (red), and synonymous (green) variants. We noticed that there was
not a very clear separation of the log(phi) values between the nonsense (red) and synonymous (green) variants, indicating a relatively poor performance 
of the GDI1 variant effect map. 


![synonymous-nonsense track](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/GDI1_2023-06-27-12-50-28_QC/synnondiff.png)
This line graph shows the moving averages of nonsense (red) and synonymous (green) variant enrichment values across the template sequence
of GDI1 gene. We observed that the running averages of nonsense and synonymous variants overlapped with each other in tiles 1, 4, 7, 9, 11, 12, and 13, 
indicating some problems occurred in the selection step.


## Comparison

### Comparison of the standard error

The comparison of the standard error of both scores is shown in the below
image: ![se boxplot](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/Score/output/se_boxplot.png)
The box plot clearly displays the distribution of standard error of both maps
separated by mutation types, where
the box width represents the sample size -- the missense mutations takes up the
largest portion of GDI1 mutations, while
the nonsense mutations takes up the least, and the box height represents the
Inter Quantile Range (IQR), which is
the difference between the 75th and 25th percentile of the standard error. Since
the **IQR of the 2021 map is narrower** than the updated version
of the map, and 2021 map standard error has a **smaller median**, we can
conclude that the **2021 map is more accurate than the updated version**.

### Comparison of the fitness scores

The comparison of the fitness scores of both maps is shown in the below image:
![score scatter1](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/Score/output/score_scatter.png)
This scatter plot demonstrates the comparison of the fitness scores of both maps separated by mutation types, 
where the x-axis represents the fitness scores of the 2023 version of the map, 
and the y-axis represents the fitness scores of the 2021 version of the map. 
**Some scatter points are labelled when the new and old version of the fitness score disagree with each other by more than (and equal to) 0.4**.

Here is the overall comparison of the fitness scores of both maps:
![overall score](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/Score/output/overall_scatter.png)

This scatter plot is another version of the score comparison, which seperated by the wild type amino acids.
![score scatter2](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/Score/output/aa_scatter.png)


The spearman correlation coefficients shown in the top-left corner of the plots are 0.31, 0.39, and -0.00023 for missense, nonsense, and synonymous mutations, 
respectively. The low correlation indicates that the fitness scores of the two maps are not consistent with each other. 
Additionally, the scatter points are clustered in the top half of the plot, 
which means that the fitness scores of the 2021 version of the map are generally higher than the 2023 version of the map.


### Moving Window Analysis
![score](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/moving_window/output/scores.png)

![spearman](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/GDI1/moving_window/output/spearman.png)

![V2019](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/moving_window/output/spearman_VARITY_2019.png)

![V2023](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/moving_window/output/spearman_VARITY_2023.png)

![Vall](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/moving_window/output/scores_VARITY_year.png)
