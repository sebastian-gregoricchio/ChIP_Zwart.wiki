Welcome to the `ChIP_Zwart` wiki!

This repository provides a snakemake-based pipeline for the analyses of ChIP-seq data. The methods, programs and versions used are Zwart Lab approved for ChIP-seq analysis. The repository allows the mapping of fastq files (both paired- and single-end) as well as other downstream analyses starting from the bam files (i.e., mapping, filtering, sample correlation, peak calling).

In this repository you can find:
* _**config**_ directory: contains the configuration .yaml files for the different pipelines. These files contains al the pre-set parameters that in most of the cases do not require any change.
* _**resources**_ directory: here are collected example files (e.g. `peakCalling_sampleConfig_example.txt`), the workflow diagrams and the wz-number renaming script from Joe.
* _**workflow**_ directory: includes all the .snakefile files of the different pipelines.


<br>

<br>

**Pipeline essentials**

The snakemake pipeline requires at least two files: a) the `.snakefile`, containing all the rules that will be run; b) the `configfile.yaml` file, in which the user can define and customize all the parameters for the different pipeline steps. <br>
Hereafter, the running commands for DNA-mapping and ChIP-seq peak calling will be described for both single and paired-end data.

<br>

--------------------

**Table of contents**

1. [Installation and dependencies](https://github.com/sebastian-gregoricchio/ChIP_Zwart/wiki/1.-Installation-and-dependencies)
2. [DNA mapping](https://github.com/sebastian-gregoricchio/ChIP_Zwart/wiki/2.-DNA‐mapping)
3. [CRAM-to-BAM conversion](https://github.com/sebastian-gregoricchio/ChIP_Zwart/wiki/3.-CRAM%E2%80%90to%E2%80%90BAM-conversion)
4. [ChIP-seq peak calling](https://github.com/sebastian-gregoricchio/ChIP_Zwart/wiki/4.-ChIP%E2%80%90seq-peak-calling)
5. [Troubleshooting](https://github.com/sebastian-gregoricchio/ChIP_Zwart/wiki/5.-Troubleshooting)
6. [Pipeline info](https://github.com/sebastian-gregoricchio/ChIP_Zwart/wiki/6.-Pipeline-info)

--------------------

