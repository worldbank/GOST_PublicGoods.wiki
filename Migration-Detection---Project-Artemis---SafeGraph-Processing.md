**Resources** 

This article refers to the scripts held here: 
https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Project%20Artemis%20-%20SafeGraph%20processing

_N.B. - Attempt 1.ipynb used a different (read: worse) methodology to identify migrations. As such, it is included in the codebase only for reference, and to provide a source of useful code snippets for general recycling. It is not the process we describe below. _

**Credits**

Once again, thanks to Ben Stewart for his general help with this project.

**Objective**

Project Artemis aims to devise a famine early warning system for Africa. This effort is broad based, with research on several fronts. One idea was that migration patterns might be able to act as a signal for famine - with people fleeing areas with no food. The team wanted to use SafeGraph data, with its high refresh rate, to help detect instances in migration. 

**Inputs**
* SafeGraph dataset - SafeGraph (https://www.safegraph.com/) offer a dataset of anonymised, real-time user locations gathered from the Location Services of users' smartphones. Location data is gathered from more than 70 apps, and repackaged into a single dataset describing the locations of people. Timestamp and location accuracy varies wildly from user to user, due to the variety of handsets, infrastructure and behavior exhibited by the many thousands of users.  
* Administrative boundary file for summarizing results. 

**Process**

