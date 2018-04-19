**[[Back to All Functions|All-Functions]]**

### Macro "GT - Destination Choice NLE" (MacroOpts)

This DC function uses the NestedLogitEngine in TC (not the older NLM).

The object name is "NLM.Model".  You can use GetClassMethodNames("NLM.Model") to
see all the methods available, but there is no help for them.  Caliper has
been willing to help explain some of them and how to use them.

One major difference between the DC and MC methods in GT is due to the fact that
TransCAD does not (currently) support market segments in the DC application of
the DC model. Thus, this macro has a fundamentally different looping structure
and steps required to build support for segments on top.

Inputs (all in a named array)
  * `period`
    * String
    * Time of day - e.g. "AM" or "PK". Must match a period in the param_file.
  * `tables`
    * Named array
    * Defines the file and (optional) selection set to use for each table data
      source. Must be nested by matrix names that match those in the template_mdl
      file. Must include a "zone_tbl" table.
    * For example:
      * tables.zone_tbl.file = se_bin
      * tables.zone_tbl.set_name = "internal"
      * tables.zone_tbl.query = "Select * where parish <> 'Ext'"
        * where "zone_tbl" is the name of one of the table data sources in the
          template_mdl file.
  * `matrices`
    * Named array
    * Defines the files and (optional) index to use for each matrix data source.
      Must be nested by matrix names that match those in the template_mdl file.
      Must include a "hwy_skim" file. If using logsums, include a "mc_mtx" file.
    * For example:
      * matrices.hwy_skim.file = ".../skim.mtx"
      * matrices.hwy_skim.index = "internal"
      * matrices.mc_mtx.file = ".../logsums.mtx"
      * matrices.mc_mtx.index = "internal"
    * By default, the first core of 'hwy_skim' will be assumed to be the distance
      core to use for the distance polynomial. You can specify a different core
      using:
      * matrices.hwy_skim.dist_core = "da_dist"
  * `template_dcm`
    * String
    * Path to the template model file (.dcm) to use. This file has matrix cores
      and table fields needed to calculate utilities. The coefficients are
      usually set to 0, as they are overwritten by the parameter file.
    * Must include the following data source names:
      * zone_tbl
      * hwy_skim
    * Optional mode choice matrix name:
      * mc_mtx
  * `param_file`
    * String
    * Path to the parameter file. This file contains the utility coefficients.
      It is specified by time period, purpose, and market segment.
    * For Example:  
    
| Period | Purpose | Segment | Section | Term     | Value | Description                         |
|--------|---------|---------|---------|----------|-------|-------------------------------------|
| PK     | HBW     | inc1    | coeff   | size     | 1     | coefficient of attraction size term |
| PK     | HBW     | inc1    | param   | dist_cap | 7     | cap on distance polynomial          |

  * `vars_file`
    * String
    * Path to the variables file. This file contains the variables used and
      their source file. For DC, there is only one alternative: "Destinations"
      (or whatever you've called it in the dcm file). Variables that can be
      included in the file: {purpose}, {segment}, {period}
    * For example:  
    
| alternative  | variable     | source                                 |
|--------------|--------------|----------------------------------------|
| Destinations | logsum       | mc_mtx.logsum_{purpose}_{segment}_ROOT |
| Destinations | dist         | hwy_skim.dist_capped                   |
| Destinations | size         | zone_tbl.dc_size                       |
| Destinations | shadow_price | zone_tbl.shadow_price                  |
    
      * The source file (e.g. hwy_skim) must match the source file names
        setup in the template mdl file. 'size' and 'shadow_price' are required
        variables as well as 'zone_tbl' and 'hwy_skim' sources.
  * `expr_vars`
    * Optional named array
    * Used to evaluate any {variables} found in the parameter files.
  * `output_matrix`
    * String
    * Path to the output directory. This is the folder where all outputs will
      be stored.
