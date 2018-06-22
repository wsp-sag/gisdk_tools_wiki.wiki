**[[Back to All Functions|All-Functions]]**

### Macro "summarize" (fields, stats, in_place)

  This macro works with group_by() similar to dlpyr in R.
  Summary stats are calculated for the columns specified, grouped by
  the columns listed as grouping columns in the df.groups property.
  (Set grouping fields using group_by().)

  Inputs
    * `fields`
      * String or array of strings
      * Field name(s) to summarize
    * `stats`
      * String or array of strings
      * Statistics to calculate:
        * first, sum, high, low, avg, stddev, count
    * `in_place`
      * Optional true/false
      * Defaults to true
      * If true, modifies the existing data frame. If false, returns a new
        data frame.

  Returns
    * A new data frame of the summarized input table object.
    * In the first example above, the aggregated fields would be sum_weight and 
      avg_weight
    * The last group field is also removed from .groups
