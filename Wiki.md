# Welcome to the Genome_Analysis wiki!
The following page is dedicated to step by step go through the performed analysis. The project aims to reproduce and explore the results of the following article: 

**“Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico ‘Dead Zone’”**  
by J. Cameron Thrash et al. 2017

See the project plan for more details and the aim of the analysis. 

The first DNA sample (SRR4342129) at site D1 was taken from a location with 4.12 mg/L oxygen levels (normoxic) and the second DNA Sample (SRR4342133) was taken from site D3 with oxygen levels 0.4 mg/L. To explore the expressions from the genes, RNA samples were collected (SRR4342137 - D1 and SRR4342139 - D3). The complete analysis contains the final results of the data obtained from the samples, such as Taxonomic ID - Phylogenetic placement of bins, functional annotation and analysis of expression levels. The analysis will also explore the abundance of organisms taken from different samples (with different oxygen levels such as hypoxic and normal levels) and will look at metabolic pathways that will be reconstructed for chosen bins.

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
| `README_log.md` | Progress updates|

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
- **HTSeq** - Read counting to genomic feature


**The first step** Is to obtain the data on a large server with a lot of memory. Next, soft link the collected DNA (SRR4342129 and SRR4342133) and RNA (SRR4342137 and SRR4342139) sequences from the shared common space to your personal space. It can look like this (Uppmax): "ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thrash_2017/DNA_trimmed raw_data/" and it facilitates working with large files without taking up your personal space on the server. The same should be done with the map RNA_untrimmed data. When using a server make sure that memory for file size is not a problem and the software under "Tools used" are avaliable.

The analysis can be performed in the following order of softwares.

# Software Setup

**FastQC**:

The first software used is called FastQC and is used to evaluate the quality of the reads. The reads were created with Illumina and are short paired ends reads. FastQC provides a detailed report on quality aspects of the reads as it reads raw FASTQ files. There is quality score (ASCII) in the FastQ files, as each base in the sequence is represent by a sign such as "*","+" or "!" etc, in a separate part of the file. The symbols represents a numeric value, for example "!" has an ASCII value of 33 which translate in Phred score to 0. A Phred score of 0 is a very low confidence and is uncertain to be sequenced correctly. FastQC do this and more evaluations as for example checking for adapter contamination (common in short reads). This is important for the next step as the RNA reads have not been trimmed and before that the reads have to through the evaluation to remove uncertain regions. The DNA reads were already trimmed which should lead to good quality results with FastQC but were checked anyway as a quality control. As expected, the resulting html files shows per base sequence quality in a boxplot, with a larger part from the untrimmed RNA reads being in the red area. The DNA reads are already trimmed and the FastQC report showed good quality of those reads. 

FastQC Settings:

Input Files: 

- All .fastq.gz files (compressed FastQ files) were analyzed.

Output Reports Generated:

- HTML Report: Interactive quality report.
- ZIP Archive: Raw data files for the report.

Biological Relevance - FastQC and Trimmomatic:

High-quality reads ensures that the data in the downstream analyses is accurate, since high-quality reads allow for better detection of reads, which will be of importance when interpreting metabolic capabilities of the organisms. Trimming the reads reduces sequencing artifacts that can lead to unreliable conclusions. 

**Trimmomatic**:

The next step is to clean up the uncertain regions from the RNA reads. The low-quality regions are identified by the score based on the Phred quality (which is translated from the ASCII quality score in the FASTQ file) and it is analysed by using a window of (your choice) 4 bases. The software calculates the average Phred score in that window and the average score is calculated over the sequence as the window "slides" over it. If the average quality score is below a threshold, it trims the read from that point. It is possible to specify how much should be removed (100 bases for example). The software also removes adapters that are still present in the reads and can discard reads that have been trimmed and do not reach a certain length, like for example 50 bases (depends on the threshold).  

Trimmomatic Settings:

Mode: Paired-end (PE) mode for paired-end RNA reads.
Adapter Removal: ILLUMINACLIP (TruSeq3-PE.fa), with settings:

- Seed Mismatches: 2 (maximum mismatches allowed in the seed).
- Palindrome Clip Threshold: 30 (threshold for adapter identification in palindrome mode).
- Simple Clip Threshold: 10 (threshold for identifying adapter in non-palindrome mode).

Quality Trimming:

- LEADING:3: Removes low-quality bases from the start of the read with a quality score below 3.
- TRAILING:3: Removes low-quality bases from the end of the read with a quality score below 3.
- SLIDINGWINDOW:4:20: A 4-base wide sliding window, trimming when the average quality within the window falls below 20.
- Minimum Length: Reads shorter than 50 bases after trimming are discarded.

Paired Output: Generates separate files for paired and unpaired reads.

Trimmomatic Biological Relevance:

**FastQC** (again):

