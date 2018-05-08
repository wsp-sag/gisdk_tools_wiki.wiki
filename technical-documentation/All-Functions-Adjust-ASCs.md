**[[Back to All Functions|All-Functions]]**

### Macro "Adjust ASCs" (MacroOpts)

Performs one update to MC alternative-specific constants by comparing trip
matrices by mode to a target file. All inputs must be the result of the GT
MC macros (or formatted to match them).

Inputs
  * `target_file`
    * String
    * Path to file containing MC targets. Looks like the following:
    
    | purpose | segment | alternative | percent |
    |---------|---------|-------------|---------|
    | HBW     | v0      | da          | 6       |
    | HBW     | v0      | sr2         | 6       |
    
  * `coeffs_file`
    * String
    * Path to the `coeffs_file` used by "GT - Mode Choice NLM"
  * `modal_trip_matrices`
    * Array
    * Paths to trip matrices that should be combined into total trips.
  * `damp_factor`
    * Optional numeric
    * Value between 0 and 1 that dampens the adjustment factor. Defaults to 
      0.75.
  * `backup_suffix`
    * Optional string
    * A backup copy of the `coeffs_file` is created. This suffix is appended
      to the file name.
    * Defaults to "_previous".

Returns
  * The %RMSE between the observed and estimated modal percentages.
  * Updates the `coeffs_file` ASCs.
  * Creates a backup of the previous `coeffs_file` with `backup_suffix` appended.
    (e.g. mc_coefficients_previous.csv)
