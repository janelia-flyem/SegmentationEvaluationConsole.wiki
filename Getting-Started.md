To launch the application, point the web browser to dist/application.html or have access to a web server that will serve the dist folder at root level.

This application provides views of data already computed by one of the services available in [DVIDSparkServices](https://github.com/janelia-flyem/DVIDSparkServices).  Please consult that site for more information about the segmentation evaluation service and the stats used.

To access this data, one can upload as a file or from [DVID](https://github.com/janelia-flyem/dvid) which is a data API for accessing large 3D image data.  Data computed by DVIDSparkServices will be stored into DVID on a specific server at version UUID.  See below.

![Picture](https://raw.githubusercontent.com/janelia-flyem/SegmentationEvaluationConsole/master/tutorial/loadfile.png)

![Picture](https://raw.githubusercontent.com/janelia-flyem/SegmentationEvaluationConsole/master/tutorial/loaddialog.png)

![Picture](https://raw.githubusercontent.com/janelia-flyem/SegmentationEvaluationConsole/master/tutorial/selectexperiment.png)

There may be multiple comparison experiments stored at a given DVID dataset version.  This would indicate that multiple segmentation evaluations were run at a given version of the dataset.  For instance, one could imagine running evaluation multiple times as the ground truth changes over time.