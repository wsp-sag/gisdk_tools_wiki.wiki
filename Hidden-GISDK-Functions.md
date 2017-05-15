# Purpose
There are thousands of undocumented functions in the GISDK language. When you ask Caliper support how to a specific task, they will often respond with one of these functions that do exactly what you want. The purpose of this page is to catalog these as we learn about them. Please feel free to contribute, but make sure to use consistent formatting for each function entry to keep this page clean and useful.

# Template for including a function
### Function Name _e.g. Name() or RunMacro("Name")_ 
Brief description of what the function does  
`Name(argument1, argument2)`
  * `argument 1` - type (string, real, etc.) - description
  * `argument 2` - type (string, real, etc.) - description

_Returns_: What the macro returns or "None"  
```
Example
```

# Functions

### RunMacro("G30 new map")
Quickly creates a new map from a geographic file. Also establishes default layer settings.  
Basically, this is the macro run when you drag/drop or open a geographic file in TC.  
`RunMacro("G30 new map", dbd)`  
  * `dbd` - String - Full path to geographic file to map

_Returns_: map name
```
hwy_dbd = scen_dir + "inputs/network/Scenario Line Layer.dbd"
map = RunMacro("G30 new map", hwy_dbd)
{nlyr, llyr} = GetDBLayers(hwy_dbd)
```

### CreateMatrixFromScratch()
Allows the user to create an empty matrix by simply specifying the dimensions.  
`CreateMatrixFromScratch(mtx_label, num_rows, num_columns, opts)`
  * `mtx_label` - String - Label of the new matrix
  * `num_rows` - Integer - Number of rows in the matrix
  * `num_cols` - Integer - Number of columns in the matrix
  * `opts.[File Name]` - String - Full path of the matrix file to be created
  * `opts.Type` - String - Whether the matrix holds "float" or "integer" values
  * `opts.Tables` - Array of strings - List of core names that the matrix is to contain

_Returns_: Matrix handle of the new matrix
```
numtaz = 1000
opts = null
opts.[File Name] = “foo/bar.mtx”
opts.[Type] = "float"
opts.[Tables] = {"SOV", "HOV", "SUT", "MUT"}
CreateMatrixFromScratch("AM Trip", numtaz, numtaz, opts)
```

### RunMacro("get midpoint along line")
Finds the midpoint of a link. The link layer must be open in a map and be the currently active layer.  
`midpoint = RunMacro("get midpoint along line", link_id)`
  * `link_id` - String - Link ID to find the midpoint of.

_Returns_: A coordinate object of the midpoint
```
midpoint = RunMacro("get midpoint along line", 25347)
```

### ConnectCentroid()
Automates the creation of centroid connectors. Can also be used for other reasons like walk link creation.  
`ConnectCentroid(link_layer, node_layer_set, opts)`
  * `link_layer` - String - name of link layer
  * `node_layer_set` - String - name of node layer and selection set of centroids separated by "|"
  * `opts.[Snap Distance]` - Real - maximum length of centroid connectors
  * `opts.Slices` - Integer - Number of centroids to create. Setting this to 4 slices 360 degrees into four, 90-degree sectors and will attempt to draw one link per sector.
  * `opts.Link` - String - optional field spec where new links can be tagged
  * `opts.Node` - String - optional field spec where nodes can be tagged
  * `opts.[Tag value]` - Varies - optional value to tag new links with
  * `opts.[Target Nodes]` - String - optional layer set of nodes that are available for connection
  * `opts.[Mid Block]` - T/F - if the split should be made mid block (defaults to false)
  * `opts.[Split Set]` - String - layer_set of links for spliting
  * `opts.Zone` - String - layer_set of zones whose boundaries must not be violated
  * `opts.[split links]` - T/F - Default option for treatment of links (default value is true)

_Returns_: "None"  
```
opts = null
opts.[Snap Distance] = maxLength           // max distance (mi)
opts.Slices = maxLinks                     // max connections
opts.Link = lLyr + ".ConnectionLink"
opts.[Tag value] = type
opts.[Split Links] = "False"
opts.[Target Nodes] = nLyr + "|" + targetNodeSet
ConnectCentroid(lLyr,nLyr + "|" + centroidSet,opts)
```