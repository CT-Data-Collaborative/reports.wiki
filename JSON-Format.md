General Formatting for a json request for a report.
======

__Notes:__
+ Any configuration available can be specified at any level of the "hierarchy" and will be applied at that scope. Hierarchy starts at a static config set in the template-specific configuration file in `static/template_config/`, then is overridden by template-level config specified in the request. Both of these levels will apply globally to all visualizations present in the request. These in turn can be overridden by visualization-level config in each visualization object listed in the request, which will only affect that single visualization.  
+ Visualization-specific config parameters are currently documented in the [Visualizations README](https://github.com/CT-Data-Collaborative/reports/blob/master/scripts/visualizations/README.md)

~~    
  




    {
      "template": "template_name", 
      "config": {
        // This is REPORT-LEVEL configuration parameters. 
        // This is second in config hierarchy, and takes precedence over default configurations from
        //   d3 scripts as well as the generic config for given report. Setting config here
        //   will apply to all visualizations unless otherwise overridden by visualization-level config.
        "height" : 800,
        "width" : 600
      },
      "objects": [
        {
          "type": "table", // one of {table, map, bar, or pie}
          "name": "viz_name", // a name for this particular visualization
          "data": [ // data is represent as a list of lists (rows) of objects (cells)
            [ // Each cell in each row is an object with a value and type
              {"value" : "Some Value", "type" : "string"},
              {...}
            ],
            [...],
            ...
          ],
          "config": { // VISUALIZATION-LEVEL config - takes highest precedence in hierarchy
            "header" : false, // only necessary if false - treats table data as if it has no column headers
            "formats" : {
              "decimal" : ",.2f" // key-object pairs corresponding to data types and there formatting rule
            }
          }
        }
      ]
    }
