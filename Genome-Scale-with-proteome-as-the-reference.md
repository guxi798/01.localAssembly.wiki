This manual will describe how to apply the pipeline to genome-scale assembly with proteome from a close relative as the reference.

### Preparation
Make a working directory for the whole work.Put `runMe.sh` and `qsub.sh` to the working directory.

    mkdir localAssembly
    cd localAssembly

Make `00.script` and `01.data` subdirectory under the working directory.

    mkdir -p 01.data/00.PriorData
    mkdir -p 01.data/01.Fastq

Put all fastq data under `01.data/01.Fastq`. Under `01.data/01.Fastq`, there should be multiple folders with each folder corresponding to one sample.

Put the reference transcriptome and/or proteome file into `01.data/00.PriorData`, and rename them as `reference.transcriptome.fa` or `reference.proteome.fa`.

Prepare a file named “Gene.v1.txt” under `01.data/04.GeneOfInterest`. The file contains multiple rows with each row representing a gene/transcript. Each row contains gene ID or transcript ID and the length of the sequence separated by tab. There should be a header should be in the first row. This is no script for this step so you need to prepare the file by yourself. 