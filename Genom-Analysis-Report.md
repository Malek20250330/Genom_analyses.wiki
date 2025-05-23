# Investigating Genomic Changes in _Streptomycs rimosous_ After Mutagenesis
## 1.	Introduction
### Purpose of the study
The aim of this study is to investigate the genetic and metabolic alterations in _Strepomyces rimosus_ following mutagenesis that leads to increased oxytetracycline production. 
The focus is on the comparison of the wild-type strain (R7) and the mutant strain (HP126). The aim is to identify genomic rearrangement, altered gene expressions that contribute to enhanced antibiotic production.
### Study objective
The objective is to analyze the genomes of _Streptomyces rimosus_  (R7 and HP126) using bioinformatics tools. By comparing the wild-type (R7) and mutant strain (HP126) genomes, uncover the genomic changes that contribute to altered gene expression and the upregulation of the biosynthesis of oxytetracycline gene cluster.
## 2.	Methods
### 2.1.	Preprocessing and Quality Control
Tools: FastQC, Trimmomatic

FastQC was used to assess the quality of both short and long reads (DNA and RNA). It ensures that the raw reads meet acceptable quality thresholds before further processing.
Trimomatic was applied to the Illumina short reads (DNA and RNA) to trim low-quality sequences and remove adapters.
### 2.2.	Genome Assembly
Tools: Flye, Pilon, BWA, Samtools

Flye was used for the assembly of the long reads (Nanopore data), resulting in the primary genome assembly for both HP126 and R7.
Pilon was used to polish the assembly using Illumina short reads. This step helps improve the accuracy of the assembled genome by correcting errors.
BWA and Samtools were used for mapping the reads back to the assembled genome and converting SAM files to BAM format for further analysis.
### 2.3.	Genome Annotation
Tool: Prokka

Prokka used to annotate the genomes of HP126 and R7, identifying genes, coding sequences (CDS) and other genomic features, including rRNA and tRNA sequences.
### 2.4.	 Synteny Comparison
Tool: MUMmer, MUMmerplot, Quast, BLASTn

MUMmer was used to compare the genomes of HP126 and R7 to identify large-scale structural differnces such as deletions, insertions and rearrangements.
MUMmerplot was used to visualize the alignment results of the two genomes, showing synteny blocks and differences.
Quast was used to help assess the quality of genome assemblies and validate the result after assembly.
BLASTn was used to compare genome against each other.
### 2.5.	RNA-Seq Data Analysis
Tools: FeatureCounts, DESeq2

RNA-Seq data from both strains were mapped to the respective genomes using BWA.
FeatureCounts was used to count the mapped reads, and DESeq2 was employed to perform differential gene expression analysis, identifying upregulated and downregulated genes between the mutant strain (HP126) and the wild-type strain (R7).
### 2.6.	Visualization
Tool: ARC

Artemis Comparision tool (ARC) was used tto compare two genomes visually and find ablout structural differences.

## 3. Results
### 3.1.	Quality Control
After performing FastQC, the raw reads passed the quality threshold, with no significant issues in GC content and data loss . The length rtention is 100-300 bp before and after trimming which is good.
Since the trimming result  is good, the data is ready for further analysis. Figure 1 and Figure 2 shows one result of FastQC before and after trimming.

| Sample | Raw Paired Reads | Trimmed Paired Reads | Difference       |
|--------|------------------|----------------------|------------------|
| HP126  | 1,183,170        | 1,141,306            | ~3.5% trimmed    |
| R7     | 1,433,028        | 1,374,052            | ~4.1% trimmed    |


| File               | %GC               |
|--------------------|-------------------|
| HP126 paired reads | 71–72%            |
| R7 paired reads    | 71–72%            |
| Unpaired reads     | Up to 73% or as low as 46–48% |


Figure 1: FastQC before trimming

