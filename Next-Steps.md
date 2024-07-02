This page includes hand-off information for the next steps of the Cheiro analyses. 

## Next Steps Following Where Hannah left off on July 2, 2024

### Finish VCF file generation for samples which did not sort successfully.
* [These samples](https://github.com/hkania/Cheiro_analyses_2024/blob/main/vcf_generation/next_steps/samples_failed_sorting.txt) did not sort successfuly in step 2b of [VCF File Generation](https://github.com/hkania/Cheiro_analyses_2024/wiki/VCF-File-Generation)
* The task will be to finish VCF file generation for these samples.
  * Either run the entire VCF pipeline through submitting [00_geno_submit_nodups.sh](https://github.com/hkania/Cheiro_analyses_2024/blob/main/vcf_generation/scripts/geno/00_geno_submit_nodups.sh) with new IDS_FILE_ALL specified.
  * OR run the VCF pipeline with adding the mapping flag (M) in getopts [00_geno_submit_nodups.sh](https://github.com/hkania/Cheiro_analyses_2024/blob/main/vcf_generation/scripts/geno/00_geno_submit_nodups.sh) with new IDS_FILE_ALL specified.
    * **In either case, make sure to edit the directories to point to the correct ones being used. They match those on the cluster, but you may need permission from Hannah to run them as-is.**

* The respective slurm outputs can be found here. They provide information about where the VCF pipelines aborted.


### Merge duplicate samples
* There were some individuals with duplicated samples from different rounds of RADseq sequencing.
* The cheiro individual names can be found [here](metadata/double_samplenames.txt).
* The specific run names can be found [here](metadata/full_dup_names.txt).
* The task is to merge the resulting bam files, listed [here](https://github.com/hkania/Cheiro_analyses_2024/blob/main/vcf_generation/next_steps/dup_bams_need_merged.txt), based on which individual they came from.
  * Path to BAMs on DCC: `/datacommons/yoderlab/users/hkania/cheiro/results/bam/final/`
* You will need samtools, either as a conda environment (can use mapping_calling) or as a module on the DCC.
* The command should be `samtools merge -rf` followed by all the BAM files for that individual cheiro

### Comprehensive individual VCF file stats. (Same as step 3 under [VCF File Generation](https://github.com/hkania/Cheiro_analyses_2024/wiki/VCF-File-Generation))
* These steps will need to be carried out as simple bash commands. Should be done after all individual VCF files are generated.
* Commands should be performed within the respective folders. You may need permission from Hannah to access.
* Commands
  * `cat *meandepth* > cheiro_meanDepth.txt` in `/datacommons/yoderlab/users/hkania/cheiro/results/geno/qc/bam`
  * `cat *FS6*idepth | grep -v "INDV" > cheiro_idepth.txt` in `/datacommons/yoderlab/users/hkania/cheiro/results/geno/qc/vcf_ind/vcftools`

### Joint Genotyping (Same as step 4 under [VCF File Generation](https://github.com/hkania/Cheiro_analyses_2024/wiki/VCF-File-Generation))
* These scripts have not been updated. They will need to be updated to run on the DCC or on a respective cluster.
* 4. `/joint_genotyping/scripts/00_joint_geno_submit.sh` script: submission script for joint genotyping once all individual VCF files are generated. Submits the `02_joint-geno_runner.sh` script which calls upon the below scripts to complete steps for joint genotyping.
* 4a. `/2_gatk/gatk2_jointgeno.sh` script: joint genotyping by scaffold
* 4b. `/2_gatk/gatk3_mergevcfs.sh` script: merge genotyping by scaffold
* 4c. `03_filterVCF_FS6_runner.sh` script: filtering steps

### Downstream analyses on VCF files.
* You should now be able to perform downstream analyses such as phylogenetics on the resulting VCF files.