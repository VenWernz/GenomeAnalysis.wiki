# RNA reads quality control
```
FastQC - "02_FastQC.sh" + "07_FastQC_2.sh"
```
Before starting to work with the RNA Illumina reads it is important to check the quality of the raw data to see if there is some trimming needed. If the quality is good enough we could continue with the raw reads. Therefore we need to remove those parts of the reads with low quality. When the trimming of the reads is done it is important to come back and look at the reads again to see that the quality actually did improve. 

For checking the quality of a read I have chosen to work with the software FastQC. I created the script "02_FastQC.sh" where I could run this analysis. Then I copied this script and created "07_FastQC_2.sh" to do the FastQC after trimming the reads with the software Trimmomatic.

# Reads preprocessing
```
Trimmomatic - "03_Trimmomatic.sh"
```
For trimming the reads the software Trimmomatic is used. This is a software created for illumina reads, both paired- and single end reads. In my first Trimmomatic run I had these settings:
```
ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TrueSeq3-PE.fa:2:30:10:2:keepBothReads LEADING:36 TRAILING:36 SLIDINGWINDOW:4:15 MINLEN:36 
```
But then when I looked more closely at my reads before the trim I can see that these settings is definitely not the best for the reads I have. What I can see is that the forward read already look good and do not need trimming and that it is the reverse read that need the trimming. This trimming is only needed at the end of the read, the rest looks good. When I look at the "Adapter content" I can see that this is at zero and therefore I do not need the ILLUMINACLIP.
<img width="500" alt="Screenshot 2022-04-08 at 13 56 59" src="https://user-images.githubusercontent.com/98101586/162430982-229fc829-8350-4837-9f15-2d25b3b14f16.png">

What I want to do is to trim at the end of the read and to do this I will use: TRAILING. Looking at the graphs from the FastQC I can see that to remove the bases from the red area in "Per base sequence quality" I can set the TRAILING value to 20. By doing this the forward read will not be trimmed (since all values are already above 20) and the reversed read will be trimmed above the red area (as mentioned before). This will give me a good trim. After reading the manual more closely I realised that TRAILING "Cut bases off the end of a read, if below a threshold quality". The settings that worked for me was ```TRAILING:36 LEADING:36```.

<img width="810" alt="Screenshot 2022-05-17 at 09 50 26" src="https://user-images.githubusercontent.com/98101586/168758480-6d93394e-5716-4adf-9ef1-47aa852264fb.png">

_Reversed read before and after trimming_

# Genome and Metagenome Assembly (DNA)
```
Canu - "01_Canu.sh"
```
For the genome assembly long read sequencing (PacBio) was used. Therefore the software chosen for this was Canu. Canu is used to assemble long reads from PacBio or Oxford Nanopore, which have higher error rates than for example short read sequencing. 

```
Extra analysis: Spades - "11_Spades.sh"
```
As an extra analysis Spades was run to hybrid assemble the Illumina reads trimmed and quality checked with Trimmomatic and FastQC with Oxford Nanopore reads provided from the article folder. Spades is intended for smaller genomes, such as the bacterial genome I'm working with. It is not meant to be used for mammalian size genomes. The software automatically reads and correct errors before starting the assembly of the genome.

# Assembly evaluation 
```
Quast - "04_Quast.sh" + "17_Quast_Illumina.sh"
```
To evaluate our assembly done with Canu I chose to work with the software Quast. From Quast I get assembly statistics, such as the N50 statistics and the GC value, when comparing to a reference genome. The reference genomes FASTA sequence was retrieved from NCBI by searching for the bacterium from the article (E.faecium) and taking the top hit from by close related species. From the report from Quast we can see that 98% of the genome managed to be aligned to the reference genome. We can also see that the N50 value is 2775628, indicating that our contigs are very long. Both of these things tells me that the assembly was good and that I can proceed with the analysis.
 
<img width="300" alt="Screenshot 2022-05-16 at 10 27 42" src="https://user-images.githubusercontent.com/98101586/168551109-d27d428b-e10a-47a0-8745-550862bd17e3.png">

To evaluate the hybrid assembly done on the Illumina and Nanopore reads I adjusted the previous Quast script and created one for the Spades result. The result I got from this were:

<img width="300" alt="Screenshot 2022-05-17 at 10 39 06" src="https://user-images.githubusercontent.com/98101586/168768574-477399c6-5a09-499c-9ed6-83cd48bf53bb.png">

```
Extra analysis: Mummer - "11_Mummer.sh" + "12_Mummer_Illumina.sh"
```
As an extra analysis I chose to also evaluate the Canu assembly and the Spades assembly with Mummer. The output I get from this is a dot-plot that compares the assembly with the reference genome.

### Mummer - PacBio (from Canu)
<img width="600" alt="Screenshot 2022-05-11 at 15 47 16" src="https://user-images.githubusercontent.com/98101586/167865151-2b897b86-6176-4112-af14-34fb9eefa991.png">

