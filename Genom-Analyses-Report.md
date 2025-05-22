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
Tool: MUMmer, MUMmerplot, BLAST

MUMmer was used to compare the genomes of HP126 and R7 to identify large-scale structural differnces such as deletions, insertions and rearrangements.
MUMmerplot was used to visualize the alignment results of the two genomes, showing synteny blocks and differences.
### 2.5.	RNA-Seq Data Analysis
Tools: FeatureCounts, DESeq2

RNA-Seq data from both strains were mapped to the respective genomes using BWA.
FeatureCounts was used to count the mapped reads, and DESeq2 was employed to perform differential gene expression analysis, identifying upregulated and downregulated genes between the mutant strain (HP126) and the wild-type strain (R7).
### 2.6.	Visualization
Tool: ARC


## 3. Results
### 3.1.	Quality Control
After performing FastQC, the raw reads passed the quality threshold, with no significant issues in GC content or sequence duplication levels.
### 3.2.	Genome Assembly
The Flye assembly produced the initial genome of both strains, and Pilon polishing resulted in imporved accuracy, with a higher number of high-quality base pairs.
Genome sizes for both strains were comparable, with HP126 exhibiting minor genomic rearrangements.
### 3.3.	Genome Annotation
Both HP126 and R7 genomes were annotated using Prokka with numerous genes identified related to polyketide biosynthesis, including the oxytetracycline biosynthesis gene cluster.
Hp126 showed some alterations in gene clusters related to CoA-precursors, which are important for oxytetracycline biosynthesis.
### 3.4.	Synteny Comparison
The comparision between HP126 and R7 genomes using MUMmer revealed significant rearrangements in the mutant genome, especially around the oxytetracycline biosynthesis cluster, suggesting that mutagenesis led to structural instability that could have contributed to enhanced production.
### 3.5.	RNA-Seq Data Analysis
Differential gene expression analysis showed upregulation of the oxytetracycline biosynthesis pathway genes in HP126 compared to R7, supporting the hypothesis that mutagenesis led to increased production of oxytetracycline.
### 3.6.	 Visualization
## 4.	Discussion
Genomic Rearrangements: Mutagenesis in HP126 led to genetic rearrangements, including structural variations in the oxytetracycline biosynthesis cluster and other metabolic pathways related to CoA-precursors.

Upregulation of key Genes: Increased oxytetracycline production in HP126 was linked to the upregulation of biosynthesis-related genes, which could be a direct result of these genomic alterations.

Future Directions: Further studies may focus on fine-tuning specific pathways through genetic engineering to optimize the production of oxytetracycline or other polyketides.
## 5.	Conclusion
This study demonstrates how genomic engineering in Streptomyces rimosus can enhace antibiotic production. By comparing the wild-type R7 and the mutant HP126 strains, we identified critical genomic alterations that directly contribute to increase oxytetracycline production. This study highlights the power of genomics in optimizing bacterial strains for industrial application.






