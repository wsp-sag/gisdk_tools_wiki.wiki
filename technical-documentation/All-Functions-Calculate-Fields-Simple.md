**[[Back to All Functions|All-Functions]]**

### Macro "Calculate Fields - Simple" (MacroOpts)

Uses a specially-formatted parameter file to quickly calculate fields from
other fields multiplied by factors. Useful for simple equilency operations
or when the factors themselves are the parameters of interest
(e.g. production/attraction rates).

Inputs (all in a named array)
  * `table`
    * String or gplyr data frame
    * Either a path to a table file (bin or csv) or the data frame where the cross
      walk will take place.
  * `param_file`
    * String
    * The CSV file used to convert.  Must have a "from_field", "to_field",
      "to_desc", and "from_factor" columns.  Data in the from_field is added into
      to_field after applying the factor.  "to_desc" is used as the field
      description for the "to_field" and helps users understand model output.
    * Each row of the table generates the following formula:  
      to_field = to_field + factor * from_field
  * `expr_vars`
    * Optional named array
    * Used to evaluate {variables} found in `equiv_tbl`  
  * `skip_missing`
    * Optional true/false
    * If true, will skip over any rows where the `from_field` isn't present in
      `table`.
    * If false (default), will throw an error if fields are missing.    
  * `start_fields_at_zero`
    * Optional true/false
    * True by default. Sets all 'to_field' entries to zero before executing
      the parameter file. This prevents multiple calls to the macro from
      incrementing the fields repeatedly. Set to False if that is desired.
      If, however, a 'to_field' is listed multiple times in 'param_file', it will
      increment.
