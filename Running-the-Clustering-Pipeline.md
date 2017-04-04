## Running the Clustering Pipeline

The commands for running the clustering pipeline are listed below in bold text with a brief explanation of their use. To get more information on any command, run it with the --help flag as follows:

```
wm_NAME_OF_SCRIPT.py --help
```
The output file(s) will be created in the output directory you specify. The output directory you specify will be created for you if it does not exist.

### Initial data quality control
This step is important to check that all subjects' tractography data has been created the same way (same data stored), that the gradient directions in the input DWI files that produced the tractography were okay (visual inspection of tract anatomy to verify correct appearance), and that in general the tractography dataset is ready to proceed to the next step. In addition, this command is useful to visually and quantitatively inspect any directory of tractography, such as the output from creating a cluster atlas.

**wm_quality_control_tractography.py**

* First step in the pipeline to check tractography files for errors.
* Outputs rendered images of each subject (each tractography file in input directory) and information about fiber length distributions and data fields stored along the tracts.
* Input fiber tracts must be in vtkPolyData format, in either .vtk or .vtp files.
* Example command to perform quality control on all files in the input_tractography directory:
```
wm_quality_control_tractography.py input_tractography/ qc_output/
```

### Commands to create a cluster atlas
The following steps create a model of common white matter structures in a population. Registration and clustering use random fiber samples to enable analysis of relatively large datasets. The final output is a fiber cluster atlas. This atlas model can then be applied to cluster all fibers from individual datasets for further quantitative and/or visual analyses.

**wm_register_multisubject_faster.py**

* Runs a multisubject unbiased group registration of tractography. 
* This is used before clustering the atlas and can be used on all data (for a large multi-subject atlas), on selected control data, or on representative data from the population (e.g. controls and/or patient datasets evenly distributed over the age range or selected using other criteria for the study).
* This command can run affine or nonrigid (b-spline) registration. (Always run affine first. Running nonrigid afterwards with the affine output as input will often produce the best results but is not essential.)
* Command options include -l (minimum length) option and the -f (fibers per subject).
* The number of processors used should be less than or equal to the number of subjects, because at each iteration the method multiprocesses over subjects. For 5 subjects it's good to use 5 processors, while for 100 subjects it's good to use a number of processors that can evenly divide the 100 subjects such as 10 or 20.
* Example command to use 12 processors (this is a good number if there are 12 subjects being registered):

```
wm_register_multisubject_faster.py -l 20 -j 12 -f 20000 
-midsag_symmetric -mode affine input_tractography/ registered_tractography/
```
**wm_cluster_atlas.py**

* Runs clustering of tractography for multiple subjects to create an atlas.  Clusters can be viewed in Slicer following this step.
* This step analyzes a subset of fibers from each subject to determine common structures in the population.
* The parameters used will affect the overall run time and depend on the fiber length distribution, number of fibers per subject, and total number of fibers in the whole population. You can find this information using the quality control script.
* With multi-fiber tractography data, the number of clusters can range from 400 to over 1000, depending on how finely the white matter is to be divided. Try for example 400 and 650, and inspect the output to see which clustering is better for your analysis purposes.
* The number of fibers per subject is an important parameter. Try for a total of at least 100,000-200,000 fibers total across subjects, or more if outlier removal iterations are to be used. (So for example, with 10 subjects, if each subject has 10,000 fibers sampled as input, then there is a total of 100,000 fibers. If 500 clusters are requested, then on average each subject can contribute 20 fibers to each cluster.)
* Check the output pdf: subjects_per_cluster_hist.pdf. This is the histogram of how many subjects are present in each cluster. If the parameters have been set reasonably, most clusters will contain fibers from all subjects.
* We recommend visualizing the output clusters using the tractography quality control command wm_quality_control_tractography.py.
* Example clustering command, where length 40-80mm is reasonable for UKF two-tensor tractography in adults (try 40mm or lower for single tensor tracts, which are shorter overall).
```
wm_cluster_atlas.py -l 40 -f 10000 
-nystrom_sample 2500 -k 400 -j 6 
registered_tractography/output_tractography/ atlas_output_l80_f10000_n2500_k400_j6/
```

### Commands to apply the atlas to a new subject
In this step, a subject is first registered to the atlas. Note that if the subject was already registered as part of a group (if all subjects were used in the atlas) then it does not need to be registered again. After ensuring the subject data is in the atlas coordinate system, then all input fibers from the subject are clustered according to the atlas.

**wm_register_to_atlas_new.py**
* This code registers a single subject to the registration_atlas.vtk that was created by multisubject registration.
* This should be run before clustering from the atlas (unless you want the output in subject space--in that case, see below -reg parameter).
* This command can run affine or nonrigid (b-spline) registration. (Always run affine first. Running nonrigid afterwards with the affine output as input will often produce the best results but is not essential.) 

