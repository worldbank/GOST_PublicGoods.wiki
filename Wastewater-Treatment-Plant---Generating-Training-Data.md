**Resources**

This article refers to this set of scripts: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/WWTP%20-%20Image%20Download%20and%20Chipping

The installation and running of the TensorFlow process was done in accordance with this excellent guide, and will not be repeated here: 
https://github.com/EdjeElectronics/TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Objects-Windows-10

**Inputs**

* Set of Areas of interest over which you want to procure image chips
* GBDX subscription is necessary for this analysis

**Objectives**

In this analysis, we trained a Google TensorFlow Object Detection classifier to identify waste water treatment plants in GBDX imagery. This guide covers ONLY the generation of image chips. 

**Process**

* Step 1 - This is a modification / functionalization of the standard process for searching GBDX for satellite imagery (see this guide for more details: https://github.com/worldbank/GOST_PublicGoods/wiki/GBDX-Satellite-Imagery-Search-Process)
* Step 2 - Here, we employ some interesting techniques to generate many image chips from a single .tif file. In essence, we massively increase the size of our training dataset by rotating, mirroring and otherwise distorting the raw .tifs.

**Step 1**

The interesting thing about this script is possibly the first cell. In this cell, we iterate through 'points_list' - a pandas DataFrame of all of the AOIs we are interested in, expressed as shapely point objects. For each point of interest, we first determine the appropriate UTM zone. Then, we randomly distort the point slightly before generating a square buffer around it (500 - 700 meters in 'radius'). This ensures that we get both different 'zoom levels', and we prevent the point of interest always appearing within the center of the image:

```
# Create blank list for AOIs
AOI_list = []
bboxx_list = []

# Iterate through all objects in shapefile
for r in range(0, len(points_list)):   

    # define AOI object
    AOI_point = points_list['geometry'].loc[r]
    AOI_gdf = points_list.loc[r:r]

    # Project to UTM zone, buffer each point 
    EPSG = 32700-round((45+AOI_point.y)/90,0)*100+round((183+AOI_point.x)/6,0)
    AOI_gdf = AOI_gdf.to_crs({'init' :'epsg:%d' % EPSG})
    
    # Generate random buffer size 
    buff_size = np.random.random_integers(low = 500, high = 700, size = 1)
    
    # buffer point, randomly adjust it
    l = AOI_gdf['geometry'].loc[r].buffer(buff_size[0], cap_style = 3)
    new_x = l.centroid.x + np.random.random_integers(low = 200, high = 500, size = 1)*np.random.random_integers(low = -1, high = 0, size = 1)
    new_y = l.centroid.y + np.random.random_integers(low = 200, high = 500, size = 1)*np.random.random_integers(low = -1, high = 0, size = 1)
    new = Point(new_x, new_y)
    new = new.buffer(buff_size[0], cap_style = 3)
    l = box(min(l.bounds[0],new.bounds[0]),
            min(l.bounds[1],new.bounds[1]),
            max(l.bounds[2],new.bounds[2]),
            max(l.bounds[3],new.bounds[3]))
    AOI_gdf['geometry'] = l
    
    # Reproject to WGS84
    AOI_gdf = AOI_gdf.to_crs(WGS84)

    # add AOI to list of AOIs
    AOI = AOI_gdf.geometry.loc[r]
    AOI_list.append(AOI)
    
    # Create bboxx - the square shaped box which will always contain the AOI.
    bboxx = []
    for coord in range(0,len(AOI.bounds)): 
        bboxx.append(AOI.bounds[coord])
    
    # add bboxx to list of AOIs
    bboxx_list.append(bboxx)
```
As per the standard GBDX search process, users are invited to determine their categorical image discard parameters:
```
cutoff_cloud_cover = 0   # images with CC over this threshold discarded
cutoff_overlap = 100     # images with AOI overlap below this threshold discarded. [N.b.: keep small if AOI large.]
cutoff_date_upper = '10-Oct-18'  # images newer than this date discarded
cutoff_date_lower = '10-Oct-14'  # images older than this date discarded\
cutoff_nadir = 25 # Images at nadir angles greater than threshold discarded
cutoff_pan_res = 1 # Images below this resolution discarded
accepted_bands = ['PAN_MS1','PAN_MS1_MS2','PAN'] #  Images with any other band entry discarded
acceptable_sensors = ['WORLDVIEW03_VNIR', 'WORLDVIEW02']
```

... and their ranking parameters / preference weights:

```
optimal = {
    'optimal_date' : '10-Oct-18', # Optimal date (enter as dd-mmm-yy)
    'optimal_pan_res' : 0.1, # Optimal pan resolution, metres
    'optimal_nadir' : 0 # optimal image angle. 0 = vertical
}

# Define continuous image ranking preference weights. Must sum to 1.
# If user cares more about scenes being contemporaneous, up 'date' weighting at expense of other categories. 

pref_weights = {
    'cloud_cover': 0.3,
    'overlap':0,
    'date': 0.1,
    'nadir': 0.2,
    'resolution': 0.4
    }
```
For more information on why setting these carefully is important, check the main GBDX search guide. 

The final interesting thing to note about this script is that it is set up to perform the GBDX search and rank operation on multiple AOIs in loop format. For that, we define a function Main that calls the sub-functions SearchUnordered, CategoricalScreen, ImageRank and OutputBuilder for each AOI. Keen-eyed readers will note that the parameters defined above for categorical screening and image ranking find their way into the script via the CategoricalScreen and ImageRank functions. 

```
def Main(AOI, i, keep, pointz): 
    
    print(AOI.centroid)
    
    # Run search on Area of Interest (AOI). Passes in AOI in Well Known Text format (wkt)
    records = SearchUnordered(AOI.wkt, 'DigitalGlobeAcquisition', count = 10, cloud_cover = 25)

    # Create list object of all catalog IDs returned in search
    ids = [r['properties']['attributes']['catalogID'] for r in records]
    
    # Generate matching scene .csv
    out = ImageList(ids)
    
    # Apply categorical screen
    out1stcut = CategoricalScreen(out)
    
    # Continuously Rank remaining images
    out2ndcut = ImageRank(out1stcut, optimal, pref_weights)
    
    # Add Point ID column
    out2ndcut['Point'] = pointz[i-1]
    out2ndcut['AOI_ID'] = i
    out2ndcut['AOI_WKT'] = AOI_list[i-1]
    
    # Clean Output
    finals = OutputBuilder(out2ndcut, keep) 
    
    # Append results to scene_list
    scene_list.append(finals)
```

Step 1 concludes by ordering to IDAHO any missing (not yet uploaded) images, and then downloading the image chips accordingly. 

Note that the script will not download any images twice (i.e. once a file with that filename exists in the destination folder, it will skip that image if re-run). It will also skip any images that return an error, allowing the user to brew a well earned cuppa: 

```
        if curFile in files:
            print('file already exists, skipping download: %s' % curFile)
            pass
        else:
            print('downloading: %s' % curFile)
            try:
                curTasks.downloadImage(catID, a, boundingBox=cWKT.bounds, imgChipSize = 100000)
            except:
                print('cannot download image: %s' % curFile)
                pass
```

**Step 2 - TIF to JPEG**

This script could equally be split into two steps. Both are essential for the machine learning process. 

Firstly, the script takes the .tifs downloaded in Step 1, projects them to a CRS measured in meters, and then generates .jpeg files of them. Several sub-processes are also accomplished here, including byte scaling to unsigned int-8, and normalization to the 97% percentile of values. 

It is then assumed that the user goes and tags up their newly created .jpeg images using a piece of software like LabelImg. 

[LabelImg Github](https://github.com/tzutalin/labelImg)

[LabelImg Download Link](https://www.dropbox.com/speedbump/tq7zfrcwl44vxan/?content_link=https%3A%2F%2Fuc5f5e77906488e800b195a8e368.dl.dropboxusercontent.com%2Fcd%2F0%2Fget%2FAlw8-mtc_DFVE4-P0sLvJkAXy69xBMRuMyWzwFm-SGe7nakfYrPXXzAow8nBDDokEvXd4LyDCZ9vTH-kbQHPzgDvSUKbFaWBJ9gr-tOEdAB04w%2Ffile%3Fdl%3D1%23&hmac=ADxpH-xVbrOqi78ZaRPfPyyhvld7RkL54nRyD6CPuJGzgA)

By following the steps for the TensorFlow guide, users will be able to tag up all of their .jpeg'd images. At that point, the second set of tools in Step 2 can be run, which improve the training data set by a factor of 6 by rotating images through 90, 180 and 270 degrees, and by flipping them on their axes. Don't worry - the tools also handle the corresponding .xml creation and manipulation automatically. 

Finally, the script concludes with a useful util block which randomly assigns jpeg and xml pairs to the test / train folders that the user specifies. This can of course be run separately to all of the other processes, but it is a useful randomization /copying tool.

Once you have turbocharged your training dataset with these tools, you are ready to continue on with the TensorFlow guide [here](https://github.com/EdjeElectronics/TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Objects-Windows-10)

_last updated by Charles Fox on 31st July 2019_