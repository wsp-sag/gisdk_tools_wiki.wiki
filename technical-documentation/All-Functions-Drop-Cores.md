**[[Back to All Functions|All-Functions]]**

### Macro "Drop Cores" (matrix, cores)

Improved version of TransCADs DropMatrixCore(). Mainly, it can drop the
first matrix core. If dropping the first core, the matrix cannot be open
in TransCAD. (This also means you have to pass the matrix path instead of
the handle.)

Inputs
  * matrix
    * String or matrix handle
    * If string, it is the full path to the matrix file.
  * cores
    * String, array, or vector of strings
    * Core(s) to drop.
    
Returns
  * The handle of the matrix.
