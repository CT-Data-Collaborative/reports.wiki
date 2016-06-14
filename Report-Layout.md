# Report Layout

The PDF Server uses a Flask-based application along with a tool named WeasyPrint to generate reports. These reports are first built using Jinja2 templates in Flask. The HTML output is then put through WeasyPrint in order to convert it to a PDF.

## General Overview
Each report is made using 3 things - the visualization templates (common to all reports), one Jinja template file (html) and one matching stylesheet.  

### Templates
All templates can be found in `/templates`.  

Currently, there are two report templates included in this repository: Town Profiles and CONNECT. There are also a series of templates for each visualization - you can think of these like partials. Each visualization is rendered in isolation, complete with it's own Jinja template, and the results are ultimately fed to the main report template where they are dealt with however the template handles them.

##### Visualization Templates
Visualization templates include:
   +   `bar.html` - bar charts
   +   `groupedbar.html` - grouped bar charts
   +   `stackedbar.html` - stacked bar charts
   +   `map.html` - maps
   +   `pie.html` - pie charts
   +   `table.html` - complex or nested tables
   +   `simpletable.html` - simple tables

For d3 based visualizations (bars of any type, pie, map) the html "partials" contain a single `<img>` tag. SVG ouput of the d3 scripts is treated as "safe" html (ie not escaped by Jinja) and then filtered through python's `base64encode`. The result is something like this:  
`<img src-"data:image/svg+xml;charset=utf-8;base64,{B64-ENCODED-IMAGE-HASH}" />`  
This partial is then kept in memory by the main application as the rest of the visulizatiosn are built in a similar manner.  

For tables and simple tables, the partial is merely output as "safe", non-escaped html. It is not treated in any way.  

###### Useful Debugging Information  
Most of the time, you'll want to use the debug output available from the main `pdf_server.py` script. There is a section (commented out for production) that will dump anything and everything to the log file at `{path to codebase}/logs/gunicorn_stdout.log`. However, you do have the option of dumping this debug information to your report template instead. As you'll see below, each visualization gets built in isolation, then put into a large list and passed to the final report template. Each object in this list has several pieces of information available:  
   +   `output` - this is the output of the visualization, and should be what you're using to build the pdf reports. See examples below.
   +   `config` - this is the object of configuration parameters as they were passed to the server/visualization scripts.
   +   `className` - this is simply the type of visualization, ie "pie" or "stackedbar" taken directly from the visualization's config. Useful in the final template if you want to target styling rules based on visualization type.
   +   `dump` - raw output of the data used for this visualization. This can be helpful for debugging any transformations done in the intermediary steps.

##### Report Templates
Currently, report templates included in the repository are:
   +   `base.html` - this is the base Jinja2 template, from which all other report templates should extend. This allows you to respect and utilize the Jinja2 template hierarchy as you need. This also includes the `base.css` stylesheet by default - more on styles below. Finally, the base template always includes JQuery.
   +   `connect.html` - the report template for the CONNECT Project.
   +   `town_profile.html` - the report template for the CERC Town Profiles.
   +   `test.html` - a generic template that can be useful for testing visualizations.

Each template can deal with the visualization output however is necessary. In the case of `test.html`, output is merely iterated over. For `connect.html` and `town_profile.html`, visualizations are specifically placed by name, in order to get the exacting layout required by each project respectively. This can be **very** tricky - WeasyPrint's implementation of physical layout such as height of the `<body>` element can be very finicky, especally when dealing with content that should wrap to the next page appropriately, or body content that does not take up the whole of the page due to the presence of headers/footers and large padding. It's important to test your layout thoroughly when developing a new report.

If you're going to use the first approach, note that you'll have less fine-grained control over the resulting layout. It is, however, much simpler to code:  
```
{% for object in objects -%}
    {{ object["output"] | safe }}
{% endfor -%}
```

This construct also lets you utilize Jinja's implementation of python-esque loop filtering. For instance, if you want to organize a series of visualizations into sections, but don't care the order past that:  
```
{% for object in objects if object["section"] == "the first section" -%}
    {{ object["output"] | safe }}
{% endfor -%}
{% for object in objects if object["section"] == "the next section" -%}
    {{ object["output"] | safe }}
{% endfor -%}
```


