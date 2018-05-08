**[[Back to All Functions|All-Functions]]**

### Macro "Split Trips by Mode" (MacroOpts)

Uses standard matrix outputs from GTs distribution and MC macros to create a
trip matrix by mode.

Standard GT distribution output matrices have cores like:
  * HBW_v0
  * NHB_all
  * etc.
  
Standard GT MC output mactrices have cores like:
  * probabilities_HBW_v0_da
  * probabilities_NHB_all_w_lr
  * etc.
  
The `coeffs_file` file from `GT - Mode Choice NLM` is used to determine
the unique combinations of purpose and segment. Then, the trip matrix is split
into modal cores using the probability cores from the MC matrix.

Inputs
  * trip_matrix
    * String
    * Path to the trip matrix.
  * prob_matrix
    * String
    * Path to the 
  * coeffs_file
    * String
    * Path to the same coefficients file used in `GT - Mode Choice NLM`.
  * output_matrix
    * String
    * Path to the output matrix to be created.
  * period
    * Optional string
    * Time period (e.g. "AM", "OP", etc.). Only used to filter the `coeffs_file`
      if that file has a period column.

Returns
  * Nothing. Creates `output_matrix` by removing the total trip cores
    (e.g. HBW_v0) and replacing them with modal cores (e.g. HBW_v0_da).
