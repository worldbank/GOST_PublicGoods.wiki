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

The objective of this analysis was to build a model of the Yemen healthcare system, so that we can estimate national and district level access to healthcare. This would then inform outreach operations by the WHO and UNICEF in-country, who have begun to make use of this analysis.

**Methodology**