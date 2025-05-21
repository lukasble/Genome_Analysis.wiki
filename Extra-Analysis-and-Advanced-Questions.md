# Extra Analysis and Advanced Questions Part 1
## Reads quality control
1. What is the structure of a FASTQ file? How is the quality of the data stored in
the FASTQ files and how are paired reads identified?

The first line in a FASTQ file is the sequence ID and starts with a @ and it means that it is the start of a new entry. It is an unique identifier for a sequence read. The second line is the is the nucleotide sequence itself. The third line is just a "+" sign that works as a separator between the sequence line and the fourth line which is the ASCII-encoded quality score. For more information about the quality score see the description for the "FastQC" software in the wiki.    


2. What is read preprocessing?

Read preprocessing includes trimming adapters, bases of low-quality score in the FASTQ file and filtering out short reads. It is meant to improve the quality and accuracy of the data. For more information, see the description for "Trimmomatic" in the wiki.

3. What parameters are of interest when looking into read quality?

These are some examples on important quality parameters:

- Per base sequence quality
- Adapters content
- Per sequence GC content
- Sequence length distribution

Per base sequence quality:

The Phred score is the translation of the ASCII quality score from the FASTQ file (since ASCII is a single character, it is easier to match each base with a single sign). There is more information about it in the description for "Trimmomatic". The Phred score is used to calculate per base sequence quality by averaging the scores at each base position across multiple reads. This can help identify regions of uncertain sequences and the start and the end of sequencing reads are the parts most prone to errors. A high average quality at each position indicates that the data is likely accurate and trustworthy, while low-quality regions may suggest sequencing errors, contamination, or technical issues.

## Genome and Metagenome Assembly
4. What does it mean to assemble genomic reads and what should the output
be?

To assemble genomic reads means to combine overlapping reads into longer contiguous sequences. These are also called contigs and contigs are combined into scaffolds which are larger structures of multiple contigs, but may contain gaps in them. Scaffolds are built using paired-end or mate-pair reads, which gives information about the relative position and orientation of contigs based on known distances between read pairs. The output of the assembly should be a set of scaffolds that represent the genome with a minimum amount of gaps and errors. The goal is to reconstruct full chromosomes in high-quality assemblies.

5. What information can you get from the plots and reports given by the
assembler (if you get any)?

- N50 - It is a metric about the length a contig or scaffold, which that 50 % of the total assembly is made of contigs of this length or longer. It is an important measure to see the contiguity of the assembly. The metric is considered better, the longer the contigs (and fewer). 

- Total length - It gives the sum of the length from all contigs in the assembly. It can give insight in how accurate the assembly is by comparing it to the expected size of a genome. If it is too long, there may be a lot of data missing and if it is too long, there might be contaminations

- GC Content - It is the percentage of bases in the assembly that Guanine or Cytosine. Organism have separate percentage of CG content in its genome and odd differences can mean assembly errors.

- Number of Contigs - This is similar to N50, but fewer contigs mean and continuous assembly and a high number means more fragmentation and likely lower quality. 

6. What intermediate steps generate informative output about the assembly?

- Assembly graphs - K-mers are mentioned in the section of "Megahit Assembly" and it stated "The assembly with Megahit do the assembling based on overlapping sequences between reads called k-mers. The k-mers form a de Bruijn graph where the k-mers works like nodes and the overlaps from the edges. The k stands for the length of the k-mer sequence." The assembly graph shows a graph based view in how the reads and contigs are interconnected. The graph is useful as it helps identify complex region, like repeats or unsolved overlaps. 

- K-mer frequency histograms - A frequency histogram shows how many times a k-mer occurs in the x.axis, while showing how many unique k-mers have a similar frequency in the y-axis. The plot can be used to estimate genome characteristics before assembly, such as genome size and error rate. There are additional metrics such as 

- Contigs statistics - The contig statistics show summaries of similar metrics discussed in the previous question (GC content, number of contigs, total length).

7. How many contigs do you expect? How many do you obtain?

This metagenomic assembly and an environmental sample like from the Gulf of Mexico is expected to have a high microbial diversity. There are also many uncultivated species and it should b expected to generate tens of thousands to hundreds of thousands contigs. The QUAST report showed that the assembly got 92,213 contigs, which is expected as i ran a co-assembly from both the samples used in the analyses. 

8. What are “contigs”, “unitigs” and “scaffolds”?

