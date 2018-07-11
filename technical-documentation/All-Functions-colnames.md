**[[Back to All Functions|All-Functions]]**

### Macro "colnames" (MacroOpts)

Either returns vector of all column names or sets all column names. Use rename()
to change individual column names.

Inputs (all in named array)
    * new_names
      * Optional array or vector of strings
      * If provided, the method will set the column names to new_names instead
        of retrieve them
    * start
      * Optional string
      * Name of first column you want returned
      * Defaults to first column
    * stop
      * Optional string
      * Name of last column you want returned
      * Defaults to last column

Returns
  By default, returns an array of column names.
