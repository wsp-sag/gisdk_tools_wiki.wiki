[**HOME**](Home) » [**SETUP GUIDE**](Setup-Guide) » **Setup Submodule**

# Overview

Designing this library as a submodule greatly increases the power of what can
be accomplished. Submodules provide a clean method for linking all models on the
GT platform together allowing them to share updates and improvements made during
the development work of any travel model.

# Introductory Readings

First, read the following information on working with submodules.

- [From the command line](https://github.com/blog/2104-working-with-submodules)  
- [In SourceTree](https://blog.sourcetreeapp.com/2012/02/01/using-submodules-and-subrepositories/)

Understanding the steps in either of these guides will allow you to bring GT
into your projects using the same approach. As a general rule, it is best if the
`gisdk_tools` folder is in the same folder as the other GISDK code. Hickory, for
example:

![](images/setup/hickory_src.png)

# Updating the GT submodule

A key feature of submodules is that your project does not update automatically
if someone updates the `gisdk_tools` library. This prevents changes from breaking
your travel model. If and when you do decide to update the GT submodule, you
will need to check to make sure everything in your model is still working. Some
changes could break backwards compatibility.

# Tagging GT

A great idea is to tag the GT repository commit being used for your final model
deliverable. When looking at the GT tags, it will be clear which models are
using which version of the repository. For example, [v0.9 of the Hickory
model](https://github.com/pbsag/HickoryNC/releases/tag/v0.9) is tagged to [this](https://github.com/pbsag/gisdk_tools/releases/tag/Hickory_v0.9) commit.
