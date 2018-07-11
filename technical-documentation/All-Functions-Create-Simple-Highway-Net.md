**[[Back to All Functions|All-Functions]]**

### Macro "Create Simple Highway Net" (MacroOpts)

Creates a simple .net file using just the length attribute. Many processes
require a simple network.

Inputs (all in a named array)
    * llyr
      * String - provide either llyr or hwy_dbd (not both)
      * Name of line layer to create network from. If provided, the macro assumes
        the layer is already in the workspace. Either 'llyr' or 'hwy_dbd' must
        be provided.
    * hwy_dbd
      * String - provide either llyr or hwy_dbd (not both)
      * Full path to the highway DBD file to create a network. If provided, the
        macro assumes that it is not already open in the workspace.Either 'llyr'
        or 'hwy_dbd' must be provided.
    * centroid_qry
      * Optional String
      * Query defining centroid set. If null, a centroid set will not be created.
        e.g. "FCLASS = 99"

Returns
  * net_file
    * String
    * Full path to the network file created by the network. Will be in the
      same directory as the hwy_dbd.