Generally, when following this second approach, it's best to do the following:  
```
{% if objects["race"] -%}
    {{ objects["race"]["output"] | safe }}
{% endif -%}
```  
It's important to note the `if` statement here. Using Jinja's `if` statement here will save you the headache of having an entire report fail over one visualization. There are several reasons a given visualization may not be present at this point:  
   +   The report is dynamic, and there is no guarantee this visualization will be requested
   +   The visualization was request improperly, and failed at the intermediary script
   +   The visualization was requested improperly, or with no data, and the visualization script failed
   +   etc.  

As you can see from these examples, it's also important that the report use the `safe` filter for all the output. Having Jinja try and outsmart the developer by escaping HTML content at this point is usually just a headache.  


### Styling and Stylesheets
Each report in `/templates` should have a matching stylesheet in `/static/styles`. The top of each template should begin with the following section:  
```
{% block head %}
    {{ super() }}
    <link rel="stylesheet" type="text/css" href="{{ url_for('static', filename='styles/my_report.css') }}">
    <link href="{{ url_for('static', filename = 'styles/bootstrap/bootstrap.min.css') }}" rel="stylesheet">
{% endblock head %}
```

If you do not need bootstrap styling, you may omit the second `<link>` tag.  

The intention of the report server is printable pdfs, and as such each report's stylesheet should include print-specific CSS. Generally, these can all go inside one media query as follows:  

```
@media print {
    @page {
        font-family: "RobotoCondensed" !important;
        size: 8.5in 11in;
        margin:0.1in 0.20in;
    }
    body {
        color: #4A4A4A;
        /* etc */
    }
    div.section {
        page-break-inside: avoid;
    }
    .noprint {
        display: none;
    }
    /* Other styles as needed */
}
```  
In general, it is always a good idea to handle your print-specific css in print-specific units, such as `pt`.

###### @page
The `size` directive in this media query section is very important - what you set here will determine the page size of the resulting pdf. If you'd like to make a landscape layout instead of portrait, reverse the parameters: `11in 8.5in`.  You will most likely want margins here.  

###### page-break-inside  
Use this rule to tell WeasyPrint that certain elements should avoid page breaking inside them as WeasyPrint lays your report out across multiple pages. Obviously, if whatever element is larger than the space available, it will simply run off the page. Chances are that you will want this rule on some part of the structural hierarchy of your report, but you should select what you apply it to carefully.  

###### Footer content
As an example, you can put page numbers into the bottom left corner as follows:  
```
@bottom-left {
    font-size: 12pt;
    text-align: left;
    vertical-align: top;
    content: "Page " counter(page);
}
```  
This will result in `Page 1` in the first page, etc. If you'd like more dynamic content in the footer, you'll have to generate that content in your intermediary script (such as in the `info` object) and add the `@bottom-left` rule (or `bottom-center`, `bottom-right`) to the top of your Jinja template as so:  
```
{% block head %}
    {{ super() }}
    <style>
        @media print {
            @page {
                @bottom-left {
                    content: counter(page) " | {{ info["month"] }} {{ info["year"] }}" ;
                }
            }
        }
    </style>
{% endblock head %}
```  

You can, of course, put all your styling *except* the content in your main css file, and simply put the content rule as shown above in the Jinja template. It is not possible to pass this dynamic content to the css file itself!  

If you would like page numbers on the outside corners of each page like a book, you can use more complicated media-specific CSS:
```
{% block head %}
    {{ super() }}
    <style>
        @media print {
            @page :left {
                @bottom-{
                    text-align: left;
                    content: counter(page);
                }
            }
            @page :right {
                @bottom-right {
                    text-align: right;
                    content: counter(page);
                }
            }
        }
    </style>
{% endblock head %}
```
**N.B.** The first page of a report is considered `page :right`!  
For more information on page counters and other relevant features, please see [the WeasyPrint documentation](http://weasyprint.readthedocs.io/en/stable/index.html).