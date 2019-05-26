## 1 Introduction
In this lab project, student try to assemble the genome and transcriptom of D. zibethinus Musang King cultivar, do annotation and differential expression analyses, then try to explain the biological meaning of the results.
## 2 Data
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
## 3 Workflow
![workflow](https://github.com/Jiarong000/Genome_Analysis/blob/master/code/Workflow.png)
## 4 Result
### Reads trimming and Quality check
![fastqc](https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/NEGLECT/Picture%20for%20Report/fastq.PNG)
Pictures above shows the summary of FastQC. As can see, The quality of 