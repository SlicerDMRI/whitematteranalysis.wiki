Welcome to the whitematteranalysis wiki!

# Running the Clustering Pipeline

Brief Outline of Steps

**wm_registermultisubject.py**

* Runs a multisubject unbiased group registration of tractography. 
* This is used to create the atlas and is typically used on the control subject data.

**wm_cluster_atlas.py**

* Runs clustering of tractography for multiple subjects to create an atlas.  Clusters can be viewed in Slicer following this step.

**wm_label_from_atlas.py**

* Labels tractography for single cases according to the multi-subject cluster representation created in step 2
* This code registers the atlas to the subject for comparison.

Additional command: **wm_cluster_subject.py** 
	
* Clusters tractography from a single subject
* This is not commonly used.  It is generally used for experimenting with one subject.
