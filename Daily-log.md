### 2022-MAR-28
Started writing on the project plan.

### 2022-MAR-29
Finished writing on the project plan. Started writing the batch script for Canu, named this "01_Canu.sh". Created this daily log and the page called "Documentation".

### 2022-MAR-30
Started running my Canu script (13:37). Created a sbatch script for my FastQC, named this "02_FastQC.sh". I ran the scrips for the untrimmed Illumina reads during this lab session as well. Started writing on my script for the Trimmomatic analysis, named this "03_Trimmomatic.sh". The Canu run ended successfully.

### 2022-APR-05
Wrote my Quast script, named this "04_Quast.sh" and ran this. Did Quast without a reference genome. Wrote my Prokka script, named this "05_Prokka.sh" and ran this. Both scripts completed successfully. Started writing on script for Blastn, called this "06_Bast.sh".

### 2022-APR-08
Doing FastQC on trimmed reads, this script is called "07_FastQC.sh". Here looking at one direction at a time (forward/reverse) and therefore using the results for single reads instead of paired reads. Trimmomatic or FastQC seem to be not working, TA will help with troubleshooting. Rerun "04_Quast.sh" but this time with a reference genome. This was found by entering NCBI genome database and taking the top hit when searching for Enterococcus faecium (the bacterium from the article). Downloaded this file and then uploaded it to Uppmax. Created script for BWA, named this "08_BWA.sh"

### 2022-APR-11
Finished the script BWA and ran this. Created script for converting SAM file to BAM file, named this "09_Samtools.sh". Waiting for BWA to be finished to be able to run the Samtools.

### 2022-APR-19
Redid the BWA script since it was wrong the last time. Chose to work with paired-end reads and chose to do an analysis on all of the three replicates. Tried re-running Trimmomatic with new constraints: TRAILING:36 LEADING:36 and then looking at the paired-end reads in the FastQC. Got a failure when running my BWA script regarding the memory in my folder and therefore chose to combine the Samtools and the BWA script to save the files as .bam files directly. 

### 2022-APR-21
Started writing on the script for Htseq, named this script "10_Htseq.sh". Got an error message telling me that it could not retrieve the index. Fixed errors and now Htseq is running. Created a script for Mummer, named this "12_Mummer.sh", finished in seconds.

### 2022-APR-27
Redid "10_Htseq.sh", added a for-loop to be able to handle all of the files - had missed this before. Now this is rerunning and I've started writing on the script for the R script for the Dseq analysis. Named this file "13_Deseq.r".

### 2022-MAY-03
Finished the script for the Deseq and ran this. Got a nice plot with up- and down regulated genes but did not get the names of the genes. Therefore I started writing on an R script taking out the top 10 minimum and maximum regulated genes and their description - named this script "14_LogValues.py".

### 2022-MAY-11
Finished my python script "14_LogValues.py" that now creates a csv file with the top 10 up- and downregulated genes with information about what each gene do, what the name of the gene is and what log value it have. Created a script called "17_Mummer_Illumina.sh" to do mummer on my Illumina DNA assembly reads as well (that I got from Spades).

### 2022-MAY-12
Started answering questions from the Student Manual and also uploading all of my completed scripts to GitHub.

### 2022-MAY-16
Continued answering questions from the Student Manual, created the script "16_Plot_Read_Coverage.r" to nicely display one of the questions. 

### 2022-MAY-17 
Finished up the questions and started conclude things in the Report. 