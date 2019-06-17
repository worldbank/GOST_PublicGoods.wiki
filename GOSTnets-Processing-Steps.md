The broad purpose of the GOSTnets library is to make it easier for non-technical users to use networkx's graph architecture to describe a road network, and then model movement along that network. 

In this short article, we will look at the underlying processing steps when using GOSTnets to generate some travel time estimates. 

Examples of the code used for each step are contained variously in the tutorial notebooks, or the sample notebooks folders. 

### Preparing the Network

The sample code for this is contained in two notebooks: "Step 1 - Extract From osm.pbf.ipynb" and "Step 2 - Clean Network.ipynb". 

Before any modelling can be done, the user needs to build a road network. This can be from a shapefile provide dby counterparts, or, more commonly, extracted and processed directly from OSM. 

The notebooks provided extract the highways from a .osm.pbf using a nested SQL phrase. Files in this format can be downloaded directly from https://www.geofabrik.de/data/download.html. 

The first notebook concerns itself with just extracting the raw 'way' type OSM objects from the .osm.pbf. It performs some basic steps, such as ensuring that the highways fall within the areas of interest, and have an acceptable OSM tag. 

The second step is typically more time intensive. In contrast to the first notebook, this process shouldn't be majorly altered. Only a handful of parameters should be tweaked, including: 
- the EPSG code of the relevant UTM projection for the country
- filepaths and filenames
- the collapse distance. Nodes within this distance from one another will be simplified to a single node. This is helpful for reducing graph complexity when dealing with large geographic areas; in such circumstances, it is not helpful to have many nodes describing a complex junction, for example. 

This final parameter is the numerical one in the line: 

```
G = CleanNetwork(G, wpath, country, UTM, WGS, 0.5, verbose = False)
```
Once these two steps (Extraction and Cleaning) have finished, the user will have a basic graph which they can customize. 

### Network Finalization

At this point, the user has a number of choices to make about how they use their network. 

Firstly, they should consider whether or not to salt the network, using ```gn.salt_long_lines()```. This function breaks up longer roads ('edges') by adding in nodes along their length at specified intervals. This is useful because it makes 'snapping' more accurate (see section on snapping in 'Modelling movement along the network'). Salting is recommended when doing national-scale analyses, but is superfluous for urban scale analyses. 

Next, the user will need to add a 'time' property to all graph edges. This is typically done via ```gn.convert_network_to_time()```, and passing an appropriate speed limit dictionary. Options also exist within this function to model walking as opposed to driving, by passing a fixed walking speed for all roads.

However, other options exist - if the user prefers an OD-matrix expressed in distance, they might not add a 'time' property at all (or simply copy the length field as 'time'...). Here, the user might have to write some custom code. 

Finally, at this point, the user might augment the network by adding in extraneous information. This might include modifying travel speed for road roughness / IRI, or preventing travel over some roads if they intersect a flood polygon. Examples of both behaviours can be seen in the Sierra Leone example in the implementations folder (https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations/SierraLeone). 

At this point, the graph object should be considered finalized, and saved using ```gn.save()```. The pickle object created by ```save()``` will serve as the 'record' of the processing. It can be loaded back in using networkx's ```nx.read_gpickle()```.

### Modelling movement along the network

Here, we bring in more input data beyond the graph itself. Typically, we need three types of data:
- The road network (we have just prepared this)
- Origins: this must ultimately be a point shapefile. However, those points might represent 'real locations' like cities, or homes, or they can represent less tangible locations, e.g. the centroid of grid cells from a raster file. Either way, this process assumes that origins have already been prepared into shapefile, point format. 
- Destinations: these are usually the points of service or locations we care about assessing the accessibility to in the analysis. These are typically hospitals, schools, ports, city centers, or jobs. 

```gn.pandana_snap()``` is the key function to run in at this stage. Here, we take either the origin or destination file, and bind it on to the graph. This function returns a copy of the input file, but with an additional 'NN' or 'Nearest Node' column, which specifies, for each feature, its nearest node on the road network graph. Journeys are assumed to start from this node location. We can now appreciate that salting the road network in national scale analyses is key to achieving small snapping distances. 

Once the origin and destination files have been snapped to the network, we generate two lists - one of the unique origin nodes, and one of the unique destination nodes. These, along with the graph, are the inputs to ```gn.calculate_OD()```, the function which generates the OD matrix. This might look something like this: 

```python
origins_snapped = gn.pandana_snap(G, origins)
origins_NN_list = list(set(origins_snapped.NN.unique()))

destinations_snapped = gn.pandana_snap(G, destinations)
destinations_NN_list = list(set(destinations_snapped.NN.unique()))

fail_value = 9999999
OD_matrix = gn.calculate_OD(G, origins_NN_list, destinations_NN_list, fail_value)
```

Here, the fail_value parameter helps to return a value when travel between two nodes cannot be completed. This might occur if the graph has more than one sub-graph, or distinct regions of the network with no links (as might happen on a country with an island or offshore territory).

### Constructing estimates

**Travel time estimates should not just be the time spent travelling along the network**. The time taken to reach the nearest node on the network to your starting position should also be factored in; as should the time to move from the closest node to the destination to the actual destination itself. These additional periods are 'off-network' travel times that should be reflected to add greater accuracy. 

the ```gn.pandana_snap()``` function also returns a column called 'NN_dist' by default; this is the distance to the nearest node, as identified in the snapping process. If the user provides EPSG codes to translate the data into a UTM projection, the units of this column will be meters. This allows a quick and easy conversion into time, which can be added to the on-network drive time. 

By adding these three times together, we are modelling a person walking in a straight line to the network, then driving along the network with a vehicle, before walking in a straight line from the network to their destination. 

Given that multiple origin points can snap to the same nearest node, it is important to make the 'NN' column the index of the pandas dataframe, then join on the minimum of the OD matrix for that nearest node. In this way, we can build up travel time estimates for each individual _origin_, and not just each _unique nearest node_.

Good examples of this post-processing work can be found in the https://github.com/worldbank/GOST_PublicGoods/tree/master/Implementations folder. In both the Sierra Leone and Yemen processing scripts, the relevant notebooks are called 'Generate Results'.

### Generating Outputs

In this step, we pick up the origin-destination matrix, and perform the 'construction' described in the previous step. The best and cleanest example of this is in the Implementations/SierraLeone folder. We load the OD matrix, re-map this to the origin file, add on travel times for the walking sections, and send these straight to a raster in the same script. 

It is in this stage that additional complications can be added, e.g. moderating the walking sections for elevation (see Implementations/Yemen/Yemen_R3_GenerateResults_walking_warfronts.ipynb) 
