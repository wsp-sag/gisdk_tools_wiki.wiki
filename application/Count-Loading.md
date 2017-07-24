[**HOME**](Home) » [**APPLICATION**](Application) » **Count Loading**

## Overview

`gisdk_tools` contains a generalized count loading macro `Load Counts` that has
a number of powerful features. The macro is designed to be called from any GISDK
script, but a dialog box (GUI) has been created to help work with it manually.

This tool was created to handle a number of short-comings found in
standard approaches when applied to complex networks. The OahuMPO master highway
network is very complex, with the H1 interstate being represented in sections
buy up to eight parallel links (HOV, zipper, general, shoulder).

Reasons to use this:

  * Handles complex cross sections and geographies
  * Provides feedback on counts to facilitate manual review
  * General enough to be applied to any TransCAD network

## Setup

The macro itself has a detailed header comment that explains what each input
variable is. The bottom of the script has a `load counts` dbox that can act as
an example. The dialog box can be opened using the GISDK Developer's Kit toolbar
in TransCAD (dbox name is `load counts`). Because this macro depends on other
functions in the gisdk_tools library, make sure to compile the "!Compile
This.lst" file in the gisdk_tools folder - not just the "load_counts.rsc" file.

This guide assumes you are familiar with running dialog boxes and/or setting up
add-ins in TransCAD and does not provide those basic steps. If you are not, see the
TransCAD help page "Installing and Running Add-Ins" or look to model user's
guides for concrete examples.

## The Dialog Box

![](images/count_loading/dialog_box.png)

The screenshot above shows the dialog box filled out and ready to run the
count loading macro for the OahuMPO master highway network and count layers.

  * Highway
    * The highway geographic file (.dbd)
  * Road Name Field
    * This field will be used to differentiate links of different facilities.
  * Road Lane Fields
    * Highlight all fields that convey lane information.
    * The total number of lanes is used to distribute count volume between
      multiple links of the same facility.
    * Note that in OahuMPO, lanes are defined by time of day.
  * Exclusion Query
    * Defines links that should not be tagged with count points.
    * Write the query exactly as you would write it in TransCADs other tools.
      * note the brackets
    * In the Oahu model, a FACTYPE of 12 denotes centroid connectors.
  * Count
    * The count geographic file (.dbd)
  * Count Station ID
    * This field will be tagged to the highway layer.
    * Identifies on the link which count the volume came from.
    * Can be the "ID" field (as in Oahu) or a different field.
  * Count Volume
    * This field contains the volume that will be assigned to the links.
  * Max Search Distance (ft)
    * This is the maximum radius around the count point to search for links.
    * If no links is found within this radius, the point is skipped.
    * Default: 100 ft
  * ROW Distance (ft)
    * This is the length of the perpendicular line drawn through the count
      point. It represents the cross section width.
    * Default: 200 ft

Pressing "Load Counts" will start the process. The "Clear Workspace" button is
provided to quickly reset all open items if the procedure crashes.

## How it works

The key concept in this approach is that a line is drawn through the count
point perpendicular to the nearest link. Links that intersect with this line
are placed into a selection set of potential links to tag with the count info.
This is an improvement over the usual procedure of creating a circular buffer
around the count. This method allows the link headings to be used to improve
accuracy.

Once all intersecting links are selected, those with a road name different from
the link nearest the count are removed.

![](images/count_loading/example_one.png)

Once the links to tag have been determined, each link is tagged with the count
ID. The volume is split among the links based on the number of lanes. Consider
the simplest example where a 4-lane freeway is represented by two, one-way
links. Each link has 2 lanes. In this case, the count volume will be divided
between the two links evenly.

## Notes on Road Name

The road name field is critical in differentiating links that belong together
or to other facilities. As a result, care should be taken to make sure the field
is setup to lead to the correct result. Consider two scenarios on the same
segment of road:

The road segment has two, one-way links representing general purpose lanes and
two, one-way links representing HOT lanes.

Scenario 1:
The count information you have is for the entire facility (GP and HOT lanes
together). In other words, there is only one count point near the facility. In
this case, make sure that every link shares the same road name. This way, the
count volume will be spread across all links based on their lanes.

You can use another field to differentiate GP and HOT. You can consider
maintaining two road name fields, using an HOT flag field (1 or 0), or some
other approach.

Scenario 2:
You have two count points at the same facility. One is for the GP lanes while
the other is for HOT. In this case, use a different road name for the HOT lanes.

## Manual Review

In addition to tagging the count's station ID and volume, the procedure also
keeps track of a number of things to facilitate manual review. Upon completion,
the analyst will be looking at a map. The count layer of this map will be active,
and will have a number of selection sets to guide the review process.

![](images/count_loading/selection_sets.png)

The image below shows one of the points in the "no nearest link" set. It is too
far away from a model link to get tagged. Manual review can decide if the count
should be moved closer to the link.

![](images/count_loading/no_nearest_link_1.png)

Other selection sets provide information on the number of links dropped due to
differences in road name attributes. These are useful to make sure that your
road name attribute is coded properly.

Another selection set on the link layer shows all the links that have been
tagged by the process. This makes it easier to see which link a count was tagged
to, even if it isn't obvious. In the image below, it would be difficult to tell
which link count 300 was tagged to, but the red highlight makes it obvious.

![](images/count_loading/tagged_link_set.png)
