This manual will describe how to apply the pipeline to genome-scale assembly with proteome from a close relative as the reference.

### Preparation
Make a working directory for the whole work.Put _runMe.sh_ and _qsub.sh_ to the working directory.

`mkdir localAssembly
cd localAssembly`

`Here's a line for us to start with.

This line is separated from the one above by two newlines, so it will be a *separate paragraph*.

This line is also a separate paragraph, but...
This line is only separated by a single newline, so it's a separate line in the *same paragraph*.`

Make _00.script_ and _01.data_ subdirectory under the working directory.

`mkdir -p 01.data/00.PriorData`

`mkdir -p 01.data/01.Fastq`

Put all fastq data under _01.data/01.Fastq_. Under _01.data/01.Fastq_, there should be multiple folders with each folder corresponding to one sample.

Put the reference transcriptome and/or proteome file into _01.data/00.PriorData_, and rename them as _reference.transcriptome.fa_ or _reference.proteome.fa_.

Prepare a file named “Gene.v1.txt” under _01.data/04.GeneOfInterest_. The file contains multiple rows with each row representing a gene/transcript. Each row contains gene ID or transcript ID and the length of the sequence separated by tab. There should be a header should be in the first row. This is no script for this step so you need to prepare the file by yourself. 