## Downloading a Pre-provided Fiber clustering Atlas

Please see instructions here: 
https://github.com/SlicerDMRI/ORG-Atlases#2-download-the-org-atlas-for-subject-specific-tractography-parcellation


<!--- The command for downloading a pre-provided atlas is list below. To get more information on any command, run it with the --help flag as follows:

```
wm_NAME_OF_SCRIPT.py --help
```

The output file(s) will be created in the output directory you specify. The output directory you specify will be created for you if it does not exist.

**wm_download_anatomically_curated_atlas.py**
* A parameter ''-atlas'' needs to be specified for choosing which atlas to be downloaded. 
* One tractography registration atlas and one fiber clustering atlas will be downloaded.
* A ''cluster_hemisphere_location.txt'' file will be downloaded. This file provides if each cluster is commissural or hemispheric.
* A ''TractAnatomicalProfile.csv'' file will be downloaded. This fibe provides the tract anatomical profile (TAP) of each fiber cluster that is the set of Freesurfer regions through which the cluster passed.
* Multiple mrml files (such as T_AF.mrml, T_CST.mrml, T_ILF.mrml, etc.) will be downloaded if the requested atlas is anatomically curated. For an uncurated atlas, there will not be such mrml files. 
```
wm_download_anatomically_curated_atlas.py -atlas ORG-800FC-100HCP atlas_output_folder
``` --->