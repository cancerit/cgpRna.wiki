# Overview
For each reference-gene build, cgpRna expects reference data to be present in a particular structure.
Pre-generated reference data is available for the following reference/gene builds:
* GRCh38 77
* hg38 77
* GRCh37 75
* hg19 75

If you require reference data for alternative combinations of reference/gene builds this will need to be built following the instructions below.

# Pre-generated data
The pre-generated reference data for cgpRna can be downloaded from the following location... TBD

# Building reference data from scratch
The reference data needs to have the following basic structure:  
`<ref-data-root> / <species> / <reference-genome-build> / <gene-build>` e.g.  
`../ref-data/human/hg38/77`

* Reference fasta (.fa) genome files and accompanying .fa.fai files should be placed under the reference-genome-build folder e.g. GRCh38.genome.fa and GRCh38.genome.fa.fai are under \<ref-data-root\>/human/GRCh38 in the pre-generated data set
* A gtf file for the gene build version should be placed under the gene build folder e.g. Homo_sapiens.GRCh38.77.gtf is under \<ref-data-root\>/human/GRCh38/77

If the reference genome contains Ensembl style chromosome names i.e. without chr as the prefix, and you intend to run the tophat-fusion pipeline, then you will also need to setup reference data in UCSC format so that tophatfusion post will run correctly. So for GRCh38 you will also need to create an accompanying hg38 folder at the same level and place the equivalent hg38.genome.fa and hg38.genome.fa.fai files there.

*N.B. If the reference genome does have UCSC style chromosome names then it's not necessary to create the GRChXX equivalent.*

Next, index files need to be built for each algorithm being used; deFuse, TopHat and Star as follows...

## Building defuse reference files
To generate defuse index files for a particular reference and gene build:  
Download the latest version of deFuse from [here] (http://sourceforge.net/projects/defuse/) and follow the 'deFuse code' and 'External Tools' sections of the installation instructions [here] (https://bitbucket.org/dranew/defuse#markdown-header-setup)    
_N.B. If you're planning to use GRCh38/hg38 reference data, you will probably need to get the latest version of the following deFuse scripts from the github repository as they contain bug fixes for format changes between different reference versions; `config.txt` and `create_reference_dataset.pl`. You can find them by clicking the source link on the left-hand side of [this] (https://bitbucket.org/dranew/defuse) site, then the scripts section._  

1. Copy the following file in the defuse installation directory `<defuse-install-folder>/scripts/config.txt` to `/<ref-data-root>/<species>/<reference-genome-build>/<gene-build>/defuse-config.txt`  
1. Create a directory under `/<ref-data-root>/<species>/<reference-genome-build>/<gene-build>/` called `defuse-index`
1. Edit the config file and update the following values:  

 * source_directory = { the directory where the defuse software was installed }
 * dataset_directory = { the full path of the defuse-index directory created in step 3. }
 * Under the section titled `# Paths to external tools` provide full paths (including the name of the executable file itself) to the following software that you should have installed in step 1; samtools, bowtie, bowtie_build, blat, faToTwoBit, R, Rscript, gmap and gmap_build  

4. Run the following script:  
`<defuse-install-location>/scripts/create_reference_dataset.pl -c defuse-config.txt`  
This will take a long time to run (approx 12 hours) but assuming the values in the updated config file (created in steps 2 and 3) are correct, the the defuse index files will be generated under  
`/<ref-data-root>/<species>/<reference-genome-build>/<gene-build>/defuse-index`

## Building star reference files
To generate the star reference data:

1. Create a folder at the level of the reference build:
`/<ref-data-root>/<species>/<reference-genome-build>` e.g. `<ref-data-root>/human/GRCh38/star-index`

1. Run the following command to generate the index files:
`<STAR_INSTALLATION>/STAR --runMode genomeGenerate --genomeDir <ref-data-root>/human/GRCh38/star-index --genomeFastaFiles <ref-data-root>/human/GRCh38/GRCh38.genome.fa --sjdbOverhang 99`

N.B._The --sjdbOverhang attribute should be set to the read length-1. The RNA-seq data the pipeline was developed for, contained libraries of 2x75bp and 2x100bp. Where there is a mixture of read lengths like this it is recommended to base the parameter on the longer length so we used 99._

_It's also possible to add annotated transcript information to the genome index, at this stage, which greatly improves mapping. From STAR version 2.4.1a onwards this can be included during the mapping step on the fly which is what we use in the cgpRna star_fusion pipeline with parameter: --sjdbGTFfile <ref-data-root>/human/GRCh38/77/Homo_sapiens.GRCh38.77.gtf so please ensure you have installed a version of STAR compatible with this functionality._

## Building tophat reference files
TopHat uses bowtie as it's aligner so bowtie index files need to be generated. TopHat1 can use bowtie1 and TopHat2 is able to use bowtie1 or 2 indexes. The index files can be distiguished by the filetype which is .ebwt for bowtie1 and .bt2 for bowtie2. In order to build the indexes:

1. Create a folder at the level of the reference build:
`/<ref-data-root>/<species>/<reference-genome-build>` e.g. `<ref-data-root>/human/GRCh38/bowtie1`

2. Run the following command to generate the index files:
`<bowtie_installation>/bowtie-build <reference_fasta> <index_base_name>` 
e.g.
`bowtie-1.1.1/bowtie-build Homo_sapiens.GRCh38.dna_sm.primary_assembly.fa <ref-data-root>/human/GRCh38/bowtie1/GRCh38.primary.assembly`
