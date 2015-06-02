# Overview
Three pipelines have been developed to detect [fusion genes] (http://en.wikipedia.org/wiki/Fusion_gene) (as a result of chromosomal translocations) in RNA-Seq data.
* **tophat_fusion.pl** which implements the TopHat-Fusion and Tophat-fusion Post algorithms (http://www.genomebiology.com/2011/12/8/R72/abstract)
* **star_fusion.pl** implements the rna-star algorithm with chimeric alignment enabled (http://www.ncbi.nlm.nih.gov/pubmed/23104886)
* **defuse.pl** implements the deFuse algorithm (http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1001138)

The pipelines have been developmed in Perl and have been built in such a way that they can be run in two modes:

1. Fire and forget - end to end processing using single command
1. Farm friendly - additional command line args allow specific steps to be triggered in isolation
