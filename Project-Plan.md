* _What is the aim of your project? What question(s) do you want to answer with your_
_research?_

One gram-positive bacterium that is one of the most frequent causes to bloodstream infection in hospitalised patients are the _Enterococcus faecium_. The aim of my project is to examine how the bacterium E. faecium can survive in human serum and what genetic factors that are involved in this survival. Another aspect I want to know more about is the virulence of the bacterium and what genes are up- or down-regulated during this process. 

* _What type of analyses will you perform in order to answer these questions? And in_
_which order? Which softwares will you use? Are there any time bottlenecks? If so,_
_can you identify any analyses that will require longer times?_

In order to answer these questions I will perform:  
1) Pre-processing with Trimmomatic
2) Genome assembly with Canu (PacBio)
3) Assembly quality evaluation with Quast
4) Structural and functional annotation with Prokka
5) Synteny comparison with a closely related genome with Nucleotide BLAST
6) Differential expression analysis:

A: Alignment with BWA

B: Analysis with Htseq

C: Plotting with Deseq2

There are some time bottlenecks - analyses that take longer computer time. These are using Canu (4.5h) for the DNA assembly and using Htseq (2-7h) for the differential expression since my aim is to work with paired-end reads.


* _What is the time frame for your project? Can you define some time checkpoints for_
_when you should have finished certain analyses? When do you need to have finished_
_running all the softwares so you can start to analyze the data?_

Time frame for project:
Final deadline for have finished running all the software so that one can start to analyse the data is 13/5. 
## Checkpoints
19/4 Genome assembly + Genome annotation

27/4 Comparative genomics

11/5 RNA mapping

* _What types of data will you be handling? How much space do you need in order to_
_store the data? (You might not know that in advance, but pay attention to this as you_
_work and manage your available space!)_

During this project I will be working with sequencing data,

* _How will you organize your data? (see “Project Organization”)_

Make sure to keep metadata, to keep information about the data. The metadata will be obtained from the original article and from public databases. Data and code will be separated. The data files will have unique and informative names whiles the RAW data will have their original name. Folders will be named by numbers so that they will appear in a numerically organised order. Big data files will be compressed with limited amount of storage resources in mind.

## Flowchart analysis
<img width="898" alt="Screenshot 2022-03-29 at 10 15 43" src="https://user-images.githubusercontent.com/98101586/160565892-7237f38d-ee43-4058-a572-b0e37125a242.png">

