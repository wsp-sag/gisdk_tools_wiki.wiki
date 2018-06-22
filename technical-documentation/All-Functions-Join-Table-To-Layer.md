**[[Back to All Functions|All-Functions]]**

### Macro "Join Table To Layer" (masterFile, mID, slaveFile, sID, overwrite)

An alternative to Caliper's JoinTableToLayer() macro (now works as of TC 8).
This version is a little more flexible and intuitive.

Inputs
  * masterFile
    * String
    * Full path of master geographic or binary file
  * mID
    * String
    * Name of master field to use for join.
  * slaveFile
    * String
    * Full path of slave table.  Can be FFB or CSV.
  * sID
    * String
    * Name of slave field to use for join.
  * overwrite
    * Boolean
    * Whether or not to replace any existing
    * fields with joined values.  Defaults to true.
    * If false, the fields will be added with ":1".

Returns
Nothing. Permanently appends the slave data to the master table.

Example application
Attaching an SE data table to a TAZ layer
