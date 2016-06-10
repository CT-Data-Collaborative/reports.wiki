# Visualizations
### D3 Based Visualization Scripts used by PDF serving application  
  
#### An important note about configuration parameters
Any configuration available can be specified at any level of the "hierarchy" and will be applied at that scope. Hierarchy starts at a static config set in the template-specific configuration file in `static/template_config/`, then is overridden by template-level config specified in the request. Both of these levels will apply globally to all visualizations present in the request. These in turn can be overridden by visualization-level config in each visualization object listed in the request, which will only affect that single visualization.

#### Common Configuration Parameters
With minor exception, the following parameters apply to all visualization types:  
+ `height` sets the height of the SVG container used to draw the chart. Corresponds to the `height` D3 parameter for an SVG object.
+ `width` sets the height of the SVG container used to draw the chart. Corresponds to the `width` D3 parameter for an SVG object.
+ `title` adds a title to the produced SVG. For **table** and **simpletable**, appends a `<p>` tag with the title instead of an svg `<text>` object.
+ ~~`source` adds a source footnote to the produced SVG. **N.B.** *This is not currently implemented in  **table** and **simpletable** visualizations.*~~ **Currently deprecated**. It is a better practice to deal with this outside of the visual produced by these scripts for space and layout reasons.
+ `footnote_number` adds a footnote number to the title. Only works if there is also a `title` parameter provided. Can only be a positive integer, with no other characters. This is then replaced digit-by-digit with superscript character codes in unicode format (ie `\u2080`). **N.B.** *This functionality relies  on the font in use providing a full range of these superscript digits!*
+ `formats` provides an interface to add or override number formatting functionality in a given script. This should be a set of key:value pairs where the key is the "type" of a given cell value, and the value is a string representing a format specifier that will be fed into `d3.format()`.
+ `colors` is expected to be an array of fully semantic hex color codes - ie `["#EBC04A", "#DB4B00"]`. This list is fed directly to `d3.scale.categorical().range()`. **N.B.** *This is not currently implemented in  **table** and **simpletable** visualizations.*

#### Table `table.js`
Tables are drawn with pure HTML, they can and currently are styled using CSS only.  Tables currently support the following configuration parameter:  
+ `header` is only necessary to set as `false` if you want to specify that there NO column are to be provided headers. By default, `<th>` tags are populated into the `<thead>` element of the produced table. If `header` is set to false, this step is skipped.
+ `header_leaf` - if producing a complex (read: nested) table, this is used like `header` - if set to false, the sub-column headers are not produced.
+ `header_zero` - if true, puts the appropriate text value in the first cell of the first column. By default, this cell is left empty.
+ `nest` - allows the user to specify the order of keys used in nesting data for complex tables.
+ `order` - **N.B.** *This is currently not functional. Due to an oversight in development, the visualization script relies on object keys from the `d3.nest()` function called with `.map()` to create the table. As object keys in Javascript are not reliably ordered, any order passed in through this parameter is ignored. As a work around until this is fixed and refactored, use **simpletable** instead.* - An object of key:value pairs, where each key corresponds to a key used in the `nest` parameter and the value is an array of expected values in the correct order. Also able to accept the key "leaf" to order the sub-columns.

###### Data structure
Data for Tables is expected to be an array of objects. Each of these objects is represented by key:value pairs. One or more of these keys should be the key by which this data is nested, and as such present in the `nest` config parameter. Any keys not present in `nest` are considered values, and will each represent a cell. Each of these values should themselves be key:value pairs, with a "type" and "value". The example below is for a singularly nested data structure. Doubly nested structures would appear the same as below, but with two grouping keys in each top-level object.

```
{
    "config" : { . . . },
    "data" : {
        "records" : [
            {
                "Cell for column 1" : {"type" : -type-, "value" : -value-},
                "Cell for column 2" : {"type" : -type-, "value" : -value-},
                "Grouping Key (row ID)" : {"type" : -type-, "value" : -row 1 name-}
            },{
                "Cell for column 1" : {"type" : -type-, "value" : -value-},
                "Cell for column 2" : {"type" : -type-, "value" : -value-},
                "Grouping Key (row ID)" : {"type" : -type-, "value" : -row 2 name-}
            },
             . . .
        ]
    },
}
```

#### Simple tables `simpletable.js`
Like Tables, Simple Tables are drawn with pure HTML, they can and currently are styled using CSS only. Simple Tables currently support the following configuration parameter:  
+   `header_offset` - accepts either boolean `false` or a string. If a string is passed into this parameter, it is placed as the first cell of the first column. This is used to add a single-cell first column header when the header column cells would otherwise have a `colspan` attribute.

###### Data structure
Data for Simple Tables is represented as an array of arrays - each cell should have a `type` and `value` parameter. Data is layed out into tabular format in a predictable way, iterating through rows of cells in the order provided.

**N.B.** The first row of cells is treated as the header row. If there are less column headers than there are columns, a `colspan` attribute is automatically calculated and used on every header column present. If the first column needs its own header separate from these colspanned elements, use `header_offset` documented above.
```
{
    "config" : { . . . },
    "data" : {
        "records" : [
            [{"type" : -type-, "value" : -value-}, . . .],
            . . .
        ]
    },
}
```
  
