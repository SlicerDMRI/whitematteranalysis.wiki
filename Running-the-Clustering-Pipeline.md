## Running the Clustering Pipeline

The following scripts are located in the whitematteranalysis/bin directory. 

To get more information on any script, run it with the --help flag as follows:

```
python ~/software/whitematteranalysis/bin/wm_NAME_OF_SCRIPT.py --help
```

**wm_quality_control_tractography.py**

* First step in the pipeline to check tractography files for errors.
* Outputs rendered images of each subject and information about fiber length distributions.
* Input fiber tracts must be in vtkPolyData format, in either .vtk or .vtp files.
* Example command to perform quality control on all files in the input_tractography directory:
```
python ~/software/whitematteranalysis/bin/wm_quality_control_tractography.py 
input_tractography/ qc_output/
```

**wm_registermultisubject.py**

* Runs a multisubject unbiased group registration of tractography. 
* This is used before clustering the atlas and is typically used on the control subject data.
* Example command to use 12 processors:

```
python ~/software/whitematteranalysis/bin/wm_register_multisubject.py 
-l 80 -j 12 -f 1000 ~/data/controls/test_reg_l80_f1000_j12_controls_sym 
-midsag_symmetric
```
**wm_cluster_atlas.py**

* Runs clustering of tractography for multiple subjects to create an atlas.  Clusters can be viewed in Slicer following this step.
* This step analyzes a subset of fibers from each subject to determine common structures in the population.
* The parameters used will affect the overall run time and depend on the fiber length distribution, number of fibers per subject, and total number of fibers in the whole population. You can find this information using the quality control script.
* Example command, where length 80mm is for UKF two-tensor tractography in adults (try e.g. 40mm for single tensor tracts, which are shorter overall).
```
python ~/software/whitematteranalysis/bin/wm_cluster_atlas.py 
-l 80 -f 10000 -nystrom_sample 5000 -k 400 -j 6 
~/data/registered_input/ atlas_controls_l80_f10000_n5000_k400_j6
```

**wm_label_from_atlas.py**

* Labels tractography for single cases according to the cluster atlas.
* This code can register the atlas to the subject (-reg).
* This step should be run for each subject in the full dataset to be analyzed.

**wm_separate_clusters_by_hemisphere.py**

* If bilateral clustering was performed, run this after labeling a subject to separate clusters into right and left hemispheres.

Additional command: **wm_cluster_subject.py** 
	
* Clusters tractography from a single subject
* This is not commonly used.  It is generally used for experimenting with one subject.

## Help

* In order to use any of the commands, “python” must be entered first
* Commands can be entered from anywhere, but the entire path to the file must be used. 
In most cases, the required command is something like 

``python   path_to_script   path_to_input_directory   path_to_output_directory``

* The output file(s) will be created in the output directory you specify. Generally, the directory will be created for you if it does not exist.

* Clustering commands can be found in the bin directory of whitematteranalysis:

``whitematteranalysis/bin/``

* To get the help menu for any of the scripts: Enter “python” then space, then the full path to the script, followed by “-h”.  This can be run from any directory.  
Example: 

``% python whitematteranalysis/bin/wm_register_multisubject.py –h``

Thank you to Julie Marie Stamm for her help writing these instructions.