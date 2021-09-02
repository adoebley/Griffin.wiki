# griffin_nucleosome_profiling  
Total time to run the griffin_nucleosome_profiling demo: ~15 minutes

1. If you haven't already activated the conda environment, activate it:  
	`conda activate griffin_demo`  

2. Copy snakemakes/griffin_nucleosome_profiling/ to a location where you would like to do the analysis (ex. a directory called run_demo):  
	`mkdir run_demo`  
	`cp -r snakemakes/griffin_nucleosome_profiling run_demo`

3. Copy the samples.GC.yaml and sites.yaml from demo/griffin_nucleosome_profiling_demo_files/config into the snakemake config folder:  
	`cp demo/griffin_nucleosome_profiling_demo_files/config/* run_demo/griffin_nucleosome_profiling/config/`  

4. If you haven't already downloaded the reference genome, download it from the link below (if you don't have wget, you can open the link in a browser), unzip it, and put it in a location of your choice (ex. Ref):  
	`wget http://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz`  
	`gunzip hg38.fa.gz`  
	`mv hg38.fa Ref/`  

5. Convert the demo cram file to bam and create an index (takes ~1 minute):  
	`samtools view -b -T Ref/hg38.fa -o demo/bam/Healthy_GSM1833219_downsampled.sorted.mini.bam demo/bam/Healthy_GSM1833219_downsampled.sorted.mini.cram`  
	`samtools index demo/bam/Healthy_GSM1833219_downsampled.sorted.mini.bam`  

6. Navigate to the scripts folder and add this folder to your path:  
	`cd scripts/`  
	`export PATH=$PATH:$PWD`  

7. Navigate to the folder with the snakefile:  
	`cd ../run_demo/griffin_nucleosome_profiling/`

8. Open the config.yaml file (run_demo/griffin_nucleosome_profiling/config/config.yaml) and update the path to the reference genome to point to the location of this file on your computer (either relative or absolute path):  
	> reference_genome: ../../Ref/hg38.fa  

9. Open the sites.yaml (run_demo/griffin_nucleosome_profiling/config/sites.yaml) and update the path to the demo sites file (if you have run the filter sites demo, you can use the path to your results instead):  
	> CTCF_demo: ../../demo/griffin_filter_sites_demo_files/expected_results/CTCF_demo.high_mapability.txt  

10. Open the samples.GC.yaml (run_demo/griffin_nucleosome_profiling/config/samples.yaml) and update the path to the demo bam file and GC correction file (if you have run the GC correction demo, you can use the path to your results instead):  
 	>samples:  
 	>  Healthy_demo:  
 	>    bam: ../../demo/bam/Healthy_GSM1833219_downsampled.sorted.mini.bam  
 	>    GC_bias: ../../demo/griffin_GC_correction_demo_files/expected_results/Healthy_demo.GC_bias.txt  

11. Run the snakemake (runtime ~1minute):  
	`snakemake -s griffin_nucleosome_profiling.snakefile -np #dry run to print a list of jobs`  
	`snakemake -s griffin_nucleosome_profiling.snakefile`  

12. The results should be nearly identical to the expected results (demo/griffin_nucleosome_profiling_demo_files/expected_results/) and plots should appear identical but there might be small differences due to the way GC correction handles unknown bases.
