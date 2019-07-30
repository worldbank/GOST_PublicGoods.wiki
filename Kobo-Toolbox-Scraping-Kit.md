**Resources** 

This article refers to the scripts contained here: https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/Kobo%20Toolbox%20-%20API%20downloader 

**Credits**

Thank you to Bernhard Metz for introducing this technology to the team, and Ben Stewart for all his help in constructing the urllib accessor objects. 

**Objective**

KoBo toolbox is fast gaining traction, especially with the FCV group, as an efficient means of conducting monitoring and supervision in tricky situations. Members of the Project Implementation Unit (PIU) can train their staff to use KoBo as a means of gathering and storing data about project sites - including their GPS coordinates, functional status, and related media (e.g. pictures, video). For more information on this process, contact Bernhard Metz or Wesley DeWitt.

This script is designed to use KoBo's API to pull down all of the data tagged to a user account. It does so by initially downloading the Microsoft Excel format summaries first, and then pulling down each individual media item (links contained with the Excel summary documents). In this way, a local record of the content can be generated very quickly. 

**Process**

This process can only be used if the user has a KoBo Toolbox account. The details should be inputted against these variables: 
```
username = ''
password = ''
token = r''
```
For assistance on getting your token, see this KoBo article: http://support.kobotoolbox.org/en/articles/592398-api-and-rest-services

Once this has been set up, the next few blocks take the user through establishing a connection to the API, and storing the metadata of their projects in an object 'a'. a is a list object, containing JSON responses - 1 for each project. An example is provided below: 
```
{'id': 132599,
  'id_string': 'a2NWYnE3DStCiTXDEvp7eL',
  'title': 'Clone of HRRP-Quantified Supervisory Checklist Final',
  'description': 'Clone of HRRP-Quantified Supervisory Checklist Final',
  'url': 'https://kc.kobotoolbox.org/api/v1/data/132599'}
```
Each project will have a specific url, which we can use to download the data itself. This is executed via the 'pull' function. Users may want to download data for each project to different locations. As such, adjusting the 'i', or index parameter on a, will be necessary. This is done in this block:

```
i = 0
downloaded_data = pull(a[i]['url'])
downloaded_data_df = pd.DataFrame(downloaded_data)
```
Note that users are asked to reconfirm their choice of i if they wish to download any associated media in the final block: 
```
# select which project to download from list a
i = 0

dataset = a[i]
data = pull(dataset['url'])
dataframe = pd.DataFrame(data)
...
```
The default file format is .jpeg. Edit that here if different:
```
for ID, imgUrl in links.items():
    imgData = requests.get(imgUrl, headers=headers)
    fileName = os.path.join(outputFolder,'%s_%s.jpeg' % (dataset['id'], ID))
```

_last updated by Charles Fox on 30th July, 2019_