# Fastqc

For the first part of the test, I will be running a fastqc on each of the samples that were given. 
I first started out by making a directory for the fastqc because that will help me be more organized.
 ```
mkdir 1_fastqc
 cd 1_fastqc
```

Next, I will create a soft link for the samples so that I can access them through my directory and in my folder. For this I will use the command 
```
ln -s ../../../raw_data/solenopsis_invicta_test2/*fastq .2
```
If I `ls` my folder I will see 4 .fastq files in bright blue meaning that I can access them and work with them. 

From here I will load fastqc and then I will run fastqc on all the samples with the following command,
```
spack load fastqc
fastqc *fastq
``` 
Using the wildcard symbol allows me to select all the files that end in fastq without having to do them one by one. 

Once the fastqc is done running, I will have 3 different files for each of the samples; a .fastq file, a .html file, and a .zip file. In order to see what the fastqc produced, I will use the .html file, but first I need to copy the files onto my own computer desktop. 
```
scp 'araffoc1@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/araffoc1/*html' ./
```
Now on my desktop there are 4 different html fastqc files that I can access. The whole purpose of a fastqc is for us to be able to do a quality control on our raw data. 

_________________________________________________________________________________________________________

# Trimming

Our next step is to trim our files. For this we will be using skewer version . I will start by going to my araffoc1 directory and making a new directory 
```
mkdir 2_trimming
cd 2_trimming
```

The information on skewer is the following: skewer v0.2.2 [April 4, 2016]
Parameters used:
* 3' end adapter sequence (-x):	AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG
* maximum error ratio allowed (-r):	0.100
* maximum indel error ratio allowed (-d):	0.030
* mean quality threshold (-Q):		30
* minimum read length allowed after trimming (-l):	95
* file format (-f):		Sanger/Illumina 1.8+ FASTQ (auto detected)
* minimum overlap length for adapter detection (-k):	3
* number of concurrent threads (-t):	2

I have to soft link the fastq files to this directory now and I will use the command 
```
ln -s ../../../raw_data/solenopsis_invicta_test2/*fastq .
```
All 4 fastq files should now be bright blue in the `2_trimming` directory.

Now I can trim them and to do this, I will use skewer. The command I used is 
```
/sphinx_local/software/skewer/skewer -t 2 -l 95 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 SRR6922236_1.fastq -o SRR6922236_1.trimmed
```
This was one of the samples that I did and I changed out the number depending on the sample. This produced a trimmed file for each of the samples.

In order to see the number of reads in the normal fastq and the trimmed files, I used the command
```
echo $(cat SRR6922185_1.trimmed-trimmed.fastq | wc -l)/4 | bc
```
I just changed out the file name depending on which sample I was looking at. 

The whole purpose of trimming our files it to get rid of reads that we don't need and that can mess with our analysis such as short reads, empty reads, and reads filtered out by quality control. 

_________________________________________________________________________________________________________

# Read Mapping

Our next step is to map the reads that we found in the trimmed files. 

I first need to go back to my araffoc1 directory and make a new directory for this section.
```
mkdir 3_read_mapping
cd 3_read_mapping
```

From here I copied my trimmed files from my `2_trimming` directory into my `3_read_mapping` directory.
```
cp *trimmed-trimmed.fastq /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/araffoc1/3_read_mapping
ls
```
The trimmed fastq files have been successfully moved into the new directory.

From here I have to create a new directory inside my `3_read_mapping` directory so that I am able to symbolically link the reference index files.
```
mkdir  solenopsis_genome_index
cd solenopsis_genome_index
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .
```
Once this is done I can `ls` to check and make sure that the files are in there and are bright blue meaning they have linked.

Now I can go back one directory into my `3_read_mapping` simply by typing `cd ../` and I can symbolically link my trimmed fast1 files.
```
ln -s ../2_trimming/SRR6922141_1.trimmed-trimmed.fastq .
```
I do this for all of my samples and once I am finished I can `ls` and check to make sure the four files are in my `3_read_mapping` directory and sure enough they are. 

I next have to load bwa and samtools using spack. Our bwa file will give us our sorted.bam file which gives us our sorted data. Spack samtools has the version 1.9.
```
spack load bwa
spack load samtools@1.9%gcc@8.4.1

bwa mem -t 3 \
solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
SRR6922141_1.trimmed-trimmed.fastq \
| samtools view -bSh \
| samtools sort \
-@ 3 -m 4G \
-o SRR6922141_sorted.bam 
```

