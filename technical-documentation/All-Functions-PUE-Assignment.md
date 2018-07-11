**[[Back to All Functions|All-Functions]]**

### Macro "PUE Assignment" (MacroOpts)

Path-Based User-Equilibrium Assignment.

Inputs (all in a named array)
    * `period`
      * String
      * Name of period. Is used as a suffix for output file names.
    * `hwy_dbd`
      * String
      * Full path to the highway DBD
    * `cycle`
      * Integer
      * Feedback iteration/cycle
    * `asn_dir`
      * String
      * Full path to assignment directory. This folder will contain output
        from every assignment cycle located in a separate folder named "cycle_x".
    * `trip_mtx`
      * String
      * Full path to the matrix of trips to be assigned.
    * `toll_mtx`
      * Optional String
      * Full path to the matrix describing OD-based tolls
    * `net_file`
      * String
      * Full path to the .net file to use for assignment. Importantly, a single
        .net file is used for all classes found in `trip_mtx`. Exclusion queries
        control which links a class can use. As a result, the .net file used
        should include all links that any of the highway classes might use. For
        example, if there are da, sr2, and sr3 .net files, the sr3 network
        should be used.
    * `class_param_file`
      * String
      * Full path to the .csv file that contains the class-specific parameters.
      * This includes things like passenger-car-equivalents (PCEs),
        values of time, and link exclusion queries.
        
      | Class  | Term            | Value                  | Description                            |
      |--------|-----------------|------------------------|----------------------------------------|
      | da     | vot             | 1                      | value of time                          |
      | da     | pce             | 1                      | passenger car equivalent               |
      | da     | pce_field       | None                   | field based pce (if it varies by link) |
      | da     | exclusion_query | HOV > = 2 or Drive = 0 | query to use to exclude links          |
      | da     | toll_field      | n/a                    | field containing toll price of link    |
      | da     | toll_core       |                        | matrix core name for OD-based tolls    |
        
    * `vdf_opts`
      * (Optional) Named Array
      * Contains VDF field info for the conical VDF. Each option has a default value
        for field name. Importantly, these are not necessarily the field names
        in the hwy_dbd. Instead, they are the names in the .net file.
      * `fftime`
        * Free-flow time field.
        * Defaults to "FFTime"
      * `capacity`
        * Capacity on the link
        * Defaults to "Capacity"
      * `alpha`
        * Alpha value to use for the link
        * Defaults to "Alpha"
      * `preload`
        * Preload fields to use
        * Defaults to "None"
