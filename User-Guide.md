# Tools
The tools available in the Geometric Attributes plugin are seperated into three different categories of Linestring, Polygon and Raster tools. Each toolbox is designed to create centerlines and define attributes along centerlines to describe geometries of features (e.g. width, sinuosity, adjacency). These tools are:

[Line Tools](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/wiki/Line-Tools) - Linestring tools including directional centerline, sinuosity and tortuosity.

[Polygon Tools](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/wiki/Polygon-Tools) - Polygon tools including centerlines, adjacency and geometric attributes (width and deviation). 

[Raster Tools](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/wiki/Raster-Tools) - Raster tools including centerline creation, transects and thresholding.

# User Guide

Make sure to first install the Geometric Attributes plugin for QGIS which is explained in detail [here](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/wiki/Installation). To use the Geometric Attributes toolbox, it is important that the dataset is in a projected coordinate system (e.g. UTM) in order to properly analyze the geometry. 

If you require any additional help, please do not hestiate to ask.    

***_Note - This user guide is a work in progress and currently only available for the polygon tools. For a more complete user guide and additional background, please refer to the old user guide as well available [here](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/blob/master/Datasets/README.pdf)._***                     

## Download Example Dataset

For this example, we will use the Congo River dataset available for download [here](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/KZDJEL) that was shown in the original [article](https://www.researchgate.net/profile/Bjoern_Nyberg/publication/279520204_Geometric_Attribute_and_Shape_Characterization_of_Modern_Depositional_Elements_A_Quantitative_GIS_Method_for_Empirical_Analysis/links/56f2aa1408ae354d162af6be/Geometric-Attribute-and-Shape-Characterization-of-Modern-Depositional-Elements-A-Quantitative-GIS-Method-for-Empirical-Analysis.pdf). This dataset contains two files, 1) the 'Congo Bars' that maps the extent of 2164 mid channel bars as individual polygons, and 2) the 'Congo River' that shows the delineation of the multi-threaded Congo River. 

Once downloaded, drag and drop the contents within the QGIS map.

##  Polygon Geometries

This tutorial will show a few steps needed to derive geometrical information from polygons. To use rasters datasets to define centerlines then check out these [tools](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/wiki/Raster-Tools). 

### 1. River Polygon Tools

To analyze the centerlines and all possible paths from start to endpoint along the Congo River polygon, we will use the 'All' function within the 'Centerlines' tool found under the Polygons tab. For the different centerline options, please check out this [link](https://github.com/BjornNyberg/Geometric-Attributes-Toolbox/wiki/Polygon-Tools#centerlines). For now, we will use the following options:

    1. Polygons -> CongoRiver
    2. Centerlines -> All
    3. Trim Iterations -> 0.0
    4. Simplify Vertex Spacing -> 0.0
    5. Densify Vertex Spacing - 250.0

***_Note - This step may take some time to complete. If it takes too long, consider using the simplify vertex spacing and/or reduce the densify vertex spacing!_***

https://user-images.githubusercontent.com/37108459/233858545-66bf4d72-9ee3-4ff8-9151-dfd023ec92c5.mp4

The last parameter in this tool will create an additional vertex every 250 meters (map units) to increase the resolution/accuracy of the centerline calculations. A simplify vertex spacing can also be used to simplify the geometry in certain locations, if it is super complex and the additional vertices create computational processes.

Based on the output from the tool, visualize the change in distance along the Congo River by following these steps:

    1. Right click -> properties
    2. Symbology -> Graduated
    3. Value -> Distance
    4. Classify


https://user-images.githubusercontent.com/37108459/233859213-2dda1347-458d-4ba1-8f50-c750096eb580.mp4


### 2. Mid-Channel Bar Centerlines

For the mid-channel bars of along the Congo River, we are not interested in defining multiple centerlines for each polygon. For this reason we will use the following paramters.

    1. Polygons -> CongoBars
    2. Centerlines -> Centerlines
    3. Trim Iterations -> 0.0
    4. Simplify Vertex Spacing -> 0.0
    5. Densify Vertex Spacing - 250.0

Optional - Change the Simplify and Densify parameters to check how this impacts the resulting centerline definition!


https://user-images.githubusercontent.com/37108459/233858653-fb7695cb-c15f-4a0b-9e7e-616f980c3ac4.mp4


***

### 3. Directional Centerlines

If you examine the 'Distance' field assigned to the centerlines of each Mid-Channel bar, you will notice that there is no order related to the river channel (e.g. increasing or decreasing upstream along the Congo River). To fix this issue, we will use the centerline distance along the Congo River in step #1 to correct the Mid-channel bar distances. To do this, open the 'Directional Centerline' tool found under the Lines Tool and use the following parameters:

    1. Centerlines -> Mid-channel bar Centerlines
    2. Direction -> Congo River Centerlines

Hopefully, you will now see that the centerlines distances of each mid-channel bar are increasing in the same direction! 

https://user-images.githubusercontent.com/37108459/233858752-a743f1a3-49e9-4ffa-9259-aa1d7f9b72d0.mp4

***

### 4. Geometric Attributes
Once we have the centerlines, we can start to define geometrical attributes along those centerlines (e.g., width, centerline deviation, etc...). To accomplish this we will use the 'Geometric Attributes' tool found under the Polygon tools option. Use the following options:

    1. Polygons -> CongoBars
    2. Centerlines -> Congo Bars Centerlines
    3. Samples -> 100

We will keep the rest of the parameters to their default values. In this case, we will sample 100 perpendicular lines at an even spacing for each mid-channel bar. If you want to have an equal spaced samples by distance, then click the 'Sample By Distance' option. You should notice that several perpendicular lines have been created in the output.

Examine the attribute table, you will notice that there are several new fields including the 'Diff' field which will show how much the right width value is similar to the left, which can be used to quality control the measurements. There are also two other fields, 'WidthL' and 'WidthR' that will show the absolute value of each measurement. 

***_Note - The fast compute option is quicker and will measure width as simply the closest distance from each centerline point to the polygon edge times 2._***


https://user-images.githubusercontent.com/37108459/233858793-c56b1731-79f6-4f79-b573-432e4b901024.mp4



***
### 5. Quality Control
Creating perpendicular lines to the centerline to measure width and other parameters may create errenous values depending on the accuracy of the original centerline. While increasing the accuracy of the centerline would be ideal by creating a more dense vertex spacing, this may not be computationally reasonable. Another way is to simply delete those values that are likely wrong by using a threshold on the 'Diff' field. Here we will use the following steps:

    1. Right click -> Attributes Table
    2. Left Click -> Select features using an expression
    3. In the blank box type ->  "Diff" < 95
    4. Left Click -> Select Features
    5. Left Click -> Toggle editing mode
    6. Left Click -> Delete selected features
    7. Left Click -> 'Toggle editing mode' and save your edits

We have improved our geometrical analyses by removing any perpendicular width measurement that differs by more than 5% between the left and right side of the centerline. 

https://user-images.githubusercontent.com/37108459/233858892-77471ad7-2f2e-43cf-b79f-991e516de8c2.mp4

### 6. Shape Analysis

Once we have defined the centerline and geometrical attributes of the mid-channel bars, we can define the shape of each features as either 1) ellipical/rectangular, 2) sinuous and 3) cresentric with either a linear, asymmetrical or symmetrical pattern to yield 9 possible classes. 

