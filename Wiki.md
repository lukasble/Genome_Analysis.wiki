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
- **Prokka** - Annotation
- **GTDB-Tk** - Phylogenetic Tree
- **HTSeq** - 


**The first step** Is to obtain the data on a large server with a lot of memory. Next, soft link the collected DNA and RNA sequences from the shared common space to your personal space. It can look like this (Uppmax): "ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thrash_2017/DNA_trimmed raw_data/" and it facilitates working with large files without taking up your personal space on the server. The same should be done with the map RNA_untrimmed data. When using a server make sure that memory for file size is not a problem and the software under "Tools used" are avaliable.

# Software Setup

**FastQC**:

The first software used is called FastQC and is used to evaluate the quality of the reads. The reads were created with Illumina and are short paired ends reads. FastQC provides a detailed report on quality aspects of the reads as it reads raw FASTQ files. There is quality score (ASCII) in the FastQ files, as each base in the sequence is represent by a sign such as "*","+" or "!" etc, in a separate part of the file. The symbols represents a numeric value, for example "!" has an ASCII value of 33 which translate in Phred score to 0. A Phred score of 0 is a very low confidence and is uncertain to be sequenced correctly. FastQC do this and more evaluations as for example checking for adapter contamination (common in short reads). This is important for the next step as the RNA reads have not been trimmed and before that the reads have to through the evaluation to remove uncertain regions. The DNA reads were already trimmed which should lead to good quality results with FastQC but are checked anyway as a quality control. 

**Trimmomatic**:

The next step is to clean up the uncertain regions from the FastQ file. The low-quality regions are identified by the based on the Phred quality score and analyse the quality by using a window of (your choice) 4 bases. The software calculates the average Phred score in that window and the average score is calculated over the sequence as the window "slides" over it. If the average quality score is below a threshold is trims the read from that point. It is possible to specify how much should be removed (100 bases for example). The software also removes adapters that are still present in the reads and can discard reads that have been trimmed that do not reach a certain length, like for example 50 bases.  

**FastQC** (again):

It is recommended to run FastQC again to check if the results from Trimmomatic are valid.

**Megahit** assembly:

The assembly with Megahit do the assembling based on overlapping sequences between reads called k-mers. The k-mers form a the Bruijn graph where the k-mers works like nodes and the edges are the overlaps between the k-mers. The k stands for the length of the k-mer sequence. There are multiple ways to remove errors like: Tip Removal - Dead end branches are removed, Bubble Removal - Merging of parallel paths, Chimeric - Path Removal - Paths which are incorrectly connected are removed. Megahit uses multiple sizes of k-mers by starting with a small size and increasing to a larger size. The small k-mers are meant to capture highly repetitive regions and the larger size will reduce false connections. By combining different k-mers sizes, the algorithm balances sensitivity and accuracy in the assembly. 

**BWA DNA-mapping**:

The next step was to map the DNA reads from the data to the assembled contigs, allowing for calculation of coverage for each contig. This facilitates the binning in the next step as the software Metabat can use the coverage to differentiate between species in the metagenome. The coverage can give indications of what contigs belong to the same genome, as contigs from the same genome will have similar coverage patterns. Burrows-Wheeler Aligner (BWA) creates an index to the reference genome that is used to map the reads to the contigs (the reads are split into smaller fragments called "seeds"). Reads are aligned based on the best match. The raw data collected contained two samples allowing calculations of coverage for both samples.

Coverage calculation:

A genome contains 5000 bp and from a sample, 50 000 reads are produced:
each read is 500 bp, then the total bases sequenced are: 50 000 x 500 = 25 000 000.
The average coverage is: 25 000 000 (total bases sequenced) / 5000 (genome) = 5000X (reads).

The two BAM files were merged into a single one, combining the coverage from both samples that can be used by Metabat for improved binning. The file .bam.bai is an idexed file used for fast access to the BAM file making running software analyses faster. 

settings:
BWA-MEM is used in alignment, optimized for short reads (like illuimina)
samtools sort map reads by their genomic position and saves them as a BAM file