Red dots corresponds to the forward strand and the blue dots corresponds to the reverse strand. From MUMmer website I find that "A line of dots with slope == 1 represents an undisturbed segment of conservation between the two sequences, while a line of slope == -1 represents an inverted segment of conservation between the two sequences." (1). From this we can conclude that we for the PacBio reads have a good match in the forward strand in the middle of the coding sequence and that there are inversions in the reverse strand in the end and beginning of the coding sequence. For the reverse strand where there are more inversions we can see that the assembly has detected the right sequence but that this sequence is inverted.

### Mummer - Illumina (from Spades)
<img width="600" alt="Screenshot 2022-05-11 at 15 46 48" src="https://user-images.githubusercontent.com/98101586/167865063-985bc7cf-7cbc-47c3-9bd9-9c3e62985fd0.png">

What we can se is this dot plot corresponds to what we see in the Quast report - a not so good assembly. It looks like we have very little alignment and that the majority of the aligned sections are inverted reads on the reverse read. The reason for the assembly being worse than for the PacBio reads is that there are short read sequencing used here, the Illumina reads. These fragments are smaller and therefore we have so many more contigs. In this case we can see that it is much better to work with PacBio long reads than Illumina short reads.

# Annotation
```
Prokka - "05_Prokka.sh"
```
For annotating the canu assembly the software Prokka is used. Prokka identifies features of interest in the genomic DNA sequences and label them with useful information. From our report from Prokka we can see that the software finds 3126 coding sequences (CDS), 18 rRNAs, 79 tRNAs, 1 tmRNAs and 9 contigs.

# Synteny search
```
Blastn - "06_Blast.sh"
```
Im also doing a synteny search where I compare my assembly to the one from the reference genome. This is an extra check for the quality. Blastn matches the assemblies and compare this - this is then visualised with ACT.

# Mapping and post-mapping analyses
```
BWA - "08_BWA_Samtools.sh"
```
To align the RNA-Seq reads the software BWA was used. BWA is a software to map low-divergent sequences against a large reference genome. BWA-mem was used and have features such as long-read support and split alignment and is known for being fast and accurate (2). Firstly a index was created for BWA and then the alignment was done, followed by the use of samtools sort (in a pipeline) to convert the SAM file directly to a BAM file. This pipeline was run for the three replicates of bacteria in BH and the three replicates from bacteria in Serum.

# Read counting
```
HTSeq - "10_Htseq.sh"
```
To count reads the software HtSeq was used. First a samtools index was created and then all the output files for the two conditions from the BWA script was used. Then the counts were plotted with the script ```15_Plot_Htseq.r```. All the triplicates for each condition were plotted. In pink we see the counts for BH and in red we see the counts for the serum.

![image](https://user-images.githubusercontent.com/98101586/168778459-77df053d-aa60-4d9c-99b4-271ae277c7d9.png)

# Expression analyses
```
DESeq2 - "13_Deseq.r"
```
To do a differential expression analysis I used the software DESeq2. From this a volcano plots was created where I could see the amount of up- and down regulated genes. To distinguish between the genes I created a python script to take out the gene name, gene information, log2 fold change, regulation information and locus tag.

Volcano plot of up- and down regulated genes:

<img width="450" alt="Screenshot 2022-05-11 at 15 49 45" src="https://user-images.githubusercontent.com/98101586/167865669-176f0bd0-3de2-4672-9c8e-17593c036320.png">

```
Python script - "14_LogValues.py"
```
From the data in the volcano plot above a table with the top 10 up- and down regulated genes were created.

<img width="800" alt="Screenshot 2022-05-11 at 15 54 22" src="https://user-images.githubusercontent.com/98101586/167866741-143ec56c-5932-4781-8374-8ac113b22429.png">

From the article: "The purine metabolism genes purL, purH, purD, which were found to be required for growth in serum in our Tn-seq experiments, were among those that were significantly upregulated during growth in serum compared to growth in rich medium."

As we can see in the table over up- and down regulated genes these three are found among the most upregulated genes among with other purine metabolism genes. This means that the analysis have been successful. 

# Visualisation of the genomes
```
Artemis Comparison Tool (ACT)
```
<img width="900" alt="Screenshot 2022-05-17 at 14 59 04" src="https://user-images.githubusercontent.com/98101586/168816419-a984bd76-7750-45ab-9c36-e1b8b3661746.png">


Here we can see that we get the same result as we got in the output from Mummer, which is good. What we can see is that the forward strand have aligned good in the middle of the coding sequence and that the reverse strand have inversions in the start and end of the sequence (where these dominate).

# Conclusion
In the analysis in the paper they find that 27.8% of genes on the E. faecium genome were differentially expressed in the two conditions. In my analysis I tried to find out what was my percentage and tried making a python script but did not get it to work in the end.

This research is, in my opinion, very important and with this analysis you could continue with working on blocking the upregulated genes that have been found since these must be important for the function of the bacteria. I think that it has worked well reproducing the steps that they did in the article and that you've had a larger understanding of what you can actually do with bioinformatics. It is very interesting that the genes that are found by the analysis can be used to serve as targets for the development of novel anti-infectives for the treatment of E. faecium bloodstream infections.

# References
1. MUMmer. https://mummer4.github.io/tutorial/tutorial.html.
2. Burrows-Wheeler Aligner. http://bio-bwa.sourceforge.net.