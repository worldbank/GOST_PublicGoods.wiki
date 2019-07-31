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

* **Step 3.a - Adjusting travel times for IRI**

* **Step 4.a - Adjusting travel times for flooding**

* **Step 5.b - Generating walking graphs**

* **Running the Graphtool Docker**