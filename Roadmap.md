Below outlines upcoming features and bug fixes slated for future releases of RSocrata on the [Comprehensive R Archive Network (CRAN)](http://cran.r-project.org/). Many of these items are already available on the [issue page](https://github.com/Chicago/RSocrata/issues) and are queued in the list below.

The next [planned release](https://github.com/Chicago/RSocrata/wiki/Roadmap#planned-releases) of RSocrata on CRAN is 1.6.3 and is available in the master branch, while version 2.0 is being planned. The version numbers follow the recommendations of [Semantic Versioning 2.0.0](http://semver.org/spec/v2.0.0.html).

Typically, we will maintain quarterly releases on CRAN. Major releases are typically scheduled for January, April, July, and October.

## Version 1.5.1
### Bug fixes
* Deprecated `httr::guess_media()`, implement `mime::guess_type()` ([#4](https://github.com/Chicago/RSocrata/issues/4))

## Version 1.6
### Features
* Show list of datasets available on any Socrata portal `ls.socrata()`
* Allow users to pass along SODA API tokens in separate, optional argument in `read.socrata()`
* Add compatibility for data.json v1.1 ([#22](https://github.com/Chicago/RSocrata/issues/22))

### Bug fixes
* Failure to posixify when no data ([#24](https://github.com/Chicago/RSocrata/issues/24))

## Version 1.6.2
Note: Was labelled 1.6.2--instead of 1.6.1--due to error in ticking-up version numbers.

### Bug fixes
* Repair bug: ```Warning: replacing previous import by ‘curl::handle_reset’ when loading ‘RSocrata’``` ([#42](https://github.com/Chicago/RSocrata/issues/42))

### Documentation & Maintenance
* Add contributor instructions ([#23](https://github.com/Chicago/RSocrata/issues/23) and [#28](https://github.com/Chicago/RSocrata/issues/28))
* Clean-up DESCRIPTION ([#40](https://github.com/Chicago/RSocrata/issues/40))
* Add continuous integration for Windows ([#39](https://github.com/Chicago/RSocrata/issues/39))
* Migrate Travis-CI to "proper" R YAML ([#46](https://github.com/Chicago/RSocrata/issues/46))
* Implement code coverage monitoring ([#41](https://github.com/Chicago/RSocrata/issues/41))
* Re-including `man/` directory in repo ([#20](https://github.com/Chicago/RSocrata/issues/20))
* Moved unit testing library to `testthat` ([#48](https://github.com/Chicago/RSocrata/issues/48))
* Moved testing library to root so is automatically built on `Rbuild`

## Version 1.7

* Support the uploading of data sets to Socrata through `write.socrata()`
* Download private (i.e., data sets requiring authentication) through `read.socrata()`


# Planned Releases

Upcoming features and functionality slated for major releases.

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