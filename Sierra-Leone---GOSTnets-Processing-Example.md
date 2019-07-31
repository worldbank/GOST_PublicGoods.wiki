**Resources**

This article refers to resources at this location: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/SierraLeone%20-%20GOSTnets

**Objective**

In this project executed for Fatima Arroyo Arroyo of the Transport GP, GOST generated travel time maps of access to various types of schools and hospitals across Sierra Leone. We then modelled flooding across the network to see how this changed accessibility in various districts. 

**Inputs**

In order to replicate this analysis, users will need: 
* ROADS - The .osm.pbf containing the OpenStreetMap of their country of interest
* POIs - Locations of the points of interest (destinations - here, a .csv containing the Lat / Long coordinates of schools and hospitals)
* BOUNDARIES - Admin boundary file for the purpose of generating summary zonal statistics (e.g. X% of people live within Y minutes of their nearest hospital)
* POPULATION - WorldPop for the country of interest

**Process**