![bild1](https://github.com/user-attachments/assets/acf0c149-fabf-4e2c-ac1d-08d2f6322c7d)

Figure 2: FastQC after trimming

![bild 2](https://github.com/user-attachments/assets/29062951-1166-418d-974e-13156755d0dd)



### 3.2.	Genome Assembly and validation
The Flye assembly produced the initial genome of both strains, summary of each strain shown in Figure 3 and Figure 4 and a comparison side by side in Figure5. R7 have a higer quality assembly overall, fewer contigs and larger primary scaffoold. HP126 have more fragmented regions or lower assembly quality.

Pilon polishing resulted in imporved accuracy for both HP126 strain and R7 strain. R7 outperforms HP126 in assembly quality but HP126 has also high quality due to not having missmatches or gaps and good genome coverage. N50 and alignment stats are still good indicating an accurate assembly.

Figure3. HP126 strain, Assembly summary

| Seq Name  | Length   | Coverage | Circular | Repeat | Mult | Alt Group | Graph Path |
|-----------|----------|----------|----------|--------|------|-----------|-------------|
| contig_1  | 6,991,807 | 168      | N        | N      | 1    | *         | *,4,1       |
| contig_2  | 1,053,786 | 167      | N        | N      | 1    | *         | *,4,2       |
| contig_4  | 550,785   | 340      | N        | Y      | 2    | *         | *,4         |
| contig_3  | 170,368   | 244      | N        | N      | 1    | *         | 3,*         |

Figure4. R7 strain, Assembly summary

| Seq Name  | Length   | Coverage | Circular | Repeat | Mult | Alt Group | Graph Path         |
|-----------|----------|----------|----------|--------|------|-----------|---------------------|
| contig_3  | 9,355,310 | 227      | N        | N      | 1    | *         | *,2,3,-2,*          |
| contig_1  | 292,402   | 377      | N        | N      | 2    | *         | *,1,*              |

Figure5. HP126 vs R7, Assembly summary

| Metric       | HP126                                     | R7                                      |
|--------------|--------------------------------------------|------------------------------------------|
| Contigs      | 4                                          | 2                                        |
| Total Length | 8,776,746 bp (sum of all contigs)          | 9,647,712 bp                             |
| Largest Contig | 6,991,807 bp (contig_1)                  | 9,355,310 bp (contig_3)                  |
| Coverage     | 168–340×                                   | 227–377×                                 |
| Circular     | No                                         | No                                       |
| Repeat       | 1 contig with repeats (contig_4)           | None flagged as repeat                   |
| Multiplicity | 1–2 (one contig has multiplicity = 2)      | 1–2 (one contig has multiplicity = 2)    |
| Notes        | Smaller genome, more fragmented assembly   | Fewer contigs, larger primary scaffold   |


Figure 6. Quast Assembly summary: HP126
| Metric                             | Value       | Notes                                                                 |
|------------------------------------|-------------|-----------------------------------------------------------------------|
| Number of contigs (≥ 0 bp)         | 4           | Only 4 contigs; indicates a near-complete assembly                    |
| Total assembly length              | 8,771,835 bp| Slightly smaller than the reference (9.6 Mb)                          |
| Largest contig                     | 6,995,866 bp| Represents the main chromosome or scaffold                           |
| N50 / NG50                         | 6,995,866 bp| Very high; most of the genome is in one large contig                 |
| L50 / LG50                         | 1           | Just 1 contig makes up 50% of the assembly                           |
| Genome fraction (%)                | 90.95%      | Excellent; covers ~91% of the reference genome                       |
| GC content (%)                     | 72.00%      | Consistent with reference (71.93%)                                   |
| Duplication ratio                  | 1.003       | Very low redundancy; minimal duplication                             |
| # Misassemblies                    | 0           | Indicates high structural accuracy                                   |
| # Local misassemblies              | 0           | No minor misjoins detected                                           |
| # Unaligned contigs                | 0           | All contigs aligned to reference                                     |
| Mismatches per 100 kbp             | 1.98        | Very low; high base-level accuracy                                   |
| Indels per 100 kbp                 | 4.06        | Also low; polishing worked well                                      |
| N's per 100 kbp                    | 0.00        | No gaps (scaffolded regions); full resolution                        |

| Metric                           | HP126                          | R7                             | Notes                                                                 |
|----------------------------------|--------------------------------|--------------------------------|-

Figure 7. Quast Assembly summary: HP126 vs R7


----------------------------------------------------------------------|
| Assembly Name                    | pilon_polished_HP126           | pilon_polished_R7              | Both are polished assemblies using Pilon                              |
| # Contigs (≥ 0 bp)               | 4                              | 2                              | Fewer contigs in R7, more contiguous                                  |
| Total Length                     | 8,771,835 bp                   | 9,653,796 bp                   | R7's assembly is closer to the reference                              |
| Largest Contig                  | 6,995,866 bp                   | 9,361,230 bp                   | R7 has a single contig nearly the full genome                         |
| Reference Length                 | 9,619,655 bp                   | 9,660,595 bp                   | Almost identical                                                      |
| Genome Fraction (%)             | 90.95%                         | **99.93%**                     | R7 covers almost the entire reference genome                          |
| GC Content (%)                  | 72.00%                         | 71.89%                         | Consistent with the reference (~71.9%)                                |
| N50 / NG50 / NA50 / NGA50       | 6,995,866 bp                   | **9,361,230 bp**               | R7 has superior contiguity                                            |
| L50 / LG50 / LA50 / LGA50       | 1                              | 1                              | Both have 1 contig covering 50% of the genome                         |
| # Misassemblies                 | 0                              | 0                              | Both assemblies structurally accurate                                 |
| # Unaligned Contigs             | 0                              | 0                              | Complete alignment for both                                           |
| Mismatches per 100 kbp          | 1.98                           | **0.22**                       | R7 is more accurate at base level                                     |
| Indels per 100 kbp              | 4.06                           | **1.73**                       | R7 has fewer insertions/deletions                                    |
| # N's per 100 kbp               | 0.00                           | 0.00                           | No gaps in either assembly                                            |
| Duplication Ratio               | 1.003                          | 1.000                          | No duplication in R7                                                 |


 
### 3.3.	Genome Annotation
Both HP126 and R7 genomes were annotated using Prokka. R7 has fewer contigs and longer length which give a more complete and contiguous genome. HP126 may need further polishing.


Figure 8. Prokka Annotation Summary: HP126 vs R7

| Feature     | HP126               | R7                  | Notes                                                              |
|-------------|---------------------|----------------------|---------------------------------------------------------------------|
| Organism    | *S. rimosus*        | *S. rimosus*         | Same species/strain used                                           |
| Contigs     | 4                   | 2                    | R7 has a more contiguous assembly (fewer contigs = higher quality) |
| Bases       | 8,771,835 bp        | 9,653,796 bp         | R7 genome is ~882 kb longer                                        |
| CDS         | 7,650               | 8,412                | R7 has ~762 more coding sequences, suggesting more genes or better assembly |
| Genes       | 7,762               | 8,528                | Total gene count follows CDS pattern                               |
| rRNA        | 21                  | 21                   | Identical — typical for bacterial genomes                          |
| tRNA        | 90                  | 94                   | R7 has slightly more tRNA genes — may suggest better completeness  |
| tmRNA       | 1                   | 1                    | Both include the essential tmRNA                                   |


### 3.4.	Blast Comparison
The comparision between HP126 and R7 genomes using MUMmer revealed significant rearrangements in the mutant genome, especially around the oxytetracycline biosynthesis cluster, suggesting that mutagenesis led to structural instability that could have contributed to
### 3.5.	RNA-Seq Data Analysis
Differential gene expression analysis showed upregulation of the oxytetracycline biosynthesis pathway genes in HP126 compared to R7, supporting the hypothesis that mutagenesis led to increased production of oxytetracycline.
### 3.6.	 Visualization
## 4.	Discussion
Genomic Rearrangements: Mutagenesis in HP126 led to genetic rearrangements, including structural variations in the oxytetracycline biosynthesis cluster and other metabolic pathways related to CoA-precursors.

Upregulation of key Genes: Increased oxytetracycline production in HP126 was linked to the upregulation of biosynthesis-related genes, which could be a direct result of these genomic alterations.

Future Directions: Further studies may focus on fine-tuning specific pathways through genetic engineering to optimize the production of oxytetracycline or other polyketides.
## 5.	Conclusion
This study demonstrates how genomic engineering in Streptomyces rimosus can enhace antibiotic production. By comparing the wild-type R7 and the mutant HP126 strains, we identified critical genomic alterations that directly contribute to increase oxytetracycline production. This study highlights the power of genomics in optimizing bacterial strains for industrial application.






