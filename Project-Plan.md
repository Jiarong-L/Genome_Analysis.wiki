## 1 Aim of this Lab Project
## 2 Data provided (scanffold 6)[Details](https://www.ncbi.nlm.nih.gov/sra)
* illumina_data: - Musang King fruit stalk  paired/unpaired, forword/backword
  * SRR6058604_scaffold_06.1P.fastq.gz 
  * SRR6058604_scaffold_06.1U.fastq.gz  
  * SRR6058604_scaffold_06.2P.fastq.gz  
  * SRR6058604_scaffold_06.2U.fastq.gz  

* pacbio_data: - Musang King fruit stalk
  * SRR6037732_scaffold_06.fq.gz

* transcriptome : 
  * trimmed
    * SRR6040092_scaffold_06.1.fastq.gz
    * SRR6040092_scaffold_06.2.fastq.gz -RNA-seq of Durio zibethinus Musang King: leaf
    * SRR6040097_scaffold_06.1.fastq.gz
    * SRR6040097_scaffold_06.2.fastq.gz -RNA-seq of Durio zibethinus Musang King: aril 3
    * SRR6040093_scaffold_06.1.fastq.gz
    * SRR6040093_scaffold_06.2.fastq.gz -RNA-seq of Durio zibethinus Musang King: root
    * SRR6156066_scaffold_06.1.fastq.gz
    * SRR6156066_scaffold_06.2.fastq.gz -RNA-seq of Durio zibethinus Monthong: aril 2
    * SRR6040094_scaffold_06.1.fastq.gz
    * SRR6040094_scaffold_06.2.fastq.gz -RNA-seq of Durio zibethinus Musang King: aril 2
    * SRR6156067_scaffold_06.1.fastq.gz
    * SRR6156067_scaffold_06.2.fastq.gz -RNA-seq of Durio zibethinus Monthong: aril 3
    * SRR6040096_scaffold_06.1.fastq.gz
    * SRR6040096_scaffold_06.2.fastq.gz -RNA-seq of Durio zibethinus Musang King: stem
    * SRR6156069_scaffold_06.1.fastq.gz
    * SRR6156069_scaffold_06.2.fastq.gz -RNA-seq of Durio zibethinus Monthong: aril 1
  * untrimmed
    * SRR6040095_scaffold_06.1.fastq.gz -RNA-seq of Durio zibethinus Musang King: aril 1
    * SRR6040095_scaffold_06.2.fastq.gz -RNA-seq of Durio zibethinus Musang King: aril 1
## 3 Analysys to do
Work flow see: [Link](https://github.com/Jiarong000/Genome_Analysis/blob/master/Workflow.png)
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
## 4 Expected result
## 5 Data Management
See : [Link](xxx)
## 6 Time scale
Follow the timeline in Appendix III of LabManual. Do Analusys according to the order in '3 Analysys to do'. Working both within and outside lab time.
## 7 References
Teh B T , Lim K , Yong C H , et al. The draft genome of tropical fruit durian (Durio zibethinus)[J]. Nature Genetics, 2017.