**[[HOME|Home]] » [[TECHNICAL DOCUMENTATION|Technical-Documentation]] » GISDK
STYLE GUIDE**

Properly written code is easier to read, follow, debug, and improve. Taking a
small amount of time to write clean code will save you and others a significant
amount of time in the future.

These are styles and conventions that we have begun to implement in our work. 
They are subject to change and/or evolution as more developers join the
projects. We invite others involved with TransCAD development to participate.

# Script Layout

A single GISDK script should accomplish only one primary purpose, though it may
contain more than one `Macro` definition if they are related to the model step.
It is preferable to write multiple scripts than to create an overly long
process.

# Line structure

Lines should be limited to 80 characters and only execute one statement or
function. Lines longer than this are difficult to view in terminals, the GISDK
debugger, or side-by-side. Function inputs should ideally occupy their own line,
indented within the function brackets. An acceptable (but not ideal) alternative
is to break the line to the opening bracket.

**Best**

    return(
      RunMacro("CreateAllStreetSkims",
        street_layer_file,
        outputs_dir,
        iteration_number,
        scenario_dir
      )
    )

**OK**

    return(RunMacro("CreateAllStreetSkims", street_layer_file, outputs_dir,
                    iteration_number, scenario_dir))

**Bad**

    return(RunMacro("CreateAllStreetSkims", street_layer_file, outputs_dir,
      iteration_number, scenario_dir))

**Worst**

    return(RunMacro("CreateAllStreetSkims", street_layer_file, outputs_dir, iteration_number, scenario_dir))

Indents should be two spaces, and never tabs.


# Operators
Operators, such as `+`, `=`, etc. should always have a space on both sides.
Commas should have a whitespace after, but never before.

**Good**

    x = y + 1

**Bad**

    x=y+1

# Naming
For variables, use lower case with underscores. Periods, in particular, must be
avoided as that creates a named array (see that section below). Also, avoid
obscure abbreviations. Use descriptive names.

**Good**
`survey_table`

**Bad**
`srvyTbl`

For function names, follow Caliper's convention of proper case with spaces.
Try to use descriptive names.

**Good**
`Macro "Run Mode Choice" (args)`

**Bad**
`Macro "runMC" (args)`

# Commenting

Comments should adequately describe the code using meaningful language.
Borrowing from [Google's Python documentation
style](https://google-styleguide.googlecode.com/svn/trunk/pyguide.html#Comments):

>Complicated operations get a few lines of comments before the operations
>commence. Non-obvious ones get comments at the end of the line.

```c
    /* We use a weighted dictionary search to find out where i is in
     the array.  We extrapolate position based on the largest num
     in the array and the array size and then do binary search to
     get the exact number. */

    if i & (i - 1) == 0:        // true iff i is a power of 2
```
Unlike their recommendation, do not assume that the reader of your code will
understand GISDK better than you.  Many clients are new to GISDK, or even coding
in general.  As a result, it is OK to explain the code if numerous loops or
complicated arrays are constructed.

Ideally, each macro and dialog box should have a comment block above it.

# Looping

**Update**: 
As of V6, TransCAD does support "foreach" style looping. The legacy style
still applies if you are writing code for V5 or earlier applications, but use
`for i in array` going forward. (Vectors and other collection types work, too.)
Also, use the legacy style if looping over multiple arrays (i.e. you cannot do
`for (i, j) in zip(array1, array2)`)

In order to keep looping clear and easy to modify, do not repeatedly use
subscripts in long or complex loops.  Instead, define variables using subscripts
at the beginning of the loop.  This makes the code easier to understand and
modify for the next user.

An exception can be made for very simple loops.

**Good (TC 8)**
```c
TimeOfDay = {"AM", "MD", "PM"}
for tod in TimeOfDay do
  FileName = tod + "_trips.bin"
  if tod = "AM" then do
    // more code
  end
end
```

**Also Good (Legacy)**
```c
TimeOfDay = {"AM", "MD", "PM"}
for t = 1 to TimeOfDay.length do
  tod = TimeOfDay[t]

  FileName = tod + "_trips.bin"
  if tod = "AM" then do
    // more code
  end
end
```

**OK**
```c
for t = 1 to TimeOfDay.length do
  FileName = TimeOfDay[t] + "_trips.bin"
end
```

**Bad**
```c
TimeOfDay = {"AM", "MD", "PM"}
for t = 1 to TimeOfDay.length do
  FileName = TimeOfDay[t] + "_trips.bin"
  if TimeOfDay[t] = "AM" then do
    // more code
  end
end
```

# Named Arrays

These are most commonly used by Caliper to pass large numbers of arguments into
Caliper-provided functions, but they provide access to powerful features, like
[indirection](https://en.wikipedia.org/wiki/Indirection), that are otherwise
missing from the language.

**Good (new to TC 8)**
```c
data = {
  Task1: "Wake Up"
  Task2: "Get Ready"
  Task3: "Go to Work"
}
```

**Good (legacy)**
```c
data = null
data.Task1 = "Wake Up"
data.Task2 = "Get Ready"
data.Task3 = "Go to Work"
```

Example of indirection:

```c
data = null
data.Number = 1
data.Letter = "A"
string = "Number"

data.(string) // returns 1. Note the ().
```

Named arrays can be nested to create complex structures.

**TC 8**
```c
data = {
  Task1: {
    SubTask1: "Open Eyes"
  }
}
```

**Legacy**
```c
data = null
data.Task1.SubTask1 = "Open Eyes"
```

# Directory Paths
Use forward slashes `/` instead of double backslashes `\\` to mark directory
paths. Always use relative references, which you can collect using
`GetInterface()` or `GetDirectoryInfo()`.

**Good**
```c
ui_dbd = GetDirectoryInfo() + "../model/directory"
```

**Bad**
```c
"C:\\\\folder\\model\\directory"
```

To store a path to a directory in a string variable, do not store the trailing
forward slash as part of the path. This is suggested because some GISDK macros
work on the `path_variable` and require no trailing forward slash.

**Good**
```c
path_variable = "C:/model/directory"
foo = path_variable + "/foo.txt"
```

**Bad**
```c
path_variable = "C:/model/directory/"
foo = path_variable + "foo.txt"
```