It is recommended to run FastQC again to check if the results from Trimmomatic are valid. The report showed that the the trimmed RNA reads were in the green part of the graph in the FASTQC html report. 

**Megahit** assembly:

The assembly with Megahit is based on overlapping sequences between reads called k-mers. The k-mers form a the Bruijn graph where the k-mers works like nodes and the edges are the overlaps between the k-mers. The k stands for the length of the k-mer sequence. There are multiple ways to remove errors like: Tip Removal - Dead end branches are removed, Bubble Removal - Merging of parallel paths, Chimeric - Path Removal - Paths which are incorrectly connected are removed. Megahit uses multiple sizes of k-mers by starting with a small size and increasing to a larger size. The small k-mers are meant to capture highly repetitive regions and the larger size will reduce false connections. By combining different k-mers sizes, the algorithm balances sensitivity and accuracy in the assembly. When the assembly was completed, the next is to evaluate it with Quast.

Megahit Settings:

- K-mer Sizes: 41, 61, 81, 101 (multiple k-mer sizes used for optimized assembly, starting from small k-mers for sensitivity and ending with larger k-mers for specificity).
- K-min-1pass: Enables a single pass for each k-mer size for faster processing.
- Minimum Contig Length: 1000 bp (contigs shorter than 1000 bp are discarded).

Input: Paired-end reads from the two samples (SRR4342129 and SRR4342133).
Output: final.contigs.fa is the main file containing all the assembled contigs in FASTA format. 

Biological Relevance - Megahit Assembly:

The short reads are reconstructed to long genomic sequences through the assembly, which is a representation of the genomes from the organisms in the samples. The reconstruction of the genomes provides insight of the metabolic functions for the organisms in its entirety.

**Quast**

QUAST (QUality ASsessment Tool) is used after the genome assembly to evaluate the quality of the contigs. It provides metrics, such as: N50, total length, number of contigs, largest contig and GC content. These metrics are important to determine how complete and accurate the assembly is. This is critical before moving forward with downstream analyses like binning and annotation.

QUAST calculates the N50, that is the length of the contig at which 50% of the total assembly length is contained in contigs of that length or longer. Higher N50 value generally indicates more contiguous assembly. It also reports the total number of contigs, which is used to assess fragmentation and GC content, that can provide information about the origin of the DNA sequences.

QUAST can operate in both reference-based and reference-free modes. This project deals with metagenomes and could contain organisms without a close reference genome and therefore QUAST was used in reference-free mode, which evaluates assembly statistics based on the contigs alone.

QUAST Settings:

- Mode: Reference-free.

Input: final.contigs.fa — the assembled contigs file from MEGAHIT.
Output: HTML and text summary reports (report.html, report.txt) containing the assembly metrics.

Biological Relevance – QUAST Assembly Quality Control:

Assessing the quality of the assembled metagenomes is highly important before making any biological interpretation. Assemblies of poor quality with many short, fragmented contigs can lead to incorrect binning and annotation. By evaluating the quality with QUAST metrics, it ensures a robust foundation for downstream analyses like correct annotations.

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

BWA Settings:

- Indexing: bwa index creates an index of the contigs for fast mapping.
- Mapping: bwa mem aligns paired-end DNA reads to the assembled contigs.
- Sorting: samtools sort sorts the mapped reads by genomic position, creating BAM files.
- Merging: samtools merge combines the two BAM files into one (optional).
- Indexing BAM: samtools index creates a BAM index (.bai) for fast access.

Output: Sorted BAM files for each sample, a merged BAM file, and their index files.

**generate depth file**:

The BAM file generated from the mapped reads is used to generate the depth file that will be used by Metabat for binning. Metabat will use the information from this file to group contigs with similar coverage to the bins. 

Depth File Generation settings:

- Tool: jgi_summarize_bam_contig_depths (part of MetaBAT).
- Purpose: Calculates coverage depth of each contig in the merged BAM file.

Output: A depth file (depth.txt) listing coverage for each contig.

**Metabat binning**:

Metabat will start by analyzing the coverage from the depth file that was generated and identify contigs from the assembly with similar coverage. For example if contig 1 has a coverage of 20X and contig 2 has 19X, then those contigs may belong to the same genome. Metabat will also analyse sequence composition by GC content (percentage of G and C bases) and tetranucleotide frequencies (species will have different patterns due to unique genomes), which will be used as feature in the clustering. The similarity score between contigs can be calculated by Pearson correlation/Coverage similarity and contigs with similar tetranucleotides frequencies are given a higher score. Example: Pearson correlation + Tetranucleotider similarity = similarity score. Each contig starts in a separate bin and then merges bins based on similarity (score). Contigs that do not fit well into their bin can be moved. Metabad creates a seperate output for each bin and each bin is a collection of contigs that are likely from the same species. Metabat does not rely on databases and is effective for metagenomes and novel sequences. 

