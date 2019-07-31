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

* **Running the Graphtool Docker** 