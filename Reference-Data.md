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
The reference data needs to have the following structure:  
`<ref-data-root> / <species> / <reference-genome-build> / <gene-build>` e.g.  
`../ref-data/human/GRCh38/77`

## Building defuse reference files
To generate defuse index files for a particular reference and gene build:  
1. Download the latest version of deFuse from [here] (http://sourceforge.net/projects/defuse/) and follow the 'deFuse code' and 'External Tools' sections of the installation instructions [here] (https://bitbucket.org/dranew/defuse#markdown-header-setup)
2. Copy the following file in the defuse installation directory `<defuse-install-folder>/scripts/config.txt` to `/<ref-data-root>/<species>/<reference-genome-build>/<gene-build>/defuse-config.txt`
