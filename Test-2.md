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

Our next step is to trim our files. For this we will be using skewer version . I will start by going to my home directory and making a new directory 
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

I first need to go back to my home directory and make a new directory for this section.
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

I next have to load bwa and samtools using spack. Our bwa file will give us our sorted.bam file which gives us our sorted data. Spack samtools has the version 8.4.1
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

