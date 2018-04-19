**[[Back to All Functions|All-Functions]]**

### Macro "Gravity" (MacroOpts)

Provides a general gravity model that leverages parameter files and abstracts
away some of the complexity with TransCADs base function.

Inputs
  * MacroOpts
    * Named array containing all input variables.
  * se_bin
    * String
    * Full path to the socio-economic bin file.
  * skim_file
    * String
    * Full path to the skim matrix that will be used for impedance.
  * param_file
    * String
    * Full path to the parameter file that controls model behavior.
  * period
    * String
    * Time period (e.g. "AM"). Used to extract a subset of parameters. Is also
      included in the output file name.
  * output_dir
    * String
    * Full path to the directory where the resulting trip matrix is written.
      
Returns
  Nothing. Writes out a trip matrix to 'output_dir'