MetaBAT2 Settings:

Input:
- Contigs file (final.contigs.fa).
- Depth file (depth.txt).

Parameters:
- Algorithm: Variational Bayesian Model (default)
- minContig 1500: Only includes contigs ≥ 1500 bp in bins.

Output: Multiple bin files (each representing a predicted genome).

Biological Relevance - Metabat Binning and CheckM quality evaluation:

By dividing groups of assembled contigs into different bins, with each represents an organism and distinct microbial lineage. This step identifies the different microbial species from the samples and allows for further more focused analysis of their separate biological functions.  

**CheckM** quality of binning:

CheckM is a tool used for assessing the quality of assembled genomes. It will be primarily used to evaluate the completeness and contamination of the genome bins. The completeness tells us what percentage of a genome that is represented in a bin and contamination inform us how much of the bin that is contaminated with sequences from other genomes. Checkm uses marker genes that are specific for the predicted lineage of each bin. Marker genes are highly conserved genes and are expected to exist in all members of a species. 


Completeness = (Detected Marker Genes/ Expected Marker Genes) * 100


Contamination = (Extra Marker Genes/ Expected Marker Genes) * 100


If a should have 100 marker genes but has 120 (with duplicates), then the contamination will be 20%. These quality measures ensures that only bins of relative good quality are used, for a more accurate analysis. Bins with metrics of high completeness and low contamination are optimal to avoid incorrect biological interpretations. 

CheckM Settings:

- checkm lineage_wf: Uses marker genes for quality assessment
- Reduced Tree: Optimized for faster analysis by using a simplified phylogenetic tree (--reduced_tree).

Input Format: FASTA files (-x fa).

Output: Summary report (checkm_summary.txt) with completeness and contamination for each bin.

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

Prokka Settings:

- Compliant: Ensures GenBank-compliant annotations.

Input: Selected high-quality genome bins (FASTA files).

Output: Annotated files (.gff, .faa, .fna, .gbk, .txt) for each bin.

Biological Relevance - Prokka annotation and GTDB-Tk phylogeny:

The genes have to be annotated to identify and predict their biological function. The phylogenetic analysis classifies the organisms taxonomically and it is very informative of the metabolic pontential of each species and gives evolutionary context.

**GTDB-Tk** phylogeny: 

GTDB-Tk stands for Genome Taxonomy Database Toolkit and is used for classifying genomes and phylogeny using the Genome Taxonomy Database (GTDB). The tool places the genome bins in a standardized phylogenetic framework. It determines the taxonomic classification of the bins based on its database and constructs a phylogenetic tree by using standardized marker genes. The marker genes works as previously described in CheckM and only the high confidence markers are used for classification. The marker genes that are extracted are used to align to a pre-computed GTDB reference and conserved regions are aligned with hidden Markov models. Regions that are poorly aligned are removed. The genomes get inserted into a tree with tools such as FastTree or pplacer, by aligning the marker genes into a pre-computed GTDB reference tree. GTDB-Tk assings taxonomic classification based on each genomes' position in the tree. The standardized GTDB taxonomy follow: Domain > Phylum > Class > Order > Family > Genus > Species. The output files are .tree files that show a complete phylogenetic tree (placement of the genome bins), a .calssification
file which shows the taxonomic classification for each genome bin and a .summary files that shows some metrics like completeness, contamination etc. 

GTDB-Tk Settings:

- classify_wf: Classifies genome bins using the GTDB database.
- extension fa: Processes only .fa (FASTA) files.
- skip_ani_screen: Skips ANI screen for faster results.

Input: Selected high-quality genome bins (FASTA files).

Output: Classification table (.classification.tsv) and phylogenetic tree (.tree).

**BWA RNA Mapping**

In this step, BWA is used to map RNA-Seq reads against the the assembled metagenomic bins. This is done to help understand which of the genomes that are actively transcribed,  indicating activity and metabolic functionality through expression. BWA Prepares the reference genomes by indexing them, which allows BWA to align efficiently. BWA searches for the longest precise matches between the RNA and the reference genome (bins). These matches then form "seeds", which are used for alignment. In regions where the seed matches are ambiguous, the local alignment can be optimized with Smith-Waterman algorithm. The mapped reads are in output format of BAM files and also as an indexing file for fast access. 

BWA RNA Mapping Settings:

- bwa index: Indexes each genome bin for efficient alignment.
- bwa mem: Aligns RNA reads (paired-end) to each bin using BWA-MEM (optimized for short reads).
- samtools view -bS: Converts the alignment output (SAM) to BAM format.
- samtools sort: Sorts the BAM file by genomic coordinates.
- samtools index: Creates a BAM index file for faster access.

Input: Selected high-quality genome bins (FASTA files).

