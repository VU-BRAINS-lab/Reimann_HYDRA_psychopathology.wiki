### Cluster Performance, Gaussian Mixture Modeling (GMM), and Data Prep
1. Identify optimal number of clusters found within the general psychopathology scores calculated in [here](EvaluatingClusterPerformance.py).

2.  Employ [Gaussian Mixture Modeling (GMM)](https://github.com/VU-BRAINS-lab/Reimann_HYDRA/blob/main/GMMDataPrep.Rmd) to cluster general psychopathology data points into groups based on their probability of belonging to different components (with the optimal number of components determined in step above). Results determined control and patient statuses. 

3. Prepare the features and covariates for HYDRA analysis as described [here](https://github.com/VU-BRAINS-lab/Reimann_HYDRA/blob/main/GMMDataPrep.Rmd). 

### HYDRA Analysis
1. Download MatLab scripts from [this wiki](https://github.com/evarol/HYDRA). This wiki includes necessary steps and instructions for running HYDRA

2. When data is finished processing, use Adjusted Rand Index (ARI) to determine the most stable number of clusters (Highest ARI).


### Data Prep and Analyses
1. Use [HYDRA_DataPrep.Rmd](https://github.com/VU-BRAINS-lab/Reimann_HYDRA_psychopathology/blob/main/HYDRA_DataPrep.Rmd) to merge in cluster assignments from Hydra, as well as bifactor scores.

2. Use [HYDRA_MainAnalyses.Rmd](https://github.com/VU-BRAINS-lab/Reimann_HYDRA_psychopathology/blob/main/HYDRA_MainAnalyses.Rmd) to analyze group differences among the clusters 

3. Sensitivity Analyses

* Use [HYDRA_Sens_Brain.Rmd](https://github.com/VU-BRAINS-lab/Reimann_HYDRA_psychopathology/blob/main/HYDRA_Sens_Brain.Rmd) to analyze group differences among the clusters while adjusting for varying brain metrics 

* Use [HYDRA_Sens_Income.Rmd](https://github.com/VU-BRAINS-lab/Reimann_HYDRA_psychopathology/blob/main/HYDRA_Sens_Income.Rmd) to analyze group differences among the clusters while adjusting for household income. 

* Use [HYDRA_Sens_MaternalEd.Rmd](https://github.com/VU-BRAINS-lab/Reimann_HYDRA_psychopathology/blob/main/HYDRA_Sens_MaternalEd.Rmd) to analyze group differences among the clusters while adjusting for maternal education.

