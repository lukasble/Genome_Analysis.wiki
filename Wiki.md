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
- **MetaBAT2** – genome binning (upcoming)