**Resources** 

This article refers to the scripts here: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Georgia%20-%20Urban%20Green%20Space 

**Credits**

This script was developed principally by Green City Watch (GCW) (https://www.greencitywatch.org/), in particular, the highly talented coders Chris van Diemen and Jim Groot with guidance from Nadine Galle. It was deployed and modified by Charles Fox (GOST) in concert with Chris van Diemen. 

**Objective**

This analysis aims to generate quantitative indicators on the quantity and quality of urban green space in a given city. It generates statistics at the park level for a range of environmental, social and economic indicators through a combination of traditional remote sensing techniques, machine learning, and OpenStreetMap processing. 

**Indicators**

This analysis aims to generate the following metrics for each park:

_Social_
* Amenity Score - count of useful amenities for the public within the park. This can be modified in the get_OSM_Amenities.py script, and as a base case includes:
```
# Count the number of amenities within each category
    Park_Id = parkid
    Fac_Bench = flat_list.count(u'Bench') + flat_list.count(u'Picnic Table')
    Fac_Waste = flat_list.count(u'Waste Basket')
    Fac_Toilet = flat_list.count(u'Toilets')
    Fac_Water = flat_list.count(u'Water Point') + flat_list.count(u'Drinking Water')
    Fac_Play = flat_list.count(u'Playground')
    Fac_Hist = flat_list.count(u'Historic (Memorial)') + flat_list.count(u'Historic (Monument)')
    Fac_Retail = flat_list.count(u'Retail') + flat_list.count(u'Cafe') + flat_list.count(u'Restaurant')
    Fac_Fount = flat_list.count(u'Fountain')
    Fac_Sports =  flat_list.count(u'Pitch')
```

_Environmental_

* NDVI Difference - Parks are scored higher if they are more 'evergreen' - i.e. the Normalized Density of Vegetation Index (NDVI) score changes very little between summer and winter. The script generates this by picking the best image for the park in summer and winter months, calculating the NDVI in the park footprint for both, and comparing the summer and winter values. This process is detailed in SomeFunctions.py script in the Functions folder. 
* Leaf Area Index - Score for the area of the park covered by leaves in summer. 
* Waterbody score - Analyses the size of the largest water body in the park, and looks at its minimum axis length (narrowest point). If the water body is more than 40 meters wide at its narrowest, it achieves a top score, declining in 10m increments:
```
            if Maxwbody >40:
                watscore = 5
            elif Maxwbody >30:
                watscore = 4
            elif Maxwbody >20:
                watscore = 3
            elif Maxwbody>10:
                watscore = 2
            elif Maxwbody >=0:
                watscore = 1
```
* Riparian vegetation score - analyzes the percentage of the land cover that is vegetation within a 20 meter buffer of water bodies. 80% or greater achieves the top score, declining in 20% increments. 
```
            if vegcover >80:
                ripscore = 5
            elif vegcover >60:
                ripscore = 4
            elif vegcover >40:
                ripscore = 3
            elif vegcover >20:
                ripscore = 2
            elif vegcover >=0:
                ripscore = 1    
```
* percentage trees - fraction of the park area covered in trees
* percentage grass - fraction of the park area covered in grass
* percentage impervious - fraction of the park area covered in impervious surfaces, e.g. concrete, paths
* percentage water - fraction of the park area covered in water
* Storm Water Capture Potential - This measure aims to capture the usefulness of the park for draining storm water. The score is based on the sum of the fraction of the park covered by grass and the fraction of the park covered by trees. 
* Impervious Surface Score - somewhat of a corollary to the last measure, this score is set in relation to the percentage of the park's surface that is covered by impervious surfaces, increasing the risk of surface run off flooding and reducing the urban drainage provided by the park

_Economic_
* Economic Value of Trees - values the park based on the number of trees present at a rate of $50 per tree (Ptretzsch et al. (2015)). Tree area is divided by an average tree crown area, calculated assuming a tree crown radius of 4.2m. 

**Process**

This analysis has two very distinct stages for each city it is run on. 
* Step 1 - Generate Training Data, Train Classifier, Test Classifier.ipynb - this script sees the generation of a machine learning classifier, which is used in the land cover analysis stage of Step 2. It is crucial for the generation of the statistics relating to park landcover (e.g. pct of park covered by trees, impervious surfaces, etc.)
* Step 2 - Step 2 - Apply Classifier to Parks, Generate Summary Stats.ipynb -  here, we iterate through each park tagged in OpenStreetMap for the city of interest. We calculate the indicators for each park, and then save down the results as a .csv

