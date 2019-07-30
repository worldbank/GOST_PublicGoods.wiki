**Resources**

This page refers to the Jupyter Notebooks here: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/GBDX%20-%20Satelite%20Imagery%20Search

This guide will specifically refer to the starter version - ImageSearch_SingleAOI.ipynb. The Multi Point and Mexico examples are iterations / customizations on this basic structure, and should be looked at after getting familiar with the SingeAOI script. 

**Objective**

These scripts aim to search Maxar / DigitalGlobe's GBDX Archive (https://www.digitalglobe.com/products/gbdx) for high quality, 25cm resolution satellite imagery which intersects one or more Areas of Interest (AOIs). In some places, this archive stretches back decades. New images can be ordered up to IDAHO, the digitized 'staging area' for GBDX imagery, and then downloaded OR operated upon using a GBDX task. 

Please note that an active subscription to GBDX is required for use. Contact Benjamin Stewart or Keith Garrett of GOST to find out more. 

**Process**

The following diagram summarises the workflow:

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/GBDX%20-%20Satelite%20Imagery%20Search/GBDX%20Satellite%20Imagery%20Search.png)

The workflow begins by downloading the metadata of all potentially overlapping images, discarding those that are not of value, and ranking the remainder in preference order as defined by the user. 

Thus, there are two bodies of variables which need to be customized by a new user: 
* Categorical Screening Parameters - these parameters control which images make it through to the ranking stage. The block of code that should be customized is reproduced below. The variable names should be self-explanatory.  

```
# Define categorical search parameters
cutoff_cloud_cover = 2   # images with Cloud cover over this threshold are discarded
cutoff_overlap = 0     # images with AOI overlap below this threshold discarded. [N.b.: keep small if AOI large.]
cutoff_date_upper = '1-Jan-19'  # images newer than this date discarded
cutoff_date_lower = '1-Jan-07'  # images older than this date discarded
cutoff_nadir = 30 # Images at nadir angles greater than threshold discarded
cutoff_pan_res = 1 # Images below this resolution discarded
accepted_bands = ['PAN_MS1','PAN_MS1_MS2'] #  Images with any other band entry discarded
```

* Ranking Parameters - retained images are ranked according to various criteria. Each image is given 'points' for how far away it is from optimal (We define the optimal resolution, date and nadir in the first bit of the ranking process). Then, we rank the images by how many points they have (points are bad - lowest total wins). 

In addition to defining the 'optimal' values for date, resolution and nadir, users are required to set their preference weights. These must sum to 1. In the example code block below, we equally weight cloud cover, overlap with the AOI, date, nadir and resolution. However, if we did not care about how recent the image was and just wanted the optically best image, we might set the date weighting lower - and redistribute its 0.2 so that all other weights had a value of 0.25, for example. The user is encouraged to think critically about the tradeoffs they are making when selecting 'good' and 'bad' images. 

```
# Define continuous image ranking preferences
optimal_date =  '1-Jan-19' # Optimal date (enter as dd-mmm-yy)
optimal_pan_res = 0.4 # Optimal pan resolution, metres
optimal_nadir = 0 # optimal image angle. 0 = vertical

# Define continuous image ranking preference weights. Must sum to 1.
# If user cares more about scenes being current, up the 'date' weighting at expense of other categories, for example.
pref_weights = {
    'cloud_cover': 0.2,
    'overlap':0.2,
    'date': 0.2,
    'nadir': 0.2,
    'resolution': 0.2
    }
```

After Steps 1 and 2 are complete, there will exist a new file 'Scene_List.csv' (generated in the block entitled 'Output image results .csv' in the Single AOI script). This is the list of ranked images which are useful for the AOI. 

There are two optional processes that can be run with this input: 

* Build composite shape from useful area WKT - This block allows for the generation of a mosaic of imagery over a large AOI. It does not need to be run in order to download imagery, it can be skipped. Running this block will generate a new field in the output pandas dataframe called 'used_scene_region_WKT'. This is the WKT description of the area of the image used when trying to build the best composite of an AOI. Sometimes, this will be zero / null - implying that other images do a better job of covering the AOI than this one. Using this new field and the images Catalog ID, the CatalogImage GBDX function (https://gbdxtools.readthedocs.io/en/latest/api_reference.html?highlight=catalogimage#catalogimage) can be called to return the raw data of the image, which can then be saved down as a .tif. 

* Imagery Ordering and Chip Download - the next two blocks help with ensuring that a given image is on IDAHO (ordering) and then downloading that image as a .tif. The curFolder variable will need to be adjusted to the location where the user wishes to save the .tif representations of the image. Bear in mind that if the image is not on IDAHO (IDAHO = 0 in the output pandas dataframe), it may take 24 hours for the image to be uploaded to IDAHO on the GBDX side before it can be accessed. 

We draw heavily on Ben Stewart's work here for the actual downloading of the image - this is contained in the GOST_GBDx_Tools library. Contact Ben to get access to this. 

N.B. if you are trying to download just the bit of the image that is used in the mosaic, then change WKT in this line to used_scene_region_WKT so that
```
        cWKT = output.AOI_WKT.iloc[i]
```
becomes:
```
        cWKT = output.used_scene_region_WKT .iloc[i]
```

_last updated by Charles Fox on July 30th 2019_