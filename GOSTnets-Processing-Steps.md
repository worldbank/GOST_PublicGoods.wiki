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

### Modelling movement along the network

### Constructing estimates

### Generating Outputs