**wm_cluster_from_atlas.py**

* Clusters tractography for single cases according to the cluster atlas.
* This code can (optionally) register the atlas to the subject space (-reg). [currently not supported]
* This step should be run for each subject in the full dataset to be analyzed.

**wm_separate_clusters_by_hemisphere.py**

* If bilateral clustering was performed, run this after labeling a subject to separate clusters into right and left hemispheres.

### Commands to test and access the output:

**wm_extract_cluster.py**

* Extract a single cluster from all subjects, into a new directory.
* This is useful to then run the wm_quality_control in the new directory to compare this cluster across all subjects.
* It is also useful when you would like to measure from just this one cluster, across subjects.
* This command prepends the subject ID to each cluster filename (subject_ID_cluster_number.vtp)
* For example, to extract cluster 170 from all subjects, who were clustered in subdirectories of the all_subjects_clusters directory, and to output the extracted clusters into the new directory cluster_170:
```
wm_extract_cluster.py 170 all_subjects_clusters cluster_170
```
Additional command: **wm_cluster_subject.py** 
	
* Clusters tractography from a single subject
* This is not commonly used.  It is generally used for experimenting with one subject.


Please see instructions for **data analysis and visualization** here:
https://github.com/ljod/whitematteranalysis/wiki/Visualization-and-Analysis-of-Clustered-Tracts

### Commands to do endpoint analysis:
The endpoint analysis allows users to find fiber clusters according to its endpoints. This needs the users to provide information about the brain parcellation, such as freesurfer cortical parcellation and fMRI functional areas, as format of label map. The method will compare the cluster's endpoints to each region in the label map and then identify the clusters that are robustly connected to a region-of-interest across multiple subjects.
   
**wm_harden_transform.py**
* This script will apply a transform in itk format to a vtk polydata (tractography) file.
* Use this command to transform fiber clusters from the atlas space to DWI space (individual subject space), to then be able to compare the fiber tract endpoints with subject-specific brain regions.
* This requires that the label map defining the brain regions has been registered to the DWI data. For example if using Freesurfer, the parcellation and its corresponding T1/T2 must be aligned to the DWI data. 
* To transform fiber clusters to subject space, multiple transforms may be needed if both affine and nonrigid registrations were conducted when generating the atlas. (If this is the case, be sure to work backward by first applying the inverse of the nonrigid transform followed by the inverse of the affine transform.) 
* -i needs to be specified for inverse transform to invert the transform files (XX.tfm) generated from the atlas registration. (Note these transforms registered the individual subject data into atlas space, so to reverse the process the inverse transforms are needed.)
```
wm_harden_transform.py subject_cluster_folder output_transformed_cluster_folder -t registered_tractography/output_tractography/itk_txform_SUBID.tfm -i
```

**wm_measure_endpoint_overlap.py**

* Computes overlap of each fiber cluster's endpoints to the regions in the label map. This will give a percentage per cluster per region, which shows how many endpoints of the cluster touch the region. 
* This can measure multiple subjects at the same time.

```
wm_measure_endpoint_overlap.py all_subject_fiber_clusters_folder all_subject_label_map_folder output_measurement_result_folder path_to_FiberEndPointFromLabelMap
```

**wm_extract_clusters_by_endpoints.py**

* Extract fiber clusters that connect to a region-of-interest.
* First, you need to define a percentage threshold (-p) to decide if a cluster connects the region-of-interest in individual subject. For example, cluster C has 10% endpoints connect to the region-of-interest R; if the percentage threshold is 20%, C and R will be considered as disconnected. 
* Then, you need to define a subject number threshold (-s) to decide if a cluster connects the region-of-interest robustly across multiple subjects. For example, for a dataset of 50 subjects, cluster C connects to the region R in 45 subjects under the percentage threshold 20%; if the subject number threshold is 48, C and R will be considered as disconnected in the population.
* The output will be the clusters that pass the two thresholds.  
* The script will generate mrml files to view the extracted clusters for each subject, if -fc_folder is specified. 

```
wm_extract_clusters_by_endpoints.py output_measurement_result_folder -p PERCENTAGE_THRESHOLD -s SUBJECT_NUMBER_THRESHOLD -fc_folder FIBER_CLUSTER_FOLDER

```


## Help

* Test input data to try running the commands can be found within the test directory:

``whitematteranalysis/test/test_data``

* The source code of the clustering commands can be found in the bin directory of whitematteranalysis:

``whitematteranalysis/bin/``

Thank you to Julie Marie Stamm for her help writing these instructions.