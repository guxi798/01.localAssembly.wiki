This is the manual for the local assembly pipeline. This pipeline is used for parallelized local transcriptome assembly in de novo mode for non-model species without a reference genome. It is built upon DIAMOND, bowtie2, blast and trinity. The pipeline can be parallelized to as many jobs as the total number of paralog groups in the transcriptome, and can be very time efficient. However, usually due to the limited computational resources, it cannot achieve the maximal speed. Even so, it is still much faster and memory efficient compared to the classic trinity, with improved accuracy. 

## **Input from Users**
** Reference **

Depending on your purpose, the reference can be of different data types or from different species. If you have a closely-related genome sequence, you can choose either proteome or transcriptome as the reference. Note both proteome and transcriptome are required by the program. If you only have an assembled transcriptome from trinity, it may be used for further improvement, but this mode hasn’t been validated with real data. 
** RNA-Seq fastq data **
PE100 (or longer reads) is recommended for current parameters in the pipeline. The data should have been cleaned up by QC control. Also, it is suggested to have ribosome/small RNAs removed unless you are interested to assemble them. 
_Note this manual currently only introduces how to start with a genome-wide proteome. Versions of starting with a transcriptome or small scale will be updated in the future._

## **Required Software**
* DIAMOND
* Bowtie2
* BLAST
* Trinity

## **Platform**
Currently pipeline is designed for UGA Sapelo and Zcluster.

## **Master Script**
There are two modes of this pipeline: small scale and large scale. Small-scale mode is used when you only have a handful of genes of interest. Large-scale mode can deal with the whole genome by parallel computing. 

You need to choose the correct version of runMe.sh and qsub.sh file and rename them to runMe.sh and qsub.sh.
* _runMe.wholescale.proteome.ref.sh_ is for whole genome with proteome of other species as the reference.
* _runMe.wholescale.transcriptome.ref.sh_ is for whole genome with transcriptome of other species as the reference.
* _runMe.wholescale.transcriptome.noref.sh_ is for whole genome you’re your assembled transcriptome as the start.
* _runMe.smallscale.proteome.ref.sh_ is for small scale with proteins of other species as the reference.
* _runMe.smallscale.transcriptome.ref.sh_ is for small scale with transcripts of other species as the reference.