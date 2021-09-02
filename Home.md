# Welcome to the Griffin wiki!

This wiki contains instructions for running a demo of Griffin on a small bam file. There are three steps which can be run independantly for the demo:
1. Filter sites
2. GC correction
3. Nucleosome profiling

To run this demo, we recommend that you use a conda environment to install the correct package versions. Testing was performed using conda 4.10.3 (installed with miniconda https://docs.conda.io/en/latest/miniconda.html).  

Instructions for initializing the conda environment. Use this conda environment for all steps.  
`conda create --name griffin_demo python=3.7.4`  
`conda activate griffin_demo`  
`pip install snakemake==5.5.4`  
`pip install pandas==1.2.4`  
`pip install scipy==1.7.1`  
`pip install pysam==0.15.4`  
`pip install pyBigWig==0.3.17`  
`pip install matplotlib==3.4.1`  
`conda install samtools=1.13`  
