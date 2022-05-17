### FastQC
_What is the structure of a FASTQ file?_

The FASTQ file is a text-based format, similar to the FASTA file, containing sequence identification, raw sequence letters and quality values for the raw sequence letters. There could also be an additional line starting with an '+' that will then optionally contain the same sequence identification as the first line of the file. The quality scores is written in so called ASCII characters (1).

_How is the quality of the data stored in the FASTQ files? How are paired reads identified?_

The quality of the data is stored on the 4:th line in the form of different symbols, so called ASCII characters, where one character corresponds to one base. Each symbol represent a score for the quality at that certain position. Paired reads are identified by being provided with a second file with the reverse reads, containing the same headers in the same order (1).

_How is the quality of your data?_

The reads provided are already trimmed reads and therefore my RNA Illumina data looks like this before being trimmed (Per base sequence quality):

<img width="400" alt="Screenshot 2022-05-12 at 15 34 15" src="https://user-images.githubusercontent.com/98101586/168087115-811d8bf4-7a64-47ac-8b73-80c8f2319c78.png">
<img width="400" alt="Screenshot 2022-05-12 at 15 34 50" src="https://user-images.githubusercontent.com/98101586/168087314-c35732b0-30a7-4b7c-8877-60205f182055.png">

Since I want to continue to work with paired reads through my analyses I look at both the forward- and reverse reads. Here above you can see the forward to the left and the reverse to the right. As we can see here the quality of the forward read is really good with a quality score above 30, while the quality of the reverse read can be improved.

_What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?_

Say I were not to trim and try to get a good quality for my reverse read. This could then lead to problems in later analyses due to, for example, the bases being incorrect. This could then lead to the mapping to the genome being wrong and that the whole pipeline not good. The quality of the data coming out is never better than the quality of the data coming in. A general problem found in Illumina reads are a decreasing quality over the read - exactly as we see in the graph to the right. This phenomenon is called "phasing". Phasing is when a nucleotides blocker is not correctly removed after signal detection - this means that in the next cycle in the Illumina - the same nucleotide will be read again. For longer reads the error gets bigger since the signal gets more asynchronous (2).

### Trimmomatic
_How many reads have been discarded after trimming?_

This is the output from Trimmomatic:
```
Input Read Pairs: 1666667 Both Surviving: 1666667 (100.00%) Forward Only Surviving: 0 (0.00%) Reverse Only Surviving: 0 (0.00%) Dropped: 0 (0.00%)
```

_How can this affect your future analyses and results?_

How many reads that have been discarded can affect the analysis by for example a too big part being deleted. This will lead to that we can miss the expression of some genes. This would mean that one gene that is expressed would look at if it were not and this would then affect the future analyses and in the end the result. In the same time we do not want to keep poor quality since we do not want it to wrongly map and give us an untrue result in the end. 

_How is the quality of your data after trimming?_

Before trimming my data looked good (because of the pre-trimming) but after the trimming I got an even better result - at least for the reverse read. This will lead to good mapping and assembly.
<img width="400" alt="Screenshot 2022-05-13 at 10 32 37" src="https://user-images.githubusercontent.com/98101586/168244213-a51d6faf-4114-4827-89b5-b962b435b736.png">
<img width="400" alt="Screenshot 2022-05-13 at 10 33 10" src="https://user-images.githubusercontent.com/98101586/168244317-2999d281-4c1d-45f1-9e10-2b5ac5592254.png">

Before vs After trimming (reverse read)

_What do the LEADING, TRAILING and SLIDINGWINDOW options do?_

LEADING - Cut bases off at the start of a read, if the base is below the set threshold quality.

TRAILING - Cut bases of at the end of a read, if the base is below the set threshold quality.

SLIDINGWINDOW - Scanning starts at the 5' end and trims the reads once the average quality within a sliding window falls below the set threshold (3). 

### Canu/Spades
_What information can you get from the plots and reports given by the assembler (if you get any)?_

From Canu: The information I can get from the plots and reports given are histogram of read lengths, k-mers in the raw and corrected reads, summary of corrected data, summary of overlaps, summary of contain lengths and more. For example: in the output file named "efaecium.contigs.layout.tigInfo" I have gotten information about the contigs, coverage, number of reads and other metadata (4).

_What intermediate steps generate informative output about the assembly?_

One example of an intermediate step that generate informative output about the assembly is the trimming step. The assembly also correct reads and can determine if a read is too short to be corrected etc.

_How many contigs do you expect? How many do you obtain?_

From the article we can see (in the Results) that we expected to find 6 plasmid (total length 2,765,010 nt), so in total 7 contigs. Instead I obtained 8 contigs (total length 3,149,645). From this we can conclude that the assembly was successful.

