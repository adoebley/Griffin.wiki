# griffin_filter_sites 
Total time to run this step: 10-15 minutes

1. If you haven't already activated the conda environment, activate it:  
	`conda activate griffin_demo`

2. Copy snakemakes/griffin_filter_sites/ to a location where you would like to do the analysis (ex. a directory called run_demo):  
	`mkdir run_demo`  
	`cp -r snakemakes/griffin_filter_sites run_demo`  

3. Copy the sites.yaml from demo/griffin_filter_sites_demo_files/config into the snakemake config folder:  
	`cp demo/griffin_filter_sites_demo_files/config/sites.yaml run_demo/griffin_filter_sites/config/`

4. Download the mapability track (1.2gb) from the link below (if you don't have wget, you can open the link in a browser) and put it in a location of your choice (ex. Ref):  
	`wget https://hgdownload.soe.ucsc.edu/gbdb/hg38/hoffmanMappability/k50.Umap.MultiTrackMappability.bw`  
	`mv k50.Umap.MultiTrackMappability.bw Ref/`  

5. Navigate to the scripts folder and add it to your path:  
	`cd scripts/`  
	`export PATH=$PATH:$PWD`

6. Navigate to the folder with the snakefile:  
	`cd ../run_demo/griffin_filter_sites/`  

7. Open the config.yaml file (run_demo/griffin_filter_sites/config/config.yaml) and update the paths to the reference files to point to the location of these files on your computer (either relative or absolute path):  
> mapability_track: ../../Ref/k50.Umap.MultiTrackMappability.bw<p>

8. Open the sites.yaml (run_demo/griffin_filter_sites/config/sites.yaml) and update the path to the demo sites file:   
> CTCF_demo: ../../demo/griffin_filter_sites_demo_files/input/CTCF.hg38.2000demo.txt  

9. Run the snakemake (expected runtime 11 seconds):  
	`snakemake -s griffin_filter_sites.snakefile -np #dry run to print a list of jobs`  
	`snakemake -s griffin_filter_sites.snakefile`  

10. The expected outputs are 1000 high mapability sites and 1000 low mapability sites (see: `demo/griffin_filter_sites_demo_files/expected_results/`).