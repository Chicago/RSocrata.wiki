Below outlines upcoming features and bug fixes slated for future releases of RSocrata on the [Comprehensive R Archive Network (CRAN)](http://cran.r-project.org/). Many of these items are already available on the [issue page](https://github.com/Chicago/RSocrata/issues) and are queued in the list below.

The next [planned release](https://github.com/Chicago/RSocrata/wiki/Roadmap#planned-releases) of RSocrata on CRAN is 1.7.1 and is available in the master branch, while future releases are being planned. The version numbers follow the recommendations of [Semantic Versioning 2.0.0](http://semver.org/spec/v2.0.0.html).

Typically, we will maintain quarterly releases on CRAN. Major releases are typically scheduled for January, April, July, and October.

## Version 1.6

* Show list of datasets available on any Socrata portal `ls.socrata()`
* Allow users to pass along SODA API tokens in separate, optional argument in `read.socrata()`
* Add compatibility for data.json v1.1 ([#22](https://github.com/Chicago/RSocrata/issues/22))

## Version 1.7

* Support the uploading of data sets to Socrata through `write.socrata()`
* Download private (i.e., data sets requiring authentication) through `read.socrata()`

# Planned Releases

Upcoming features and functionality slated for major releases. Items being considered are listed below as well as the [issues page](../../issues).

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