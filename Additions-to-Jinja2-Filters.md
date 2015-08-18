The following functions have been added to Jinja's native filters:  
+ `base64encode` 
   + Simply passes the `base64encode` function from python as-is. Used to create the svg data-urls for pie charts, bar charts, and maps.  
+ `listValues`
   + an aliased list comprehension that simply takes all the cell-objects from a given row of data and returns a simple list of just the values that are not empty.
   + returns `[o["value"] for o in row if o["value"] != ""]`