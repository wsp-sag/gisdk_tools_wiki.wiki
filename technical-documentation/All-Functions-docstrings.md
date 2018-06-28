**[[Back to All Functions|All-Functions]]**

### Macro "docstrings" (dir, create_lst)

This is a simple text file parser that runs through every .rsc file in a
directory (and subdirectories) and pulls out macro names into a markdown file.
To create a sub-page with detailed macro documentation, use a comment block
above the macro like so:

```  
 /*doc  
 These are detailed comments. Markdown is supported  
```  

To not document a macro, use `/*dontdoc` to open the comment block like so:

```
 /*dontdoc  
 Some comments for an internal macro not meant to be called directly.  
```

In addition to creating the .md pages, it can also writes relative paths to all
rsc files to !gisdk_tools.lst in `dir`. This makes it easier to include
gisdk_tools by copy/pasting into a project .lst file.

Inputs
  * `dir`
    * Optional string
    * Full path of the directory to document. All .rsc files inside will be
      documented.
    * If null, will prompt user to select a folder.
  * `create_lst`
    * Optional true/false
    * Whether to create the list file (.lst).
    * If null, will prompt user to choose.
    
Returns
  * The path to the lst file if created.
