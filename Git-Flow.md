The Git flow process is important to establish the workflow for developers, both City of Chicago and external developers. It describes how the team will organize code, branches, and issues on GitHub. An ideal Git flow process will enhance the benefits of decentralized development, minimize merge conflicts, and provide clear organization of current production code, development code, and alpha code. The importance of the Git flow has been documented by others.

The proposed Git flow is heavily borrowed from [Vincent Driessen](http://nvie.com/posts/a-successful-git-branching-model/) proposal.

## Main branches
There are two main branches, `master` and `dev`, that will exist in perpetuity.

The `master` branch should contain *stable* code that passes all unit tests and be considered the up-to-date RSocrata *beta*. The `master` branch may *differ* from CRAN if it hasn't been submitted as part of the [quarterly release cycle](https://github.com/Chicago/RSocrata/wiki/Roadmap#planned-releases).

The `dev` branch represents the *potentially unstable* code and be considered an *alpha*. All pull-requests should be submitted to the `dev` branch.

Avoid committing directly to master or dev. Instead, do work on "issue branches" and use the `git merge` function to add them to the dev branch. Likewise, limit changes to the master branch by merging the dev branch into the master branch.

## Issue Branches: for every branch, a corresponding issue
An "issue branch" is the name for a variety of branches that correspond to parallel development of new features and bug fixes. It is called an "issue branch" because each branch *should* correspond to an issue in the GitHub Issue Tracker.

Each branch is a significant piece of work. Adding a new feature or fixing bug involves conversation, emails, and micro-decisions which should be documented. Since the issue tracker allows for conversation, status updates, etc., this method will allow us to tie the code with documentation.

The core components of an issue branch are:
* Each branch should be labeled with `iss` and followed by the issue number. For instance, `iss3` corresponds to Issue #3 found in the issue tracker.
* Before you create a branch, create an issue which describes the work you're going to do. Label it as an enhancement, bug fix, or whatever label best fits your work. Then, create a branch that corresponds to the issue.
* If you're working on an enhancement or bug fix opened by another developer or community member, create the branch that corresponds to the issue.
* As you work on the issue, comment liberally in the issue tracker. This provides a link between the code and documentation/discussion.

For instance, suppose we want to work on a bug that was noted in issue #4. We begin with the development code base:
```bash
$ git checkout dev
$ git checkout -b iss4
$ git push iss4
```

Once you've finished your work, close the issue (through the commit message), merge it into `dev`, and push the changes to GitHub.com,:
```bash
$ git checkout iss4
$ git commit -am 'Made final changes, closes #3'
$ git checkout dev
$ git merge iss4
$ git push origin dev
```

**However, this isn't a cardinal rule. Strictly interpreting this rule is sometimes impractical. Developers should apply common sense if a couple of issues are being resolved in the same branch. Simply note this in the corresponding issues**

## Creating Releases
A release should be created before submitting to the CRAN repository. By definition, each merge into master should have a corresponding release. Each release should also include the build of the package source code (a `tar.gz` file).

New releases should be created using the following syntax: `vX.Y.Z-buildNumber`, where `X` denotes major version, `Y` denotes minor version, and `Z` denotes patch number. The buildNumber number shows the number of builds. Please find the DESCRIPTION file and increment the build number before making a commit. There are often multiple builds for each version and this aids to ensure which version of code you're working on.

We will follow the [semantic versioning 2.0.0](http://semver.org/spec/v2.0.0.html) process to determine version number. In short, `X` should only increment upward when non-backward compatible changes are made, `Y` denote new features, bug fixes and `Z` denote small bug fixes.
```

### Attaching source package
When creating a release, please build the package and attach it to the release. Ideally, use the same file to submit to CRAN as you attach to the release. To create the package, run:
```bash
$ cd /path/to/RSocrata
$ R CMD build RSocrata
```
Attach the resulting `RSocrata_X.Y.Z-buildNumber.tar.gz` file to the release.

### Major versions and CRAN
Per the semantic versioning specification, a major release (e.g., 2.0.0) is created when there are non-backward compatible changes made to the code base. Imagine, re-running `install.packages("RSocrata")` to find that it can broken your existing code.

Unfortunately, it's not terribly easy to determine which version you are getting when running `install.packages("RSocrata")`. Therefore, **a new major release should result in a new package**. That is, version 2.0.0 of RSocrata should result in the RSocrata2 package. However, all of the work should continue within the same GitHub repository.