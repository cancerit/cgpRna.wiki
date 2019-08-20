# Overview
Three pipelines have been developed to detect [fusion genes] (http://en.wikipedia.org/wiki/Fusion_gene) (as a result of intra- or inter-chromosomal translocations) in RNA-Seq data.
* **tophat_fusion.pl** which implements the TopHat-Fusion and Tophat-fusion Post algorithms (http://www.genomebiology.com/2011/12/8/R72/abstract)
* **star_fusion.pl** implements the rna-star algorithm with chimeric alignment enabled (http://www.ncbi.nlm.nih.gov/pubmed/23104886)
* **defuse_fusion.pl** implements the deFuse algorithm (http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1001138)

The fusion related scripts (in the perl/bin directory of cgpRna) should be run in the following order:
[[images/fusion-scripts-flow.png]]
_N.B. filter_fusions.pl is automatically run by tophat_fusion.pl, star_fusion.pl and defuse_fusion.pl and tophat_add_strand.pl is automatiaclly run by tophat_fusion.pl_

The pipelines have been developed in Perl and have been built in such a way that they can be run in two modes:

1. Fire and forget - end to end processing using single command
2. Farm friendly - additional command line args allow specific steps to be triggered in isolation

### Usage
*N.B. for full help instructions, run each script without input parameters*  
All three pipelines have the same basic usage and mandatory parameters:  

    <script> -s <sample-name> -o <output-directory> [file(s)...] e.g.
    tophat_fusion.pl -s TEST -o RESULTS test.1_1.fastq test.1_2.fastq
    
Input data can be in fastq or BAM format, multiple input files can be specified and the fastq files can be gzipped so the following are all valid:

*    `star_fusion.pl -s TEST -o RESULTS test.1_1.fastq.gz test.1_2.fastq.gz`
*    `defuse_fusion.pl -s TEST -o RESULTS test.bam`
*    `tophat_fusion.pl -s TEST -o RESULTS test_folder/*bam`
*    `star_fusion.pl -s TEST -o RESULTS test.1_1.fastq.gz test.1_2.fastq.gz test.2_1.fq.gz test.2_2.fq.gz`

After running defuse_fusions.pl, defuse_filters.pl should be run to add a flag that can be used to filter out potential false positives called by deFuse:

`defuse_filters.pl -s <sample> -o <out-dir> -i <sample>.defuse-fusion.normals.filtered.txt`

Finally, compare_overlapping_fusions.pl can be run to compare fusions that have been called by star-fusion, Tophat-fusion and deFuse as part of the InFuse (Intersecting Fusions) pipeline. Each breakpoint, in a fusion pair, is annotated, using VAGrENT, with the gene name, gene Id, transcript Id and exon number. If VAGrENT is unable to annotate a breakpoint, then the GTF for the reference-gene build is used. As well as overlapping fusions, singletons called by each of the algorithms are annotated and listed in the output report. This script also runs Grass to add the grass fusion flag. This provides biological information as to whether the resulting fusion product is in-frame so can potentially be used as another filter.

`compare_overlapping_fusions.pl -s <sample> -o <out-dir> -g /ref/data/root/species/ref-build/cgpRna/ensembl-build/ensembl.gtf -c /ref/data/root/species/ref-build/vagrent/ensembl-build/vagrent.cache.file.gz <sample>.tophat-fusion.normals.filtered.strand.txt <sample>.star-fusion.normals.filtered.txt <sample>.defuse-fusion.normals.ext.filtered.txt`

_N.B. compare_overlapping_fusions.pl will only work if all of the scripts shown in the diagram above are run on the sample data._