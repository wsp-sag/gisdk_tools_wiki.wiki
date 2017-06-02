## Intro

`gisdk_tools` contains a generalized count loading macro `Load Counts` that has a number
of power features. It was created to handle a number of short-comings found in
standard approaches when applied to complex networks. The OahuMPO master highway
network is very complex, with the H1 interstate being represented in sections
buy up to eight parallel links (HOV, zipper, general, shoulder).

Reasons to use this:

  * Handles complex cross sections and geographies
  * Provides feedback on counts to facilitate manual review
  * General enough to be applied to any TransCAD network

## Setup

The macro itself has a detailed header comment that explains what each input
variable is. The bottom of the script has a "test load counts" macro that
acts as an example.

## How it works

The key concept in this approach is that a line is drawn through the count
point perpendicular to the nearest link. Links that intersect with this line
are placed into a selection set of potential links to tag with the count info.
Links with a road name different from the link nearest the count are removed.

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
You have two count points. One is for the GP lanes while the other is for HOT.
In this case, use a different road name for the HOT lanes.
