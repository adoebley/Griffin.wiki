# griffin_GC_correction
Total time to run griffin_GC_correction: ~45 minutes

1. If you haven't already activated the conda environment, activate it:  
	`conda activate griffin_demo`

2. Copy snakemakes/griffin_GC_correction/ to a location where you would like to do the analysis (ex. a directory called run_demo):  
	`mkdir run_demo`  
	`cp -r snakemakes/griffin_GC_correction run_demo`  

3. Copy the samples.yaml from demo/griffin_GC_correction_demo_files/config into the snakemake config folder:  
	`cp demo/griffin_GC_correction_demo_files/config/samples.yaml run_demo/griffin_GC_correction/config/`

4. Download the reference genome from the link below (if you don't have wget, you can open the link in a browser), unzip it, and put it in a location of your choice (ex. Ref):  
	`wget http://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz`  
	`gunzip hg38.fa.gz`  
	`mv hg38.fa Ref/`  

5. Convert the demo cram file to bam and create an index (takes ~1 minute):  
	`samtools view -b -T Ref/hg38.fa -o demo/bam/Healthy_GSM1833219_downsampled.sorted.mini.bam demo/bam/Healthy_GSM1833219_downsampled.sorted.mini.cram`  
	`samtools index demo/bam/Healthy_GSM1833219_downsampled.sorted.mini.bam`  

6. Navigate to the scripts folder and add this folder to your path:  
	`cd scripts/`  
	`export PATH=$PATH:$PWD`  

7. Navigate to the folder with the snakefile  
	`cd ../run_demo/griffin_GC_correction/`

8. Open the config.yaml file (run_demo/griffin_GC_correction/config/config.yaml) and update the paths to the reference files to point to the location of these files on your computer (either relative or absolute path):  
	> reference_genome: ../../Ref/hg38.fa  
	> chrom_sizes: ../../Ref/hg38.standard.chrom.sizes  
	> mapable_regions: ../../Ref/repeat_masker.mapable.k50.Umap.hg38.bedGraph  
	> genome_GC_frequency: ../../Ref/genome_GC_frequency  

9. Open the samples.yaml (run_demo/griffin_GC_correction/config/samples.yaml) and update the path to the demo bam file:  
	> Healthy_demo: ../../demo/bam/Healthy_GSM1833219_downsampled.sorted.mini.bam

10. If you do not want the snakemake to use 8 CPUs, open the cluster_slurm.yaml (run_demo/griffin_GC_correction/config/cluster_slurm.yaml) and edit the ncpus parameter (line 18) for the GC_counts step (other parameters in this file are not used unless launching to a slurm cluster). Increasing the CPUs will parallelize genomic regions to make the analysis run faster, as long as your computer has the CPUs available. 

11. Run the snakemake (expected runtime 30 minutes - 8 cores):  
	`snakemake -s griffin_GC_correction.snakefile -np #dry run to print a list of jobs`  
	`snakemake -s griffin_GC_correction.snakefile`  

12. The outputs should be very similar to the expected outputs (plots should appear identical) but there might be small differences due to the way the GC correction handles unknown bases.  