**generate depth file**:

The BAM file generated from the mapped reads is used to generate the depth file that will be used by Metabat for binning. Metabat will use the information from this file to group contigs with similar coverage to the bins. 

**Metabat binning**:

Metabat will start by analyzing the coverage from the depth file that was generated and identify contigs from the assembly with similar coverage. For example if contig 1 has a coverage of 20X and contig 2 has 19X, then those contigs may belong to the same genome. Metabat will also analyse sequence composition by GC content (percentage of G and C bases) and tetranucleotide frequencies (species will have different patterns due to unique genomes), which will be used as feature in the clustering. The similarity score between contigs can be calculated by Pearson correlation/Coverage similarity and contigs with similar tetranucleotides frequencies are given a higher score. Example: Pearson correlation + Tetranucleotider similarity = similarity score. Each contig starts in a separate bin and then merges bins based on similarity (score). Contigs that do not fit well into their bin can be moved. Metabad creates a seperate output for each bin and each bin is a collection of contigs that are likely from the same species. Metabat does not rely on databases and is effective for metagenomes and novel sequences. 

settings: Metabat has 2 binning algorithms? find out: 1:simpler, 2: improved.
  

**CheckM** quality of binning:

CheckM is a tool used for assessing the quality of assembled genomes. It will be primarily used to evaluate the completeness and contamination of the genome bins. The completeness tells us what percentage of a genome that is represented in a bin and contamination inform us how much of the bin that is contaminated with sequences from other genomes. Checkm uses marker genes that are specific for the predicted lineage of each bin. Marker genes are highly conserved genes and are expected to exist in all members of a species. 


Completeness = (Detected Marker Genes/ Expected Marker Genes) * 100


Contamination = (Extra Marker Genes/ Expected Marker Genes) * 100


If a should have 100 marker genes but has 120 (with duplicates), then the contamination will be 20%. These quality measures ensures that only bins of relative good quality are used, for a more accurate analysis. Bins with metrics of high completeness and low contamination are optimal to avoid incorrect biological interpretations. 

**Prokka** annotation:

Prokka (Prokaryotic Genome Annotation Pipeline) is a software designed to quickly annotate prokaryotic genomes (also archaeal and viral genomes). It uses the fasta file from the genome assembly and annotates gene predictions, functional annotation and genome features. In this project it uses the files generated with the bins and for further analysis only the bins which meet the following criteria will be used:


Completeness ≥ 80% and Contamination ≤ 10%


The following bins were used for the rest of the analysis:


"bin.62.fa"
"bin.36.fa"
"bin.11.fa"
"bin.20.fa"
"bin.9.fa"
"bin.5.fa"
"bin.49.fa"
"bin.22.fa"
"bin.31.fa"
"bin.2.fa"
"bin.54.fa"
"bin.13.fa"
"bin.12.fa"
"bin.10.fa"

Each of these bins are a separate genome sequence and works as the input in the program (14 in total). Prokka extracts the sequence from the input file and uses "Prodigal", which is a fast gene prediction tool to find Open Reading Frames (ORFs) and predict the protein-coding genes. Aragorn is used to detect tRNAs and RNAmmer or Barrap is used for rRNAs (16s, 23s, 5s rRNAS). Infernal is used for detection of non-coding RNAs. Prokka uses multiple databases to match the predicted protein sequence against, such as UniProt, HAMAP, TIGRFAM, Pfam, RefSeq. The most reliable annotations from the databases are saved in several output files (.gff, .faa etc) for all the predicted proteins.  


**GTDB-Tk** phylogeny: 

