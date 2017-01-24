# Purpose
There are thousands of undocumented functions in the GISDK language. When you ask Caliper support how to a specific task, they will often respond with one of these functions that do exactly what you want. The purpose of this page is to catalog these as we learn about them. Please feel free to contribute, but make sure to use consistent formatting for each function entry to keep this page clean and useful.

# Template for including a function
**Function Name _e.g. Name() or RunMacro("Name")_**  
Brief description of what the function does  
`Name(argument1, argument2)`
  * `argument 1` - type (string, real, etc.) - description
  * `argument 2` - type (string, real, etc.) - description

`Example`

# Functions

**CreateMatrixFromScratch()**  
Allows the user to create an empty matrix by simply specifying the dimensions.  
`CreateMatrixFromScratch(mtx_label, num_rows, num_columns, opts)`
  * `mtx_label` - String - Label of the new matrix
  * `num_rows` - Integer - Number of rows in the matrix
  * `num_cols` - Integer - Number of columns in the matrix
  * `opts.[File Name]` - String - Full path of the matrix file to be created
  * `opts.Type` - String - Whether the matrix holds "float" or "integer" values
  * `opts.Tables` - Array of strings - List of core names that the matrix is to contain
```
numtaz = 1000
opts = null
opts.[File Name] = “foo/bar.mtx”
opts.[Type] = "float"
opts.[Tables] = {"SOV", "HOV", "SUT", "MUT"}
CreateMatrixFromScratch("AM Trip", numtaz, numtaz, opts)
```