Output: Sorted and indexed BAM files (.bam, .bai) for each genome bin.

Biological Relevance - BWA RNA Mapping and HTSeq read counting:

The RNA mapping identifies which gene that is actively transcribing indicating biological functions and metabolic pathways. It gives insight in which environments what biological functions seem to be of importance for the organism's survival and their ecological function.

**HTSeq**

HTSeq-Count is used for counting reads mapped to genomic features and is a tool typically for RNA-Seq analysis. It takes the BAM files generated from the mapped RNA alignment and the GFF file from Prokka, and the script specifically uses Coding DNA Sequences (CDS) to count reads mapped to them. For each mapped read in the BAM file, HTSeq checks if the read overlaps with a CDS in the GFF file. The reads is assigned to the CDS if it overlaps with it and the read is only counted once. There are multiple modes for counting such as "union", when a read is counted if it overlap any part of a CDS and other modes such as if the read is counted only if it completely overlaps a CDS. The output is a simple text file where each line contain the CDS ID and the number of reads mapped to that gene. It directly quantifies the number of RNA reads that are expressed by the gene from the genome. 

HTSeq-Count Settings:

- htseq-count -f bam: Reads are counted directly from the BAM file (aligned RNA reads).
- r pos: Reads are processed in the order of their genomic position.
- i ID: Counts are assigned based on gene identifiers in the GFF file.
- CDS only: Counting is restricted to coding DNA sequences (CDS) from the GFF file (filtered).

Input: BAM files (aligned RNA reads) and GFF files (genome annotations) for each bin.

Output: A text file (*_counts.txt) for each bin with gene IDs and the corresponding read counts.

# Extra analyses:

**Eggnog Mapper** for Metabolic Pathways:

The software tool EggNOG (Evolutionary, Genealogy of Genes: Non-supervised Orthologous Groups) is used for functional annotation of genes and the tool can be used for metabolic pathways (linking genes to known pathways), functional annotation and orthology detection. It takes FAA files from Prokka as input, as it contains the sequences representing the CDS of the genome. Eggnog mapper matches each protein against the Eggnog database. It finds the closest orthologous groups from the database as they represent group of proteins with similar functions. For each protein, KEGG pathways can be identified using KEGG orthology links for the metabolic pathway analysis. For each annotated protein, it assigned a KEGG Pathway ID (linking the protein to metabolic pathways) and EC numbers (describing its enzymatic function). This information is very useful in constructing a metabolic network to the organisms present in the samples. The output file is in .annotations format and contains: Protein ID, EggNOG Orthologous Group, Functional Categories, KEGG Pathway IDs, EC Numbers and Description.

Eggnog Mapper Settings:

- Annotation Extraction: Extracts KEGG Pathways and EC Numbers from the annotation file for each bin.

Input: Protein sequences (FAA files) from Prokka-annotated bins.

Output: Annotation files (*.annotations) and a summary file listing bin, KEGG Pathways, EC Numbers, and descriptions.

Biological Relevance - Eggnog Mapper metabolic pathways:

This is the final step to identify the metabolic pathways associated to each genome. 

**BWA DNA Mapping** for Abundance Analysis:

The abundance analysis is performed to quantify the relative abundance of microbial genomes. The same 14 selected previous bins are used here to do the read mapping. The proportion of reads that map to each bin shows the abundance of that genome within the sample. The analysis starts by aligning the DNA reads to the genome bins using BWA and this is done separately with each sample to each bin. How many reads that align to each bin is calculated and for each bin in each sample, the following values are calculated: Total Reads (In the sample), Mapped reads (amount of reads that are aligned to the sequence in a bin) and mapped percentage (Mapped Reads/ Total Reads). The proportion of mapped reads in each bin gives an indication of the relative abundance in each sample. Higher percent of mapped reads to a bin suggest that the genome is more abundant in that sample. Factors that can affect the quality of the mapping: Bin completeness, bin contamination, genome complexity, sequencing error and unrepresented genomes.    

BWA Mapping Settings for Abundance:

- BWA Mapping: Reads mapped to each bin using bwa mem -t 4 (4 threads for mapping).
- SAMtools Sorting: Sorted with samtools sort -m 4G -@ 4 (4 GB memory per thread, 4 threads).

Calculation:

- Total Reads: Counted using samtools view -c.
- Mapped Reads: Counted using samtools view -c -F 4 (only mapped reads).
- Mapped Percentage: Calculated as (Mapped Reads / Total Reads) * 100.

Input: Trimmed paired-end DNA reads (two samples) and genome bins (FA files).

Output: Summary file listing Sample, Bin, Total Reads, Mapped Reads, and Mapped Percentage.

Biological Relevance - BWA DNA Mapping Abundance Analysis:

This analysis determines the relative abundance of each species in the samples. This identifies the dominant species from the samples taken in different environments. 


