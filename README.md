# Cauris_insertion_mutagenesis
This repository contains all code used to analyze a Candida auris agrobacterium insertion mutagenesis library. 

## Prerequisits
The following programs packages are used in the analysis:
- cutadapt
- bwa-mem2
- samtools
- bedtools
- deeptools
- python3

## Directory organization
The repository has the following directory structure:
- ./fastq_files/     # this is where the raw fastq files (available from SRA) should be placed to reproduce the results reported in our manuscript
- ./genome/          # contains the current (November 2025) fasta and gene annotation files for C. auris strain B11220 (NCBI RefSeq assembly GCF_003013715.1)
- ./shell_scripts/   # contains four shell scripts that act as wrappers for the analysis
- ./python_files/    # contains several custom python programs used during the analysis

## Code organization
The code is organized into four separate shell scripts that will sequentially perform 
1. trimming (identification of hybrid reads containing yeast and Ti insertion sequence and removal of Ti insertion sequence)
2. mapping of trimmed reads and one of the raw read files to the C. auris genome and extraction of insertion sites
3. calculation of the number of insertion sites per gene
4. calculation of the sequence footprint around the insertion site

## Running the analysis
To reproduce the analysis, execute the following commands in this order:
```
sh ./shell_scripts/1_trimming.sh
sh ./shell_scripts/2_mapping.sh
sh ./shell_scripts/3_insertion_coverage.sh
sh ./shell_scripts/4_footprint_calculations.sh
```