GTDB-Tk stands for Genome Taxonomy Database Toolkit and is used for classifying genomes and phylogeny using the Genome Taxonomy Database (GTDB). The tool places the genome bins in a standardized phylogenetic framework. It determines the taxonomic classification of the bins based on its database and constructs a phylogenetic tree by using standardized marker genes. The marker genes works as previously described in CheckM and only the high confidence markers are used for classification. The marker genes that are extracted are used to align to a pre-computed GTDB reference and conserved regions are aligned with hidden Markov models. Regions that are poorly aligned are removed. The genomes get inserted into a tree with tools such as FastTree or pplacer, by aligning the marker genes into a pre-computed GTDB reference tree. GTDB-Tk assings taxonomic classification based on each genomes' position in the tree. The standardized GTDB taxonomy follow: Domain > Phylum > Class > Order > Family > Genus > Species. The output files are .tree files that show a complete phylogenetic tree (placement of the genome bins), a .calssification
file which shows the taxonomic classification for each genome bin and a .summary files that shows some metrics like completeness, contamination etc. 

**BWA RNA Mapping**

In this step, BWA is used to map RNA-Seq reads against the the assembled metagenomic bins. This is done to help understand which of the genomes that are actively transcribed,  indicating activity and metabolic functionality through expression. BWA Prepares the reference genomes by indexing them, which allows BWA to align efficiently. BWA searches for the longest precise matches between the RNA and the reference genome (bins). These matches then form "seeds", which are used for alignment. In regions where the seed matches are ambiguous, the local alignment can be optimized with Smith-Waterman algorithm. The mapped reads are in output format of BAM files and also as an indexing file for fast access. 

**HTSeq**

HTSeq-Count is used for counting reads mapped to genomic features and is a tool typically for RNA-Seq analysis. It takes the BAM files generated from the mapped RNA alignment and the GFF file from Prokka, and the script specifically uses Coding DNA Sequences (CDS) to count reads mapped to them. For each mapped read in the BAM file, HTSeq checks if the read overlaps with a CDS in the GFF file. The reads is assigned to the CDS if it overlaps with it and the read is only counted once. There are multiple modes for counting such as "union", when a read is counted if it overlap any part of a CDS and other modes such as if the read is counted only if it completely overlaps a CDS. The output is a simple text file where each line contain the CDS ID and the number of reads mapped to that gene. It directly quantifies the number of RNA reads that are expressed by the gene from the genome. 

Extra analyses:

**Eggnog Mapper** for Metabolic Pathways:

The software tool EggNOG (Evolutionary, Genealogy of Genes: Non-supervised Orthologous Groups) is used for functional annotation of genes and the tool can be used for metabolic pathways (linking genes to known pathways), functional annotation and orthology detection. It takes FAA files from Prokka as input, as it contains the sequences representing the CDS of the genome. Eggnog mapper matches each protein against the Eggnog database. It finds the closest orthologous groups from the database as they represent group of proteins with similar functions. For each protein, KEGG pathways can be identified using KEGG orthology links for the metabolic pathway analysis. For each annotated protein, it assigned a KEGG Pathway ID (linking the protein to metabolic pathways) and EC numbers (describing its enzymatic function). This information is very useful in constructing a metabolic network to the organisms present in the samples. The output file is in .annotations format and contains: Protein ID, EggNOG Orthologous Group, Functional Categories, KEGG Pathway IDs, EC Numbers and Description.

**BWA DNA Mapping** for Abundance Analysis:

The abundance analysis is performed to quantify the relative abundance of microbial genomes. The same 14 selected previous bins are used here to do the read mapping. The proportion of reads that map to each bin shows the abundance of that genome within the sample. The analysis starts by aligning the DNA reads to the genome bins using BWA and this is done separately with each sample to each bin. How many reads that align to each bin is calculated and for each bin in each sample, the following values are calculated: Total Reads (In the sample), Mapped reads (amount of reads that are aligned to the sequence in a bin) and mapped percentage (Mapped Reads/ Total Reads). The proportion of mapped reads in each bin gives an indication of the relative abundance in each sample. Higher percent of mapped reads to a bin suggest that the genome is more abundant in that sample. Factors that can affect the quality of the mapping: Bin completeness, bin contamination, genome complexity, sequencing error and unrepresented genomes.    

The bins has to be aligned to each sample (since the have been mixed)

samtools flagstat tells you how many reads aligned to which bin

Find out which of the raw data was taken from which location, online

