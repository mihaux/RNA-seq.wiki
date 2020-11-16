## Getting started

The pipeline is not automated yet. Each step needs to be launched manually. 

**Setup:** create 5 new directories (one for each step)
```
mkdir 1_quality_control 2_trimming 3_quality_control_trimmed 4_alignment 5_featureCounts
```
and copy in running and submission scripts from **/home/home02/ummz/RNA-seq/**  
(e.g run-1-qc.sh & submit-1-qc.sh for the first step)   

and create **arc_files** folder in each of these 5 directories.  

**NOTICE:** the *qsub* command should be called from the *arc_files* folder

**1. Quality control (FastQC):**  
  * modify the last line in the submission file: 
```
/path/to/running/script/run-1-qc.sh /path/to/data /path/to/results ${SGE_TASK_ID} >> /path/to/arc_files/output.$JOB_ID.txt
```
  * launch the submission file: `qsub submit-1-qc.sh`
  
**2. Trimming (Trimmomatic):**
 * create a new directory for results *processed_fastq* and 2 sub-directories within the *report* folder: *paired* and *unpaired*
 * modify the last line in the submission file:
```
/path/to/running/script/run-2-trim.sh /path/to/data /path/to/results ${SGE_TASK_ID} >> /path/to/arc_files/output.$JOB_ID.txt
```
  * launch the submission file: `qsub submit-2-trim.sh`
  * **NOTICE:** output files need to be moved to *paired* and *unpaired* folders manually once the running is finished
  
**3. Quality control after trimming (FastQC):**
  * create 2 new directories: *report* (for results) and *temp* (for intermediate files) and 2 sub-directories within it: *paired* and *unpaired*
  * modify the last line in the submission file: 
```
/path/to/running/script/run-3-qc-trim.sh /path/to/data /path/to/results ${SGE_TASK_ID} >> /path/to/arc_files/output.$JOB_ID.txt
```
  * launch the submission file: `qsub submit-3-qc-trim.sh`
  * **NOTICE:** output files need to be moved to *paired* and *unpaired* folders manually once the running is finished
  * *unpaired* files should not be used (TO BE CONFIRMED)
  
**4. Alignment (STAR & samtools & Picard tools):**
 * NOTICE: when running for the first time, follow the instruction from /home/home02/ummz/reference/README.txt (i.e. generate index first) 
 * modify the last line in the INDEX submission file: (first time running only) 
```
/path/to/running/script/run-4-index.sh /nobackup/ummz/reference/index /nobackup/ummz/reference/genome/Homo_sapiens.GRCh38.dna.primary_assembly.fa /nobackup/ummz/reference/annotation/Homo_sapiens.GRCh38.98.gtf >> /path/to/arc_files/output.$JOB_ID.txt
```
 * launch the submission file: `qsub submit-4-index.sh` (first time running only) 
 * create a new directory for results *bam*
 * modify the last line in the ALIGN submission file: 
```
/path/to/running/script/run-4-align.sh /path/to/input/files /path/to/results /nobackup/ummz/reference/index ${SGE_TASK_ID} >> /path/to/arc_files/output.$JOB_ID.txt
```
**NOTICE:** there are 3 ruuning scripts according to: 
 * single-end output from Trimmomatic: run-4-align_SE.sh 
 * paired-end (paired) output from Trimmomatic: run-4-align_PE_paired.sh
 * paired-end (unpaired) output from Trimmomatic: run-4-align_PE_unpaired.sh

 * launch the submission file: `qsub submit-4-align.sh`
 
**NOTICE:** samtools is used for indexing and is included in run-4-align

Picard is used to identify duplicate reads. It locates and tags duplicate reads in a BAM or SAM file, where duplicate reads are defined as originating from a single fragment of DNA.

**run Picard Tools using run-4-picard.sh**

**5. Reads quantification (2 software):**

**5.A. Cufflinks:**
 * modify the last line in the submission file:
 ```
/path/to/running/script/run-5-count.sh /path/to/files/bam /path/to/results /nobackup/ummz/reference/annotation/Homo_sapiens.GRCh38.98.gtf ${SGE_TASK_ID} >> /path/to/arc_files/output.$JOB_ID.txt
```
 * launch the submission file: `qsub submit-5-count.sh`

**5.B. featureCounts():**  
This step is implemented in R. The Anaconda module must be loaded and the 'r36' environment must be activated before launching step:
```
module load anaconda
source activate r36
# use 'conda env list' to see all available environments
```
There are two scripts (and two submission files consequently):
 * **run-5-featureCounts_I.R** => WITH the array concept & the 'SGE_TASK_ID' parameter (running in parallel | one output per sample)
 * **run-5-featureCounts_II.R**	=> WITHOUT the array concept & the 'SGE_TASK_ID' parameter (running one at a time | one output for all samples) | **run-5-featureCounts_FINAL.R** is a copy of this file
