**[[Back to All Functions|All-Functions]]**

### Macro "Highway Project Management" (MacroOpts)

A function to manage scenario network creation from a master highway database.
See the [user's guide](https://github.com/pbsag/gisdk_tools/wiki/Highway-Manager) 
for more information on using the tool.

Inputs (all in a named array)
  * hwy_dbd
    * String
    * Full path to highway network to update
  * proj_list
    * String
    * CSV file of project IDs. Must contain a single column titled "ProjID" with
      a proj ID on each row.
  * master_dbd
    * String
    * Ful path to master highway network to be cleaned (if necessary)

Returns  
Nothing. Destructively modifies the input hwy_dbd by changing the base
attributes with the project attributes.
