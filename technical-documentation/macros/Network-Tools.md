**[[HOME|Home]] » [[TECHNICAL DOCUMENTATION|Technical-Documentation]] » [[MACROS|Macros]] » NETWORK TOOLS**

Tools like project managers, count loading, and other GIS/network related tasks
are in the `network_tools` directory.

## Highway Capacity

These tools leverage the hcmr package built in R, which has some issues. Most
importantly, NCDOT has declined to make the repository open source, which makes
it difficult to bring into new models. In addition, after coding the HCM equations
faithfully and plotting their results over a range of attributes, some problems
were detected ([details](http://pbsag.github.io/hcmr/)).

- [Hourly Capacity](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HCMCapacity.rsc#L1-L21)
- [Assign FT to Ramps](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HCMCapacity.rsc#L122-L137)

## Highway Project Manager

For help using the highway project manager during model application, see
[[Highway Manager|Highway-Manager]].

- [Highway Project Management](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L1-L55)
    - [Get Project Groups](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L175-L183)
    - [Get Project Attributes](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L202-L204)
    - [Get Project's Group](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L227-L229)
    - [Check Project Group Validity](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L252-L254)
    - [Clean Project Groups](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L318-L322)
        - [Create Project Set](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L418-L431)
        - [Delete Empty Project Groups](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L455-L457)
        - [Get All Project IDs](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L483-L489)
        - [Create Project Group](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L510-L512)
        - [Move Project To Group](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/HighwayProjectManagement.rsc#L533-L537)

## Transit Project Manager

For help using the transit project manager during model application, see
[[Transit Manager|Transit-Manager]].

This section is organized with one main macro `Transit Project Manager` that
calls the others.

- [Transit Project Management](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/TransitProjectManagement.rsc#L39-L73)
    - [Create Scenario Route System](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/TransitProjectManagement.rsc#L112-L114)
    - [Update Scenario Attributes](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/TransitProjectManagement.rsc#L337-L339)
    - [Check Scenario Route System](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/TransitProjectManagement.rsc#L399-L401)
    - [Convert ProjID to RouteID](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/TransitProjectManagement.rsc#L517-L537)
    - [Get Route Length](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/TransitProjectManagement.rsc#L583-L610)

## Load Counts

- [Load Counts](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/load_counts.rsc#L1-L85)
- [load counts](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/load_counts.rsc#L386-L389)(dialog box)

A test macro showing how to call the `Load Counts` macro (without the dbox) can
be seen [here](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/load_counts.rsc#L545-L561).

## Delay Allocation Method

A method for project prioritization.

- [Delay Allocation](https://github.com/pbsag/gisdk_tools/blob/7e169ab5de7b7deb12aeb7a3f23a9a711b2e1d10/network_tools/delay_allocation/delay_allocation.rsc#L12-L75)

## Network Utilities

These macros are basic/general enough to be used in the creation of other
processes dealing with networks.

- [Add Link](https://github.com/pbsag/gisdk_tools/blob/63533318e37bf6093db4a21fdfd73121e9a5b0d6/network_tools/network_utilities.rsc#L11-L41)
- [Get Local Azimuth](https://github.com/pbsag/gisdk_tools/blob/12c3b62ded7b4794e4964aa811ebdc3665d0edb4/network_tools/network_utilities.rsc#L162-L173)
- [Copy RTS Files](https://github.com/pbsag/gisdk_tools/blob/12c3b62ded7b4794e4964aa811ebdc3665d0edb4/network_tools/network_utilities.rsc#L202-L232)
- [Get RTS Highway File](https://github.com/pbsag/gisdk_tools/blob/12c3b62ded7b4794e4964aa811ebdc3665d0edb4/network_tools/network_utilities.rsc#L294-L310)
- [Create Simple Highway Net](https://github.com/pbsag/gisdk_tools/blob/7e169ab5de7b7deb12aeb7a3f23a9a711b2e1d10/network_tools/network_utilities.rsc#L345-L375)
