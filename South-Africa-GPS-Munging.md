**Resources**

This article refers to the script located here: https://github.com/worldbank/GOST_PublicGoods/blob/master/Implementations/South%20Africa%20-%20GPS%20munging/Route%20Analyzer.ipynb

**Objectives**

The objective of this script was to identify the Origin-Destination matrix of taxi users where their journyes intersected Khayelitsha, Cape Town, South Africa, from GPS traces of vehicles operating in the area. This analysis was performed for Eddie Beukes and Carli Bunding-Venter.

**Inputs**

* GPS data describing taxi trips for the city of interest
* municipal / ward level administrative boundaries for the city of interest

**Process**

The processing strategy in this script can bu summarized as follows: 
* Data preparation - typical data munging. Convert UNIX timestamped fields, match on useful fields from one dataset to another, remove erroneous values, etc. 
* Develop a series of dataframes at different 'analytical resolutions' - the route level (all journeys which follow the same path through the city); the trip level (for individual journeys); and the city-level (for analytics relating to average fares, peak travel times, and demographic breakdowns of passengers across all trips and routes)
* Khayelitsha specific analysis - using the dataframes prepared in the first step, look in detail at the Khayelitsha area

Large portions of this script were custom built specifically for the data shape which the GOST team was presented with. As such it may not be useful for similar situations, as the data is likely to be laid out differently when gathered from different GPS providers. 

One useful section is the modification of Geopandas' fiona drivers in-script to allow the user to open .kml files using Geopandas, which it is not natively set up to do (!). See below for this handy chunk of code:

```
import geopandas as gpd
import fiona
fiona.drvsupport.supported_drivers['kml'] = 'rw' # enable KML support which is disabled by default
fiona.drvsupport.supported_drivers['KML'] = 'rw' # enable KML support which is disabled by default

...

# we walk the folder with the kmls in it, which adds the file names to 'files' list
for root, folder, files in os.walk(r'C:\Users\charl\Documents\GOST\South Africa\Connectivity\Submission_15_12_2018\COCT_Dec'):
    pass

# now, we walk through the files, and check whether the filename corresponds to anything in the Trip Route Description bucket
# if it matches, we add load it as a geopandas dataframe, and then append the geoemetry specifically to a dictionary, geom_dict
gathered = []
geom_dict = {}

# go through files...
for f in files:
    
    # split on underscore, take the first bit (this should be a string which matches a route_description object)
    route = f.split('_')[0]
    
    # check to see if it is, and that we haven't already gathered it
    if route in set_of_routes and route not in gathered:
        
        # if it's a kml
        if f.split('_')[2] == 'trip.kml':

            # read it in
            f = gpd.read_file(os.path.join(root, f))
```            

_last updated by Charles Fox on 31st July 2019_