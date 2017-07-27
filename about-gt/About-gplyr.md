**[[HOME|Home]] » [[ABOUT GT|About-GT]] » ABOUT GPLYR**

# Overview

The basic task of data munging is difficult in base GISDK. Tables are hard to
work with, and even adding columns is not straight forward. In addition, many
people working with GISDK are also familiar with R's
[tidyverse](http://tidyverse.org/) of functions for data munging. "gplyr" (or
dplyr for GISDK) makes many of these functions available. Even complex tasks
like spreading and gather tables is supported.

Limitations in GISDK's object-oriented support to limit some of what is possible.
For example, operators cannot be overloaded, and the familiar `%>%` operator
is not available.

`gplyr` is most useful for simple summary tasks where you don't want the overhead
of moving from GISDK to R. It is also useful for clients who demand GISDK-only
models.

# Starting with gplyr
Working with gplyr starts by creating a data frame object in GISDK.

`df = CreateObject("df")`

From there, a CSV file can be read in using:

```
df.read_csv(path_to_csv_file)
```

If using the [unit test csv
table](https://github.com/pbsag/gisdk_tools/blob/master/gplyr/unit_test_data/example.csv)
provided with this repo, a simple calculation to multiply the Count column by
two would look like:

```
df.mutate("Count2", df.get_vector("Count") * 2)
```

It could be written back out using:

```
df.write_csv(path_to_new_csv_file)
```

A group-and-summarize task would look like the code below, with the result
being a data frame with unique combinations of Size and Color and the sum and
average of the Count field.

```
df.read_csv(path_to_csv_file)
df.group_by({"Size", "Color"})
summary.Count = {"sum", "average"}
df.summarize(summary)
```

# Unit testing

`gplyr` makes use of some basic unit testing script (`Macro "test gplyr"`).
These functions read/write/munge the example data files and compare them to
known outputs. If making a change or a pull request, these checks must pass.
