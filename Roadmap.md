Items being considered are listed below as well as the [issues page](../../issues).

### New features
* Compatibility with [GeoJSON](http://dev.socrata.com/docs/formats/geojson.html) returns and leveraging it for mapping ([#43](https://github.com/Chicago/RSocrata/issues/43))
* Support for [Catalog API calls](http://labs.socrata.com/docs/search.html)
* Adding fine-grain arguments to the `read.socrata` function for easier scriptability:
```r
read.socrata(url, domain, fourbyfour, app_token, query)
```
* Change default file type (when not specified in `url` argument) from CSV to JSON for performance improvements.

### Document and maintenance
* Provide explicit error handling for HTTP/url issues, for instance:
    * Add specific error message for non-SoDA resource ([#16](https://github.com/Chicago/RSocrata/issues/48))
    * Replace errors similar to `2015-07-10 11:18:47.945 getResponse: Error in httr GET: 401 http://data.cityofchicago.org/resource/j8vp-2qpg.json` with a nice message/warning/stop functions
* Separate RSocrata.R into separate files for better code organization