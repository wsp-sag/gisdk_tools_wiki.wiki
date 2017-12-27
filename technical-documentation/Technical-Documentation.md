**[[HOME|Home]] » TECHNICAL DOCUMENTATION**

# Overview

This section of the wiki includes guidance on proper GISDK style/syntax, notes
on hidden/undocumented GISDK functions as they are discovered, and a list of
all macros in GT organized by which file they are in.

Each macro should have a comment that contains:

- Description
- Inputs
- Returns (outputs)

*Note: A custom text parser in docstrings.rsc creates the simple list of macros.
Doxygen or Sphinx/Breathe could be investigated, as GISDK uses the same
commenting style as C++.*
