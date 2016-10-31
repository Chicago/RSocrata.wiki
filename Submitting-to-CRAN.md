The canonical document on policies for submitting to CRAN is the R project's [Writing R Extensions](https://cran.r-project.org/doc/manuals/r-release/R-exts.html).

1. Create a pull request from the `dev` branch into `master`.
2. Wait for the builds to pass [Travis CI](https://travis-ci.org/Chicago/RSocrata/) and [AppVeyor](https://ci.appveyor.com/project/tomschenkjr/rsocrata) and ensure they pass. Check [Coveralls](https://coveralls.io/github/Chicago/RSocrata) to ensure code coverage remains high.
3. Once all tests pass, retrieve the [artifacts](https://www.appveyor.com/docs/packaging-artifacts/) from [Appveyor](https://ci.appveyor.com/project/tomschenkjr/rsocrata) and download it. This ensures the package submitted to CRAN has passed the appropriate tests and is the correct version.
4. [Submit](https://cran.r-project.org/submit.html) the downloaded artifacts to CRAN.
