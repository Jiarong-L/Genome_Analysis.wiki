<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/1.png" width = 100% height = 100% div align=center/>
<br\>
Take an example of my trimmed RNA-seq Illumina:
<br\>
<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/123.png" width = 100% height = 100% div align=left/>

There are 4 lines. Line 1 begins with '@' followed by a sequence identifier and optional descriptions. Line 2 is the raw sequence letters. Line 3 begins with '+', can be empty or followed by the same sequence identifier and description again. Line 4 shows the quality, each symbol represents the quality of corresponding base, in my case the data is in medium quality.   

The data before trimming is from NCBI SRA, after trimming it’s still in the same format. But it lost information about paired-end due to fastq-dump. In other cases, /1 (paired) or /2 (not paired), or just 1:Y, 2:N, 2:Y.. in line 1 shows the information.   

According to the FastQC report, there could be some issues. My data is trimmed, so Per base sequence quality, Per Sequence Quality Scores and Per base N content are nice. But content distribution (Per Base Sequence Content, Per Base GC Content) turns ‘Red’, which could be caused by overrepresented sequence, indicates the possible bias in PCR replicate. If so, this could influence the following differential analyses. But it could also due to the real differential expression.   


<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/2.png" width = 100% height = 100% div align=center/>

I implement trimmamotic on SRR6040095_scaffold_06.1 and 06.2, using the paired end mode (PE), remove bases with quality below 3 started from 5’ end (LEADING:3), remove bases with quality below 3 started from 3’ end (TRAILING:3), set the size of sliding window to 4, and cutoff when average quality below 20 (SLIDINGWINDOW:4:20), if reads after cutoff is shorter than 50bp, discard this read (MINLEN:50).    

The result shows like: Input Read Pairs: 2768706 Both Surviving: 2634801 (95.16%) Forward Only Surviving: 36149 (1.31%) Reverse Only Surviving: 83525 (3.02%) Dropped: 14231 (0.51%)    

The quality of my data after trimmed improved in N base rate and sequence quality, but it can’t deal with issues caused by replication.    




<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/3.png" width = 100% height = 100% div align=center/>

According to CANU’s documentation, it will report the histogram of read lengths, the histogram or k-mer in the raw and corrected reads, the summary of corrected data, summary of overlaps, and the summary of contig lengths.    

There are 3 phases: correction, trimming and assembly. In correction and trimming phase, reads quality improved, can see report or histogram of reads and mers of each step. The assembly phase will order the reads into contigs, generate consensus sequences and create graphs of alternate paths, also provide reports and histograms.     

In my result, I get 659 contigs. According to the formula (with N:232420, c: 66.86, T: 1, average L: 7767) and NCBI information, I should have 1 contig.    

A contig seems to be reads linked via overlaps. A unitig can be part of a contig, or be ‘an over compressed assembly of several high-fidelity copies of a repeat’.    

Scaffold contains gaps and contigs. The order of contigs in scaffold is indicated via paired-end or mate-end library.    

K-mer is defined by the user, the length of the substrings of the reads. For example, AATTCC can be divided into AATT ATTC TTCC when setting k-mer=4. I’m analyzing plant, so usually I should use k-mer=31. Choosing smaller k-mer increase the chance for all the k-mer to overlap, but could result a higher level of path ambiguities. Larger k-mer can detect small repeat regions, but the risk of not overlapping with another k-mer by k-1 increased. By the way, smaller k-mer results in more calculation effort, larger k-mer results in more memory to store DNA sequence.     

In CANU’s case, read-correction step includes correction (improve the accuracy of bases) and trimming (such as removing suspicious adapter). It aims to increase the read quality, which could reduce the calculation burden of the following assembly step.    

When comparing my genome assembly (using CANU) with the assembly in paper (using FALCON), there’s many ‘noises’ which indicates some small difference between the two assembly. This could partly due to a smaller subset of data, also could be caused by different tools of assembly. But at large, the majority of assembly keeps the same. Also, via different working process and different parameter settings, different tools could be used to assemble: short-reads/long-reads, genomic/transcriptome, single-cell/metagenomics, etc.      

I didn’t see any in my CANU output fasta, but there could be: U (for RNA), R (for G A), Y (for T C), K (for G T) , M (for A C), S (for G C), W (for A T) , B (for G T C), D (for G A T), H (for A C T), V (for G C A), N (for A G C T). This allows a certain ambiguous degree.




<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/4.png" width = 100% height = 100% div align=center/>

N50 means the sequence length of the shortest contig at 50% of the total genome length. N90 is 90%. Longer N50 may indicate a better assembly quality, but it’s not absolute. When summarizing quality, a fine way might be to compare with the ‘correct assembly’, but it usually doesn’t exist. So, it is better to combine the result of every measurement together.     

My assembly is similar to the reference assembly, but have too much ‘noise’ around. It could due to a different assembly tools, also could due to less coverage, also could due to the fact that I'm using part of the genome (maybe there's genes from other scaffold, and generated in my scaffold).     

I think my assembly is worse than the public one, because in paper the researchers tried CANU (I’m using that) but found a poor quality, than they turn to another tool. Also, in my trial, the polish tool Pilon doesn’t improve the assembly. And my coverage is far more less than that in paper.     

[Didn’t do metaQuast but here’s the guess: There might be local misassembles or interspecies shifts. And some poor-quality reads are filtered out before assembly.]




