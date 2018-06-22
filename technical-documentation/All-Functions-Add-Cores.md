**[[Back to All Functions|All-Functions]]**

### Macro "Add Cores" (mtx, cores, initial_values)

Enhanced version of TCs AddMatrixCore(). If the core already exists,
it is left alone instead of causing an error. Use `initial_values` to reset the
core to 0 (or null) if that is desired.

Inputs
  * string or matrix handle
    * Either a string pointing the matrix file to modify or it's handle.
  * cores
    * String or array of strings
    * Name of core(s) to add.
  * initial_values
    * Optional number or array of numbers
    * Values to fill the new cores with (must be numeric)
