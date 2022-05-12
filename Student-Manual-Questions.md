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

After trimming they where xxx reads discarded.

_How can this affect your future analyses and results?_

_How is the quality of your data after trimming?_

_What do the LEADING, TRAILING and SLIDINGWINDOW options do?_

LEADING - Cut bases off the start of a read, if the base is below the set threshold quality.

TRAILING - Cut bases of at the end of a read, if the base is below the set threshold quality.

SLIDINGWINDOW - Scanning starts at the 5' end and trims the reads once the average quality within a sliding window falls below the set threshold. 

### DEseq2

_Do you need a normalization step? What would you normalize against? Does
DESeq do it?_

Yes I could need a normalisation step since I'm working with three biological replicates that can have different read counts.

**References**
1. Course material, Lecture "Sequencing technologies - Output, quality etc.", 2022-03-24
2. ecSeq Bioinformatics. Why does the per base sequence quality decrease over the read in Illumina? 2017. https://www.ecseq.com/support/ngs/why-does-the-sequence-quality-decrease-over-the-read-in-illumina