<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/5.png" width = 100% height = 100% div align=center/>
[Didn’t have this task in Paper 5.]


<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/6.png" width = 100% height = 100% div align=center/>
[Didn’t have this task in Paper 5.]

<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/7.png" width = 100% height = 100% div align=center/>   

Maker detect structural features (CDS, repeat, mRNA, exon, 5’ UTR, etc.), in my case CDS are more reliable priori, since there might be intron. EggNOGmapper predicts functional annotation of predicted sequences.    
    

For CDS I detected 1439. I didn’t detect the same number, due to: My assembly quality is worse than paper. I didn’t use protein as input in the first round of MAKER. I abandon MAKER result with trained snaphmm and AUGUSTUS and use the untrained one, which is not correct. Though I didn’t see the gene number of contig 6 in paper, I think I get far more CDS than the paper, because some of them should be masked in the following MAKER rounds.     
    
Functional annotation is more difficult in eukaryotic, partly due to alternative splicing (and sometimes undetected introns), which could not be detected via blast.     

I grep 1444 CDS from my gff file, 1061 sequence but only 1012 can be annotated.   

In my ‘export.aa’ file there are 1061 sequence, converted from ‘uni.ann’ and ‘uni.dna’ , since there’s almost none overlap gene in eukaryotes, on each sequence there’s single gene. But only 1012 can be annotated to a function, the rest might be hypothetical protein.     

There are many methods to evaluate structural annotation, such as ‘sn’, ‘sp’ of exon annotation. But I’m not sure about the functional annotation. I think we could check the result of blast (such as e-value) to deduct the quality of each gene, and count the percentage of each quality to see if this annotation is good. (Not manually, can write a script.) Also, can compare the result of different annotation software.    

I think different structural annotation software may use different pipeline, for different usages. The pipeline of annotating prokaryote and eukaryote can be different due to exon/intron, different promoter, etc. Also, different software may use different training set or model. If choose the wrong pipeline the result could be significantly different. But if using the suitable ones, the overall result should be the same.


<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/8.png" width = 100% height = 100% div align=center/>
[Didn’t have this task in Paper 5.]
<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/9.png" width = 100% height = 100% div align=center/>
[Didn’t have this task in Paper 5.]


<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/10.png" width = 100% height = 100% div align=center/>   

Use samtools to analysis the DNA Illumina’s bam file, result shows that 97.40% reads mapped back.   

On technical level, assembly quality may cause this, such as the assembly of untrimmed or low-quality reads. Also, the quality of RNA reads. On the other hand, intron/exon and alternative splicing may cause this, but only happen in eukaryotic projects.   

I use Tophat for RNA reads mapping to genome. There’s an output file ‘align_summary.txt’ indicating, for example, SRR6040097 have 93.6% reads mapped to my assembly.     

6.4% non-mapping, I think it moderate, since my assembly quality is not perfect. Also, my reads is sequenced using Illumina, during the PCR process there might cause some bias and error.     

The difference of coverage across genome can caused by the differential expression of gene, but it can also cause by technical bias in library preparation.    

I see it in IGV, find some sites have more coverage than others.


<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/11.png" width = 100% height = 100% div align=center/>   

BAM file is the compressed binary representation of the SAM file, they contain the same information. SAM format consists of a header (started with @) and an alignment section (11 strings separated by tab).    
   
[Didn’t count SNPs in paper 5. But according to the samtool’s GitHub, ‘VCF contains meta-information lines, a header line, and then data lines each containing information about a position in the genome.’ And BCF is the compressed.]


<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/12.png" width = 100% height = 100% div align=center/>    

The distribution is far from normal distribution, so need to be normalized. Htseq counted out 1444 model, but extracted protein only contains 1012 model, so obviously there could be some unexpressed. I think one count indicates an express, but it depends on the balance between finding out rare gene expression or avoiding counting in the error of highly expressed gene.     
   
[Didn’t have metagenome task in Paper 5.]


<img src="https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Mannual%20Questions/13.png" width = 100% height = 100% div align=center/>
     
In my case, it could be due to using part of the gene instead of the whole genome. Maybe scaffold 6 contains gene clusters that is important/unimportant of fruit metabolism. Also, could due to my assembly quality and not collapse the models (which codes for the same protein) before using Deseq2.   
     
Based on the variance.     
    
Low p-value in this case may indicate a possible differential expression. (usually set α=0.05 or 0.01, if p<α, against H0). For example, to rank the result by p-value, and select modules with p<0.01 as differentially expressed, vice versa.     
     
P-value is the probability to observe the outcome (or something more extreme) given that H0 is true. Usually compare p-value to α-level (probability to reject a true H0, or ‘false positive rate’).   Q-value can be considered as the p-value adjusted for false discovery rate (the proportion of false positives among all positive results) in multiple hypothesis tests, rejecting H0 for tests with q-value less than some threshold.  For a single test we can use p-value, but for multiple tests of small samples (like in this project) we can use q-value.      
     
Yes, I did the normalization using ‘rlog()’. This is provided by R, we need to manually call this step. Mention that log to fold change is to make 0.5->1 the same as 1->2, since expression is usually increase in double or triple, etc.    
       
Statistical Power=1 – β, where β is the probability to accept a false H0. To reduce β, we can increase the sample size. Or, when the effect size is large, β may also reduce.     
      
[Didn’t have metagenome task in Paper 5.]