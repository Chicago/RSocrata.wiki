Below outlines upcoming features and bug fixes slated for future releases of RSocrata on the [Comprehensive R Archive Network (CRAN)](http://cran.r-project.org/). Many of these items are already available on the [issue page](https://github.com/Chicago/RSocrata/issues) and are queued in the list below.

The next planned release of RSocrata on CRAN will be version 1.6, while version 1.7 is being planned.

## Release 1.5.1

### Bug fixes
* Deprecated `httr::guess_media()`, implement `httr::guess_type()` ([#4](https://github.com/Chicago/RSocrata/issues/4))

## Release 1.6

### Features
* Show list of datasets available on any Socrata portal `ls.socrata()`
* Allow users to pass along SODA API tokens in separate, optional argument in `read.socrata()`
* Add compatibility for data.json v1.1 ([#22](https://github.com/Chicago/RSocrata/issues/22))

### Bug fixes
* Failure to posixify when no data ([#24](https://github.com/Chicago/RSocrata/issues/24))

## Release 1.7

TBD