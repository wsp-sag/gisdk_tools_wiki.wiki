**[[Back to All Functions|All-Functions]]**

### Macro "Create Directory" (dir)

Simple improvement on TCs CreateDirectory(). This only creates a directory if it
doesn't already exist. It does not throw an error like CreateDirectory(). It
also normalizes the path of `dir` (resolves relative paths and removes any
trailing slashes).

Inputs
  * dir
    * String
    * Path of directory to create.
