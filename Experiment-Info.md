After loading the data, the top navbar will contain information about the experiment being evaluated.

![Picture](https://raw.githubusercontent.com/janelia-flyem/SegmentationEvaluationConsole/master/tutorial/jobinfo.png)

This row contains the name of the segmentation dataset (with #UUID version) and ground truth dataset (with #UUID version).  (Note that a segmentation can be evaluated against another non-ground truth segmentation but we will use the terminology of ground truth to note which dataset is the basis for comparison).

There is also an info icon that when clicked will bring up the exact configuration file used to generate the stats using DVIDSparkServices.  

The drop-down allows a user to select between comparison types.  Traditionally, segmentation quality is evaluated over voxel space (how similar is X's voxels to Y).  This drop-down allows the user to choose different sets of points for evaluation (if computed during the evaluation).  For instance, rather than examine similarity considering all the voxels, perhaps only certain points are considered, such as skeletal/branch points of the structures.  Or in the target domain of EM connectomics, these points could be different synapses that should be grouped together to form a correct connectome.