![image](https://user-images.githubusercontent.com/37108459/233854744-3753e082-9a68-45fc-b18b-5c2344f2e17c.png)

Use the 'Shape Analysis' tool found under the Polygons toolbox and use the following parameters.

    1. Polygons -> CongoBars
    2. Geometric Attributes -> Congo Bars Geometric Attributes

The results show the mid-channel bars as a new polygon shapefile. Examine the new attribute table and you will notice a new field called 'Shape' that will show the geometry of shape the of the feature. 


https://user-images.githubusercontent.com/37108459/233858839-010eec05-54fb-44c4-b075-13908e978f4a.mp4

### 7. Adjacency

The adjacency tool will show which polygon features are connected to which feature and the length of the perimeter shared between those two polygons. Use the 'Adjacency' tool found under the Polygons toolbox and use the following parameters.

    1. Polygons -> Shape (dervied from step #4)
    2. Field -> Shape
    3. Tolerance -> 1.0
    4. Calculate Shared Perimeter

The resulting attribute table of the output will contain an ORIG_ID field that indicated the ID used for the polygon. The 'Adjacent' will populate all the ORIG_IDs that are the current polygon has intersected sperated by a comma field. Lastly, the attributes table will contain one field for each unique field in the 'Shape' parameter showing the length shared between the current polygon and that field. This may be useful to identify for example, how long does the current polygon share a border with an ellipictal assymetrical mid-channel bar? 

***_Note - A tolerance is needed to create an intersected region between the two adjacent polygons. The shared perimeter between two polygon is thus an estimate calculated based on the intersected length of the polygons divided by two._***

https://user-images.githubusercontent.com/37108459/233858896-5c259e9a-b45c-4415-b19f-334221d32fa3.mp4

##  Linestring Tools

## Raster Tools




