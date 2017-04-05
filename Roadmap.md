Below are new features, improvements, and better documentation that are loosely planned for the future. The list is not exhaustive. A full list of enhancements, bugs, and items being considered are listed below as well as the [issues page](../../issues). 

Feel free to open new issues to suggest new items or report bugs. If you do wish to contribute, please look at the [contribution guidelines](https://github.com/Chicago/RSocrata/blob/master/CONTRIBUTING.md); all new contributions must adhere to those instructions.

### New features
* Download [GeoJSON](http://dev.socrata.com/docs/formats/geojson.html) data and leveraging it for mapping ([#43](https://github.com/Chicago/RSocrata/issues/43))
* Support for [Catalog API calls](http://labs.socrata.com/docs/search.html) (e.g., [#114](https://github.com/Chicago/RSocrata/issues/114), [#128](https://github.com/Chicago/RSocrata/issues/114))
* Add the additional functionality for the latest API endpoints ([version 2.1](https://dev.socrata.com/docs/endpoints.html#version-21-latest))
* Adding fine-grain arguments to the `read.socrata` function for easier scriptability:
```r
read.socrata(url, domain, fourbyfour, app_token, query)
```
* Allow for easier bulk-exporting of _all_ data from a portal (e.g., [#123](https://github.com/Chicago/RSocrata/issues/126#issuecomment-284863402))
* Add an ability to do some built-in aggregated functions (e.g., counting number of data sets, [#101](https://github.com/Chicago/RSocrata/issues/101))

### Document and maintenance
* Provide more graceful warnings instead of abrupt failures, user-friendly descriptions of errors and their causes, and fewer columns of `NA` values when errors occur, for instance [#16](https://github.com/Chicago/RSocrata/issues/48), [#121](https://github.com/Chicago/RSocrata/issues/121), etc.
* Separate `RSocrata.R` into separate files for better code organization and reducing merge conflicts.