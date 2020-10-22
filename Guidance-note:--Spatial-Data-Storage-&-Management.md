# Introduction
With information being key to decision-making, data is a vital resource for projects and Country Management Unit teams. Good data management ensures the best return on investments in data collection and analysis by reducing duplication, enhancing discovery and enabling reuse. CMUs face a number of challenges in managing their data including storage, access, organization and sharing. This guidance note discusses these challenges and provides template solutions for typical use cases.

# Problem statement
Data storage is often the first challenge encountered by CMUs. Institutionally, there are a number of platforms for storing data from local hard drives through OneDrive, Sharepoint files, to various dedicated cloud storage options like Amazon Web Services or Azure Data Lakes. Each of these options fits a different set of requirements. Selecting the most appropriate solution depends on a number of criteria - how much storage is needed and for how long? Who needs access to upload, view, edit or download the data? How will the data be used? Each of these questions affects not only the technical solution, but also costs incurred. Clearly identifying requirements for storage allows the most effective storage option to be selected. 

Big data storage (>10 TB??), external collaborators, data management, multiple downloads of complete dataset 

# Requirements - need to define 

## Volume of Data
How much data needs to be stored is an important consideration. While quotas for file storage can be expanded where necessary, some platforms are better suited for large volumes of data than others. Cloud platforms typically provide "elastic" storage - where storage expands or contracts dynamically so is potentially better for large data needs.

Both data upload and download for external vendors 

Volume of data 

Volume of transfers 

Who has access?  

How many users? 

Types of data (classification)? 

What type of data use? (analytics? APIs? Web services? File download? visualization?) 

Non world bank data (owned by Government, collected/processed by the Bank) 

# Concerns/considerations

Performance 

What conditions does this work for? 

Internet connectivity (consultants?) 

Where can the data be physically stored? (legal issues) 

EU regulations? 

# Cost

Storage costs 

Transfer costs 

Management costs? (# users) 

Data management 

Integration with Bank platforms 

End of project – what happens? 

 

# Potential solutions (pros and cons)

**Azure Data Lake** 
some info on Azure -add ; why preferred ITS solution.
This solutions includes charges for data upload and download. For an estimated storage need of 150 TB, the total annual cost amounts to $166.500, with the assumption of 10 complete downloads. A break-down of costs is below for Storage and Download of data:
* Storage needed: 150 TB
* Cost (GB/Month): $0.020
* Cost (TB/Year): $240
* Total Annual Cost for Storage: $36.000

* Download Cost (GB): $0.087
* Download Cost (150 TB): $13,050
* Estimated number of full downloads: 10
* Total Cost of Downloads (10 x 150TB): $130,500


**Box**

Box is an external provider that offers a data storage solution enhanced with two additional products: boxShield and boxGovernance that come with the following features:
* boxShields: enables classification-based access/ detects access abuse, compromised accounts and potential data theft
* boxGovernance: rentention management of unstructured content/ legal holds to identify, preserve and export content.
Box has several storage zones that can benefit your project: US, Canada, UK, Ireland, Germany, Japan, Singapore and Australia. Users can select a storage zone that is in the proximity of their project and can also change the zone at any time.

The pricing options for box depend on the number of users and do not occur data transfer costs (upload/download). This makes it a cost-effective solution for projects that involve large data dumps or downloads.
Below are the box quotes for a 3 year contract, for 3 levels of usage:
- 50 users -> Total annual cost: $28.200
- 100 users -> Total annual cost: $53.016
- 150 users -> Total annual cost: $72.180

OneDrive 

**Sharepoint site** 
-maximum size: 25TB
- obtained through XYZ request
- initial storage: 200GB
- can one staff have more than 1 sharepoint site??!?!


Actual costs 

# Procedure for 3rd party solution

**Contact ITS**

Contact person: Pankaj Mendiratta

**Choose option**
 

**Fill out form**
- see Annex xyz

**Request demo**

**OIS review**

**Data management**

# Typical use cases

Data storage

External collaboration 

Analysis requirements 

Visualization requirements 


**RAS projects**

The multitude of RAS projects that the WB supports are particularly challenging use cases in the context of data storage and management. On one hand, RAS projects generate huge amounts of data for a country, that need a specific storage and management solution. The data is too big (>10TB) to benefit from the institutional cloud solutions (OneDrive, SharePoint) and, in most cases, it must be shared externally with companies that will perform different types of analysis on the data. On the other hand, the data is not WB property and thus, its management is not an institutional priority for the bank, even if, in most cases, the WB collects the data with a custom license for usage. The effects are that this valuable source of information is not discoverable in the WB and so it cannot be easily reused to inform other WB projects.
This also comes with a significant security risk to each RAS activity, where the project team is the sole responsible for the data until the data delivery phase at the end of the project, and the only means available are external hard drives and pieces of data scattered around the different personal OneDrive accounts of each team member.

One such example is the current RAS project on Flood Management in Romania (P170989), the biggest RAS project in the history of the WB, valued at XXX $ . This project is an exclusive data driven project, where the team manages several contracts for big spatial data collection estimated at over 150 TB in size, consisting of Lidar data, DTM, DSM and exposure data which will be used for flood risk analysis and modelling. 
The team needs a storage solution that would enable the external consultants to upload the collected data, from where other consultants can download the data to perform different spatial analysis and upload back the results and that will be a home for the data after the project is ended, to benefit other WB teams.

**Transfer of large data files between team members**

The challenge around transferring big amounts of data is not unique to CMUs or to project teams, but it is an issue widely encountered internally as well, amongst team members, who struggle with sending data to other colleagues (in the same office space or not) or to WB consultants, who most often are the ones using the data for analysis and deriving insights.

**Country data management**

CMU's project work make use, most of the times, of country specific official data, that is obtained from representatives of the GOV and various Ministries under a specific license that enables project teams to make use of the data for their respective project alone. Therefore, the usual process in which a team gets hold of the information required is: 1) identify which ministry body has the database needed; 2) discuss with the GOV representatives to understand the extent/quality of the data in order to subset the exact information needed 3) make a formal request to obtain the data 4) when available, go with an external drive to retrieve the data 5) start working
The data discovery process is time-consuming, depending on the political stability and bureaucracy in each country. In spite of all the effort, there is no life for this data inside the WB repositories/archives, at the end of the project. This leads to a situation where the data is not easily discoverable to a new team joining the CMU, which has no knowledge of the information layers that can benefit their work and is forced to start the process all over. 

**Spatial data visualization at a country/regional level**

Among countries and regions there seems to be a need for easier data discovery and visualization that is relevant to their geographic context. The datasets of interest can be split into two main categories:
1. foundational datasets, meaning a limited number of basic geographic datasets that are useful cross-sectors, e.g land use/land cover, crop types, population distribution, road network, electricity access etc.
2. country specific datasets obtained either from the client representatives or derived in past/current WB projects.

While the WBG has solutions in place that satisfy parts of each requirement (DDH serves as a storage space for project derived data and the Geo Platform provides access to a limited number of foundational datasets), there is no user-friendly and intuitive solution available to CMUs or regional offices to take stock of all the geospatial data available to them to support their projects.

**Spatial data discovery: Inventory with most up-to-date available data from reputable sources**

Linking to the previous point, one challenge noticed across the institution is that teams make use of different versions of the same foundational dataset in their work, of different spatial or temporal resolution, which, indubitably, leads to a discrepancy in the results. The WBG should push for preferred or "approved" state-of-the-art datasets by making available to the team the latest information layers from reputable sources (UN agencies, universities, other NGOs). 



