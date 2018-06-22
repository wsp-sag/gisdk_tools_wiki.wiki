**[[Back to All Functions|All-Functions]]**

### Macro "left_join" (slave_tbl, m_id, s_id)

  Joins two data frame objects.

  Inputs
    * slave_tbl
      * data frame object
    * m_id
      * String or array of strings
      * The id fields from the master table to use for join.  Use an array to
        specify multiple fields.
    * s_id
      * Optional string or array of strings
      * The id fields from the slave table to use for join. Use an array to
        specify multiple fields.
      * Defaults to m_id
