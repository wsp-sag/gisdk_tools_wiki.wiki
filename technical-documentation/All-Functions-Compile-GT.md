**[[Back to All Functions|All-Functions]]**

### Macro "Compile GT"

Creates a compiled UI of GT ready for client delivery or integration into their
model. Also runs docstrings to document all functions and update the .lst file.
The markdown docstrings files should be moved to the wiki repository.

**Note:** Call this using the "Compile" and "Test" buttons on the GISDK
Developer's Toolbar.

### Model integration
Integrate the compiled UI into a model using `SetLibrary(path_to_ui)`.

Returns
  * Nothing. Creates gisdk_tools.dbd in the gisdk_tools folder.
