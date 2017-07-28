**[[HOME|Home]] » [[TECHNICAL DOCUMENTATION|Technical-Documentation]] » [[MACROS|Macros]] » ASSIGNMENT**

Currently, the only macro is for origin-based user equilibrium assignment as was
used in the Hickory, NC model. Importantly, it is setup to support state of the
art assignment and feedback (1e-6 convergence and independent feedback for each
time period)

- [OUE Assignment](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/Assignment_Highway.rsc#L10-L75)

See how the project code is setup to use this in the Hickory model ([private
repo](https://github.com/pbsag/HickoryNC/blob/8f5748dd82918dbe993b40fe2f0e9fc4845f0604/src/gisdk/11%20-%20HighwayAssignment.rsc#L46-L73))

```
Macro "Run Highway Assignment"
  UpdateProgressBar("Run Highway Assignment", 0)

  scen_dir = MODELARGS.scen_dir
  period = MODELARGS.period

  // Set options for the OUE macro call
  opts = null
  opts.period = period
  opts.hwy_dbd = MODELARGS.hwy_dbd
  opts.cycle = MODELARGS.cycle
  opts.asn_dir = scen_dir + "/outputs/assignment"
  opts.trip_mtx = opts.asn_dir + "/assignment_" + period + ".mtx"
  opts.toll_mtx = null
  opts.net_file = scen_dir + "/outputs/networks/" + period + "net.net"
  opts.class_param_file = scen_dir +
    "/inputs/assignment/assignment_class_parameters.csv"

  {rmse, prmse} = RunMacro("OUE Assignment", opts)

  RunMacro("Close All")
  return({rmse, prmse})
EndMacro
```
