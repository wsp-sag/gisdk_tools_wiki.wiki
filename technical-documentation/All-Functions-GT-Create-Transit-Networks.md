**[[Back to All Functions|All-Functions]]**

### Macro "GT - Create Transit Networks" (MacroOpts)

Creates fully-specified transit network files (.tnw) that can be used for
skimming or assignment.

Inputs (all in named array)
  * rts_file
    * String
    * Path to the route system file
  * settings_file
    * String
    * Path to the transit net settings CSV
  * output_dir
    * String
    * Path to the output directory where the .net files will be created. The
      file name itself is specified in 'settings_tbl'.
  * mode_table
    * Optional string
    * Full path to a CSV that defines transit attributes at the route layer.
    * A specific format is required.
  * period
    * String
    * The period name for the networks being created. (e.g. "PK", "AM", etc)
  * flip_drive_access
    * True/False
    * Only applies to drive-to-transit networks (networks where a drive link
      query has been set).
      * True: Flip access to walk and egress to drive.
      * False (default): Standard drive access and walk egress.
