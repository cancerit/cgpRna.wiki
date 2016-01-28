# Overview
Three pipelines have been developed to detect [fusion genes] (http://en.wikipedia.org/wiki/Fusion_gene) (as a result of intra- or inter-chromosomal translocations) in RNA-Seq data.
* **tophat_fusion.pl** which implements the TopHat-Fusion and Tophat-fusion Post algorithms (http://www.genomebiology.com/2011/12/8/R72/abstract)
* **star_fusion.pl** implements the rna-star algorithm with chimeric alignment enabled (http://www.ncbi.nlm.nih.gov/pubmed/23104886)
* **defuse.pl** implements the deFuse algorithm (http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1001138)

The pipelines have been developed in Perl and have been built in such a way that they can be run in two modes:

1. Fire and forget - end to end processing using single command
2. Farm friendly - additional command line args allow specific steps to be triggered in isolation

# Usage
*N.B. for full help instructions, run each script without input parameters*  
All three pipelines have the same basic usage and mandatory parameters:  

    <script> -s <sample-name> -o <output-directory> [file(s)...] e.g.
    tophat_fusion.pl -s TEST -o RESULTS test.1_1.fastq test.1_2.fastq
    
Input data can be in fastq or BAM format, multiple input files can be specified and the fastq files can be gzipped so the following are all valid:

*    `star_fusion.pl -s TEST -o RESULTS test.1_1.fastq.gz test.1_2.fastq.gz`
*    `defuse.pl -s TEST -o RESULTS test.bam`
*    `tophat_fusion.pl -s TEST -o RESULTS test_folder/*bam`
*    `star_fusion.pl -s TEST -o RESULTS test.1_1.fastq.gz test.1_2.fastq.gz test.2_1.fq.gz test.2_2.fq.gz`