I will run this command for all the samples. The bwa command will automatically produce a SAM file. However this SAM file is unreadable so it has to be converted to a BAM file and the samtools view -bSh is what allows the conversion. 

Once it is done running on all of the samples, I can use samtools flagstat on each sorted.bam file to get stats on each of the files. I will do this for all of the samples.
```
samtools flagstat SRR6922141_sorted.bam > SRR6922141_sorted.stats
```

I can use `cat` to open each sorted.stats file to see some stats for each of the samples.
```
cat SRR6922141_sorted.stats
```
In here, I can get the information of reads mapped and its relative percentage, and the number of supplementary mappings.

______________________________________________________________________________________________________________________________________

# Adding Read Groups and GATK

For this section I will be adding read groups to my bam files. I start by loading java and samtools. Samtools has the version 1.9 and java has the version 11.0.8
```
spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9
```

Now I will add read groups to my files. I will do this for each of the four samples.

```
java -jar /pickett_shared/software/picard-2.27.4/picard.jar AddOrReplaceReadGroups \
	I=SRR6922141_sorted.bam \
	O=SRR6922141_sorted.RG.bam \
	RGSM=SRR6922141 \
	RGLB=SRR6922141 \
	RGPL=illumina \
	RGPU=SRR6922141
```
Next I will index each of the .RG.bam files. This allows me to extract alignments that overlap in the genome. I will do this for all the four samples.

```
samtools index SRR6922141_sorted.RG.bam
```
Once this is complete, I can `ls` into my directory and double check that there is a file for every sample.

Now I can run GATK. GATK will identify SNPs and Indels in my DNA data. 
I first need to go back a directory to my araffoc1 directory and then create a new directory for this section. 
```
cd ../
mkdir 4_gatk
cd 4_gatk
```

I will then need to link my bam files with the read groups to this directory.
```
ln -s ../3_read_mapping/*sorted.RG.bam .

ln -s ../3_read_mapping/*sorted.RG.bam.bai .

ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta
```
In the first two lines of code, I just used the wildcard symbol because this saves me time and this tells my computer that I want every file that ends in whatever comes after the wildcard sign to be linked. Sure enough, i have four different files that all end in sorted.RG.bam in the new directory.

I next have to get the reference genome ready for GATK to run. This will give me a file that ends in .dict
```
/pickett_shared/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R UNIL_Sinv_3.0.fasta

samtools faidx UNIL_Sinv_3.0.fasta
```

I am finally ready to start calling SNPs and Indels on my samples. I will do this for each of my samples and it takes a bit of time for each of them to run and finish. This will produce a file that ends in .vcf. I can then use another command using bcftools to create a stats text file that I can then open up and read the number of SNPs and Indels. I will do this for all my samples and each will get a stats txt file.
```
/pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I SRR69222141_sorted.RG.bam \
        -O SRR6922141.vcf
```
```
spack load bcftools

bcftools stats -f "PASS,." SRR6922141.vcf > SRR6922141_vcf.stats.txt

head -n 50 SRR6922141_vcf.stats.txt 
```
By using the head command, this shows me the first 50 lines of the stats.txt file. This shows me the number SNPs and Indels in this sample. I can run this same command on the other .stats.txt files for the other samples and find out their SNPs and Indel numbers. 

We created the .vcf files, but what we want is to call the SNPs and Indels using GVCf and this will produce a file that ends in .g.vcf. This type of file will allow me to get all the SNPs and Indels using information from all the samples. I also will need a bam file that I can look and see realigned reads. I will fun the following code for all my files. 
```
/pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I SRR6922141_sorted.RG.bam \
        -O SRR6922141.g.vcf \
        -ERC GVCF \
        -bamout SRR6922141_sorted.RG.realigned.bam
```
______________________________________________________________________________________________________________________________________

# IGV

In order to be able to use IGV I have to copy 4 different files per sample onto my personal computer. I do that by opening a new terminal that is speaking to my computer and is not linked to sphinx. I will then transfer the files one by one to my desktop on my computer to then be able to access and use them on IGV. I need files that end in _sorted.RG.bam, _sorted.RG.bam.bai, _sorted.RG.realigned.bai, and _sorted.RG.realigned.bam. I use the same code below, but just change the file name. I also need to copy over my reference genome files that end in .fasta and .fasta.fai, and I will use the same code below, but just change the file name.
```
scp araffoc1@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/araffoc1/4_gatk/SRR6922141_sorted.RG.bam .
```
Now I have to open IGV online and I have to load the reference genome and in my computer I have to shift select both .fasta and the .fasta.fai files so it can load into IGV. Then I am able to load the tracks from the RG and realigned files. I also have to shift select the bai and bam files together for the track to work. Once both tracks are loaded onto IGV, I can go back to work in my sphinx terminal.

