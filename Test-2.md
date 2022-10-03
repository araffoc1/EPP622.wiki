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

From here I will load fastqc and then I will run fastqc on all the samples with the following command, ```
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
-- 3' end adapter sequence (-x):	AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG
-- maximum error ratio allowed (-r):	0.100
-- maximum indel error ratio allowed (-d):	0.030
-- mean quality threshold (-Q):		30
-- minimum read length allowed after trimming (-l):	95
-- file format (-f):		Sanger/Illumina 1.8+ FASTQ (auto detected)
-- minimum overlap length for adapter detection (-k):	3
-- number of concurrent threads (-t):	2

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

Our next step is to 

