From version `2.3.1`, cgpRna is also available as a Docker container, which we also tested it with Singularity (version 3.2.0). This page shows an example of using the tools in the container with Docker and Singularity. 

## Use Docker or Singularity?

If Docker is available on the computing platform (e.g. your personal computer or an HPC farm) where you'll run your analyses, just use Docker when pulling the image and running the analysis, as it's slightly easier to use comparing to Singularity. However, in many computing environments, Docker won't be available due to its root access requirement. Singularity will be the best solution for using a container.

## How to use the container to run cgpRna?

### 1. Pull the image

The docker container is built and tagged on [Quay.io](https://quay.io/repository/wtsicgp/cgprna).

Please check our current release and release notes to find out which version number to use.

#### If using Docker:

```bash
CGPRNA_VER=x.x.x # cgpRna version, check our current release and release notes to find out which version number to use.
docker pull quay.io/wtsicgp/cgprna:${CGPRNA_VER}
```

#### If using Singularity:

```bash
CGPRNA_VER=x.x.x # cgpRna version, check our current release and release notes to find out which version number to use.
singularity pull docker://quay.io/wtsicgp/cgprna:${CGPRNA_VER}
# a file: cgprna_${CGPRNA_VER}.sif will be created in your current working directory
```

### 2. Prepare reference files

cgpRna expects reference files to be present in a particular structure.

If you're working within Sanger, please contact cgphelp@sanger.ac.uk for pre-generated reference files, otherwise please follow these two pages below to prepare your files.

#### Reference files for mapping

Please follow [Prepare mapping and QC reference data](https://github.com/cancerit/cgpRna/wiki/1.1-Prepare-mapping-and-QC-reference-data) to build/prepare your reference files for mapping, QC and gene count.

#### Reference files for Infuse pipeline

Please follow [Prepare fusion pipeline reference data](https://github.com/cancerit/cgpRna/wiki/1.3-Prepare-fusion-pipeline-reference-data) to build/prepare your reference files for Infuse pipeline.

### 3. Prepare scripts

cgpRna container is a toolkit for processing RNA-Seq data. In order to calculate gene counts and/or detect fusion events, we'll need to run a set of commands on each sample inside of the container. We grouped these commands into three scripts based on their CPU usages and their functions.

You'll need to save them as instructed below into file on the computing platform where you'll run your Docker/Singularity command later, so that Docker/Singularity can present these files to the container to use. You should create a folder to place the files into, so that you only need to provide this folder to the container to use the three scripts.

#### Map and QC script

The script below uses STAR to map a BAM file or a pair of FastQ files to a reference genome and generates various stats for QC purpose for the sample. Note that if using FastQ files, names of the pair must follow the convention that they have the suffix of `_1` and `_2` immediately prior to `.f[ast]q`.

The script assumes that a sample is sequenced on a single lane, i.e there's only one unmapped BAM file or a pair of FastQ files for a sample.

Create a folder, eg: `mkdir scripts`, and save the the script below to a file, eg: `scripts/rna_seq_map_qc.sh`. Make necessary changes and add permisson of executing the file, eg: `chmod +x scripts/rna_seq_map_qc.sh`.

```bash
#! /bin/bash

set -xe

# ---- Modify the variables in this section to suit your needs
# Number of cores to use. We found 4 cores are sufficient. Using more cores can only reduce runtime a little.
THREADS=4
# Name of the species of the reference genome. There must be a folder of the same name in reference root.
SPECIES_NAME="human"
# Name of the genome build. There must be a folder of the same name in "reference root/${SPECIES_NAME}/".
REF_BUILD_NAME="GRCh38_full_analysis_set_plus_decoy_hla"
# Name of the gene annotation build version. There must be a folder of the same name in "reference root/${SPECIES_NAME}/${REF_BUILD_NAME}/cgpRna/"
GENE_BUILD_NAME="77"
# Name of the gene annotation file. It must exist in folder "reference root/${SPECIES_NAME}/${REF_BUILD_NAME}/cgpRna/${GENE_BUILD_NAME}/"
GENE_BUILD_GTF_NAME="ensembl.gtf"
# ----

# ---- Do NOT modify variables in this section
# Sample name, output bam files will be named after this string and also have it in their headers. The script will take the value from the container environment
SAMPLE_NAME=${SAMPLE_NAME}
# Mounting point of the raw data folder, the script will take the value from the container environment.
MOUNTED_RAWDATA_DIR=${MOUNTED_RAWDATA_DIR}
# Filename(s) of the raw sequence file(s) within the container, the script will take the value from the container environment.
RAW_READS=${RAW_READS}
# Mounting point of the output folder inside the container, the script will take the value from the container environment.
MOUNTED_OUT_DIR=${MOUNTED_OUT_DIR}
# Mounting point of the reference root folder inside the container, the script will take the value from the container environment.
REFERENCE_DATA_ROOT=${MOUNTED_REF_ROOT_DIR}
# ----

# ---- NO need to modify variables in the section below in most cases
# output folder name for the sample. The folder will be created in your output folder if not exist. It's not recommended to change, as other scripts depend on this path to find their inputs. If changed, make sure that the other scripts are modified accordingly.
OUTDIR_NAME=${SAMPLE_NAME}_cgprna_analysis
# files below must exist, you can modify the paths if you have not organised your ref files as cgpRna expects. Note that these are paths within the container.
RIBOSOMAL_RNA_BED=${REFERENCE_DATA_ROOT}/${SPECIES_NAME}/${REF_BUILD_NAME}/rseqc/rRNA.bed
REFERENCE_BED=${REFERENCE_DATA_ROOT}/${SPECIES_NAME}/${REF_BUILD_NAME}/rseqc/RefSeq.bed
HOUSEKEEPING_GENES_BED=${REFERENCE_DATA_ROOT}/${SPECIES_NAME}/${REF_BUILD_NAME}/rseqc/HouseKeepingGenes.bed
REFERENCE=${REFERENCE_DATA_ROOT}/${SPECIES_NAME}/${REF_BUILD_NAME}/genome.fa
# ----

# ---- below are commands to run
OUTDIR=${MOUNTED_OUT_DIR}/${OUTDIR_NAME}
mkdir -p $OUTDIR

# extend raw reads file names to full path
RAW_READS=(${RAW_READS})
RAW_READS_STRING=""
for i in "${RAW_READS[@]}"
do
   RAW_READS_STRING="${RAW_READS_STRING}${MOUNTED_RAWDATA_DIR}/$i "
done

# star_prepare
star_mapping.pl -s ${SAMPLE_NAME} -o $OUTDIR -p prepare -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} -g ${GENE_BUILD_GTF_NAME} ${RAW_READS_STRING}

# star
star_mapping.pl -s ${SAMPLE_NAME} -o $OUTDIR -p star -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} -g ${GENE_BUILD_GTF_NAME} ${RAW_READS_STRING}

# star_bammarkduplicates
bammarkduplicates2 I=${OUTDIR}/${SAMPLE_NAME}.star.Aligned.out.bam O=$OUTDIR/${SAMPLE_NAME}.bam md5=1 index=1 markthreads=$THREADS md5filename=$OUTDIR/${SAMPLE_NAME}.bam.md5 indexfilename=$OUTDIR/${SAMPLE_NAME}.bam.bai M=$OUTDIR/${SAMPLE_NAME}.bam.met tmpfile=${OUTDIR}/biormdup

# star_transcriptome_index
bamindex < ${OUTDIR}/${SAMPLE_NAME}.star.AlignedtoTranscriptome.out.bam > ${OUTDIR}/${SAMPLE_NAME}.star.AlignedtoTranscriptome.out.bam.bai

# bamstats_stats
bam_stats  -r ${REFERENCE}.fai -i $OUTDIR/${SAMPLE_NAME}.bam -o $OUTDIR/${SAMPLE_NAME}.bam.bas

# bamstats_transcriptome
bam_stats  -i ${OUTDIR}/${SAMPLE_NAME}.star.AlignedtoTranscriptome.out.bam -o ${OUTDIR}/${SAMPLE_NAME}.transcriptome.bas

# rseqc_rrna
split_bam.py -i ${OUTDIR}/${SAMPLE_NAME}.bam -r ${RIBOSOMAL_RNA_BED} -o ${OUTDIR}/${SAMPLE_NAME}.rRNA > ${OUTDIR}/${SAMPLE_NAME}.rrna.txt

# rseqc_gene_coverage
geneBody_coverage.py -i ${OUTDIR}/${SAMPLE_NAME}.bam -r ${HOUSEKEEPING_GENES_BED} -f 'png' -o ${OUTDIR}/${SAMPLE_NAME}

# rseqc_read_distribution
read_distribution.py -i ${OUTDIR}/${SAMPLE_NAME}.bam -r ${REFERENCE_BED} > ${OUTDIR}/${SAMPLE_NAME}.read_dist.txt

# process_rna_lane_stats
process_qcstats.pl -s ${SAMPLE_NAME} -i ${OUTDIR} -o ${OUTDIR}

# collate_rna_lane_stats
paste ${OUTDIR}/${SAMPLE_NAME}.bam.bas ${OUTDIR}/${SAMPLE_NAME}.insert.bas ${OUTDIR}/${SAMPLE_NAME}.read.dist.bas ${OUTDIR}/${SAMPLE_NAME}.rrna.bas ${OUTDIR}/${SAMPLE_NAME}.gene.cov.bas > ${OUTDIR}/${SAMPLE_NAME}.RNA.bas
```

#### Bigwig tracks and HTSeq-count script

The script below generates BigWig files for the sample and also counts reads mapped to genes using HTSeq-count.

Save the the script below to a file, eg: `scripts/rna_seq_track_count.sh`. Make necessary changes and add permisson of executing the file, eg: `chmod +x scripts/rna_seq_track_count.sh`.

```bash
#! /bin/bash

set -xe -o pipefail

# ---- Modify the variables in this section to suit your needs
# Name of the species of the reference genome. There must be a folder of the same name in reference root.
SPECIES_NAME="human"
# Name of the genome build. There must be a folder of the same name in "reference root/${SPECIES_NAME}/".
REF_BUILD_NAME="GRCh38_full_analysis_set_plus_decoy_hla"
# Name of the gene annotation build version. There must be a folder of the same name in "reference root/${SPECIES_NAME}/${REF_BUILD_NAME}/cgpRna/"
GENE_BUILD_NAME="77"
# Name of the gene annotation file. It must exist in folder "reference root/${SPECIES_NAME}/${REF_BUILD_NAME}/cgpRna/${GENE_BUILD_NAME}/"
GENE_BUILD_GTF_NAME="ensembl.gtf"
# ----

# ---- Do NOT modify variables in this section
# Sample name, output bam files will be named after this string and also have it in their headers. The script will take the value from the container environment
SAMPLE_NAME=${SAMPLE_NAME}
# Mounting point of the output folder inside the container, the script will take the value from the container environment.
MOUNTED_OUT_DIR=${MOUNTED_OUT_DIR}
# Mounting point of the reference root folder inside the container, the script will take the value from the container environment.
REFERENCE_DATA_ROOT=${MOUNTED_REF_ROOT_DIR}
# ----

# ---- NO need to modify variables in the section below in most cases
# output folder name for the sample, this should be consistent with other scripts
OUTDIR=${MOUNTED_OUT_DIR}/${SAMPLE_NAME}_cgprna_analysis
IN_BAM=${OUTDIR}/${SAMPLE_NAME}.bam
# files below must exist, you can modify the paths if you have not organised your ref files as cgpRna expects. Note that these are paths within the container.
HTSEQ_GTF=${REFERENCE_DATA_ROOT}/${SPECIES_NAME}/${REF_BUILD_NAME}/cgpRna/${GENE_BUILD_NAME}/${GENE_BUILD_GTF_NAME}
REFERENCE=${REFERENCE_DATA_ROOT}/${SPECIES_NAME}/${REF_BUILD_NAME}/genome.fa
# ----

# ---- below are commands to run
# Per chromosome BigWigs
bamToBw.pl -o $OUTDIR  -r $REFERENCE -b $IN_BAM -p bamToBw

# Generates merged BigWig
bamToBw.pl -o $OUTDIR  -t 1 -r $REFERENCE -b $IN_BAM -p generateBw -i 1

# rna_bamcollate2+
bamcollate2 collate=1 filename=$IN_BAM inputformat=bam outputformat=bam level=1 exclude=SECONDARY,SUPPLEMENTARY O=$OUTDIR/tmpCollated.bam

# rna_htseqcount+
mkdir $OUTDIR/HTSeq
OUT_COUNT_GZ="$OUTDIR/HTSeq/${SAMPLE_NAME}.rna_htseqcount.gz"
htseq-count --format=bam --order=name --stranded="no" --type="exon" --idattr="gene_id" --mode="union" --quiet $OUTDIR/tmpCollated.bam ${HTSEQ_GTF} | bgzip -c > ${OUT_COUNT_GZ}

rm -r $OUTDIR/tmpCollated.bam
```

#### Infuse pipeline script

The script runs Tophat-fusion, Defuse and Star-fusion on the sample, and runs `compare_overlapping_fusions.pl`, which reports annotated, overlapping fusions and also singletons.

Save the the script below to a file, eg: `scripts/rna_seq_infuse.sh`. Make necessary changes and add permisson of executing the file, eg: `chmod +x scripts/rna_seq_infuse.sh`.

```bash
#! /bin/bash

set -xe

# ---- Modify the variables in this section to suit your needs
# Number of cores to use. We found 8 cores are sufficient.
THREADS=8
# Name of the species of the reference genome. There must be a folder of the same name in reference root.
SPECIES_NAME="human"
# Name of the genome build. There must be a folder of the same name in "reference root/${SPECIES_NAME}/".
REF_BUILD_NAME="GRCh38_full_analysis_set_plus_decoy_hla"
# Name of the gene annotation build version. There must be a folder of the same name in "reference root/${SPECIES_NAME}/${REF_BUILD_NAME}/cgpRna/"
GENE_BUILD_NAME="77"
# Name of the gene annotation file. It must exist in folder "reference root/${SPECIES_NAME}/${REF_BUILD_NAME}/cgpRna/${GENE_BUILD_NAME}/"
GENE_BUILD_GTF_NAME="ensembl.gtf"
# ----

# ---- Do NOT modify variables in this section
# Sample name, output bam files will be named after this string and also have it in their headers. The script will take the value from the container environment
SAMPLE_NAME=${SAMPLE_NAME}
# Mounting point of the output folder inside the container, the script will take the value from the container environment.
MOUNTED_OUT_DIR=${MOUNTED_OUT_DIR}
# Mounting point of the reference root folder inside the container, the script will take the value from the container environment.
REFERENCE_DATA_ROOT=${MOUNTED_REF_ROOT_DIR}
# ----


# ---- NO need to modify variables in the section below in most cases
# output folder name for the sample, this should be consistent with other scripts
OUTDIR=${MOUNTED_OUT_DIR}/${SAMPLE_NAME}_cgprna_analysis
IN_BAM=${OUTDIR}/${SAMPLE_NAME}.bam
# output folder name for the sample, which will be created under $OUTDIR if no exist.
INFUSE_OUTDIR_NAME="infuse"
# files below must exist, you can modify the paths if you have not organised your ref files as cgpRna expects. Note that these are paths within the container.
GTF_FILE=${REFERENCE_DATA_ROOT}/${SPECIES_NAME}/${REF_BUILD_NAME}/cgpRna/${GENE_BUILD_NAME}/${GENE_BUILD_GTF_NAME}
VAGRENT_CACHE_FILE=${REFERENCE_DATA_ROOT}/${SPECIES_NAME}/${REF_BUILD_NAME}/vagrent/${GENE_BUILD_NAME}/vagrent.cache.gz
# ----

# ---- below are commands to run
# path of the output folder where files of this script generated will be placed
OUTDIR=${OUTDIR}/${INFUSE_OUTDIR_NAME}
mkdir -p $OUTDIR

# tophat_bamtofastq + tophatfusion + tophat_split + tophatpost + tophat_filter + tophat_strand
## tophat_bamtofastq
tophat_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p bamtofastq -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}
## tophatfusion
tophat_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p tophatfusion -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${OUTDIR}/tmpTophatFusion/input/*
## tophat_split
tophat_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p split -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}
## tophatpost
tophat_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p tophatpost -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}
## tophat_filter
tophat_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p filter -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}
## tophat_strand
tophat_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p strand -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}

# defuse_prepare + defuse_merge + defuse + defuse_filter + defuse_flag
## defuse_prepare
defuse_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p prepare -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}
## defuse_merge
defuse_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p merge -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}
## defuse
defuse_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p defuse -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${OUTDIR}/tmpDefuse/input/*
## defuse_filter
defuse_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p filter -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}
## defuse_flag
defuse_filters.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -i ${OUTDIR}/${SAMPLE_NAME}.defuse-fusion.normals.filtered.txt

# star_prepare + star +	starfusion + star_filter
## star_prepare
star_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p prepare -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}
## star
star_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p star -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${OUTDIR}/tmpStar/input/*
## starfusion
star_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p starfusion -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}
##  star_filter
star_fusion.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -p filter -t ${THREADS} -r ${REFERENCE_DATA_ROOT} -sp ${SPECIES_NAME} -rb ${REF_BUILD_NAME} -gb ${GENE_BUILD_NAME} ${IN_BAM}

# infuse_compare+
compare_overlapping_fusions.pl -s ${SAMPLE_NAME} -o ${OUTDIR} -g ${GTF_FILE} -c ${VAGRENT_CACHE_FILE} ${OUTDIR}/${SAMPLE_NAME}.tophat-fusion.normals.filtered.strand.txt ${OUTDIR}/${SAMPLE_NAME}.star-fusion.normals.filtered.txt ${OUTDIR}/${SAMPLE_NAME}.defuse-fusion.normals.ext.filtered.txt
```

### 4. Run cgpRna with Docker or Singularity

The following examples show how to use the scripts above with Docker and Singularity. Remove the infuse script from the commands if you don't need to run it.

#### Docker

```bash
# the version of cgpRna, set it to a version of which you have pulled the image.
CGPRNA_VER=x.x.x
# Sample name, output bam files will be named after this string and also have it in their headers.
SAMPLE_NAME="test_1"
RAWDATA_DIR=/path/to/raw_data/sample_test_1
# File name of raw sequence file within the container. If using a pair of FastQ files, use double quote around the names, eg: RAW_READS_FILE_NAME="test_1_1.fastq.gz test_1_2.fastq.gz"
RAW_READS_FILE_NAME="test_1_unmmaped_raw.bam"
# path to the output folder, make sure it has group write permission.
OUT_DIR=/path/to/out
# path to the ref root folder
REF_ROOT=/path/to/ref_root
# path to the scripts folder
SCRIPTS_DIR=/path/to/scripts
# no need to change the mounting points below
MOUNTED_RAWDATA_DIR=/home/casm/raw_data
MOUNTED_SCRIPTS_DIR=/home/casm/scripts
MOUNTED_OUT_DIR=/home/casm/out
MOUNTED_REF_ROOT_DIR=/home/casm/ref
# the docker command
docker run -d \
--read-only --tmpfs /tmp \
--env SAMPLE_NAME=${SAMPLE_NAME} \
--env MOUNTED_RAWDATA_DIR=${MOUNTED_RAWDATA_DIR} \
--env RAW_READS=${RAW_READS_FILE_NAME} \
--env MOUNTED_OUT_DIR=${MOUNTED_OUT_DIR} \
--env MOUNTED_REF_ROOT_DIR=${MOUNTED_REF_ROOT_DIR} \
-v ${RAWDATA_DIR}:${MOUNTED_RAWDATA_DIR}:ro \
-v ${SCRIPTS_DIR}:${MOUNTED_SCRIPTS_DIR}:ro \
-v ${REF_ROOT}:${MOUNTED_REF_ROOT_DIR}:ro \
-v ${OUT_DIR}:${MOUNTED_OUT_DIR}:rw \
quay.io/wtsicgp/cgprna:${CGPRNA_VER} \
bash -c "${MOUNTED_SCRIPTS_DIR}/rna_seq_map_qc.sh && ${MOUNTED_SCRIPTS_DIR}/rna_seq_track_count.sh && ${MOUNTED_SCRIPTS_DIR}/rna_seq_infuse.sh"
```

#### Singularity

```bash
# the version of cgpRna, set it to a version which you have built a sif file from.
CGPRNA_VER=x.x.x
# Sample name, output bam files will be named after this string and also have it in their headers.
SAMPLE_NAME="test_1"
RAWDATA_DIR=/path/to/raw_data/sample_test_1
# File name of raw sequence file within the container. If using a pair of FastQ files, use double quote around the names, eg: RAW_READS_FILE_NAME="test_1_1.fastq.gz test_1_2.fastq.gz"
RAW_READS_FILE_NAME="test_1_unmmaped_raw.bam"
# path to the output folder
OUT_DIR=/path/to/out
# path to the ref root folder
REF_ROOT=/path/to/ref_root
# path to the scripts folder
SCRIPTS_DIR=/path/to/scripts
# no need to change the mounting points below
MOUNTED_RAWDATA_DIR=/home/casm/raw_data
MOUNTED_SCRIPTS_DIR=/home/casm/scripts
MOUNTED_OUT_DIR=/home/casm/out
MOUNTED_REF_ROOT_DIR=/home/casm/ref
# the singularity command
SINGULARITYENV_SAMPLE_NAME=${SAMPLE_NAME} \
SINGULARITYENV_MOUNTED_RAWDATA_DIR=${MOUNTED_RAWDATA_DIR} \
SINGULARITYENV_RAW_READS=${RAW_READS_FILE_NAME} \
SINGULARITYENV_MOUNTED_OUT_DIR=${MOUNTED_OUT_DIR} \
SINGULARITYENV_MOUNTED_REF_ROOT_DIR=${MOUNTED_REF_ROOT_DIR} \
singularity exec \
--no-home --cleanenv \
--bind ${RAWDATA_DIR}:${MOUNTED_RAWDATA_DIR}:ro \
--bind ${SCRIPTS_DIR}:${MOUNTED_SCRIPTS_DIR}:ro \
--bind ${REF_ROOT}:${MOUNTED_REF_ROOT_DIR}:ro \
--bind ${OUT_DIR}:${MOUNTED_OUT_DIR} \
cgprna_${CGPRNA_VER}.sif \
bash -c "${MOUNTED_SCRIPTS_DIR}/rna_seq_map_qc.sh && ${MOUNTED_SCRIPTS_DIR}/rna_seq_track_count.sh && ${MOUNTED_SCRIPTS_DIR}/rna_seq_infuse.sh"
```