In sphinx I have to go to my 4_gatk directory and use nano to open my vcf files, for the different samples, to look at my SNPs and Indels.
```
spack load nano
nano SRR6922141.vcf
```
While looking at the nano output, I can choose position that has either a SNP or an indel. I chose different positions for the different samples. Once I chose a position for each sample, I used the grep command on that specific position and I was given all the information I needed to be able to compare my vcf file to my IGV output. 
```
grep 'NC_052664.1\s75311' SRR6922141.vcf
```
I typed NC_052664.1:75311 into the search bar in IGV and it showed me that exact position in the genome and I was able to analyze and compare the tracks to the reference genome. 

______________________________________________________________________________________________________________________________________

# Combining and recalling SNPs across all four samples with GVCF EXTRA CREDIT

I am going to create a new directory in my araffoc1 directory so that I am able to copy my .g.vcf files to, so I can later recall information across files. 

```
mkdir GCVFs
```
While in my 4_gatk directory I can copy the .g.vcf files.
```
cp *.g.vcf / /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/araffoc1/GVCFs
```

There should be four files in my GVCF directory after copying everything over. 

Now I will move back to my araffoc1 directory and create a new directory so I can combine the samples. 
```
cd ../
mkdir 5_gatk_combine
cd 5_gatk_combine
```
I have to link the reference genome files to my 5_gatk_combine directory in order to run any of the next codes.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta
```

I want to combine all the g.vcf files, but it all needs to be listed in a specific way. To do this I can use a loop to get all four files there at once with their own parameter flag. 
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/araffoc1/GVCFs/*g.vcf .

echo "/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs \\
-R UNIL_Sinv_3.0.fasta \\"

for f in *g.vcf 
do
        echo "-variant $f \\"
done

echo "-O solenopsis_combined.g.vcf.gz"
```

Now I have to run and combine the samples and create a combined .g.vcf.gz file. I have to run the following command to create the combined g.vcf file for the samples. 
```
/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs \
-R UNIL_Sinv_3.0.fasta \
-variant SRR6922141.g.vcf \
-variant SRR6922185.g.vcf \
-variant SRR6922187.g.vcf \
-variant SRR6922236.g.vcf \
-O solenopsis_combined.g.vcf.gz
```
Now I need to recall the variants in the solenopsis_combined.g.vcf.gz file.
```
/pickett_shared/software/gatk-4.2.6.1/gatk --java-options "-Xmx10g" GenotypeGVCFs \
   -R UNIL_Sinv_3.0.fasta  \
   -V solenopsis_combined.g.vcf.gz \
   -O solenopsis_combined.vcf.gz
```
Now I can see how many SNPs and Indels I have in the solenopsis_combined.vcf.gz. I have to first load bcftools and then make a stats.txt file.
```
spack load bcftools
bcftools stats solenopsis_combined.vcf.gz > solenopsis_combined.vcf.stats.txt
```
Now I can open the stats.txt file and see the SNPs and Indels number.
```
head -n 50 solenopsis_combined.vcf.stats.txt
```

Now I will filter the file using basic filters and GATK filters.
```
/pickett_shared/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta  \
        -V solenopsis_combined.vcf.gz \
        -O solenopsis_combined.Basicfilters.vcf \
        -filter-name "basic_filter" -filter "QUAL > 20.0 && DP > 5"

/pickett_shared/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta  \
        -V solenopsis_combined.vcf.gz \
        -O solenopsis_combined.GATKfilters.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum" -filter "ReadPosRankSum < -8.0" 
```
From these two produced files that have been filtered and the original non-filtered vcf file, I only want the variants that passed, so I can create stats.txt files that show what passed. 

```
bcftools stats -f "PASS,." solenopsis_combined.vcf.gz >solenopsis_combined.vcf.stats.txt

bcftools stats -f "PASS,." solenopsis_combined.Basicfilters.vcf >solenopsis_combined.Basicfilters.vcf.stats.txt

bcftools stats -f "PASS,." solenopsis_combined.GATKfilters.vcf.gz >solenopsis_combined.GATKfilters.vcf.stats.txt
```

I can then `grep` these files all at once using the wildcard symbol and see their SNP numbers. 
```
grep 'number of SNPs:' *stats.txt
```
