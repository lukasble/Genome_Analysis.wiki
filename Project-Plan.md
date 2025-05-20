The following page is dedicated for the project plan from 3/4 to 25/5 - 2025. It will mark deadlines and briefly describe work through out the project. The project details and plan will be uploaded to Github for documentation.


|Table of contents:|
|------------------|
|1. Goal of the Project|
|2. Article Summary|
|3. Overview of Work Sessions|
|4. Work Session Details and Software|
|5. Data Overview|
|6. Reproducibility|



# 1. Goal of the Project

The aim of this project is to try to recreate the key results from the article "Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”", written by J. Cameron Thrash et al. The purpose of their study was to construct genomes of organisms in areas where there are low levels of oxygen. The data collected from their samples will be used as part of a pipeline to reproduce the results of the study. Because of the large size of data only a part of it will be used in this project. This is because Uppmax is used to store the data and has limited storage, but also because the time spent with computations would take too long. Therefore, mostly only the bash scripts of how the data has been processed will be uploaded to the repository. The final goal is to deepen the understanding of metabolic and ecological roles of organisms in oxic and hypoxic sea environments, by reproducing the results of the article below. The project will include taxonomy, functional annotation, expression of genes and an abundance analysis and a metabolic pathway analysis to compare the difference of the samples in different oxygen environments (Site:D1 - Sample:SRR4342129 - Oxygen level:Normoxic 4.12 mg/L, Site:D3 - Sample:SRR4342133 - Oxygen level: Near hypoxic 0.4 mg/L)


# 2. Article Summary

The article "Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”", written by J. Cameron Thrash et al, is about investigating the roles of uncultivated bacterioplanktion lineages in the northern Gulf of Mexico. The bacterioplankton of interest are collected in hypoxic "dead zones", where there is low levels of oxygen. In the study, they used meta-genomic and meta-transcriptomic analyses to reconstruct the genomes and identify the metabolic functions of the microbial groups. These microbes can usually be difficult to study in lab cultures. The main concepts used in this study are: meta-genomic assembly, binning of assembly, phylogenetic placement and RNA analysis from the expressed genomes that were assembled. High-quality genome bins were recovered from several uncultivated microbial lineages, such as Marine Group II Euryarchaeota, SAR404, SAR202, and candidate phyla such as Parcubacteria and Peregrinibacteria. The gene expression analysis identified pathways for aerobic and anaerobic respiration, carbon degradation, nitrogen and sulfur cycling. See the results from the article for more details about the phylogeny and metabolic pathways of the bacterioplankton in the study.


# 3. Overview of Work Sessions

(Details of the sessions can be found further down)
| Day(s) | Time | Work session started                          |
|--------|------|-----------------------------------------------|
| 03/4   | 4 h  | Project Plan                                  |
| 10/4   | 4 h  | Quality Assessment and Assembly               |
| 25/4   | 4 h  | Binning                                       |
| 28/4   | 4 h  | Bin quality assessment + annotation           |
| 02/5   | 4 h  | Phylogeny                                     |
| 09/5   | 4 h  | Abundance and metabolic pathway analysis      |
| 20/5   | 4 h  | RNA Mapping                                   |
| 23/5   | 4 h  | Wiki                                          |
| 28/5   | 8 h  | Project Presentation                          |

Notes: Once a work session is started, it is optimal that it is completed before next work session starts. The plan and deadlines may change during the project.


# 4. Work Session Details and Software

Notes: Some software usage will be determined during the project since it may facilitate the project when the TAs have experience with software during the work sessions. Since this is a metagenomic assembly study, software which are customized for this may be preferable. Most of the analyses will be run on the cluster within Uppmax.


**03/4 Project Plan:**

The plan will be finished and uploaded to Github by the date. It will define aims, tools and steps in the project.


**10/4 Quality assessment and Assembly:**

Before assembly, it will be useful to use software FastQC to assess the quality of the reads in the data. Bases may have to be removed which are not good enough. Trimmomatic can be used remove adapters or low quality base-calls from the read, however the data for DNA should already be trimmed.

FastQC will be used to check the quality on the DNA reads. It will also be used on the RNA reads since those are untrimmed. Once the reads have been trimmed with Trimmomatic, FastQC will be used again to assess the quality of the final RNA reads. 

