**Project Plane Genomic Analysis paper 2**


| Analysis                   | Type                                   | Software    | Running time                     | Checkpoints |
|----------------------------|----------------------------------------|------------|----------------------------------|-------------|
| Reads Quality Control      | DNA, RNA                              | FastQC     | 1 min (2 cores), 15 min (2 cores) | 04/4        |
| Long reads preprocessing   | DNA                                   | Porechop   | 1.5 h (2 reads)                  | Optional    |
| Short reads preprocessing  | DNA, RNA                              | Trimmomatic | < 5 min/sample (2 cores), < 15 min/sample (2 cores) | 06/4        |
| Assembly                   | DNA, Nanopore (long reads), DNA, illumina (short reads) | Flye, Pilon | 2 h (2 cores), < 5 min (2 cores) | 10/4        |
| Assembly evaluation        | DNA                                   | Mummerplot | < 5 min (1 core)                 | 22/4        |
| Annotation                 | DNA                                   | Prokka     | < 10 min (2 cores)               | 25/4        |
| Aligner                    | DNA indexing, DNA paired-end reads, RNA paired-end reads | BWA | < 1 min (2 cores), < 10 min (2 cores), < 15 min/sample (2 cores) | 14/5        |
| Differential Expression    | RNA                                   | Htseq      | A few minutes, 30 min/sample (2 cores) | 20/5        |
| Genome comparison         | DNA                                   | Blast      | < 1 min (2 cores)                | 23/5        |
| Visualization              | DNA, RNA                              | Act        | N/A                              | 23/5        |