_What is the difference between a ‘contig’ and a ‘unitig’?_

A contig is a set of unitigs. A unitig is a high-confidence contig, in other words is it a contig of very high accuracy. The contig is therefore a set of reads which leaves no gaps and are a longer sequence than only a unitig (5).

_What is the difference between a ‘contig’ and a ‘scaffold’?_

A scaffold on the other hand is a set of ordered and oriented contigs. It can be gaps in the sequence. The scaffold is longer than the contig (5).

_What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?_

A k-mer are a substring of a sequence of the length k and are used to match unitigs and contigs. A shorter k-mer length increases computation time but makes the coverage higher while a longer length decreases computation time but makes coverage lower. Having a too short k-mer can also lead to bad specificity and mapping to the wrong place. Whilst a too long k-mer will lead to too much gaps (6). A lot of tools sets the k-mer value to 31 since this can be translated into 65 bit systems which should be specific enough for the bacterial genome being worked with in this analysis.

_Some assemblers can include a read-correction step before doing the assembly. What is this step doing?_

The read-corrector step is, in Canu, a step where the software do a correction of the read before starting the assembly. It corrects and trims overlaps that are wrong and then correct the full sequences. All so that the assembly will become as good as possible. 

_How different do different assemblers perform for the same data?_

In this project I have only worked with PacBio for the Canu software. Using different assemblers could lead to different results since different assemblers uses different algorithms. The intermediate steps, such as the read-corrector step in Canu, is also different between the algorithms. Using different assemblies usually give almost the same answer. An extra assembly using the Illumina reads with Spades was also done.

_Can you see any other letter apart from AGTC in your assembly? If so, what are those?_

No I can't.

### Quast/MUMmerplot
_What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)_

N50, N90, etc. are quality measures of a set of contig or scaffold lengths. N50 means 50% coverage and N90 means 90% coverage. By this means that if contigs of a certain length or longer is used, these in the end will sum up 50% of the bases in the assembly. These measures are then used to estimate the quality of the assembly. With other words - N90 is a quality measure of the length of the largest contig which covers at least 90% of the bases in the assembly. By having these measures we can get an estimate over how good out quality is by showing us information about the contigs. In my assembly, by looking at the Quast report, we can see that 98% of the assembly aligned to the reference and that we have very long contigs by looking at the N50 value (2775628). To summarise the quality of the assembly it is good to look at several measures, such as include the CG content, which is 37.77% in my assembly.

_How does your assembly compare with the reference assembly? What can have caused the differences?_

One of the assembly evaluations I used was MUMmer. This software produces a dot plot that compares the assembly to a reference genome. What we can see in the plot (see plot in 'Report') is that the assembly do not align perfectly to the reference genome. A more detailed description can be found in the Report. The other assembly evaluation I used is Quast. My assembly is 3153598 basepairs while the reference assembly is 2919198 basepairs (taken from report.txt from Quast). In the article they do an assembly on PacBio reads, just as I do, but then they also use Illumina and Nanaopore reads to close gaps in the assembly. This means that their assembly is more reliable. For improving my own assembly I could've done something like them. In the article there are also other softwares used than I have chosen to work with, such as: Celera. 

_Why do you think your assembly is better/worse than the public one?_

I think that my assembly is worse than the articles assembly because of that they have worked with several assembly softwares which have increased their quality. That my assembly is longer can be due to 1) more information being added over the years, 2) my alignment could have included contigs wrongly. A public assembly have also gone through various quality checks to be accepted to publish. Therefore I do not doubt that the public one is better than mine.

### Prokka
_What types of features are detected by the software? Which ones are more reliable a priori?_

The features detected by the software are coding sequences, such as rRNA, tRNA and rmRNA. These can either have a function or be annotated as hypothetical proteins. The more reliable a priori is the annotated coding sequence with a function. The ones that are less reliable are the one annotated as hypothetical since we have not established a function for these - so it is just a possible coding sequence, we do not know more.

_How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?_

In the output from Prokka I can see that I find 3215 coding sequences (CDS) and in the article it is 3095 coding sequences in the genome. This means that we basically find the same amount of CDS which is really good.

_Why is it more difficult to do the functional annotation in eukaryotic genomes?_

It is more difficult to do the functional annotation in the eukaryotic genomes since one single origin of replication (ORI) can produce several different proteins because of that the proteins can be spliced in different ways. Because of this it can be good to verify the annotated genes with RNA and protein data. Since the genome contains introns and exons the genes are few and far between. The splicing means that in the genetic code the genes are, in other words, interrupted by introns. All of this leads to a lower accuracy than for prokaryotic genomes.  

