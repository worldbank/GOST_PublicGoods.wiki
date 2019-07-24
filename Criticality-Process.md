RESOURCES: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Criticality%20II

**Criticality.py**

Unlike many of the scripts in the Implementations repository, this script is a straight .py python script - and is not intended to be run in a Jupyter Notebook environment (N.B. it can still be run from a terminal session launched from the Jupyter home screen...). 

**Methodology**

Preparation for this analysis was undertaken on two main input layers – the road network, and the population of the country. We describe these below, before addressing the main mechanics of the analysis.  

**Generation of Road Network**

The purpose of the analysis is to objectively measure the resilience of the primary and secondary road network for a range of countries. OpenStreetMap (OSM) provides the requisite coverage and road detail to perform this analysis. 

**OSM road network pre-processing**

We start from a position of extracting all of the ‘way’ relations in OSM with a ‘highway’ tag in them – the typical notation in OSM for roads. Then, we slice this set of roads by removing any roads not tagged as one of the ‘primary / secondary’ types as listed in Appendix 1. 

At this point, we perform two other cleaning operations.

* **Removal of redundant ‘interstitial’ nodes**: by removing road types such as ‘residential’ and ‘tertiary’, several junctions that would have joined such roads onto the network of primary and secondary roads no longer exist. Instead, a ‘node’ or join between two of the remaining road types is left over. These nodes have degree 2 – i.e. two edges join to the node. These nodes can be safely removed from the network without creating further subgraphs. They serve only to break up longer stretches of valid road types in our model (see Diagram 1). 

**Diagram 1**

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Criticality%20II/Criticality_Diagram1.PNG)

* **Collapsing of complex node objects**. Here we refer to roundabouts and complex junctions.  When analyzing roads at the national scale, minor roads such as slip roads add unnecessary computational complexity. Complex junction objects were simplified by buffering all remaining nodes by a certain distance threshold ([INSERT THRESH PARAM]). Where buffers intersected, the resulting polygon object was defined as a junction area. The centroid of the junction area polygon then replaced the original points (see Diagram 2): 

**Diagram 2**

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Criticality%20II/Criticality_Diagram2.PNG)
 
The remaining edges (roads) and nodes (junctions) were used to generate a graph object (“G”) using the networkx python library. 

Final preparation steps included assigning a road travel speed and traverse time to each road, based on the ‘highway’ tag, preserved from the original OSM. The set of speed limits used can be found in Appendix 2, and ensuring that all edges were bi-directional (we make the simplifying assumption that there are no one-way roads in our analysis). 

**Generation of Population and Demand model**

In order to identify which roads were critical in the road network, it was necessary to model movement along the road network from a collection of origins and destinations that described human settlement patterns in the country. WorldPop was chosen as the base data for this task given its wide geographic availability and robust methodology. 

The WorldPop raster data were summarized at a chosen administrative level for each country – usually administrative level 1 [CHECK!]. The sum of the population within each administrative unit was calculated, and mapped to the geographic centroid of that polygon. We selected the top 50 administrative regions by population to represent densely populated nodes. These were then removed from the set of districts. Of the remaining districts, we chose the largest by land area. The 50 largest districts were then selected. This method generates a set of 100 points (“the O/D set”), with population, that represent both densely populated regions and the larger, more rural administrative units with lower total population values. Our decision to include both densely populated and larger, more sparsely populated administrative units by design was to ensure that rural roads had some traffic modelled along them, and were therefore significant in the subsequent calculations.

A simple demand model was constructed to describe the demand for journeys between any two points in the O/D set using the population values and the prepared road network for travel times. Demand for the journey between point A and point B is described by:

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Criticality%20II/Equation_1.PNG)

Where ρ was set to 1, and 〖Distance〗_(A,B) was the travel time between A and B, expressed as a fraction of the longest travel time between any two points in the O/D set. Demand was then normalized to 100 trips, with the minimum demand set to 1 trip, to ensure all points in the O/D set had at least some demand for the journey between them. This process generated a demand matrix of shape (100,100), with values ranging from 1 – 100, which we call the ‘baseline demand matrix’. The travel time for a hypothetical trip between A and B was also calculated for the O-D set, and also generates a matrix of shape (100,100). This will be referred to as the ‘baseline O-D matrix’.

