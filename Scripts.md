Locations of some R scripts we used.

The script we used to generate the nonsense-synonymous separation plot using data
in MaveDB (on galen): `/home/rothlab/bnong/tileseq/scripts/separation.R`

The script we used to check biochemistry consistency (on galen):`/home/rothlab/bnong/tileseq/scripts/biochemistry.R`

```
usage: biochemistry.R [--] [--help] [--opts OPTS] [--name NAME] [--pdb
PDB] [--chain CHAIN] [--surfaceThreshold SURFACETHRESHOLD]
[--coreThreshold CORETHRESHOLD] [--burialThreshold
BURIALTHRESHOLD] [--outputFile OUTPUTFILE] map

Generate a beeswarm plot for biochemistry consistency check

positional arguments:
map                     the location of map file in MAVEdb format.

flags:
-h, --help              show this help message and exit

optional arguments:
-x, --opts              RDS file containing argument values
-n, --name              name of the gene
-p, --pdb               a string represents PDB accession
-c, --chain             a string represents chain identifier
-s, --surfaceThreshold  greater than the threshold amount (in
percentage) of surface area accessible to
solvent, default = 50 [default: 50]
--coreThreshold         less than the threshold amount (in
percentage) of surface area accessible to
solvent, default = 20 [default: 50]
-b, --burialThreshold   threshold for burial, default = 0.1 [default:
0.1]
-o, --outputFile        output PDF file name [default: beeswarm_plot.pdf]
```
- example (at R console):
```  
# beeswarm plot for SUMO1 biochemistry consitency check
consistency_check(name = "SUMO1", 
                    pdb.acc = "3UIP", 
                    main.chain = "B",output.file = "sumo1-beeswarm-plot.pdf", 
                    map="SUMO1/SUMO1_2023-05-09-16-17-21_scores/select_t1_simple_aa.csv")
```
- example (at command line):
```
Rscript biochemistry.R --name "SUMO1" --pdb "3UIP" --chain "B" --outputFile "sumo1-beeswarm-plot.pdf" "SUMO1/SUMO1_2023-05-09-16-17-21_scores/select_t1_simple_aa.csv"
```
- example output:
![beeswarm](https://github.com/Bilin22/Tileseq-Score-Comparison/blob/main/SUMO1/SUMO1_Figures/sumo_struc.png)
