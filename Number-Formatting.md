#### Default number formats are as follows:  
+ `integer` will round to the nearest whole number and separates thousands by commas.
   + Uses D3 format `,0f`
+ `currency` will round to nearest whole integer and provide a dollar sign as prefix. Also separates thousands by commas.
   + Uses D3 format `$,.0f`
+ `decimal` will round to two fixed decimal places and separate thousands with commas.
   + Uses D3 format `,2f`
+ `percent` will round to one fixed decimal place, and suffix a percent sign at the end.
   + Uses D3 format `.1%`
+ `string` does nothing to the value and returns it untouched.