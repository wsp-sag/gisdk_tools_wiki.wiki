[**HOME**](Home) » [**SETUP GUIDE**](Setup-Guide) » **Setup GISDK**

# The .lst file

Complex GISDK models *should* have their script broken up and organized into
separate files. If not, a single `.rsc` file will become long and hard to
maintain. TransCAD supports this multiple-rsc approach by using a `.lst` file.
This is a simple text file the lists the paths to all `.rsc` files that should
be compiled when the `.lst` file is compiled.

As of TransCAD v6, the `.lst` file supports relative referencing. For example,
if `compile.lst`, `script1.rsc`, and `script2.rsc` are located in

`C:\model\src`

then `compile.lst` should look like this (the entire path is not needed):

```
script1.rsc
script2.rsc
```

If the `gisdk_tools` folder is in the same directory, you would add the basic
model utilities script like so:

```
script1.rsc
script2.rsc
gisdk_tools\ModelUtilities.rsc
```

# Required .rsc files

For almost any application of `gisdk_tools`, you will want to the following
files in your project:

```
ModelUtilities.rsc
gplyr\gplyr.rsc
```

These provide the lowest-level building blocks and tools. From there, other
script files can be added depending on what you want to bring in to the model.
For example, to add in the destination choice tool, add

`Distribution.rsc`

to your `.lst` file. This file contains a macro for both gravity and destination
choice models.
