* _What is the aim of your project? What question(s) do you want to answer with your_
_research?_

One gram-positive bacterium that is one of the most frequent causes to bloodstream infection in hospitalised patients are the _Enterococcus faecium_. The aim of my project is to examine how the bacterium E. faecium can survive in human serum and what genetic factors that are involved in this survival. Another aspect I want to know more about is the virulence of the bacterium and what genes are up- or down-regulated during this process. 

* _What type of analyses will you perform in order to answer these questions? And in_
_which order? Which softwares will you use? Are there any time bottlenecks? If so,_
_can you identify any analyses that will require longer times?_

In order to answer these questions I will perform (in this order):  
1) **Genome assembly with _Canu_** (PacBio) ~4.5h
- Trimming is done in Canu (DNA-reads) - long reads
- Input: DNA - FASTA file (PacBio)
- Output: DNA - FASTA files (contigs.fasta, )
2) **Check untrimmed Illumina reads with _FASTQC_** ~unknown
- Input: DNA - FASTAQ file (Illumina)
- Output: HTML file with quality control
3) **Pre-processing with _Trimmomatic_** ~50min/file
- Input: DNA - FASTAQ file (Illumina) - short reads 
- Output: DNA - FASTAQ file
4) **Check trimmed illumination reads with _FASTQC_** ~unknown
- Input: DNA - FASTAQ file (Illumina) - output from _Trimmomatic_ 
- Output: HTML file with quality control
5) **Assembly quality evaluation with _Quast_** < 15min
- Input: DNA - FASTA file (contigs.fasta) - output from Canu
- Output: Text file (report.txt) - Quality evaluation report
6) **Structural and functional annotation with _Prokka_** < 5min
- Input: DNA - FASTA file (contigs.fasta) - output from Canu
- Output: Annotated FASTA file
7) **Synteny comparison with a closely related genome with _Nucleotide BLAST_** ~unknown
- Input: DNA - FASTA file (contigs.fasta) - output from Canu **+** reference genome from NCBI
- Output: BLAST output file

**Visualisation in _ACT_**
- Input: BLAST output file - output from nBLAST
- Output: Visualisation of the synteny
8) Differential expression analysis:

A: **Alignment with _BWA_** (paired-end reads) ~30min
- Input 1: DNA - Annotated FASTA file - output from Prokka **+** RNA-Seq_BH 
- Input 2: DNA - Annotated FASTA file - output from Prokka **+** RNA-Seq_Serum
- Output: SAM (text file format)

B: **Convert SAM files to BAM files using _Samtools_**
- Input: SAM - output from BWA
- Output: BAM

C: **Analysis with _Htseq_** (paired-end reads) ~2-7h
- Input: BAM - output from Samtools
- Output: Genome count files

D: **Check for regulations of genes in R with _Deseq2_** ~unknown
- Import Deseq2 library!
- Input: Genome count files - output from Htseq
- Output: Table of up- and down regulation of genes 

E: **Plotting in R**
- Plot (fold change)
- Input: Table of up- and down regulation of genes - output from Deseq2
- Output: Plot of fold change of the up- and down regulated genes

There are some time bottlenecks - analyses that take longer computer time. These are using Canu (4.5h) for the DNA assembly and using Htseq (2-7h) for the differential expression since my aim is to work with paired-end reads.

It will also be time consuming to read up on every analysis step and to write scrips/google for scripts and adjust them to my analysis. I think this is the part that can take the longest time in regard to the analyses that are not included as my bottlenecks. Analysis steps that needs to be read up on: Canu, FASTQC, Trimmomatic, Quast, Prokka, nBLAST, BWA, Samtools, Htseq and Deseq2.


* _What is the time frame for your project? Can you define some time checkpoints for_
_when you should have finished certain analyses? When do you need to have finished_
_running all the softwares so you can start to analyze the data?_

Time frame for project:
Final deadline for have finished running all the software so that I can start to analyse the data is 11/5. 
## Checkpoints
19/4 Genome assembly + Genome annotation

27/4 Comparative genomics

11/5 RNA mapping

* _What types of data will you be handling? How much space do you need in order to_
_store the data? (You might not know that in advance, but pay attention to this as you_
_work and manage your available space!)_

During this project I will be working with sequencing data, DNA and RNA.

* _How will you organize your data? (see “Project Organization”)_

Make sure to keep metadata, to keep information about the data. The metadata will be obtained from the original article and from public databases. Data and code will be separated. The data files will have unique and informative names whiles the RAW data will have their original name. Folders will be named by numbers so that they will appear in a numerically organised order. Big data files will be compressed with limited amount of storage resources in mind.

## Flowchart analysis
### PacBio
<img width="768" alt="Screenshot 2022-03-29 at 13 47 03" src="https://user-images.githubusercontent.com/98101586/160604614-18c3e25a-c232-4547-a410-9dc70638870c.png">
### Illumina
<img width="768" alt="Screenshot 2022-03-29 at 14 07 05" src="https://user-images.githubusercontent.com/98101586/160607675-f3ced83a-20f0-4915-a9bf-d5b6f0706643.png">


ln -s /proj/genomeanalysis2022/Genome_Analysis/1_Zhang_2017 1_Zhang_2017
