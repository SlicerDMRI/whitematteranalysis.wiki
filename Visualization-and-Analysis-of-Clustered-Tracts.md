### Visualization
* Load output clustered_tracts.mrml file into Slicer.
* The output clusters are vtkPolyData format and could be viewed with other programs that support vtk.

### Organization/Labeling
* Organize atlas clusters into labeled regions of interest for your study in the Models module of Slicer.
* Click "include fibers" to see tracts in the interface.
* Right click or Ctrl-click to add a Hierarchy Node, and use drag and drop to add tracts into the hierarchy.
* (Pick Tracts is an alternative but does not yet support hierarchy creation.)

### Measurement
* The Fiber Tract Measurements module takes as input the MRML file with the hierarchy, and outputs measured values in each structure of the hierarchy. (somewhat under construction)
