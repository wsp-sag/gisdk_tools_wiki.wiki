**[[Back to All Functions|All-Functions]]**

### Macro "Gravity2" (MacroOpts)

Provides a general gravity model that leverages parameter files and abstracts
away some of the complexity with TransCADs base function.

Uses the Distribution.Gravity object instead of "TCB Run Procedure".
In the latest build of TC 8 (currently 22150), the old TCB gravity procedure
destroys too many progress bars.

Inputs (all in a named array)
  * `se_bin`
    * String
    * Full path to the socio-economic bin file.
  * `skim_file`
    * String
    * Full path to the skim matrix that will be used for impedance.
  * `param_file`
    * String
    * Full path to the parameter file that controls model behavior.
  * `period`
    * String
    * Time period (e.g. "AM"). Used to extract a subset of parameters. Is also
      included in the output file name.
  * `output_matrix`
    * String
    * Full path where the resulting trip matrix is written.
      
Returns
  An array of results from the gravity application. Also, writes out
  `output_matrix`.
