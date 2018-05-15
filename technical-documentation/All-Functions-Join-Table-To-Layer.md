**[[Back to All Functions|All-Functions]]**

### Macro "Join Table To Layer" (masterFile, mID, slaveFile, sID, overwrite)

An alternative to Caliper's JoinTableToLayer() macro now works as of TC 8 (it did not work in
2017); however, the table must have a field that lines up with the ID field
in the layer. It also fails if there are a different number of records in
either file. Instead, this macro is more flexible.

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
