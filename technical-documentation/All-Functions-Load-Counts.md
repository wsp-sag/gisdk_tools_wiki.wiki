**[[Back to All Functions|All-Functions]]**

### Macro "Load Counts" (MacroOpts)

This macro loads count data from a point geographic file onto a highway
line geographic file. It is usually called from the "Load Counts" dialog box.
See the [[Count Loading User's Guide|Count-Loading]] for more information.

Inputs (all in a named array)
  * `hwy_dbd`
    * String
    * Full path to the highway line geographic file.
  * `count_dbd`
    * String
    * Full path to the count point geographic file.
  * `hwy_exclusion_query`
    * String
    * Query definition to exclude certain links from the tagging process.
      Centroid connectors, for example. Can be of the form "Select * where
      HCMType = 'CC'" or just "HCMType = 'CC'" Also recommend removing short
      links (less than 100 feet).
  * `max_search_dist`
    * Optional integer
    * The search radius around the count point. If no links are found within
      this distance, the count will not be loaded onto the network. Defaults to
      100 ft.
  * `row_dist`
    * Optional integer
    * Right of way distance. If an initial link is found within the
      max_search_dist, then a perpendicular line will be drawn to look for other
      links that might be representing the same facility. This variable
      (row_dist) is the length of that line. Defaults to 200 ft.
  * `road_name_field`
    * Optional string
    * Name of the field that contains road names. When tagging 1-way pairs of
      links, the name field will be used to determine which links are associated
      with the same road. If the first link found is "Highway Eastbound", then a
      link named "Highway Westbound" won't get the count id. Therefore, if using
      this option, make sure that the road name field used calls all links
      representing a single cross section the same thing. If not used, all links
      found within the right of way distance will be tagged.
    * Consider a complex freeway where HOV lanes are represented with separate
      links. If a count point represents total volume on the corridor, then
      either:
      * Don't use `road_name_field` or
      * Make sure that the road name of all links (general purpose and HOV) are
        the same.
    * If you have a point representing HOV volume separate from GP volume, then
      differentiate the road name of the HOV links.
    * Lastly, this macro performs much better when a road name field is
      supplied. Consider standardizing the road name fields before using. A good
      strategy is to use two road name fields much like addresses are split in
      2. The first road name field gives the primary name of the road. The
      second field can supply any additional information (like direction, HOV,
      etc.)
  * `road_lane_fields`
    * Array of strings
    * Array of all field names containing lane information. These fields will be
      added together to get the total number of lanes for each link.  This total
      laneage is used to divide the count volume among multiple links
      representing the same road. This will work even if the lanes are defined
      by time of day. The total will not equal the cross section of the road,
      but it will apportion the count volume correctly.
  * `count_station_field`
    * Optional string
    * Name of the field containing the count station ID. This ID field will be
      tagged to to each link representing the same road. If not provided, the
      object ID (the "ID" field) will be used.
  * `count_volume_field`
    * String
    * Name of the field containing the counted volume. The count volume will be
      spread across all links representing the same road according to their
      number of lanes.
