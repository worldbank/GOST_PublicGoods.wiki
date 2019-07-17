RESOURCES: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Bangladesh%20-%20LandSat%20Processing

The objective of this analysis was to map the change in land cover around the Padma Bridge area of Bangladesh, from 2009 to present. The output of this script is a .gif file, or series of .gif files, that show the land cover change visually - though it would not be hard to quantify the change mathematically by using zonal statistics type operations on each subsequent tif file. 

The analytical process is summarized below: 

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Bangladesh%20-%20LandSat%20Processing/LandSat%20Imagery%20Processing.png)

Although tools for automatically downloading LandSat scenes do exist (See: Google Earth Engine, others) this script starts from raw tarballs downloaded from the USGS' Earth Explorer site (https://earthexplorer.usgs.gov/). I used LandSat Level-2 imagery corrected for 'top of atmosphere' reflectance. This means the user DOES NOT have to make adjustments to the imagery beyond RGB histogram balancing.

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Bangladesh%20-%20LandSat%20Processing/Earth%20Explorer.JPG)

Imagery downloaded from this site for your AOI will come in a tarball format. Thus, Step 1 involves the unzipping of these tarballs into their original file formats, which are collections of .tifs

_last updated by Charlesfox1 on 17th July 2019_