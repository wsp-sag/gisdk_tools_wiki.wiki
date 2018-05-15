**[[Back to All Functions|All-Functions]]**

### Class "df" (tbl, desc, groups)

Creates a new class of object called a data_frame. Allows tables and other data
to be loaded into memory and manipulated more easily than a standard TC view.
Designed to mimic components of R packages `dplyr` and `tidyr`.

Inputs
  * tbl
    * Optional named array or string
    * Loads table data upon creation. If null, the data frame is created empty.
      If a string, must be a CSV or BIN file path. See the example below for a
      named array.
  * desc
    * Optional named array
    * Provides descriptions for each column in the data frame. Names must match
      column names in tbl.
    * The descriptions will only be visible if written to a bin file.
  * groups
    * Optional array of strings
    * Lists the grouping fields.
    * Set with `group_by()`

Create an empty data_frame by calling  

`df = CreateObject("df")`

Create a data frame with a starting table by passing a named array

```
tbl.a = {1, 2, 3}
tbl.b = {"a", "b", "c"}
desc.a = "This is a column of numbers."
desc.b = "This is a column of letters."
df = CreateObject("df", tbl, desc)
df.view()
```

| a | b |
|---|---|
| 1 | a |
| 2 | b |
| 3 | c |

