The canonical document on policies for submitting to CRAN is the R project's [Writing R Extensions](https://cran.r-project.org/doc/manuals/r-release/R-exts.html).

## Project Maintainer
1. Ensure the `NEWS.md` file is updated
2. Create a pull request from the `dev` branch into `master`.
3. Wait for the builds to pass [Travis CI](https://travis-ci.org/Chicago/RSocrata/) and [AppVeyor](https://ci.appveyor.com/project/tomschenkjr/rsocrata) and ensure they pass. Check [Coveralls](https://coveralls.io/github/Chicago/RSocrata) to ensure code coverage remains high.
4. Manually check any tests that contain a `skip()` call in the test block.
5. Once all tests pass, retrieve the [artifacts](https://www.appveyor.com/docs/packaging-artifacts/) from [Appveyor](https://ci.appveyor.com/project/tomschenkjr/rsocrata) and download it. This ensures the package submitted to CRAN has passed the appropriate tests, is the correct build of RSocrata, and is built using the latest version of R.
6. [Submit](https://cran.r-project.org/submit.html) the downloaded artifacts to CRAN.
7. **Upon acceptance in CRAN**, make others aware of the new release through the following channels:

  * Send a note to project team on the availability of the new version
  * Message through social media (e.g., [@ChicagoCDO](https://www.twitter.com/ChicagoCDO))
  * Post on [Digital Chicago](http://digital.cityofchicago.org) -- typically for major and minor releases

8. Create a new [release on GitHub](https://github.com/Chicago/RSocrata/releases) with release notes (use notes from `NEWS.md`).

## Project Manager
1. _If needed_, close the applicable issues on the Issues page.
2. Remove branches that have been merged and accepted in the CRAN release.
3. Close the milestone
4. Schedule a sprint review