First install 3D Slicer from www.slicer.org.

### Visualization
* Load output clustered_tracts.mrml file into Slicer. This will load all clusters into the scene.
* The output clusters are vtkPolyData format and could be viewed with other programs that support vtk.
* The percentage of each fiber bundle (cluster) that is visible is controlled by the SubsamplingRatio in the MRML file. If you would like to change this for all tracts at once, the easiest way is to edit the MRML file in a text editor. (Note: the total number of fibers displayed is calculated according to the parameter -mrml_fibers SHOWNFIBERSINSLICER of wm_cluster_atlas.py. This is used to determine an appropriate SubsamplingRatio.)
* Another complementary and useful way to visualize atlas clusters is by running wm_quality_control_tractography.py on the atlas output directory to create html pages displaying all clusters.

### Organization/Labeling
* Organize atlas clusters into labeled regions of interest for your study in the Models module of Slicer.
* Click "include fibers" to see tracts in the interface.
* Right click or Ctrl-click to add a Hierarchy Node, and use drag and drop to add tracts into the hierarchy.
* Save your hierarchy by saving the scene in Slicer. This will produce a MRML file.
* (Pick Tracts is an alternative but does not yet support hierarchy creation.)

### Measurement
* The Fiber Tract Scalar Measurements module takes as input the MRML file with the hierarchy, and outputs measured values in each structure of the hierarchy. It can also simply measure all fiber files in a directory.
* The output of the Fiber Tract Scalar Measurements module is a comma-separated or tab-separated file that can be viewed in Excel or any other spreadsheet program.
* To measure automatically from all fiber clusters in a directory:
```
cli=SLICER_SUPERBUILD_PATH/Slicer-build/lib/Slicer-4.5/cli-modules/FiberTractMeasurements
inputdir=PATH_OF_FIBER_CLUSTERS
outputtxt=PATH_OF_FIBER_CLUSTERS/measurements.txt
$cli --inputtype Fibers_File_Folder --inputdirectory $inputdir --outputfile $outputtxt --format Column_Hierarchy --separator Tab 
```
* To run this module from the command line by launching using the environment of Slicer to make sure all libraries are found (this example uses a nightly version of Slicer on linux):
```
~/software/Slicer-nightlies/Slicer-4.4.0-2015-10-26-linux-amd64/Slicer --launch ~/software/Slicer-nightlies/Slicer-4.4.0-2015-10-26-linux-amd64/lib/Slicer-4.4/cli-modules/FiberTractMeasurements -f Column_Hierarchy -i  Fibers_File_Folder --inputdirectory 1T_fw_subjID_clean_reg_reg --outputfile 1T_fw_subjID_clean_reg_reg.csv
```

* To measure using a fiber hierarchy (for example to combine corpus subregions together and correctly measure their mean FA):
```
/opt/quarantine/slicer/nightly/build/lib/Slicer-4.5/cli-modules/FiberTractMeasurements --outputfile /projects/saba/SCZsubtype_classification_project/file_FibersHierarchy2.csv --inputdirectory /projects/saba/SCZsubtype_classification_project/wma_output_new/ApplyAtlasToNewSubjects/ClusterByHemisphere/S015/tracts_commissural/ --fiberHierarchy /projects/saba/SCZsubtype_classification_project/wma_output_new/ApplyAtlasToNewSubjects/ClusterByHemisphere/S015/tracts_commissural/clustered_tracts_mod2.mrml#vtkMRMLModelHierarchyNode1 -i Fibers_Hierarchy --separator Tab
```
* To find the node ID of the hierarchy node to use for measurement using the --fibersHierarchy parameter, you can use the grep command on the mrml file to get the node ID:
``` 
grep -i corpus_callosum ./clustered_tracts_mod2.mrml | cut -d ' ' -f 3
```
* Please note these commands must be edited for your location of Slicer and your data.

* Slicer4 Fiber Bundle Selection and Scalar Measurements Tutorial: https://www.slicer.org/slicerWiki/index.php/Documentation/4.5/Training#Fiber_Bundle_Selection_and_Scalar_Measurements
* Tractography selection and measurements in command line interface (CLI) mode: http://slicerdmri.github.io/docs/tutorials/CLITutorial.pdf
* Usage from CLI with whitematteranalysis: https://github.com/SlicerDMRI/whitematteranalysis/wiki/Visualization-and-Analysis-of-Clustered-Tracts

### Data quality control
* To ensure all measurements have the same header (same variables measured) and to test subject clustering success and report possible outliers:
```
wm_quality_control_cluster_measurements.py measurement_directory
```
* At this stage, any datasets failing the clustering pipeline can be detected. For less strict outlier detection:
```
wm_quality_control_cluster_measurements.py measurement_directory -outlier_std 3
```

### Data export
* To export data measured by Slicer into one Excel-readable file containing data from all subjects:

```
wm_statistics_export_data.py measurement_directory subject_IDs.xlsx output.txt -m tensor1.FractionalAnisotropy tensor1.Trace
```

### Creation and visualization of atlas image data

* This step can provide a sum image (proportional to group average image) in the group atlas space.
* This is useful for visualizing atlas tracts with images, for publications and for anatomical reference when creating tract hierarchies.
* Only images in each subject's DWI/DTI space should be used (such as FA or b0/baseline images).
* Load all affine and non-rigid transforms (in ITK format) from the groupwise tractography registration (`wm_registermultisubject_faster.py` step).
* Load each subject-specific structural volume (either FA or baseline).
* Apply and harden each subject transform to subject-specific volumes in Slicer (see [Transforms Module documentation](http://wiki.slicer.org/slicerWiki/index.php/Documentation/Nightly/Modules/Transforms))

#### To create an average brain volume:
* Open the `Cast Scalar Volume` module in Slicer.
* Select the first subject volume as input.
* Under `Output Volume`, select `Create New Volume As...`, and enter `Atlas Average`
* For `Output Type`, select `Double`.
* Click `Apply`.
* Open the `Simple Filters` Slicer module (note: requires SimpleITK, which is available by default in release and nightly builds, but may not be available if your Slicer was built from source).
* For the first `Input Volume` selector, choose the *second* subject volume.
* For the second `Input Volume` selector, choose `Atlas Average`.
* For the `Output Volume` selector, choose `Atlas Average`.
* Click `Apply`.
* Now select the third subject volume with the first `Input Volume` selector, and `Apply`; select the forth subject volume, `Apply`, etc. Continue until all subject volumes have been added.