_How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?_

By using the command ```grep 'hypothetical protein' PROKKA_04052022.faa | wc -l``` I get that I have 1361 genes that are annotated as 'hypothetical proteins'. A protein get annotated as a 'hypothetical protein' when the database the coding sequence is getting matched against cannot find a related protein. One way of tackling this problem is to do genome wide studies of these proteins trying to find their function. Another way could be to improve the assembly by adding Illumina and Nanopore reads. This would most likely also lead to a better annotation.

_How can you evaluate the quality of the obtained functional annotation?_

The quality of the obtained functional annotation can be evaluated by for example compare with the curated reference sequence of this organism (on NCBI) and then visualise this in Artemis. The curated annotations are annotations that are manually controlled and therefore more reliable.

_How comparable are the results obtained from two different structural annotation softwares?_

The results obtained from two different structural annotation softwares are not that comparable since different softwares can choose to focus on different things. One software might think that a certain feature of the coding sequence is more important, says more for the annotation, then another software does. For example these features could be: start codons, stop codons, homology searches, GC content etc. In an ideal world one would take all features into consideration when making an annotation. 

### Blastn
_How relevant is the output format that you choose?_

The output format I choose is valuable since it depends on the output how I can visualise the BLAST files - one output could be easier to read than another. Otherwise it can be hard to figure out the homology and syntheny between the genomes.

_How do the resulting hits vary when you change the minimum e-value?_

The lower the e-value, the better the results, the fewer results displayed. The e-value is the expected value and is the number of hits one can expect to see by chance in the selected database. Therefore a larger e-value will give us more hits and a lower e-value will give us less. 

_How is the alignment score calculated?_

The alignments score is calculated by a substitution matrix, i.e. PAM/BLOSUM. The calculation gives different scores depending on if it find a gap/mismatch/match. A score is signed to each base and the sum of the whole sequence results in the alignment score. 

_How important is the number of threads when you blast against a database, or against a particular sequence?_

The number of threads used when you blast against a database/sequence is important in considering the computational time. The exception is when there is only one sequence compared to another - then it do not matter if we have one core or several. Otherwise it is a good idea to use multithreading when doing a blast. 

### BWA
_What percentage of your reads map back to your contigs? Why do you think that is?_

By running the command ```samtools flagstat <filename.bam>``` I can retrieve the percentage of reads mapping back to the contigs. For the bacteria living in BH I got these percentages for the three replicates: 98.66%, 98.73% and 98.71%. In total this adds up to 98.70% mapping back to the contigs. For the bacteria living in the serum I get these percentages for the three replicates: 98.40%, 98.51% and 98.44%. In total this adds up to 98.45% mapping back to the contigs. 

The reason to that the percentage is not 100% could be due to that my assembly did not turn out that good for the plasmids. Therefore these did not get mapped and the percentage might be a bit lower. Another thing that could affect the results is the   proportion of expression of genes. A low percentage could come from if there are a few, but highly expressed, genes that are not being mapped.

_What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?_

For mRNA reads to not be mapped properly it could be that the reads get mapped back to the already assembled chromosome. This differ between the prokaryotic and eukaryotic projects since the eukaryotes have introns and exons. There could, for example, be a mRNA where the splicing have gone wrong and there are still parts of an intron left leading to issues with the mapping. For this reason it is easier to map prokaryotic genome. 

_What percentage of reads map to genes?_
By running the command ```samtools stats <filename.bam>``` I can retrieve the total number of reads per replica: 
In BH these were - 27513752, 27395308, 24827942
In Serum there were - 24827942, 26141126, 29385498

Number of genes not mapping to genes (retrieved from HtSeq):

BH - 854382, 824896, 775952 genes

Serum - 4116593, 4395276, 4437803 genes

