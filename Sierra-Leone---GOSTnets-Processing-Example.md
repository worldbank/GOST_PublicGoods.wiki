**Resources**

This article refers to resources at this location: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/SierraLeone%20-%20GOSTnets

**Objective**

In this project executed for Fatima Arroyo Arroyo of the Transport GP, GOST generated travel time maps of access to various types of schools and hospitals across Sierra Leone. We then modelled flooding across the network to see how this changed accessibility in various districts. 

**Inputs**

In order to replicate this analysis, users will need: 
* ROADS - The .osm.pbf containing the OpenStreetMap of their country of interest
* POIs - Locations of the points of interest (destinations - here, a .csv containing the Lat / Long coordinates of schools and hospitals)
* POPULATION - WorldPop for the country of interest
* BOUNDARIES - Admin boundary file for the purpose of generating summary zonal statistics (e.g. X% of people live within Y minutes of their nearest hospital)
* OPTIONAL: ROAD CONDITION DATA - in this analysis, Step 3.a sees the road network adjusted for road conditions. This is an optional step. 
* OPTIONAL: FLOOD MAP - for this analysis, we generate copy of the network in Step 4.a adjusted for the effects of flooding. We use the Fathom flood maps available inside the WBG from Fathom (https://www.fathom.global/flood-maps)

**Process**

The in-line commentary for the Sierra Leone implementation is very extensive; therefore, we sketch out the broad analytical process below:

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/SierraLeone%20-%20GOSTnets/workflow.JPG)

Several behaviors in these scripts deserve discussion: 

* **Step 3.a - Adjusting travel times for IRI** - in this step, we use a spatial index to match on IRI data from an entirely separate road network on to our topologically correct, OSM-based road network. We transform the IRI data to geometry:IRI pairs first. Next, we take each road in turn, buffer it by 20 meters, identify the points intersecting this buffered road, and then take the average of their IRI values. In this way, we spatially join the two datasets without having to do a line:line intersection. We only go on to adjust the travel time along each edge in the next step, Step 4 (see extensive in-notebook explanation and graph for this).

* **Step 4.a - Adjusting travel times for flooding** - in this step, we intersect the graph with a flood raster describing the depth of flooding, in meters, for a 20-year return period event. This was a custom-generated raster which took the maximum expected depth of fluvial or pluvial flooding at that location over a 20-year period. The script prevents travel via roads which are expected to experience flooding of a depth of 50cm or greater during a 20-year return period flood event, and increases travel times up to that threshold. The following formula is used to generate new travel times: 
```
data['time_adj'] = orig_time * (1/ ((thresh - depth) / thresh))  # linearly increase travel times 
```
...where thresh is set to 0.5 meters. Thus, a 40cm flood will generate an adjusted time of (1 / ((0.5 - 0.4)/0.5)) = 5 times greater than the original travel time along that stretch of road. 

* **Step 5.b - Generating walking graphs** - in this step, we take the current version of the graph and add a new edge property - 'walk_time' - which generates the traverse time for the edges assuming a constant walk speed of 4.5km/h. 

* **Running the Graphtool Docker** - This process occurs entirely outside a jupyter notebook environment, and requires a fairly high powered machine with Docker installed, as well as c. 30GB of RAM assigned to that docker for general use (additionally, the more cores made available to docker, the faster it will run). This is the point at which the key file, the OD matrix .csv, is generated. This is essential for Step 6, Generate Results. 

Users should follow the Docker Instructions.txt, reproduced here: 

BEFORE setting up graphtool, place all required files in a folder named 'graphtool' in your workspace. The necessary files include: 
- GRAPH - final graph object(s). There may be more than 1 (e.g. flooded graph, walk graph, etc.). If so, this process will need to be re-run
- ORIGINS: Here, the origins_100m_snapped.csv file (centroid of WorldPop Grid cells, snapped to the relevant graph per Step 5.)
- DESTINATIONS: all destination .csvs, snapped, per Step 5.
- the OD.py file

Users should carefully read through OD.py to make sure all folder paths and file names refer to their own workspace / filenames. 

Thereafter, in Powershell with an active / running Docker environment, user should enter the following commands: 

1.) docker pull tiagopeixoto/graph-tool

2.) Replace the path "C:/Users..." below with a path to the graphtool folder location you set up above:

docker run --name GT -p 8888:8888 -p 6006:6006 -it -v C:\Users\charl\Documents\GOST\SierraLeone\graphtool:/home/user/home -w /home/user tiagopeixoto/graph-tool bash

This will bash you into a terminal inside a virtual machine (the docker container). 

If this command has an error, it is probably because the image is already running, in that case you can kill the service and start it again - this is useful if you want to map a different folder.
  	docker kill GT - kills process
        docker rm GT- releases the name 

3.) install the necessary libraries to run OD.py with:
python -m ensurepip
python -m pip install networkx shapely

4.) navigate to the correct folder using cd, run OD.py.

This will generate the OD matrix .csv fairly quickly, which can then be picked up again and worked with in Step 6: Generate results. 

_last updated by Charles Fox, July 31st, 2019_