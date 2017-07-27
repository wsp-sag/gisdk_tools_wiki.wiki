[**HOME**](Home) » [**APPLICATION**](Application) » **Roadway Manager**

# Intro
With this approach, highway projects are managed using a master network and a
CSV file of projects to include in each scenario.  When a scenario is being
created, the model reads the user-provided list of project IDs, and includes
those projects in the scenario network.

This arrangement facilitates model application in a number of ways.

  * Maintains projects in a central database
  * Avoids repetitive coding tasks
  * Provides clarity as to which projects are included in a scenario

This page provides guidance on how to use the highway project management system,
which has been designed to be light weight and easy to learn.

# HighwayProjectList.csv

Each scenario must have a copy of this file as an input.  It is located in the
top level of the scenario directory.

![PList Location](images/highway_manager/project_list_location.png)

The file contains a single column named "ProjID" along with a list of project
IDs that will be included in the scenario.

![PList](images/highway_manager/project_list.png)

This file must be present even if no projects are being included in the scenario
(a base year network).  In this case, the "ProjID" column would simply be blank.

# Master Network

The geodatabase contains fields for base and project attributes. Project
attribute fields are grouped together to allow for overlapping projects. For
example, a model could use the following base year fields for capacity and speed
determination:

  * HCMType
  * PostedSpeed
  * ABLanes
  * BALanes
  * HCMMedian
  * Terrain

A group of project fields is added to the database as shown below. The prefix "p1" identifies each field as part of a project group.

  * p1ID
  * p1HCMType
  * p1PostedSpeed
  * p1ABLanes
  * p1BALanes
  * p1HCMMedian
  * p1Terrain

If the ID listed in a link's "p1ID" field is found in the scenario project list,
the project attributes will overwrite the base attributes. In this way, any
base year field can have a project version by simply including the "p1" prefix
and the name in a new column.

If projects overlap, another set of project fields must be created:

  * p2ID
  * p2HCMType
  * etc.

While multiple groups of project fields can exist (p1, p2, etc.), a project must
be fully defined in one group. In other words, for a given project, don't put
some of the attributes in the p1 fields and others in p2. This extra restriction
makes more advanced processing of overlapping projects simpler. The tool also
comes with a utility macro "Clean Project Groups" to correct any issues. The
master network is checked every time the roadway manager is executed. If
problems with the project fields are found, the cleaning program is run before
quitting.

## New location and road closure projects
During scenario creation, after selecting the appropriate project attributes,
the model takes a second pass over the network.  If any link has null values for
all attributes, it is removed.

Knowing this, coding road closures or new-location projects is simple.  For road
closures, the project fields are empty except for the project ID. If the project
ID is included in the scenario, the null values will overwrite the base year
attributes, which will cause the link to be removed. New-location projects have
project attributes and empty base attributes.  This way, the links are removed
unless the project is selected for that scenario.

## Project Priority
If two, overlapping projects are both included in a scenario, the project listed
last in the project list has priority. Its attributes will be included in the
final scenario network. The makes it easy to copy another scenario's project
list, add a new project ID to the end of the list, and be confident that those
attributes will be used.

# Managing Projects Off-Model
All planning agencies have a database or excel sheet of roadway and/or transit
projects. These sheets include details on numerous aspects of the project, many
of which aren't needed by the model. The best idea is to continue using these
data sets to manage/track projects. They can be integrated with model by simply
including an extra field that contains the model project ID (if applicable).
Model scenarios can be created by simply selecting projects from these lists and
pasting the IDs into a scenario's `HighwayProjectList.csv`.
