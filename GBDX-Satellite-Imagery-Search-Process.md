**Resources**

This page refers to the Jupyter Notebooks here: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/GBDX%20-%20Satelite%20Imagery%20Search

**Objective**

These scripts aim to search Maxar / DigitalGlobe's GBDX Archive (https://www.digitalglobe.com/products/gbdx) for high quality, 25cm resolution satellite imagery which intersects one or more Areas of Interest (AOIs). In some places, this archive stretches back decades. New images can be ordered up to IDAHO, the digitized 'staging area' for GBDX imagery, and then downloaded OR operated upon using a GBDX task. 

Please note that an active subscription to GBDX is required for use. Contact Benjamin Stewart or Keith Garrett of GOST to find out more. 

**Process**

The following diagram summarises the workflow:

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/GBDX%20-%20Satelite%20Imagery%20Search/GBDX%20Satellite%20Imagery%20Search.png)

In short, there are two bodies of variables which need to be customized by a new user: 
* Categorical Screening Parameters - these parameters are the 

```
# Define categorical search parameters
cutoff_cloud_cover = 2   # images with CC over this threshold discarded
cutoff_overlap = 0     # images with AOI overlap below this threshold discarded. [N.b.: keep small if AOI large.]
cutoff_date_upper = '1-Jan-19'  # images newer than this date discarded
cutoff_date_lower = '1-Jan-07'  # images older than this date discarded\
cutoff_nadir = 30 # Images at nadir angles greater than threshold discarded
cutoff_pan_res = 1 # Images below this resolution discarded
accepted_bands = ['PAN_MS1','PAN_MS1_MS2'] #  Images with any other band entry discarded
```