The percentage of reads that map to genes can then be calculated by taking (1-(number of genes not mapping to genes/total number of reads per replica). For the three BH replicas this is: 96.90%, 96.99% and 96.88%. For the three Serum replicas this is: 83.42%, 83.19% and 84.90%. What we can see from this is that there are less genes mapping to genes in the Serum than in the BH.

_How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?_

Percentage of reads that do not map in BH is: 3.10%, 3.01% and 3.12%. Percentage of reads that do not map in Serum is: 16.58%, 16.81% and 15.10%. One reason for this could be that my assembly is done wrongly or that something has happened during it. Could also be due to that it is regulatory RNAs that has been detected in the assembly. Can also be that the RNA is mapped wrongly. In my analysis I am working with PacBio reads (long read sequencing) and this technique have a ~15% error rate, so it can be this we are seeing as well.

_What do you interpret from your read coverage differences across the genome?_

Differences in read coverage across the genome can be due to genome size, sequencing technology used, what assembler you choose etc. To see a bit more into the different conditions we can run the following command in the terminal ```samtools depth -o <filename>.tsv <filename>.bam```. Then I plotted against the first 100 000 positions in the genome by using the script ```16_Plot_Read_Coverage.r```.

![image](https://user-images.githubusercontent.com/98101586/168607036-6aa3a044-9c69-4e30-9092-92f32b2d65ec.png)
![image](https://user-images.githubusercontent.com/98101586/168607142-7cc54022-eb94-41db-9005-eb3905ab6fda.png)

What we can see in the plots are that there are a lot of read coverage variety along the genome. One reason for it varying so much, both within and between replicated, could be that the genes can be expressed in different amounts at different positions. At one position it might be needed that one certain protein is always expressed and then the read coverage here will be higher.  

_Do you see big differences between replicates?_

From the previous questions about read coverage we can see that the replicates are very alike each other (their different percentages). This indicates that there should not be a bigger difference between the replicates.

### SAMtools
_What is the structure of a SAM file, and how does it relate to a BAM file?_

A SAM file is a text-based format and means Sequence Alignment Map. The file contains the aligned reads and then a consensus contig. The various sequences in the file are mapped against reference sequences. The file contains a header and an alignment section. The alignment section contains 11 mandatory fields. Relates to a BAM file since BAM contains the exact same information but in a binary form (machine readable). 

### HTSeq
_What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?_

Plot of distribution of the counts per gene in the different conditions was made by using the script ```15_Plot_Htseq.r```. 

![image](https://user-images.githubusercontent.com/98101586/168613180-bf9ab523-1f4d-465d-b339-19ce977a7885.png)

If a gene have a higher count that indicates that the gene are highly expressed. How many counts that would indicate that a gene is expressed can vary between species. Even if a count is higher than 0 it does not indicate that a gene expressed. For a gene to be expressed it must be over zero and if it is only a few counts it could be wrong. For example there could be wrongly mapped genes.

What is interesting to look at here is how the counts differs between the conditions. It seems like there are a lot more genes that are expressed in the BH than in the Serum condition. 

### DEseq2
_If your expression results differ from those in the published article, why could it be?_

My expression results do not differ from those in the published article, we both find the pur-cluster to be the most upregulated one. 

_How do the different samples and replicates cluster together?_

Looking at the distribution of counts for the different conditions one can see that it seems like the dots come in triplicates. This indicates that the replicates seem to correspond to each other nicely. If you compare between the conditions you can on the other hand see a bigger difference. This indicated on a difference in expression in the different conditions. 

_What effect and implications has the p-value selection in the expression results?_

The p-value is the probability of obtaining the observed result by chance, a smaller p-value means stronger evidence for the expression result being true. Setting a smaller p-value threshold for the expression will therefor lead to that the number of hits decreases and hopefully the wrong values will be sorted out.

_What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?_

The q-value is the proportion of false positives, the false discovery rate (FDR). In genomics there are usually a large amount of samples that are being processed and this can lead to the FDR propagating. If then only the p-value is being used you will not have a good control of the amount of false positives. This is why you need the q-value to adjust for this. To determine if the result is statistically significant and to improve the accuracy the q-value should be used within genomics - because of the large sample size. In genomics there are such a large amount of data and there can be a significant p-value just by chance and therefore we need the q-value to correct for this. This usage of p- and q-value can be found in ex. DESeq. 

_Do you need a normalization step? What would you normalize against? Does DESeq do it?_

Yes I could need a normalisation step since I'm working with three biological replicates that can have different read counts. Could for example normalise against these read counts. The DESeq normalises on several features, such as: sequencing depth and RNA composition. Another normalisation step that could be nice to add is  gene length.

_What would you do to increase the statistical power of your expression analysis?_

To increase the statistical power of my expression analysis I could increase the sample size, set a lower p-value, adding gene length to my normalisation step etc.

**References**
1. Course material, Lecture "Sequencing technologies - Output, quality etc.", 2022-03-24
2. ecSeq Bioinformatics. Why does the per base sequence quality decrease over the read in Illumina? 2017. https://www.ecseq.com/support/ngs/why-does-the-sequence-quality-decrease-over-the-read-in-illumina
3. usadellab. Trimmomatic Manual: V0.32. http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf
4. Canu. Canu Tutorial. https://canu.readthedocs.io/en/latest/tutorial.html#outputs
5. Celera Assembler Terminology. http://wgs-assembler.sourceforge.net/wiki/index.php/Celera_Assembler_Terminology
6. Course material, Lecture "de novo DNA assembly algorithms", 2022-03-29