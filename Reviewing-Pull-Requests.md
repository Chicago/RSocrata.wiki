### Requestor
Person who opened the pull request. The person may be part of the public or with the development team and are responsible for communicating with the Assignee(s) and Reviewer, updating the pull request, and following the [contributor guidelines](https://github.com/Chicago/RSocrata/blob/master/CONTRIBUTING.md#making-changes).

### Assignee(s)
Responsible for shepherding the pull request and will have the ultimate responsibility to either merge the pull request or to close it without merging. The Assignee may also be the same person who opened the pull request.

The assignee should:
  1. Conduct a cursory check of the pull request and has followed the instructions in [CONTRIBUTING.md](https://github.com/Chicago/RSocrata/blob/master/CONTRIBUTING.md#making-changes), in particular, the `DESCRIPTION` file has been updated and that the Requestor has signed the [CLA](https://www.clahub.com/agreements/Chicago/RSocrata). Communicate with the Requestor if there are any issues.
  1. Assign the Reviewer to provide a technical review of the code.
  1. Accept the pull request only when there is consensus from the Reviewer.

### Reviewer
The reviewer is responsible for double-checking the quality of the code. The reviewer must be on the [RSocrata Core Development Team](https://github.com/Chicago/RSocrata/wiki#core-development-team) and should not be the Requestor. Reviews _must be completed_ before accepting a pull request.

  1. Ensure the pull request has followed the [contributor guidelines](https://github.com/Chicago/RSocrata/blob/master/CONTRIBUTING.md#making-changes).
  1. Ensure the pull request is against the proper branch. Pull requests should be against the `dev` branch, unless it's a specific hotfix. This should have been made clear by the Requestor.
  1. Check the syntax, ensuring it is consistent with existing code. If not, comment on the code and point-out inconsistencies.
  1. Ensure that all tests have passed. If the `write.socrata` unit test failed, re-build tests to ensure that all tests pass on Travis-CI and AppVeyor. _Note: code may not necessarily pass on local machines, reviewers should rely on the CI engines._
  1. Ensure new unit tests have been written for any new functions, (optional) parameters, or functionality. Check that the unit test is written concisely, clearly, and is grouped next to similar unit tests.
  1. Check code-coverage and ensure it has not significantly fallen, and if it has, ask for justification from the Requestor.

When finished, either approve or request changes. Comment liberally during the review. However, closing or merging the pull request should be left to the Assignee (the Requestor may also withdraw and close the pull request).

