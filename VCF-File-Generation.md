These steps were carried out by Hannah Kania.

# Associated Data and Scripts.
* See directory [here](https://github.com/hkania/Cheiro_analyses_2024/tree/main/vcf_generation).
* See scripts [here](https://github.com/hkania/Cheiro_analyses_2024/tree/main/vcf_generation/scripts).
  * See below for descriptions of the scripts and implementation.
* See path overview [here](https://github.com/hkania/Cheiro_analyses_2024/tree/main/paths).
  * Paths are relative to the Duke Compute Cluster.
  * Uses metadata, fastq, results, reference_genome

# Workflow
## Here is the basic workflow for running the `00_geno_submit_` scripts.

1. `00_geno_submit_` script: runner script. Submit using bash command. This script will run through a series of listed samples and generate individual VCF files. It calls upon the `01_ind-geno_runner.sh` script, outlined below.
2. `01_ind-geno_runner.sh` script: the runner script called by `00_geno_submit_` scripts. This script calls various other scripts to run a series of steps that culminate in a final, filtered VCF file per sample.
* Note: some of these scripts call upon a conda environment `mapping_calling`. The .yml file for generating the same environment can be found at the main repository under vcf_generation/environment.
 
* 2a. `bam1_align.sh` script: aligns RADseq fastq to the specified reference genome. 
* 2b. `bam2_sort.sh` script: sorts the resulting BAM file.
* 2c. `bam3_filter.sh` script: filters the sorted BAM file.
* 2d. `bam4_dedup.sh` script: de-duplicated the filtered BAM file.
* 2e. `bam5_realign.sh` script: realigns the BAM file to fix any issues with indels or structural vairants.
* 2f. `/conversion/bam_selectregions.sh` script: selects regions to exclude due to non-autosomal status. This step is skipped as we do not have that information for the cheiro reference genome.
* 2g. `/qc/qc_bam.sh` script: generates statistics of the BAM file.
* 2h. Disregard, this script is for merging only which should be performed outside of the script on the duplicated BAM files for next steps.
    * See [Next Steps](https://github.com/hkania/Cheiro_analyses_2024/wiki/Next-Steps) page for more information.
* 2i. `gatk1_vardisc.sh` script: variant discovery on sorted, filtered, deduped, and realigned BAM files. Results in intermediate gvcf files.
* 2j. `gatk2_jointgeno.sh` script: performs genotyping on BAM files. Still performed on individual genotyping. Results in VCF files.
* 2k. `/qc/qc_vcf.sh` script: generates statistics on VCF file.
* 2l. `/filtering/filterVCF_FS6.sh` script: filters VCF files, resulting in FS6 filtered VCF files. 
    * Note: final VCF files can be found at this path `/datacommons/yoderlab/users/hkania/cheiro/results/geno/final/` with suffix `.FS6.vcf.gz`.


### Everything below here will need to be carried out as next steps!


3. Comprehensive individual VCF file stats. 
  * These steps will need to be carried out as simple bash commands.
  * See [Next Steps](https://github.com/hkania/Cheiro_analyses_2024/wiki/Next-Steps) page for more information.
4. `/joint_genotyping/scripts/00_joint_geno_submit.sh` script: submission script for joint genotyping once all individual VCF files are generated. Submits the `02_joint-geno_runner.sh` script which calls upon the below scripts to complete steps for joint genotyping.
* 4a. `/2_gatk/gatk2_jointgeno.sh` script: joint genotyping by scaffold
* 4b. `/2_gatk/gatk3_mergevcfs.sh` script: merge genotyping by scaffold
* 4c. `03_filterVCF_FS6_runner.sh` script: filtering steps
  * See [Next Steps](https://github.com/hkania/Cheiro_analyses_2024/wiki/Next-Steps) page for more information.
5. Downstream analyses on VCF files.
  * See [Next Steps](https://github.com/hkania/Cheiro_analyses_2024/wiki/Next-Steps) page for more information.

# Considerations
Built from lessons learned while working with existing scripts courtesy of Jelmer W. Poelstra
* Be careful of where the variable directories are pointing.
* When possible, be explicit in variable calling within scripts to avoid incongruences between the submission script and the running script.
* Run the script step by step on one or two individuals prior to running the whole script on an individual to check how each step interacts with one another.
* Use up-to-date software and have the /bin available so any user can access the software. Or make a conda environment that can be easily replicated with a .yml