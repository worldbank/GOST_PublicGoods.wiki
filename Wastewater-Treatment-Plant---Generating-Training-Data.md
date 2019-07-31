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



_last updated by Charles Fox on 31st July 2019_