## K-mer and Genome Size prediction
Use jellyfish, 00_JellyFish.txt. Get bad result, counted genome far from provided one. Thus, decide to use the genome size provided in paper for CANU.
## Genome Assembly
Using 01_CANU.sh. Get a folder in /domus/h1/jili0178/GA2019/analyses_results/01_assemblyDNA, folder name durian_pacbio_0411_27m. Within the folder, durian_pacbio_assembly_0411_27m.contigs.fasta is the wanted assembly result.
## Assembly Polish
Use 02_Pilon.sh. Get a fasta file in the folde: pilon_out_0427.fasta (later renamed to .fa)
## Assembly quality check
See 03_Quast.txt. Compaired between CANU-Pilon-paper. Results show difference between paper and my assembly, and Pilon doesn't improve CANU output in my case.
## Trimming
Plan to use trim_galore, but LabManual infers trimmomatic. Command line see 04_trimmomatic.txt.
## Illumina Reads quality check
Using 00_FastQC. Checked read quality before and after trimming. Result shows some improvement, but still not good.
## RNA Assembly
First use bowtie2 to build index. Then mapping using tophat. Then sort tophat result. Use sorted result to Trinity.<br />
 See code files started with '05'. Detonated is used to check quality, but since there's no reference assembly, it doesn't help. Also tried transrate, but doesn't work, error due to the reads, very weird.<br />
* use only SRR6040092:leaf SRR6040093:root SRR6040096:stem SRR6040097:aril 3 
## Maker
##### Plan to :
* 1st round: DNA assembly(fasta) & RNA assembly(fasta) as input
* training snaphmm on 1st round's output, then run 2nd round
* training AUGUSTUS on 2nd round's output, then run 3rd round
* When training AUGUSTUS, the sbatch to run optimize_augustus.pl may not complete, but it doesn't matter, since it is used to optimize the parameter. A complete iterate may take days. JUST don't forget to run the following command in that sbatch.
##### Reality:
* output of the 2nd round doesn't meet my expection (that there's no possible gene on scanffold 6), same happened when running only AUGUSTUS. So use the output of 1st round for the next step, because I've already used up too many resources in UPPMAX.
## Functional annotation
Use eggnogdb's website. Used 'DIAMOND', since HMMER doesn't work for my input.
## IGV to see
* pilon_out_0427.fa
* merged_sorted.bam (must be in the same directory with merged_sorted.bam.bai)
* gff file(the anotation)
## Count genes
Using htseq.sh.
## Statictical analysis
See 08_Deseq_R.txt. Compare between fruit and non-fruit parts.