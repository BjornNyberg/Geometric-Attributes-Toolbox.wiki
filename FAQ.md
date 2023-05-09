## SAGA or GRASS tools are not working?

You may have to enable GRASS GIS extension in QGIS by opening the 'Options' button on the processing toolbox (see picture below).

![image](https://user-images.githubusercontent.com/37108459/233860696-4bf6eb74-6b08-4f39-97b1-ef929a3ca270.png)

If you are using a newer version of QGIS (3.28? +), then you need enable GRASS GIS via the plugin manager (Plugins -> manage plugins) and check GRASS GIS or SAGA provider.

![image](https://user-images.githubusercontent.com/37108459/233860709-0b7ec351-1da7-4a50-804b-200fdd562cd5.png)

## What are the different options for the Centerlines tool?

Please refer to the [user guide](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/blob/master/Datasets/README.pdf) for additional examples.
The dataset below is one example from OpenStreetMap containing one dissolve polygon representing roads of London. The centerlines tool script has the following options:

#### Centerlines
<img src="https://user-images.githubusercontent.com/37108459/99538930-ee5bb280-29ad-11eb-9dcf-21569c57c4ea.jpg" width="500">

In this case a centerline is created from one startpoint to the endpoint representing the longest shortest pathway in the polygon.

#### All Centerlines
<img src="https://user-images.githubusercontent.com/37108459/99538965-f6b3ed80-29ad-11eb-86db-f16b6977fd81.jpg" width="500">

In this case the algorithm will define all centerlines from one startpoint to one endpoint. 

#### Trim iterations
<img src="https://user-images.githubusercontent.com/37108459/99539290-55796700-29ae-11eb-8177-336cf327be69.jpg" width="500">

Trim iterations will be able to find multiple endpoints. In this example trim iterations were set at 10 but will vary depending on the complexity of your polygon (i.e. how many vertices will define a new branch).

## Failed to install segment-geospatial?

If the configure tool failed to install and you are on a windows machine with the error: 

    Error: Microsoft Visual C++ 14.0 or greater is required...
    [end of output]
    note: This error originates from a subprocess... 
    ERROR: Failed building wheel for pycocotools...
    ERROR: Could not build wheels for pycocotools...

To fix the problem attempt to install Microsoft Visual C++ 14.0 or greater using the Microsoft C++ Build tools available [here](https://visualstudio.microsoft.com/visual-cpp-build-tools/). Select the 'Desktop Development with C++' option and press install. Once installed rerun the configure tool in QGIS and segment-geospatial should be installed without any error. 

_Note - You may have to restart your computer/QGIS prior to using the configure tool after Microsoft Visual C++ installation._ 

![image](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/assets/37108459/565bde2c-16ae-4105-9e0e-3ca359bc5768)


