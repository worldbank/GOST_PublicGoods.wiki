RESOURCES: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Bangladesh%20-%20LandSat%20Processing

The objective of this analysis was to map the change in land cover around the Padma Bridge area of Bangladesh, from 2009 to present. The output of this script is a .gif file, or series of .gif files, that show the land cover change visually - though it would not be hard to quantify the change mathematically by using zonal statistics type operations on each subsequent tif file. 

The analytical process is summarized below: 

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Bangladesh%20-%20LandSat%20Processing/LandSat%20Imagery%20Processing.png)

Although tools for automatically downloading LandSat scenes do exist (See: Google Earth Engine, others) this script starts from raw tarballs downloaded from the USGS' Earth Explorer site (https://earthexplorer.usgs.gov/). I used LandSat Level-2 imagery corrected for 'top of atmosphere' reflectance. This means the user DOES NOT have to make adjustments to the imagery beyond RGB histogram balancing.

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Bangladesh%20-%20LandSat%20Processing/Earth%20Explorer.JPG)

**Step 1 - Tarball Unzipper**

Imagery downloaded from this site for your AOI will come in a tarball format. Thus, Step 1 involves the unzipping of these tarballs into their original file formats, which are collections of .tifs. This process requires very little user customization, beyond ensuring that: 
- all tarballs are placed in one destination folder
- no tarballs are manually unzipped / edited before the script is run. 

Thereafter, the user will be left with a folder containing nested sub-folders, each of which contains several .tif files, one for each band of the LandSat sensor, plus various additional helpful files like the Quality Assurance (QA) band .tif and the metadata and readme files. 

**Step 2 - Raster Processor**

There are various threshold / variables that can be user customized throughout this script, most of which are made explicit in the main function, ProcessImage. Important ones include: 
- max_cloud - the maximum percentage of cloud cover, as defined by the QA band, which the user will accept in an image. If exceeded, the image is discarded
- matching - boolean. If set to True, this will balance the histogram of each band to that of the reference image. 
- max_perc - percentile of values to keep when downscaling the raw imagery values to 8-bit, for the purposes of making JPG format images. 

_last updated by Charlesfox1 on 17th July 2019_