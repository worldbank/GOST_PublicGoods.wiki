**Resources**

This article refers to the scripts posted [here](https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Yemen%20-%20GOSTnets).

**Inputs**

* ROAD NETWORK - we start from a .osm.pbf. Note that in the case of Yemen, we also hired an STC to improve the road network across the country using OpenStreetMap tools JOSM and ID Editor. 
* POPULATION LAYER - we used grided population data developed for us by WorldPop, a project run out of Southampton University

* DESTINATIONS - Dr. Kent Garber improved a version of WHO's HeRAMS database, which contained location information for several hundred Yemeni hospitals and several thousand Primary Healthcare Facilities (PHCs). 

* ELEVATION - The walking segments in this model are informed by elevation. We used NASA's SRTM3 product, in .hgt tile format, for this project. These can be downloaded [here](https://dds.cr.usgs.gov/srtm/version2_1/SRTM3/).

* OPTIONAL - ROAD CLOSURES - Part of our approach to modelling conflict was to build in the impact of conflict on road availability. The UN Logistics Cluster publishes a regular dataset on which roads are open, closed and restricted. We intersect this dataset with our own road network to reflect the impact of conflict on accessibility. 

* OPTIONAL - WARFRONTS - A key criticism / area for improvement in the V1 version of this analysis was to build in the impact of warfronts on accessibility - specifically, prevent patients from crossing warfronts to reach hospitals, instead sending them to the closest facility within their area of homogenous control. We received data on which districts were under which side's control from the WHO. 

**Objective**

The objective of this analysis was to build a model of the Yemen healthcare system, so that we can estimate national and district level access to healthcare. This is now informing outreach operations by the WHO and UNICEF in-country, who have begun to make use of this analysis.

**Methodology**

This analysis is possibly the most sophisticated implementation of the GOSTnets python library to date. There are a lot of complications applied to the base analysis to reveal additional insight: 

* Conflict - Yemen is, notoriously, the worst humanitarian situation in the World at present. Any accessibility analysis must reflect the impact conflict is having on access to healthcare. 
* Time - One ask was to compare accessibility for 2016 vs 2018. In order to do this, we needed input file version for both time periods - especially for the population, where internal displacement has resulted in large changes, and for facilities, were targeted strikes have taken some facilities offline, whilst others have been rebuilt. 
* Walking - As access to motor vehicles is also limited, a walking model had to be generated.

The labeling of the scripts reflects this - there are several extraneous steps that need to be completed outside the main process: 

* Prep A - This script was used to generate areas of homogeneous control. The output from this script is used as an input to Step 4, where we prevent movement across borders by modelling each area of homogeneous control independently (as if the rest of the country beyond that region's warfronts didn't exist - which, from a patient standpoint, may well be true). This script can be run at any time before Step 4 - Generate Results.

* Prep B - Road Closure Merge - This script merges the UN Logistics Cluster's road closure information on to our detailed GOSTnets base. This script is run after Step 3, but before the graphtool step. 

* Prep C - This script is used to resample WorldPop from 100m resolution to 1km resolution, to reduce the number of origin points to a manageable number. This can be run at any time prior to Step 3, where origins are snapped to a final network. 

* Prep D - This script only needs to be run if the user is interested in comparing two different time periods using WorldPop rasters with a non-overlapping grid. _N.B. the grids themselves should still have the same spatial resolution; this script only corrects for the offset_.

The central pillar to the analysis is the generation of the OD matrix using graphtool, a docker container for quickly running large network analyses. The scripts provided are organized around two main strands of preparation for the graphtool process: 

* Network Preparation - the diagram below illustrates the running order of the scripts to generate the road network correctly for use in graphtool. There are several extraneous / optional steps for building in components like walking, conflict, etc. 

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Yemen%20-%20GOSTnets/Graph%20Preparation.png)

* Origin Preparation - the WorldPop files also need to be prepared for use in graphtool. Again, additional steps need to be run if the intent is to analyse more than one time period, as the grids need to be aligned.

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Yemen%20-%20GOSTnets/Origins%20Preparation.PNG)

**Running the Graphtool Docker**

This process occurs entirely outside a jupyter notebook environment, and requires a fairly high powered machine with Docker installed, as well as c. 30GB of RAM assigned to that docker for general use (additionally, the more cores made available to docker, the faster it will run). This is the point at which the key file, the OD matrix .csv, is generated. This is essential for Step 4, Generate Results.

Users should follow the Docker Instructions.txt, reproduced here:

BEFORE setting up graphtool, place all required files in a folder named 'graphtool' in your workspace. The necessary files include:

GRAPH - final graph object(s). There may be more than 1 (e.g. conflict adj graph, walk graph, etc.). If so, this process will need to be re-run.
ORIGINS: The origins file (centroid of WorldPop Grid cells, snapped to the relevant graph per Step 3.)
DESTINATIONS: all destination .csvs, snapped, per Step 3.
the OD.py file
Users should carefully read through OD.py to make sure all folder paths and file names refer to their own workspace / filenames.

Thereafter, in Powershell with an active / running Docker environment, user should enter the following commands:

1.) docker pull tiagopeixoto/graph-tool

2.) Replace the path "C:/Users..." below with a path to the graphtool folder location you set up above:

docker run --name GT -p 8888:8888 -p 6006:6006 -it -v C:\Users\charl\Documents\GOST\SierraLeone\graphtool:/home/user/home -w /home/user tiagopeixoto/graph-tool bash

This will bash you into a terminal inside a virtual machine (the docker container).

If this command has an error, it is probably because the image is already running, in that case you can kill the service and start it again - this is useful if you want to map a different folder. docker kill GT - kills process docker rm GT- releases the name

3.) install the necessary libraries to run OD.py with: python -m ensurepip python -m pip install networkx shapely

4.) navigate to the correct folder using cd, run OD.py.

This will generate the OD matrix .csv fairly quickly, which can then be picked up again and worked with in Step 4: Generate results. Separate OD-matrices will need to be run when changing settings relating to: 

* conflict

* mode of travel

**Generate Results**

Two versions of this file have been provided. It is recommended that users familiarize themselves with the non-automated version first, which has a full markup, before attempting to run the automated version. 

**Extensions**

Various additional analyses have been performed on top of the base process described above (e.g. intersecting vulnerability matrix information with accessibility results; calculating per-facility population catchments at various time thresholds). We include two such scripts in this repository: 

* Extension A - Deprivation Graphs: devised for Laura Lloyd-Braff of the WHO, this workbook identifies the top 30 districts, by head of isolated population, for a given medical service. This essentially generates a 'hit list' of districts for investment to reduce deprivation, against various different types of human suffering. 

* Extension B - Extension B - Catchment by Clinic - This analysis is very similar to Step 4 - Generate Results. The main difference is that we never use a min function on the OD matrix - we carry through the full OD-matrix, from each origin point to each valid destination, to the end. This allows us to calculate the 'catchment' of each destination point in terms of the origin points' populations. We work out the catchment at various different thresholds (30 mins, 1 hour, 2 hours, and 4 hours) and also the 'unique catchment' - the head of population which can only reach this facility in time, for each facility. 
_N.B. Some methodological simplification occurred to make this possible in the allotted timeframe. All journeys are assumed to occur via the network, with no off-network direct trips allows. Walking to and from the network still allowable)._

_last updated by Charles Fox on 6th August 2019_