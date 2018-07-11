**[[Back to All Functions|All-Functions]]**

### Macro "Update MSATime" (MacroOpts)

During assignment, GT saves the MSA travel time to a "___MSATime" field (3
underscores), but this only happens on one net file. For feedback and skimming,
the other net files need to have the field added or updated.

Inputs (all in a named array)
  * net_settings_file
    * String
    * Full path to the csv file that describes the network settings. This is the
      same file used by GTs create network functions. Highway or transit
      setting files can be used.
  * expr_vars
    * Optional array of strings
    * Used to evaluate variables found in net_settings_file.
  * congested_net_file
    * String
    * Full path to the .net file used in assignment that has the latest
      ___MSATime.
    * All networks to update must be in the same directory as this one.
  * dbd_or_rts
    * String
    * Full path to the highway DBD or transit RTS that the `net_settings_file`
      is based on.
