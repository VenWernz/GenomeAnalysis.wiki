### FastQC
_What is the structure of a FASTQ file?_

The FASTQ file is a text-based format containing sequence identification, raw sequence letters and quality values for the raw sequence letters. There could also be an additional line starting with an '+' that will then optionally contain the same sequence identification as the first line of the file do.

_How is the quality of the data stored in the FASTQ files? How are paired reads identified?_

The quality of the data is stored on the 4:th line in the form of different symbols. Each symbol represent a score for the quality at that position.

### DEseq2

_Do you need a normalization step? What would you normalize against? Does
DESeq do it?_

Yes I could need a normalisation step since I'm working with three biological replicates that can have different read counts.