**Main Mechanics**

With the road graph G, O/D set, baseline demand matrix and baseline O-D matrix prepared, the main process can be easily described. 

The main process seeks to model some fraction (“β”) of the road network being destroyed, and the economic impact of this alteration. The choice of roads to be removed was randomized. The road identifiers / IDs removed belong to a set “λ”. This generated an altered road network graph, G’. 

This process was repeated for 21 values for β, ranging from 0% to 100% in 5% increments. For each value in this range, 1,000 iterations were calculated – up to 1,000 different sets of roads λ were removed from the network, generating up to 1,000 different versions of G’ for each value of β. This amounted to 21,000 versions of G’ for each country. 

For each G’, a revised matrix of travel times was prepared for each point in the O/D set, travelling to every other point. As there were 100 unique points in the O/D set, this generated a new travel time matrix of shape (100,100), “revised O/D matrix”. The delta between the revised O/D matrix and the baseline O-D matrix described the increase in travel time for making any trip between a pair of points A, B in the O/D set. These were then weighted by the baseline demand matrix to calculate several summary statistics for each G’:

**Percent of trips isolated**: the fraction of total trips that can no longer be completed via any route in G’ (no routes between some pair of points (A, B) in the O/D set can be designed on G’).  

**Average Disruption Time**: The average percentage increase in travel times for all trips that can still be completed, weighted by the baseline demand matrix. 

**Trips disrupted by 30% or more**: The fraction of total trips that have a new travel time of more than 30%, weighted by demand. This also includes the trips that have been isolated entirely and can no longer be completed. 
Going further, we modelled the loss of surplus on a given route between some points (A,B) in the O/D set. The sum of these values across all routes was then calculated to derive an estimate of the total surplus loss arising from the disruptions to G built into G’. This value was also expressed as a percentage reduction in total surplus, as calculated against the baseline G.

For each pair of points (A,B) in the O/D set, there are three known pieces of information – the baseline demand for the trip, without disruptions; the originally predicted travel time; and the adjusted travel time for the changes made to G’, which in the event of no disruption was equal to the travel time under G. To calculate surplus, the duration of trips needed to be converted into a cost or price. We priced the time of travelers at the hourly per-capita GDP of the country, expressed in USD. By also assuming some elasticity µ, we were able to calculate the surplus loss arising from the disruptions to the network (Diagram 3). 

In Diagram 3, the original demand and cost combination (equilibrium E1) for a given trip is expressed as (D1, C1), as modelled on G. If we use the adjusted network G’, the equilibrium is E2, with reduced demand D2 due to a higher trip price C2 (as travel time has increased). The original surplus was given by triangle (aC1E1). Now at equilibrium 2, the area (C1C2E2E1) represents lost surplus. This region is calculated for all trips and summed. This is compared to the sum of area aC1E1 for all trips to identify the percentage reduction in surplus arising from G’. 

**Diagram 3**

![](https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/Criticality%20II/Criticality_Diagram3.PNG)

 
We used the maximum and minimum values of µ we could find from the literature for each iteration. This generated four more summary statistics for each iteration, bringing the total to 7: 

**Surplus lost (µ1)** – surplus loss from all trips, expressed in USD, assuming elasticity µ1.
**Percentage of total** surplus lost (µ1) – percentage of total surplus lost, assuming elasticity µ1
**Surplus lost (µ2)** – surplus loss from all trips, expressed in USD, assuming elasticity µ2.
**Percentage of total surplus lost (µ2)** – percentage of total surplus lost, assuming elasticity µ2

_Appendix 1: Retained highway types_

Any OSM way with the highway tag equal to the following was retained: 

Highway = [
‘motorway’, 
’motorway_link’, 
’trunk’, 
’trunk_link’, 
’primary’, 
’primary_link’, 
’secondary’, 
’secondary_link’ ]

_Appendix 2: Assumed travel speeds by highway type (kilometers per hour)_

*     'motorway': 80
*     'motorway_link': 65
*     'trunk': 60
*     'trunk_link':50
*     'primary': 50
*     'primary_link':40
*     'secondary': 40
*     'secondary_link':30

