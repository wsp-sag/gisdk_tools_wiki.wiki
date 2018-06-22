**[[Back to All Functions|All-Functions]]**

### Macro "Calibrate MC" (MacroOpts)

An autocalibration function for GT mode choice models. Wraps the `Adjust ASC`
function into a while loop that also runs model steps.

This function requires the model's project code to be more or less modular, 
with steps able to be called indepenently of the GUI. If the project code is
not like this:

  * Option 1
    * Refactor project code
  * Option 2 (assuming refactor is not possible)
    * Write a project-specific equivalent macro that wraps `Adjust ASCs` to do
      a lot of the heavy lifting.
  * Option 3 (assuming model non-standard outputs prohibit `Adjust ASCs`)
    * In this case, a completely customized calibration algorithm will be
      needed. You can still look to `Adjust ASCs` to understand what is
      involved.

Inputs
  * `model_steps`
    * Array of strings
    * Names of the model macros (in order) needed to update modal trip matrices.
  * `model_step_args`
    * Optional array of arguments needed for model steps
    * This is limited in functionality due to the syntax for passing arguments
      in TransCAD. Each model step can only have one argument; however, that
      argument can be an array of arguments. (See Example 2 below.)
  * `max_iters`
    * Optional numeric
    * Maximum number of iterations to perform calibration.
    * Defaults to 50.
  * `rel_gap`
    * Optional numeric
    * Value of %RMSE between observed and modelled modal percentages under
      which they are said to match.
    * Defaults to 0.1. ("zero-point-one percent")
  * `coeffs_file`, `target_file`, `modal_trip_matrices`, `equiv_file`
    * Arguments passed to `Adjust ASCs` macro. See that documentation for details.
      
Example 1:
```
opts = null
opts.max_iters = 50
opts.rel_gap = 0.1
opts.model_steps = {
  "Calc Mode Shares",
  "Apply Mode Shares"
}
opts.target_file = "Y:\\projects\\NRV\\repo\\docs\\data\\mc_targets.csv"
opts.coeffs_file = "Y:\\projects\\NRV\\repo\\master\\mode\\mc_coefficients.csv"
mode_dir = "Y:\\projects\\NRV\\repo\\scenarios\\Base_2016\\outputs\\mode"
opts.modal_trip_matrices = {
  mode_dir + "/_mc_modal_trips_AM.mtx",
  mode_dir + "/_mc_modal_trips_MD.mtx",
  mode_dir + "/_mc_modal_trips_PM.mtx",
  mode_dir + "/_mc_modal_trips_NT.mtx"
}
RunMacro("Calibrate MC", opts)
```

In the above example, the NRV model uses a global MODELARGS variable, and 
no arguments are needed to pass directly to the model steps. The example
below shows how the code would change with a more traditional model architecture.

Example 2:  
Given two model steps requring arguments:
```
Macro "Model Step 1" (scenario_directory)
  // does stuff
EndMacro

Macro "Model Step 2" ({arg1, arg2, arg3}) // note: they must be in an array
  // does more stuff
EndMacro
```

You would setup `model_steps` and `model_step_args` like so:
```
opts.model_steps = {
  "Model Step 1",
  "Model Step 2"
}
opts.model_step_args = {
  "Y:\\projects\\NRV\\repo\\scenarios\\Base_2016",
  {50, "true", "HBW"}
}
```
