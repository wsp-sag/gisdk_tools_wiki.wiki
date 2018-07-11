**[[Back to All Functions|All-Functions]]**

### Macro "GT - Create Highway Networks" (MacroOpts)

Creates a fully-specified highway network file (.net) using paramter files.
More complex version of "Create Simple Highway Network".

Inputs (all in a named array)

  * hwy_dbd
    * String
    * Path to the highway DBD file to create a .net file from
  * settings_tbl
    * String
    * Path to a csv with network settings (except field definitions). The file
      should be organized as shown below. The "default" network provides base
      settings for all networks. Other networks (like "da") can overwrite these
      settings with their own values.

      | Network | Parameter       | Value                             | Description                                                 |
      |---------|-----------------|-----------------------------------|-------------------------------------------------------------|
      | default | link_query      | Walk = 1 or Drive = 1             | The subset of links to be included in the .net file         |
      | default | out_file        | net.net                           | File name of output .net file.                              |
      | default | uturn_degrees   | 10                                | Tolerance that defines a u-turn. Default is 10.             |
      | default | through_degrees | 30                                | Tolerance that defines a through movement. Default is 30.   |
      | default | time_units      | Minutes                           |                                                             |
      | default | distance_units  | Miles                             |                                                             |
      | default | left_tp         | 0                                 | Penalty for left turns (in time_units). -1 means prohibited |
      | …       |                 |                                   |                                                             |
      | etc.    |                 |                                   |                                                             |
      | …       |                 |                                   |                                                             |
      | da      | link_query      | HOV = 0 & (Walk = 1 or Drive = 1) |                                                             |
      | da      | out_file        | da_{period}.net                   |                                                             |

  * fields_tbl
    * String
    * Path to a csv with the link and node fields to include in .net. AB/BA 
      field specs can include expression variables (e.g. {period}). These will
      be normalized using the 'expr_vars' array. For example:

      | layer | net_field_name | ab_field_name  | ba_field_name  |
      |-------|----------------|----------------|----------------|
      | link  | Length         | Length         | Length         |
      | link  | FFTime         | FFTime         | FFTime         |
      | link  | InitCongTime   | InitCongTime   | InitCongTime   |
      | link  | WalkTime       | WalkTime       | WalkTime       |
      | link  | Alpha          | Alpha          | Alpha          |
      | link  | Capacity       | ABAMCapE       | BAAMCapE       |

  * period
    * Time of day
  * expr_vars
    * Optional named array
    * Lookup for any {variables} in the parameters file. 'period' is included
      by default.
  * out_dir
    * String
    * Path to the output directory where the .net files will be created. The
      file name itself is specified in 'settings_tbl'.
  * label
    * Optional string
    * Network label. Default is "network".
