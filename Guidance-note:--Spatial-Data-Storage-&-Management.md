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

Azure Data Lake 

Box 

OneDrive 

Sharepoint site 

Actual costs 

# Procedure for 3rd party solution

**Contact ITS**

Contact person: Pankaj Mendiratta

**Fill out form**
	#	Service Risk Profile Question	Response Options
1.0 General information	1.1	Approved third party name	
	1.2	WBG Project Sponsor	
	1.3	Requested completion date	
	1.4	Has this third party previously been assessed?	
	1.5	Service description	
	1.6	Business unit(s) using the services	
	1.7	Select the relevant WBG Institution(s)	
			
			
			
			
2.0 Information security inherent risk	2.1	Choose the highest classification of data accessed, processed, transmitted, or stored by the third party?	
	2.2	Is the service / solution in the scope of Internal Controls over Financial Reporting?	
	2.3	In the event of a security breach, what would be the financial impact considering both direct (e.g.  Incident response) and indirect costs (e.g. data recovery)?	
	2.4	In the event of a security incident, what is the level of management involvement required and duration of impact to stakeholder confidence?	
	2.5	Does the solution integrate with WBG business systems?	
	2.6	Will WBG data be stored or processed in a third party developed application?	
3.0 Business continuity inherent risk	3.1	"Does the solution affect any Time Critical Business Processes (refer to the link below)?
WBG Time Critical Business Processes"	
	3.1a	"If the answer to Question 3.1 was Yes 
Document each of the relevant Time Critical Business Process IDs that apply (if applicable)"	
	3.1b	"If the answer to Question 3.1 was Yes 
 - Select the lowest Time Criticality"	
	3.2	"If the answer to Question 3.1 was No
 - Select how long the business can operate without this third-party service"	
	3.3	"If the answer to Question 3.1 was No
What is the financial impact to the business process due to an outage/disruption?"	
	3.4	"If the answer to Question 3.1 was No
In the event of a disaster related to this service, what is the level of management involvement required and duration of impact to stakeholder confidence?"	
4.0 Additional considerations	4.1	Will the third party access, process, and/or store cardholder data?	
	4.2	Will the third party provide cloud-related services? If so, select the cloud service model.	
	4.3	Will the third party provide web hosting services?	
			
Inherent Risk Score			Low


Choose option 

OIS review 

Request demo 

Data management 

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



