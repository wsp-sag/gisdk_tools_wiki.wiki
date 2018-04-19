**[[Back to All Functions|All-Functions]]**

### Macro "test da"

This macro reads the example data and parameters in the GT repository, performs
the delay allocation method, and then checks the results against known answers.
This way, it will be easy to determine if the algorithm is broken by a
modification to the script.

There is no way to automatically locate the directory of this script on
different computers without compiling to UI. Instead, modify the 'test_dir'
variable in the script to point to the "unit_test" folder before testing. Try
to avoid commiting that change to the repo.