#### Pie and "Donut" charts `pie.js`
Pie Charts accept the following configuration parameters: 
+ `radius` sets the radius for the drawn chart. By default, this visualization will use half the height or half the width - whichever is smaller - as the major radius for the graphic. Corresponds to the `innerRadius` D3 parameter for `d3.layout.pie` object.
Pie Charts accept the following configuration parameters: 
+ `innerRadius` sets the inner radius for the drawn chart, anything other than `0` will turn the visualization into a donut chart. Corresponds to the `innerRadius` D3 parameter for `d3.layout.pie` object.
+ `outerRadius` sets the outer radius for the drawn chart. Corresponds to the `outerRadius` D3 parameter for `d3.layout.pie` object.
+ `startAngle` sets the start angle __in radians__ for the pie slices drawn in the visualization. Corresponds to the `startAngle` D3 parameter for the `d3.svg.arc` path object. Useful for creating half-circle charts, ie:  
   + `startAngle = 1.5 * Math.PI, endAngle = 2.5 * Math.PI`.
+ `endAngle` sets the end angle __in radians__ for the pie slices drawn in the visualization. Corresponds to the `endAngle` D3 parameter for the `d3.svg.arc` path object. Useful for creating half-circle charts, ie:  
   + `startAngle = 1.5 * Math.PI, endAngle = 2.5 * Math.PI`.

###### Data structure
Data for Pie charts is represented as an array of length one, where the single entry is an object of key:value pairs. The keys in this object represent the slices of the produced pie. The values should themselves be objects, with a "type" and a "value".

```
{
    "config" : { . . . },
    "data" : {
        "records" : [
            {
                "key1" : {"type" : -type-, "value" : -value-},
                "key2" : . . .,
                . . .
            }
        ]
    },
}
```

#### Bar charts `bar.js`
Bar Charts accept the following configuration parameters:
+ `barWidth` sets the width of the SVG rectangles drawn on the chart - roughly equivalent to a bin width parameter.

###### Data structure
Data for Bar charts is represented as an array of objects. Each of these objects should have one key:value pair. This outermost key is the name of the value presented in the corresponding bar. The value is itself an object with a "type" and "value".

```
{
    "config" : { . . . },
    "data" : {
        "records" : [
            {
                "Bar 1" : {"type" : -type-, "value" : -value-}
            },{
                "Bar 2" : {"type" : -type-, "value" : -value-}
            },{
                . . .
            },
             . . .
        ]
    },
}
```

#### Grouped Bar charts `groupedbar.js`
Grouped Bar Charts accept the following configuration parameters:
+ `barWidth` sets the width of the SVG rectangles drawn on the chart - roughly equivalent to a bin width parameter.
+ `grouping` sets the key used to group the bars. Should be one of the keys present in each of the cells passes as data.


###### Data structure
Data for Grouped Bar charts is represented as an array of objects. Each of these objects should have several key:value pairs.One of these keys should be the key used to group the bars, the rest represent the names of the data present in that group. Each of the values should itself be an object with a "type" and "value".

```
{
    "config" : { . . . },
    "data" : {
        "records" : [
            {
                "Bar 1" : {"type" : -type-, "value" : -value-},
                "Bar 2" : {"type" : -type-, "value" : -value-},
                "Grouping Key" : {"type" : -type-, "value" : -group 1 name-}
            },{
                "Bar 1" : {"type" : -type-, "value" : -value-},
                "Bar 2" : {"type" : -type-, "value" : -value-},
                "Grouping Key" : {"type" : -type-, "value" : -group 2 name-}
            },
             . . .
        ]
    },
}
```

#### Stacked Bar charts `groupedbar.js`
Stacked Bar Charts accept the following configuration parameters:
+ `barWidth` sets the width of the SVG rectangles drawn on the chart - roughly equivalent to a bin width parameter.
+ `grouping` sets the key used to group the bars into stacks. Should be one of the keys present in each of the cells passes as data.

###### Data structure
Data for Stacked Bar charts is represented as an array of objects. Each of these objects should have several key:value pairs.One of these keys should be the key used to group the bars into stacks, the rest represent the names of the data present in that group. Each of the values should itself be an object with a "type" and "value".

```
{
    "config" : { . . . },
    "data" : {
        "records" : [
            {
                "Bar 1" : {"type" : -type-, "value" : -value-},
                "Bar 2" : {"type" : -type-, "value" : -value-},
                "Grouping Key" : {"type" : -type-, "value" : -group1 name-}
            },{
                "Bar 1" : {"type" : -type-, "value" : -value-},
                "Bar 2" : {"type" : -type-, "value" : -value-},
                "Grouping Key" : {"type" : -type-, "value" : -group 2 name-}
            },
             . . .
        ]
    },
}
```

#### Maps `map.js`
Maps accept the following configuration parameters:
+ `height` sets the height of the SVG container used to draw the map. Corresponds to the `height` D3 parameter for an SVG object.
+ `width` sets the height of the SVG container used to draw the map. Corresponds to the `width` D3 parameter for an SVG object.
+ `margin` A percentage as a whole integer (ie `5` not `.05`) that sets the margin between the SVG container and the bounding box of the map. Used in calculating the bounding box and center of the map.
+ `legend` - Legends are drawn by default. Set this parameter to false to skip drawing a legend.\

###### Data structure
Data for maps is expected to be an array of objects. Each object should represent a single geography to be mapped - currently this must be a Town in Connecticut. Each town object should have two key:value pairs. One of these keys should be "FIPS" and is used to match the geography with the GEOJSON features. The name of the other key is irrelevant, and if more than one other key is provided only the first will be used as the "value" for the given geography. It is best practice to use "FIPS" and "Value" as the only two keys present in each of these objects. As with all other data structures, each lowest-level object should have a "type" and "value" present.
```
{
    "config" : { . . . },
    "data" : {
        "records" : [
            {
                "FIPS" : {"type" : "string", "value" : "1234567890"},
                "Value" : {"type" : -type-, "value" : -value-}
            },{
                . . .
            },
             . . .
        ]
    },
}
```
