# Getting Started...

Make sure to first install the Geometric Attributes plugin for QGIS which is explained in detail [here](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/wiki/Installation). To use the Geometric Attributes toolbox, it is important that the dataset is in a projected coordinate system (e.g. UTM) in order to properly analyze geometry. 

If you require any additional help, please do not hestiate to ask.                         

## Download Example Dataset

For this example, we will use the Congo River dataset available for download [here](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/KZDJEL) that was shown in the original [article](https://www.researchgate.net/profile/Bjoern_Nyberg/publication/279520204_Geometric_Attribute_and_Shape_Characterization_of_Modern_Depositional_Elements_A_Quantitative_GIS_Method_for_Empirical_Analysis/links/56f2aa1408ae354d162af6be/Geometric-Attribute-and-Shape-Characterization-of-Modern-Depositional-Elements-A-Quantitative-GIS-Method-for-Empirical-Analysis.pdf). This dataset contains two files, 1) the 'Congo Bars' that maps the extent of 2164 mid channel bars as individual polygons, and 2) the 'Congo River' that shows the delineation of the multi-threaded Congo River. 

Once downloaded, drag and drop the contents within the QGIS map.

##  Polygon Geometries

This tutorial will show a few steps needed to derive geometrical information from polygons. To use rasters datasets to define centerlines then check out these [tools](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/wiki/Raster-Tools).

### 1. River Polygon Centerlines

To analyze the centerlines and all possible paths from start to endpoint along the Congo River polygon, we will use the 'All' function within the Centerlines tool. For the different centerline options, please check out this [link](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/wiki/Polygon-Tools#centerlines). For now, we will use the following options:

    1. Polygons -> CongoRiver
    2. Centerlines -> All
    3. Trim Iterations -> 0.0
    4. Simplify Vertex Spacing -> 0.0
    5. Densify Vertex Spacing - 250.0

***_Note - This step may take some time to complete. If it takes to long, consider using the simplify vertex spacing and/or reduce the densify vertex spacing!_***

The last parameter in this tool will create an additional vertex every 250 meters (map units) to increase the resolution/accuracy of the centerline calculations. A simplify vertex spacing can also be used to simplify the geometry in certain locations, if it is super complex and the additional vertices create computational processes.

Based on the output from the tool, visualize the change in distance along the Congo River by following these steps:

    1. Right click -> properties
    2. Symbology -> Graduated
    3. Value -> Distance
    4. Classify

### 2. Mid-Channel Bar Centerlines

For the mid-channel bars of along the Congo River, we are not interested in defining multiple centerlines for each polygon. For this reason we will use the following paramters.

    1. Polygons -> CongoBars
    2. Centerlines -> Centerlines
    3. Trim Iterations -> 0.0
    4. Simplify Vertex Spacing -> 0.0
    5. Densify Vertex Spacing - 250.0

***

### 3. Directional Centerlines

If you examine the 'Distance' field assigned to the centerlines of each Mid-Channel bar, you will notice that there is no order (e.g. increasing or decreasing upstream along the Congo River). To fix this issue, we will use the centerline distance along the Congo River in step #1 to correct the Mid-channel bar distances. To do this, open the 'Directional Centerline' tool found under the Lines Tool and use the following parameters:

    1. Centerlines -> Mid-channel bar Centerlines
    2. Direction -> Congo River Centerlines

Hopefully, you will now see that the centerlines distances of each mid-channel bar are increasing in the same direction! 

![Media2 (1)](https://user-images.githubusercontent.com/37108459/179213806-20d5aaca-fef4-425e-ad09-783996c772b3.gif)

***

### 4. Geometric Attributes
Once we have the centerlines, we can start to define geometrical attributes along those centerlines (e.g., width, centerline deviation, etc...). To accomplish this we will use the 'Geometric Attributes' tool found under the Polygon tools option. Use the following options:

    1. Polygons -> CongoBars
    2. Centerlines -> Congo Bars Centerlines
    3. Samples -> 100

We will keep the rest of the parameters to their default values. In this case, we will sample 100 perpendicular lines at an even spacing for each mid-channel bar. If you want to have an equal spaced samples by distance, then click the 'Sample By Distance' option. You should notice that several perpendicular lines have been created. If you examine the attribute table, there are several new fields including the 'Diff' field which will show how much the right width value differs from the left, which can be used in a quality control aspect to delete erronous measurements.

***_Note - The fast compute option is quicker and will measure width as simply the closest distance from each centerline point to the polygon edge times 2._***

***