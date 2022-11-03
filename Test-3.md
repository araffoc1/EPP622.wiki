# **Transferring files**

In order to begin any analysis, I first need to soft link the reference genome files over to my directory, so that I can then run analysis on them.

```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_pacbio.4.fastq . 
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq .
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/Maustralasica_genome.4.fasta .
```
I can use `ls` so check and see if the files linked and sure enough, they are in blue in my directory.

# **Mapping**

Now that I have the files in my directory, I can begin mapping these files to look for SVs and I will use minimap2. Nanopore and Pacbio bio use normally the same parameters except for one that it changes. 

```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax map-ont \
        --eqx \
        -o Citrus_nanopore.sam \
        -t 2 \
        Maustralasica_genome.4.fasta  \
        microcitrus_australasica_nanopore.4.fastq
```
```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax map-hifi \
        --eqx \
        -o Citrus_pacbio.sam \
        -t 2 \
        Maustralasica_genome.4.fasta  \
        microcitrus_australasica_pacbio.4.fastq
```
Once they have finished mapping, over 3000 SVs each for the nanopore and pacbio are found. Mapping using minimap took about 30min to an hour for each file.

# **Calling SVs**

Since mapping produced a .sam file, I need to convert this into a .bam file. This is so that we can read the file and find what we need. I can convert it by using samtools.

```
spack load /r67sol
samtools view -b -@ 2 Citrus_pacbio.sam > Citrus_pacbio.bam
samtools sort -@ 2 Citrus_pacbio.bam -o Citrus_pacbio_sorted.bam
samtools index Citrus_pacbio_sorted.bam

samtools view -b -@ 2 Citrus_nanopore.sam > Citrus_nanopore.bam
samtools sort -@ 2 Citrus_nanopore.bam -o Citrus_nanopore_sorted.bam
samtools index Citrus_nanopore_sorted.bam
```

I then have to use conda to produce a .vcf file which is a variant call format and this will allow me to see the SVs in the two different files. I will use Sniffles in conda to create these .vcf files. Sniffles is a structural variation calling system. Sniffles took a very short time to run for both files, under 20min each.

```
conda create -n sniffles
conda activate sniffles
conda install sniffles=2.0

sniffles --input Citrus_nanopore_sorted.bam --vcf Citrus_nanopore.vcf -t 2
sniffles --input Citrus_pacbio_sorted.bam --vcf Citrus_pacbio.vcf -t 2
conda deactivate
```
Now that I have my .vcf files for both nanopore and pacbio, I can use nano to look at them and look at different positions where there is an SV, whether that be an insertion, deletion, duplication, etc.

```
spack load nano
nano Citrus_nanopore.vcf
nano Citrus_pacbio.vcf
```
When looking at the file with nano, there are many positions with the different types of SVs. However, instead of counting them by hand, I can use a command to count them for me.

```
grep -c '<DEL>' Citrus_nanopore.vcf = 1781
grep -c '<INS>' Citrus_nanopore.vcf = 17
grep -c '<DUP>' Citrus_nanopore.vcf = 10
grep -c '<INV>' Citrus_nanopore.vcf = 62
grep -c '<BND>' Citrus_nanopore.vcf = 0

grep -c '<DEL>' Citrus_pacbio.vcf = 2000
grep -c '<INS>' Citrus_pacbio.vcf = 19
grep -c '<DUP>' Citrus_pacbio.vcf = 30
grep -c '<INV>' Citrus_pacbio.vcf = 126
grep -c '<BND>' Citrus_pacbio.vcf = 0
```
The numbers after each line is the number that each command produced. So when I typed `grep -c '<DEL>' Citrus_nanopore.vcf` it produced 1781 and so on for the others. 

# **IGV**

In order to look and compare my SV from my files in nano and IGV, I need to transfer a few files to my Desktop, so that I am then able to upload it to IGV.

One of the files that I need, I currently do not have which is the index reference genome file which ends in .fai. I can create this file by running the following code.
```
spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9

samtools faidx Maustralasica_genome.4.fasta
```

Now I can begin to secure copy the files that I need over to my Desktop.
```
scp araffoc1@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/araffoc1/Maustralasica_genome.4.fasta .
scp araffoc1@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/araffoc1/Citrus_pacbio_sorted.bam .
scp araffoc1@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/araffoc1/Citrus_pacbio_sorted.bam.bai .
scp araffoc1@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/araffoc1/Citrus_pacbio.vcf .
scp araffoc1@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/araffoc1/Maustralasica_genome.4.fasta.fai .
```

I can now load these files into IGV and then look at them and compare the SV that I can see in the nano file. If I open up the .vcf file using nano I can choose a position that has an SV and then exit out and use the commands below to look just at the specific position where the SV is. There are no BND present in this file. 
```
# INV
grep '34625' Citrus_pacbio.vcf
# DEL
grep '11440' Citrus_pacbio.vcf
# INS
grep '49882' Citrus_pacbio.vcf
# DUP
grep '150437' Citrus_pacbio.vcf
```
In IGV, I can type these specific positions into the search bar and then compare them. The IGV documentation will be in a word document with the required screen shots. 
