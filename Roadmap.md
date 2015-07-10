Below outlines upcoming features and bug fixes slated for future releases of RSocrata on the [Comprehensive R Archive Network (CRAN)](http://cran.r-project.org/). Many of these items are already available on the [issue page](https://github.com/Chicago/RSocrata/issues) and are queued in the list below.

The next [planned release](https://github.com/Chicago/RSocrata/wiki/Roadmap#planned-releases) of RSocrata on CRAN will be version 1.6.1, while version 2.0 is being planned. The version numbers follow the recommendations of [Semantic Versioning 2.0.0](http://semver.org/spec/v2.0.0.html).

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

# Planned Releases
## Version 1.6.1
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

## Version 2.0 
This release will incorporate compatibility with recent features with Socrata's SoDA API. Tentatively, this includes:
* Compatibility with [GeoJSON](http://dev.socrata.com/docs/formats/geojson.html) returns and leveraging it for mapping
* Support for [Catalog API calls](http://labs.socrata.com/docs/search.html)