**Resources** 

This article refers to the scripts posted here: 
https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Project%20Artemis%20-%20SafeGraph%20processing

_N.B. - Attempt 1.ipynb used a different (read: worse) methodology to identify migrations. As such, it is included in the codebase only for reference, and to provide a source of useful code snippets for general recycling. It is not the process we describe below._

**Credits**

Once again, thanks to Ben Stewart for his general help with this project.

**Objective**

Project Artemis aims to devise a famine early warning system for Africa. This effort is broad based, with research on several fronts. One idea was that migration patterns might act as a signal for famine - with vulnerable people fleeing areas with no food. The team wanted to use SafeGraph data, with its high refresh rate, to help detect instances in migration. 

**Inputs**
* SafeGraph dataset - SafeGraph (https://www.safegraph.com/) offer a dataset of anonymised, real-time user locations gathered from the Location Services of users' smartphones. Location data is gathered from more than 70 apps, and repackaged into a single dataset describing the locations of people. Timestamp and location accuracy varies wildly from user to user, due to the variety of handsets, infrastructure and behavior exhibited by the many thousands of users. Note also the selection effect at play here - the absolute poorest will not have a smartphone capable of providing location services.
* Administrative boundary file for summarizing results. 

**Process**

The workflow is divided into two sections:-
* Step 1 - Migration Detection - this is the data science bit, where the SafeGraph records are processed to try to identify instances of individuals migrating.
* Step 2 - Layer Generation - this much simpler script takes the output of Step 1, and summarizes it using an administrative boundary layer. 

**Step 1**

This script works through SafeGraph record summaries to try to define a 'home range' for each user. Large movements in this home range indicate migration. The in-line commentary on Step 1 is thorough, so to avoid duplication, we sketch the broad-brush _processing strategy_ of the script. In order, Step 1: 
* Takes as input a folder containing _raw_  SafeGraph user files (one file per unique user - NOT monthly summaries)
* Drops all observations where the location accuracy is too low to be reliable
* Generates a daily summary of the users' movements, with an approximate centroid. This is done in these lines: 
```
# grouping function. extracts specific records from passed in dataframe, returns new df.
    def grouper(x):
        y = pd.DataFrame()
        y['minx'] = [x.longitude.min()]
        y['maxx'] = [x.longitude.max()]
        y['miny'] = [x.latitude.min()]
        y['maxy'] = [x.latitude.max()]
        y['Pointbag'] = [list(x.Point)]
        return y
    
    # from the larger dataframe, create a dataframe which summarises by day. One row per each day. 
    daydf = df.groupby('date').apply(lambda x: grouper(x))
```
* tries to break the user's movements into 'homerange' blocks, based on consecutive daily movements remaining in approximately the same geographic area. The key variables for this can be seen and set here:
```
for fil in files:
    outs.append(Main(fil, i, hr_daythresh, hr_distthresh, migr_dist_thresh))
    i+=1
```
_hr_daythresh_ - this is the number of consecutive days where the user's movement centroid needs to stay within hr_distthresh of the previous days' in order for the pattern of movement to be declared a homerange. 

_hr_distthresh_- this is the level of 'geographic tolerance' for setting a homerange. This should be fairly large - at least a kilometer - otherwise the rate of false positive errors will increase.

_migr_dist_thresh_ - this is the distance by which the new homerange must move in order to be declared a migration. The default for this is 50km. 

A migration is therefore only detected if the following statements are true:
* At least two homeranges have been defined - distinct areas of activity where the daily centroids of movement remained within _hr_distthresh_ of each other for a minimum of _hr_daythresh_ days at a time;
* At least one pair of homeranges is _migr_dist_thresh_ meters away from each other. 

As such, the script should only return a migration result when a person consistently moves in one area, then travels a fair distance away, and starts moving only in that area again - for a period of several days at a time. 

**Step 2**

Step 2 requires the result of Step 1 - namely a dataframe identifying instances of migration (or not) for each user file, plus the centroids of any detected homeranges where a migration occurred (these are discarded in the event of no migration). 

The script makes use of a spatial index to efficiently count the number of migration events by polygon. These counts are matched on to the shapefile, for quick and easy visualization in a GIS. The final layer will include the count of detected migrations out of and into the territory. 

**Privacy** 

GOST has made every effort to ensure that, unlike the input data, the derivative product includes no PII: 
* movements are summarized at the daily level - with only the centroid of movement analyzed; 
* all identifiers (e.g. hashes, user IDs) in the SafeGraph data are discarded early on during processing, with users identified only by a number which cannot be linked back to the original data - this can be seen here: 
```
    # generate a unique ID for each person
    daydf['ID'] = 'person_%s' % i
```
* When generating the final product, we match on to the input administrative boundary layer ONLY the _count_ of users moving into or out of a territory - and explicitly NOT their identifier numbers from Step 1, nor the location of their new or old homeranges, nor any other identifiable information - only the count of qualifying events which had their start or end point within that territory. 

_last updated by Charles Fox on July 30th, 2019_