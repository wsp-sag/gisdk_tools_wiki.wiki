**[[HOME|Home]] » [[GUIDES|Guides]] » GPLYR**

# Intro
Gplyr for GISDK is like dplyr for R (or pandas for Python). It provides a library
of functions to make basic data munging tasks easier. It uses the idea of a
data frame (a table of data held in memory) and verbs like mutate, select,
filter to do basic processing.

Many of the most popular verbs from dplyr and tidyr are present. In addition to
the basics like mutate and select, others like spread/gather, separate, and
bind_rows, are examples of more advanced functions that are available for use.
For a full list, see the technical documentation in this wiki.

# Using Gplyr

## Creating a data frame

Data frames are objects in GISDK. They store table data and have methods to
process that data. Creating one is simple:

```
df = CreateObject("df")
```

## Reading and writing data

Gplyr has a number of methods for reading in data from various sources.
`read_csv`, `read_bin`, and `read_dbd` are some examples. You can also read in
data when creating a data frame object.

```
df = CreateObject("df")
df.read_csv(csv_file_path)

// or

df = CreateObject("df", csv_file_path)
```

Writing is similarly straight forward. Methods like `write_csv` and `write_bin`
are self-explanatory. Other methods like `update_bin` provide options for
updating pre-existing files with new data.

`df.write_bin(bin_file_path)`

## Data Munging

Gplyr is limited by the underlying language it is abstracted from: GISDK. As
such, it looks a little different from dplyr, but picking it up is quick for R
users. The example below shows what a basic task would look like. The code takes
a  list of zones with socio-economic information like households, population,
and employment and summarizes population by county.

```
csv_file = "path_to_file/file.csv"

df = CreateObject("df", csv_file)
df.select({"TAZ", "County", "Population"})
df.group_by("County")
df.summarize("Population", "sum")
```

The resulting data frame would look something like the following:

| County | Population_sum |
|--------|----------------|
| A      | 100000         |
| B      | 150000         |
| C      | 50000          |

## Viewing data frames in TransCAD

The `view` method will display any data frame in an editor window in TransCAD.
This is handy when constructing code or debugging. Multiple data frames can be
displayed and labeled.

```
df1.view("label 1")
df2.view("label 2")
df3.view() // labels aren't required
```
