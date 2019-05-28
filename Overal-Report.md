# 1 Introduction
In this lab project, student try to assemble the genome and transcriptom of D. zibethinus Musang King cultivar, do annotation and differential expression analyses, then try to explain the biological meaning of the results.
# 2 Data
note: illumina reads using non-stranded method
##### illumina_data: - Musang King fruit stalk  paired/unpaired, forword/backword
* SRR6058604_scaffold_06.1P.fastq.gz 
* SRR6058604_scaffold_06.1U.fastq.gz  
* SRR6058604_scaffold_06.2P.fastq.gz  
* SRR6058604_scaffold_06.2U.fastq.gz  
##### pacbio_data: - Musang King fruit stalk
* SRR6037732_scaffold_06.fq.gz
##### transcriptome (RNA-seq of Durio zibethinus Musang King): 
* trimmed
  * SRR6040092_scaffold_06.1.fastq.gz, SRR6040092_scaffold_06.2.fastq.gz   - leaf
  * SRR6040097_scaffold_06.1.fastq.gz, SRR6040097_scaffold_06.2.fastq.gz   - aril 3
  * SRR6040093_scaffold_06.1.fastq.gz, SRR6040093_scaffold_06.2.fastq.gz   - root
  * SRR6040096_scaffold_06.1.fastq.gz, SRR6040096_scaffold_06.2.fastq.gz   - stem
* untrimmed
  * SRR6040095_scaffold_06.1.fastq.gz, SRR6040095_scaffold_06.2.fastq.gz   - aril 1
# 3 Workflow
![workflow](https://github.com/Jiarong000/Genome_Analysis/blob/master/code/Workflow.png)
# 4 Result
## Reads trimming and Quality check
![fastqc](https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Report/fastq.PNG)
Pictures above shows the summary of FastQC. As can see, sequence quality of the RNA’s Illumina reads has been improved after trimming, but the read length distribution disturbed. And content distribution (Per Base Sequence Content, Per Base GC Content) is not improved, possibly caused by overrepresented sequence due to bias in PCR replicate, or it could also due to the real differential expression of RNA.    

The quality of DNA’s Illumina reads is nice.    
## K-mer and genome size
![jellyfish](https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Report/jellyfish.PNG)
The genome size according to [paper](https://www.ncbi.nlm.nih.gov/Traces/wgs/NSDW01?display=contigs) is 27M, so both results not correct. The length of k-mer seems to affect the result seriously, too large k-mer makes matching hard and lose information, while too short k-mer seems to count in the false ones. According to FastQC, my DNA Illumina reads’ quality is fine, the error may come from selecting the wrong k-mer size.     
Also, my plot also seems weird, both with large and small k-mer. I think it is because I’m only use part of the genome (scaffold 6).   
## Genome Assembly & Polish & Quality Check
CANU’s draft genome includes 659 contigs, with a total length of 35452764 bp. 97.40% illumina reads mapped back to the draft genome (before Pilon), but Pilon didn’t improve the assembly quality.    

The assembly quality is checked using QUAST, the below plot shows that my assembly have too much 'noise'. One execuse is not using the whole genome, maybe integrated genes from other scaffold. Or due to less coverage than in paper. Also, as mentioned in paper, CANU didn't give good result so the auther turn to FALCON (which provides some pre-assembly and repeat masking steps).
![QUAST](https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Report/03_Quast.PNG)

## Transcriptome Assembly & Quality Check
Tophat shows that 90%-95% reads mapped to genome’s assembly. And get a N50 of 3145, which I think is fine (but I can't find N50 for transcriptome of scaffold 6 of paper).   

## Annotation
Fail to do training (snaphmm & AUGUSTUS will mask all CDS) for functional annotation, maybe due to the poor quality of my assembly, also could be not integrating protein as an input of the first round.   
Functional annotation generates gff file, use this to construct 'export.aa' (contains all possible protein sequence), upload to eggnogdb and get a [result](http://eggnogdb.embl.de/#/app/emapper?jobname=MM_8IFoTk).   

## Statistical analyses
Use Htseq to count the CDS number in gff file and analyse with Deseq2 package in R.    
The below PCA plot and the overal heatmap shows the fruit part and non-fruit part have quite different gene expression pattern. Also, in the same tissue, there are more expressed genes and less expressed genes.
![pca_heatmap](https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Report/pca_heat.PNG)
The below heatmap shows the top 15 differentially expressed genes.
![top15](https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Report/15gene.PNG)
And below listed some possibly shared genes:
* serine threonine-protein phosphatase
* Vesicle-associated membrane family protein
* RNA recognition motif. (a.k.a. RRM, RBD, or RNP domain)
* Hydroxyproline-rich glycoprotein family protein
* 30S ribosomal protein
* Cytochrome p450
* Protein of unknown function (DUF1336)
* heat shock protein
* zinc finger protein
* 66 kDa stress 
##### Warning    
There are cytochrome P450 in my shared and differentially expression. So, I search for it in my functional annotation list, and find hits of cytochrome P450 of different organisms (see below). It could be different genes, since cytochrome P450 is a family. But on the other hand, if it’s the same gene with different splicing or just due to my unprecise structural annotation, the expression analyses of this gene is questioned. And there could be the same status happened on other genes. Currently I fail to solve this, maybe I should replace the module name by coding name before I use Deseq2.  

![P450](https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Report/P450.PNG)
## IGV
Take a look at my assembly and genome, looks like below. There are part that covered by many reads, also are parts where no reads aligned to. 
![IGV](https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/IGV.PNG)
# 5 Discussion
Take a look at the top 15 differentially expressed gene, they are coding for both regulatory protein and enzyme, I didn’t see clear pattern between those two kinds of genes, but there should be a logic: Different expression level of regulatory protein regulate the expression of enzyme/structure protein via pathways, hence different parts of Durian have different chemical composition and structure.      

Then switch to genes with similar expression levels. They code for some conserved protein (to maintain the structure, to start DNA replication/transcription, .etc.), enzyme related to basic metabolite processes, proteins for resisting stressed environment and others. This part of genes counts for the majority.    

Also, I should mention that my result is not trustable. From the assembly step I gain a lot of errors, which affects the following steps because they rely on the assembled genome. And during structural annotation I failed to do training and add protein information in, which could result both false positive and false negative errors. At last, I count reads by different model, though I should count them by protein name. By every step error accumulated and iterated, but I think I can improve it by using FALCON to assembly the genome, it used error correction steps (repeat masking, pre-assembler) and may significantly improve the quality.     