Short read sequences are assembled into longer sequences as part of the reconstruction of the microbial genomes. Tools that will be used for this is Megahit (this is preferable since it is designed for complex meta-genomics reads).

To test assembly quality, software like QUAST can be used with or without reference and can accept multiple assemblies.


**25/4 Binning:**

Assembled sequences are grouped into genomes based on similarities. A tool for binning is Metabat (Meta-genomics).


**28/4 Bin quality assessment + annotation:** 

Evaluation of completeness and contamination of bins can be done with CheckM and can take some time to run (2h).

Annotating genes and prediction of functions can be done with Prokka which combines different tools for prokayotic annotation, but Prokka is also useful for archaeal and viral genomes. 

**02/5 Phylogeny:**

Construction of phylogenetic trees will determine evolutionary relationships between the constructed genomes. For construction of trees, tools such as GTDB-Tk can be used (works well with metagenome-assembled genomes).

IGV or ACT can be used for visualisation of the results and will probably be tested for this purpose, but otherwise R is an option. 

**09/5 Abundance and Metabolic pathway analysis:**

Eggnog mapper will be used for metabolic pathway analysis and BWA DNA alignment will be used to calculate the abundance of the organism to each sample. 

**20/5 RNA Mapping:**

It is preferable that annotating and phylogeny is finished before RNA Mapping since it will give insight in what genes/functions are involved in specific pathways. Phylogeny will give further insight in who (what organism) is doing what.

Mapping of RNA reads to genome bins for analysis of gene expression, which will facilitate identification of active metabolic pathways, can be done with BWA (DNA and bacterial RNA) and it maps reads against assembled genomes (STAR is an option for Eukaryotic RNA). 

For post mapping, SAMtools provide utilities such as sorting, merging etc.

HTSeq or featureCounts can be used to count reads that map on genomic features, after mapping RNA reads.

**23/5 Wiki:**

Documentation of methods and results in the Github wiki. A log can be used for daily/weekly updates in a README file. Scripts, interpretations and methods should be uploaded to the GitHub Wiki.

**28/5 Project Presentation:**

Final presentation of the project and the results.


5. Data overview

Data type of the raw input data: Paired-end Illumina short reads of DNA and RNA (FastQ).
 
Storage location of the input data in Uppmax: 

/proj/uppmax2025-3-3/Genome_Analysis/3_Thrash_2017/DNA_trimmed

/proj/uppmax2025-3-3/Genome_Analysis/3_Thrash_2017/RNA_untrimmed

Note: These will be linked to the local repository "Genome_Analyses". Symbolic links (ln -s) will be used to reference the raw data files from the shared directory and copying large files into the home directory in Uppmax will be avoided. Smaller files like metadata and some result files may be uploaded later.  

Map of local repository folder structure:
(The folder "code" will be the folder mainly pushed on Github)

```
📁 Genome_Analyses/
├── 📁analyses
│   ├── 📁01_preprocessing
│   │   ├── FastQC reports before and after trimming of DNA and RNA reads.
│   ├── 📁02_genome_assembly
│   │   ├── Megahit assembly
│   │   └── Quast evaluation of assembly
│   ├── 📁03_structural_annotation
│   │   ├── DNA mapping and depth file
│   │   ├── Metabat bins
│   │   ├── Checkm evaluation of the bins
│   │   ├── Prokka annotation of selected bins
│   │   └── GTDB-Tk phylogeny of selected bins
│   ├── 📁04_functional_annotation
│   │   ├── RNA mapping of selected bins
│   │   └── HTSeq
│   ├── 📁05_abundance_analysis
│   │   └── DNA alignment 
│   ├── 📁06_metabolic_pathways
│   │   └── Eggnog mapping
├── 📁code
│   ├── (script.sh)
├── 📁data
    ├── 📁metadata
    ├── 📁raw_data
    └── 📁trimmed_data
```

# 6. Reproducibility

- The scripts used in the analysis are stored in a "code" folder that will be uploaded on GitHub.
- All analyses were performed on the Uppmax servers
- The raw data is not uploaded on GitHub due to its size but is accessible on Uppmax. 
