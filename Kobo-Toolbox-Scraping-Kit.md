**Resources** 

This article refers to the scripts contained here: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Kobo%20Toolbox%20-%20API%20downloader 

**Credits**

Thank you to Bernhard Metz for introducing this technology to the team, and Ben Stewart for all his help in constructing the urllib accessor objects. 

**Objective**

This script is designed to use Kobo's API to pull down all of the data tagged to a user account. It does so by initially downloading the MicroSoft Excel format summaries first, and then pulling down each individual media item (links contained with the Excel summary documents). In this way, a local record of the content can be generated very quickly. 

**Process**

