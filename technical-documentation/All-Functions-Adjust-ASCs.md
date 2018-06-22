**[[Back to All Functions|All-Functions]]**

### Macro "Adjust ASCs" (MacroOpts)

Performs one update to MC alternative-specific constants by comparing trip
matrices by mode to a target file. All inputs must be the result of the GT
MC macros (or formatted to match them).

Inputs
  * `coeffs_file`
    * String
    * Path to the `coeffs_file` used by "GT - Mode Choice NLM". It lists the
      coefficients for each combination of purpose, segment, and mode. This
      is what gets adjusted. Example:
      
    | purpose | segment | section | term      | value   |
    |---------|---------|---------|-----------|--------:|
    | HBW     | v0      | asc     | da        | -999    |
    | HBW     | v0      | asc     | sr2       | 0       |
    | HBW     | v0      | asc     | sr3       | -3.0048 |
    | HBW     | v0      | asc     | walk      | -3.9589 |
    | HBW     | v0      | asc     | bike      | -5.6167 |
    | …       | …       | …       | …         | …       |
    | HBO     | ilvi    | coeff   | ivt_drive | -0.025  |
    | etc.    | etc.    | etc.    | etc.      | etc.    |
      
  
  * `target_file`
    * String
    * Path to file containing MC targets. Looks like the following:
    
    | target_name | target |
    |-------------|-------:|
    | HBW_il_da   | 15000  |
    | HBW_ih_sr2  | 30000  |
    
  * `modal_trip_matrices`
    * Array
    * Paths to trip matrices that should be combined into total trips.
    * Cores to use in calibration must follow the GT MC naming convention:
      purpose_segment_term (e.g. HBW_v0_da)
    * Other cores can exist in these matrices. If not in `coeffs_file`, they are
      ignored.
  * `equiv_file`
    * Optional string
    * Path to an equivalency between the modal matrix cores and the target file.
    * By default, it is assumed that each matrix core has an associated target
      in `target_file`,  but often the targets are more aggregate and require
      the matrix cores to be aggregated. In the example below, the matrix cores
      include segmentation by auto sufficiency and income. These are are
      collapsed to match targets, which only have market segmentation by income
      group (high and low).
      
      | core         | target     |
      |--------------|------------|
      | HBW_v0_da    | HBW_il_da  |
      | HBW_ilvi_da  | HBW_il_da  |
      | HBW_ihvs_sr2 | HBW_ih_sr2 |
      
  * `damp_factor`
    * Optional numeric
    * Value between 0 and 1 that dampens the adjustment factor. This reduces
      over-correction and helps ensure the calibration process converges.
    * Defaults to 0.75.
  * `backup_suffix`
    * Optional string
    * A backup of the original `coeffs_file` is created. This suffix is appended
      to the file name.
    * Defaults to "_original".

Returns
  * The %RMSE between the observed and estimated modal trips.
  * Updates the `coeffs_file` ASCs.
  * Creates a backup of the original `coeffs_file` with `backup_suffix` appended.
    (e.g. mc_coefficients_original.csv)