Contigs and Scaffolds were discussed in question 4 and a de Bruijn graph was discussed in question 6. A unitig is a part of the graph where there is only one path forward or backwards and you can follow the graph without hitting a "fork", where the paths splits.  A unitig is a sequence where the assembler is confident in how the sequence fit together. 

9. Do you expect the same result between different assemblers, for the same
data? 

No, I do not expect the same result between different assemblers, even with the same input data. Each assembler uses its own error correction method, graph construction, and ways of solving repeats and bubbles in a de Bruijn graph. This will lead to difference in the metrics during the assembly, which ultimately gives a different output result. Additionally, since this is a metagenomic assembly and it is without a reference genome, the variability between assemblers would probably be even more significant.   

10. What does it mean that coverage of a genome is 98% at depth of 40X?

Coverage is discussed under the section "BWA DNA-mapping". If the coverage of a genome is 98% at a depth of 40X would mean 98% of the genome's bases are covered by sequencing reads and for those bases, each one is covered on average by 40 sequencing reads. This level of coverage suggests high confidence in the sequencing data. 

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of
an assembly? If so, what would they mean?

Yes, other letters besides A, T, G, C are expected to appear in a DNA sequence of the assembly. The additional letter represents ambiguity in places where the assembled could not confidently determine a base. Letters like R means A or G, Y means C or T and B means not A etc. There is a whole system where the letters have a specific meaning and it is called the IUPAC nucleotide code. 

## Assembly evaluation
12. What are the measures that we can use to summarize the quality of an
assembly? Name and explain at least three.

- The same as in question 5 and 6 ??? Ask about this

## Binning
15. Metabat uses information about the contig coverage and tetranucleotide

- 

frequency to classify contigs into bins. What are they?
16. Check how many contigs you have in your metagenome assembly. And look
at how many contigs are in your bins.
a. Do the numbers add up?
b. Is this expected? What does it mean?
## Binning evaluation
17. How does CheckM estimate the completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
## Annotation
18. What is the difference between structural and functional annotation?
19. What types of features are detected by the software? Would you trust the
prediction of some features over others and why?
20. Why is it more difficult to do the functional annotation in eukaryotic genomes?
## Phylogenetic placement
24. How precise are the taxonomic IDs you got?
a. How could you improve them?
b. What are the implications of erroneous IDs to the analyses?
## Mapping
25. What are SAM files and what information can we find in them? How are BAM
files different from SAM files and why do we always want to have BAM
instead of SAM files?
26. What percentage of your reads map back to your contigs? Why do you think
that is?
27. What do you interpret from your read coverage differences across the
genome?
## Read counting
29. In the metagenomics project, the data doesn’t offer enough statistical power
for a differential expression analysis. Why not? What can you still tell from the
data only from the read counts?
30. What is the distribution of the counts per gene (plot a histogram of read
counts per gene)? Are most genes expressed? How many counts would
indicate that a gene is expressed?
## Expression analyses
31. If your expression results differ from those in the published article, why could
it be?
32. How do the different samples and replicates cluster together?
33. How did you sort your differential expression results? Why?
34. Do you need a normalization step? What would you normalize against? Does
DESeq do it?


# Part 2
## Reads quality control
1. How is the quality of your data?
2. How important is read preprocessing for downstream analyses and why?
3. What can generate the “fails” in FastQC that you observe in your data? Can
these cause any problems during subsequent analyses?
## Reads preprocessing
4. How many reads have been discarded after trimming?
5. How can this affect your future analyses and results?
6. How is the quality of your data after trimming?
7. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?
## Genome and Metagenome Assembly
8. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?
9. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?
## Annotation
10. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?
11. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?
## Binning evaluation
12. What is the difference between the estimates of “contamination” and
“heterogeneity”?
13. Is it useful to have a rough ID of your assembled genome? Why?
## Homology search
14. What is the e-value and the bitscore? How do they relate to your database’s
size? Do we expect low or high values of e-values and bitscores for the best
blast matches?
## Mapping
15. What can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
16. Why can there be reads that don’t align to genes? How does that relate to the
type of sequencing data you are mapping?
## Expression analyses
17. What effect and implications does the p-value selection have on the
expression results?
18. What is the q-value and how does it differ from the p-value? Which one
should you use to determine if the result is statistically significant?
19. What would you do to increase the statistical power of your expression
analysis?