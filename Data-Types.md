

## Gene Expression

### gene-level expression (fpkm)
format 

Sample | gene01 | gene02 
----------|--------|------
C | 383 | 23 
C | 45 | 23 
E | 8 | 3 
E | 12 | 6 


examples            
https://github.com/epigeneticstoocean/2018_L18-adult-methylation/blob/main/analyses/gene_fpkm.csv

### transcript-level expression (fpkm)

transcriptID | sample01 | sample02 
----------|--------|------
1 | 34| 2 
2 | 45 | 23 
3 | 80 | 3 
4 | 12 | 6 


examples   
- https://github.com/epigeneticstoocean/2018_L18-adult-methylation/blob/main/data/fpkm-all_transcripts.csv

### number of transcript per gene, per sample

Gene | sample01 | sample 02 
----------|--------|------
gene01 | 1 | 1 
gene02 | 4 | 2 
gene03 | 8 | 3 
gene04 | 12 | 12 

examples 
- https://github.com/epigeneticstoocean/2018_L18-adult-methylation/blob/main/analyses/transcript-counts_per-gene-per-sample.csv

| gene_name    | transcript_counts.S12M | transcript_counts.S13M | transcript_counts.S16F | transcript_counts.S19F | transcript_counts.S22F | transcript_counts.S23M | transcript_counts.S29F | transcript_counts.S31M | transcript_counts.S35F | transcript_counts.S36F | transcript_counts.S39F | transcript_counts.S3F | transcript_counts.S41F | transcript_counts.S44F | transcript_counts.S48M | transcript_counts.S50F | transcript_counts.S52F | transcript_counts.S53F | transcript_counts.S54F | transcript_counts.S59M | transcript_counts.S64M | transcript_counts.S6M | transcript_counts.S76F | transcript_counts.S77F | transcript_counts.S7M | transcript_counts.S9M |
|--------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|-----------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|------------------------|-----------------------|------------------------|------------------------|-----------------------|-----------------------|
| ATP6         | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                     | 1                     |
| COX1         | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                     | 1                     |
| COX2         | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                     | 1                     |
| COX3         | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                     | 1                     |
| CYTB         | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                     | 1                     |
| LOC111099029 | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                      | 1                     | 1                      | 1                      | 1                     | 1                     |
| LOC111099030 | 1                      | 1                      | 1                      | 0                      | 0                      | 1                      | 1                      | 1                      | 0                      | 0                      | 1                      | 0                     | 0                      | 0                      | 1                      | 1                      | 1                      | 0                      | 1                      | 1                      | 1                      | 1                     | 0                      | 0                      | 1                     | 1                     |

### CoV  



examples https://github.com/epigeneticstoocean/2018_L18-adult-methylation/blob/main/analyses/control.vs.exposed_fpkm_CoV.csv

| t_id | controls_FPKM_Coeff_of_Var | exposed_FPKM_Coeff_of_Var |
|------|----------------------------|---------------------------|
| 1    | 1.39634103                 | 0.18158972                |
| 2    | 2.01885031                 | 0.20564244                |
| 3    | 1.30551856                 | 0.26756208                |
| 4    | 0.46552035                 | 0.28213028                |
| 5    | 0.30604057                 | 0.34016969                |
| 6    | 0.39104129                 | 0.35860854                |

https://github.com/epigeneticstoocean/2018_L18-adult-methylation/blob/main/analyses/female.vs.male_fpkm_CoV.csv

https://github.com/epigeneticstoocean/2018_L18-adult-methylation/blob/main/analyses/treatment_fpkm_CoV.csv