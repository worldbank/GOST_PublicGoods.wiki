**Resources** 

This article refers to the scripts here: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Georgia%20-%20Urban%20Green%20Space 

**Credits**

This script was developed principally by Green City Watch (GCW) (https://www.greencitywatch.org/), in particular, the highly talented coders Chris van Diemen and Jim Groot with guidance from Nadine Galle. It was deployed and modified by Charles Fox (GOST) in concert with Chris van Diemen. 

**Objective**

This analysis aims to generate quantitative indicators on the quantity and quality of urban green space in a given city. It generates statistics at the park level for a range of environmental, social and economic indicators through a combination of traditional remote sensing techniques, machine learning, and OpenStreetMap processing. 

**Indicators**

This analysis aims to generate the following metrics for each park:

_Social_
* amenity score - count of useful amenities for the public within the park. This can be modified in the get_OSM_Amenities.py script, and as a base case includes:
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

**Process**

This analysis has two very distinct stages for each city it is run on. 
* Step 1 - Generate Training Data, Train Classifier, Test Classifier.ipynb - this script sees the generation of a machine learning classifier. 
* Step 2 - Step 2 - Apply Classifier to Parks, Generate Summary Stats.ipynb -  here, we iterate through each park tagged in OpenStreetMap for the city of interest. We calculate the indicators for each park, and then save down the results as a .csv

