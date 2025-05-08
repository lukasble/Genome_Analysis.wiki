Welcome to the Genome_Analysis wiki! This project aims to reproduce and explore the results of the following article: 

**“Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico ‘Dead Zone’”**  
by J. Cameron Thrash et al. 2017

The completed basic analysis will contain final results of the data obtained from the samples, such as Taxonomic ID - Phylogenetic placement of bins, functional annotation and analysis of expression levels.

The extra analysis will explore the abundance of different organisms taken from different samples (with different oxygen levels such as hypoxic and anoxic). Another extra analysis will look at metabolic pathways that will be reconstructed for chosen bins.

## Project Timeline
**Start:** April 3  
**End:** May 28  
**Presentation:** May 28

## Project folder structure

| Folder | Description |
|--------|-------------|
| `code/` | Contains all bash scripts used during the project (Uploaded to Github) |
| `analyses/` | Output files from preprocessing, assembly, annotation, etc. |
| `data/` | Linked input data |
| `README_log.md` | Progress updates and notes |

Note: Only the code folder is currently uploaded to Github. See the projectplan for a more in depth folder structure.

## Tools Used


- **FastQC** – Quality control
- **Trimmomatic** – Adapter and quality trimming
- **MEGAHIT** – Metagenome assembly
- **QUAST** – Assembly quality control
- **BWA + SAMtools** – Mapping the reads to contigs
- **MetaBAT** – genome binning (upcoming)
- **Prokka**

**The first step** Is to obtain the data on a large server with a lot of memory. Next, soft link the collected DNA and RNA sequences from the shared common space to your personal space. It can look like this (Uppmax): "ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thrash_2017/DNA_trimmed raw_data/" and it facilitates working with large files without taking up your personal space on the server. The same should be done with the map RNA_untrimmed data. When using a server make sure that memory for file size is not a problem and the software under "Tools used" are avaliable.

# Software Setup

**FastQC**:
The first software used is called FastQC and is used to evaluate the quality of the reads. The reads were created with Illumina and are short paired ends reads. FastQC provides a detailed report on quality aspects of the reads as it reads raw FASTQ files. There is quality score (ASCII) in the FastQ files, as each base in the sequence is represent by a sign such as "*","+" or "!" etc, in a separate part of the file. The symbols represents a numeric value, for example "!" has an ASCII value of 33 which translate in Phred score to 0. A Phred score of 0 is a very low confidence and is uncertain to be sequenced correctly. FastQC do this and more evaluations as for example checking for adapter contamination (common in short reads). This is important for the next step as the RNA reads have not been trimmed and before that the reads have to through the evaluation to remove uncertain regions. The DNA reads were already trimmed which should lead to good quality results with FastQC but are checked anyway as a quality control. 

Trimmomatic:
The next step is to remove

FastQC: again

Megahit assembly

bwa_map_dna_reads

generate_depth file

metabat binning

checkm quality of binning

prokka annotation

finally, GTDB-Tk for phylogeny 



