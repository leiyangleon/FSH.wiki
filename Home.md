# **Welcome to the FSH wiki!**

![](https://github.com/leiyangleon/FSH/blob/master/preview.jpg)

This Forest Stand Height (FSH) Python software performs the automated forest height inversion and mosaicking from spaceborne repeat-pass L-band HV-pol InSAR correlation magnitude data (e.g. JAXA’s ALOS-1/2, and the future NASA-ISRO’s NISAR) that have been pre-processed by JPL’s ROI_PAC and/or ISCE programs.

This GitHub repository consists of [Python 2 version of source code](https://github.com/leiyangleon/FSH/blob/dev/scripts/), [Python 3 version of the scripts](https://github.com/leiyangleon/FSH/blob/dev/scripts_Py3/), [scripts for ISCE preprocessing](https://github.com/leiyangleon/FSH/blob/dev/ISCE_processing_scripts/), [user's manual](https://github.com/leiyangleon/FSH/blob/dev/docs), [license file](https://github.com/leiyangleon/FSH/blob/dev/LICENSE), three test example folders with [one for ROI_PAC products](https://github.com/leiyangleon/FSH/blob/dev/docs/test_example_ROIPAC.md), [one for ISCE's insarApp products](https://github.com/leiyangleon/FSH/blob/dev/docs/test_example_ISCE_insarApp.md) and [one for ISCE's stripmapApp products](https://github.com/leiyangleon/FSH/blob/dev/docs/test_example_ISCE_stripmapApp.md), as well as an illustration of the [sample FSH mosaic map](https://github.com/leiyangleon/FSH/blob/dev/preview.jpg).

The current version of the software can handle both ALOS-1 (processed by ROI_PAC or ISCE), ALOS-2 (processed by ISCE) data, as well as the future NISAR data (as long as pre-processed using ISCE).

Please follow the [manual](https://github.com/leiyangleon/FSH/blob/dev/docs/README.md) (which is self-explanatory) to install the per-requisite Python packages as well as the FSH software, and understand the basic workflows.

This software is simple to use and efficient in creating the FSH mosaic maps because once the InSAR data are pre-processed by ROI_PAC/ISCE and organized as detailed in the manual and the test example folders, **_only two command lines are involved to automatically perform the forest height inversion and mosaicking task (one command for FSH inversion and the other one for FSH mosaicking)_**.