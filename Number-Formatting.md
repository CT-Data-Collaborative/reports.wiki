# Default number formats:
This application comes with a set of sensible default number formatting options. In addition, you can specify formats in the request config at either the report level (ie all `integers` in this report should be formatted with a given specifier) or at the individual visualization level. See [JSON request format wiki](/CT-Data-Collaborative/reports/wiki/JSON-Format) for more information about the config hierarchy.  

### Tables and Simple Tables
The Table and Simple Table d3 scripts are coded with the following default formats:  
+ `integer` will round to the nearest whole number and separates thousands by commas.
   + Uses D3 format `,0f`
+ `currency` will round to nearest whole integer and provide a dollar sign as prefix. Also separates thousands by commas.
   + Uses D3 format `$,.0f`
+ `decimal` will round to two fixed decimal places and separate thousands with commas.
   + Uses D3 format `,2f`
+ `percent` will round to one fixed decimal place, and suffix a percent sign at the end.
   + Uses D3 format `.1%`
+ `string` does nothing to the value and returns it untouched.  

### Bar charts, Maps, and Pie Charts
These d3 scripts are coded with slightly different defaults, taking page real estate more heavily into consideration:  
+   `integer` values over 7 digits in length (ie values > 999999) will be shortened to 3 significant digits with a magnitude abbreviation. For example 1234567890 will result in "1.23B". Numbers shorter than that will be comma-separated and presented in full.
+   `currency` follows a similar pattern as integer - values longer than 7 digits will be truncated to 2 significant digits with an abbreviation. For example 1234567890 will result in "$1.2B". Numbers shorter than 7 digits will be comma separated and with two decimal places. All currency formats will prepend a currency symbol based on the locale, or defaulting to "$".
+   `decimal` again follows the same pattern. Values longer than 7 digits are truncated to two decimal places with an abbreviation. For example 1234567890.123 will result in "1.23B". Shorter numbers will be comma separated, and displayed with two decimal places.
+   `percent` will round to one fixed decimal place, and suffix a percent sign.
+   `string` does nothing to the value, and returns it untouched.  

### Superscript and Subscript
There are two special formatting functions present in the d3 visualization scripts - aptly names "superscript" and "subscript". The current implementation is designed as helper functions when creating the footnote numbers appended to a given visualizations title. They work by replacing integer values, digit-by-digit, with the appropriate unicode for that superscript or subscript character. They rely on the superscript and subscript characters being present in the correct unicode positions in the font used in your report. For example, the CONNECT report uses Google font's *Roboto Condensed Regular* font, however the original from Google does not include the superscript OR subscript numbers in their appropriate specifications. This repository has included a hand-edited version of Roboto in which the *Condensed Regular* `.ttf` file has additional superscript characters added as appropriate, however it is still lacking subscripts. If you plan on using a different font with superscript footnotes, you will have to either choose a font that has all 10 superscript characters in their specified unicode positions, or add them to whatever font you choose to use.