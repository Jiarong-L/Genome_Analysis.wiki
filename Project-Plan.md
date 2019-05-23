## 1 Aim of this Lab Project
This project aims to reproduce part of the researches in the referencing paper. Main tasks are to assembly the genome and transcriptom, do annotation and compare the difference in gene expression of fruit and non-fruit part of D. zibethinus Musang King cultivar. Details see: [Link](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA400310)
## 2 Data provided (scanffold 6)[Details](https://www.ncbi.nlm.nih.gov/sra?linkname=bioproject_sra_all&from_uid=400310)
### illumina_data: - Musang King fruit stalk  paired/unpaired, forword/backword
* SRR6058604_scaffold_06.1P.fastq.gz 
* SRR6058604_scaffold_06.1U.fastq.gz  
* SRR6058604_scaffold_06.2P.fastq.gz  
* SRR6058604_scaffold_06.2U.fastq.gz  
### pacbio_data: - Musang King fruit stalk
* SRR6037732_scaffold_06.fq.gz
### transcriptome (RNA-seq of Durio zibethinus Musang King): 
* trimmed
  * SRR6040092_scaffold_06.1.fastq.gz, SRR6040092_scaffold_06.2.fastq.gz   - leaf
  * SRR6040097_scaffold_06.1.fastq.gz, SRR6040097_scaffold_06.2.fastq.gz   - aril 3
  * SRR6040093_scaffold_06.1.fastq.gz, SRR6040093_scaffold_06.2.fastq.gz   - root
  * SRR6156066_scaffold_06.1.fastq.gz, SRR6156066_scaffold_06.2.fastq.gz   - aril 2
  * SRR6040094_scaffold_06.1.fastq.gz, SRR6040094_scaffold_06.2.fastq.gz   - aril 2
  * SRR6156067_scaffold_06.1.fastq.gz, SRR6156067_scaffold_06.2.fastq.gz   - aril 3
  * SRR6040096_scaffold_06.1.fastq.gz, SRR6040096_scaffold_06.2.fastq.gz   - stem
  * SRR6156069_scaffold_06.1.fastq.gz, SRR6156069_scaffold_06.2.fastq.gz   - aril 1
* untrimmed
  * SRR6040095_scaffold_06.1.fastq.gz, SRR6040095_scaffold_06.2.fastq.gz   - aril 1
## 3 Analysys to do
Work flow see: [Link](https://github.com/Jiarong000/Genome_Analysis/blob/master/code/Workflow.png)
* Reads Quality Check -FastQC
* Analyses Genome Length -Jellyfish
* Genome Assembly -CANU
* Polish Assembly -Pilon
* Assembly Quality Check -QUAST
* trimming + quality check -Trimmomatic + FastQC
* Transcriptom Assembly -Tophat
* Assembly Quality Check -detonate
* Structural Annotation -MAKER
* Functional Annotation -eggNOGmapper
* Differential Expression -Htseq & R's Deseq
## 4 Expected result: [Valid Working Record](https://github.com/Jiarong000/Genome_Analysis/wiki/Valid-Working-Record), [Result Folder](https://github.com/Jiarong000/Genome_Analysis/tree/master/Result)
* Quality report of Raw Data [see 00]
* K-mer distribution & Genome size [see](https://github.com/Jiarong000/Genome_Analysis/blob/master/Result/00_Jellyfish_Report.pdf)
* Polished Genome Assembly
* Transcriptom Assembly
* Quality report of Assembly[see 05]
* Structural Annotation file
* Function Annotation report [see](http://eggnogdb.embl.de/#/app/emapper?jobname=MM_8IFoTk)
* Differential expression report [see 08]
## 5 Data Management
See : [Link](https://github.com/Jiarong000/Genome_Analysis/blob/master/data/Data_Management.png)
## 6 Time scale
Follow the timeline in Appendix III of LabManual. Do Analusys according to the order in '3 Analysys to do'. Working both within and outside lab time.
## 7 References
Teh B T , Lim K , Yong C H , et al. The draft genome of tropical fruit durian (Durio zibethinus)[J]. Nature Genetics, 2017.