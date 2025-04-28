Welcome to the Genome_Analysis wiki! This project aims to reproduce and explore the results of the article: 

**“Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico ‘Dead Zone’”**  
by J. Cameron Thrash et al. 2017


## Project Timeline
**Start:** April 3  
**End:** May 28  
**Presentation:** May 28

## Project folder structure

| Folder | Description |
|--------|-------------|
| `code/` | Contains all bash scripts used during the project |
| `analyses/` | Output files from preprocessing, assembly, annotation, etc. |
| `data/` | Linked input data |
| `README_log.md` | Progress updates and notes |

Note: Only the code folder is currently uploaded to Github

## Tools Used


- **FastQC** – Quality control
- **Trimmomatic** – Adapter and quality trimming
- **MEGAHIT** – Metagenome assembly
- **QUAST** – Assembly quality control
- **BWA + SAMtools** – Mapping the reads to contigs
- **MetaBAT** – genome binning (upcoming)
- **Prokka**

The first step in this project is soft link the collected DNA and RNA sequences from the shared common space on Uppmax to your personal space. It can look like this: "ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thrash_2017/DNA_trimmed raw_data/" and facilitates working with large files without taking up your personal space. The same should be done with the folder for RNA_untrimmed data. 

The next step is to evaluate the quality of the reads and this can be done with quast. The reads were created with Illumina and are short paired ends reads. Quast works like ... (explanation) ...  The DNA reads were already trimmed which should lead to good quality results with quast but are checked anyway as a quality control. The RNA reads

Trimmomatic

Quast again

Megahit assembly

bwa_map_dna_reads

generate_depth file

metabat binning

checkm quality of binning

prokka annotation

finally, GTDB-Tk for phylogeny 



