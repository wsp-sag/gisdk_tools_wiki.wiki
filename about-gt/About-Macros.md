**[[HOME|Home]] » [[ABOUT GT|About-GT]] » ABOUT MACROS**

# Overview

There are many macros designed to package multiple, base GISDK steps together
in easy-to-use functions.

# Organization

The organization of the macros is driven on one hand by a desire to keep things
organized and on the other by a limitation in GISDK. In GISDK, all the scripts
required to compile a model file must be listed in a text file with extension
".lst". Importantly, this file is not allowed to reference other LST files.
Because of this limitation, it is not possible to put all GT scripts into a
single LST file that is then referenced by your model code. Instead, you must
list every ".rsc" file from GT that you want to use.

This limitation has driven organization in the following way: All core/utility
macros, likely to be used in many different top level libraries, are stored in [ModelUtilities.rsc](https://github.com/pbsag/gisdk_tools/blob/master/ModelUtilities.rsc). They will all be loaded when including this file path in your LST file.

From there, the other scripts high-level functions by what they do. For example,
the macros to execute gravity or destination choice models are stored in
[Distribution.rsc](https://github.com/pbsag/gisdk_tools/blob/master/Distribution.rsc).

Later, functions and scripts related to network processing (highway and transit
managers and count loading) were placed into the `network_tools` folder.
Utilities specific to these tools are in the `network_utilities` script in the
same folder.
