## Genome Assembly
Using sbatch_canu_27m.sh. Get a folder in /domus/h1/jili0178/GA2019/analyses_results/01_assemblyDNA, folder name durian_pacbio_0411_27m
## K-mer and Genome Size prediction
Use jellyfish, see wrong code-kmer_bashdraft.txt. Get bad result, counted genome far from provided one. Deleted results to save room.
## Assembly Polish
Use sbatch_pilon_27m_0427.sh. Get a fasta file in the folder.
## Trimming
Plan to use trim_galore, but LabManual infers trimmomatic. Command line see trimmomatic.txt.
## RNA Assembly
First use bowtie2 to build index. Then mapping using tophat. Then sort tophat result. Use sorted result to Trinity.<br />
 Using trinity.sh <br />
There's an untedted improve sbatch file to it: trinity_improve.sh
* Seperate sorted tophat results--8 bam files
* Merge sorted tophat results to one file, and sort it--1 bam file
* (Actions see merge_sorted_tophat.txt)
* use only SRR6040092:leaf SRR6040093:root SRR6040096:stem SRR6040097:aril 3
## DNA assembly quality check
Using Quast. Result shows Pilon didn't improve CANU result much. (Almost changed nothing)
## RNA assembly qualty check
Tried both detonate and transrate, both doesn't work, error both due to the fastq.gz, very weird. 
## Maker
following
* https://reslp.github.io/blog/My-MAKER-Pipeline/
* (neglect it)https://www.jianshu.com/p/9ef16e63977b
* (neglect it)https://www.jianshu.com/p/679bd6bb0ea4
* (neglect it)http://www.chenlianfu.com/?p=2323
* 1st round: DNA assembly(fasta) & RNA assembly(fasta) as input
* training on 1st round's output
* 2nd round: DNA assembly(fasta) & the 3 trainning results as input
* can repeat to train snaphmm & augustus, but not this time
* the sbatch to run optimize_augustus.pl may not complete, but it doesn't matter, since it is used to optimize the parameter. A complete iterate may take days. JUST don't forget to run the following command in that sbatch.
## IGV
* pilon_out_0427.fa
* merged_sorted.bam (must be in the same directory with merged_sorted.bam.bai)
* gff file(the anotation)