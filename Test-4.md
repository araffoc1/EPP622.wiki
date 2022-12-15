# **Mapping Reads Using Star**

I first have to login into ISAAC using `ssh`
```
ssh araffoc1@login.isaac.utk.edu
```
I will be prompted to put in our password and then duo security.

I can then move into the project directory for this class, then into the analysis folder to then create a new directory with my username.
```
cd /lustre/isaac/proj/UTK0208/test4/analysis
mkdir araffoc1
cd araffoc1
```
Once I am in my test directory, I can make a directory that I can map files using star.
```
mkdir 2_star
cd 2_star
```
I then have to soft link the raw fastq files to this directory so that I can map them.
```
ln -s /lustre/isaac/proj/UTK0208/test4/raw_data/*.fastq .
ls -lh
```

In order to continue on with mapping, I need an indexed genome. In this case the genome has already been indexed and I can find it at
```
/lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_gtf_idx
```

From here I have to create a nano file that I can add SBATCH information.
```
nano star.qsh
```

```
#!/bin/bash
#SBATCH -J star-map
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 02:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=araffoc1@vols.utk.edu

module load star

time \
for fq in *fastq
do
sample=$(basename $fq ".fastq")
STAR \
--genomeDir /lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_gtf_idx \
--runThreadN 8 \
--readFilesIn $fq \
--outFileNamePrefix ${sample}. \
--outSAMtype BAM SortedByCoordinate \
--quantMode GeneCounts
done
```
Now I can tell the system to run this file and it will send me an email when it is done. I can check on its progress by using `squeue`
```
sbatch star.qsh

squeue -u araffoc1
```

Once that is done running, there are specifics that I need to look for in a certain file. I will use one file as an example, and for every other file that I use, I will just change the file name, but the steps are the same to find the information.
```
cat Badami_LB_400CH_Clone14.Log.final.out
```

In this file, there is quite a bit of information from our mapped read. I can just scroll through and look for the specific information that is asked of us for this test and it is clearly labeled as percentages. I will put this information in an excel table as asked. Some information that is wanted is # of reads, % uniquely mapped reads, % of reads mapped to multiple loci, and so on.

I also need to look at information for specific genes that Dr. Staton asked for and for this I look specifically at that gene by using the following code. I just change the gene name for the 4 different genes that she asked for. The information is inserted in the excel table.
```
grep 'Prupe.6G364900' *.ReadsPerGene.out.tab
```

# **Mapping Reads Using Salmon**

I have to go back one directory so that I can create a new directory for this portion.
```
cd ../
mkdir 3_salmon
cd 3_salmon
```
I have to soft link the files again to this directory.
```
ln -s /lustre/isaac/proj/UTK0208/test4/raw_data/*.fastq .
ls -lh
```

I have to now make a nano text file so that I can input my SBATCH information so that I can map the reads.
```
nano salmon.qsh
```
I this nano file I can add the following SBATCH information
```
#!/bin/bash
#SBATCH -J salmon
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 02:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=araffoc1@vols.utk.edu

time \
for fq in *fastq
do
sample=$(basename $fq ".fastq")
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
quant \
-i ../../../../rnaseq/raw_data/salmon_transcripts_index/ \
-l A \
-r ${fq} \
--validateMappings \
-o ${sample} \
--threads 4
done
```

This is all the required information for the salmon to run and map the files. From here I can use the following code to run the script in the nano file:
```
sbatch salmon.qsh
```

I will receive an email when the job is done and then I can continue on with the analysis of the files. 

Once I know that the job is finished, there is now specific information that I need to get from the files. The code below shows what I did for one file and for the others, I just change the file name and look for the information. Below the command is using grep to find  specific information that Dr. Staton wanted in the table, the rest of the information that she was searching for I just replaced in between the '_' marks right after grep like number of mappings discarded because of alignment score, mapping rate, etc.
```
grep 'Number of mappings discarded because of alignment score' Badami_LB_400CH_Clone14/logs/salmon_quant.log
```

I then have to look at the specific genes that Dr. Staton is interested in. I will use the following command to look at the specific genes and their values. I will change the gene name and the sample name for each to get the unique values. This is an example for one gene with one sample file.
```
grep 'Prupe.6G364900.1' Badami_LB_400CH_Clone14/quant.sf
```

# **Comparing STAR and Salmon Reads**

I will use the following commands from my salmon directory to compare percentage of uniquely mapped reads and the time it took for STAR and Salmon to run. I will then look at my information and determine which transcript of genes with more than one was dominant. 
```
grep 'Mapping rate' slurm*
grep 'Uniquely mapped reads %' ../2_star/*Log.final.out

grep "^real" slurm*
grep "^real" ../2_star/slurm*
```
