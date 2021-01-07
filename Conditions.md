The Issue is eligible for tracking per defect resolution commitments on the Package if all of the following conditions are met.

* The Issue has been raised on https://bugs.gentoo.org .
* The Issue affects the Package.
* The Issue discusses a defect; not an enhancement or a feature request.
* The Issue fits into one of the following cases.
  * Newer upstream release exists which is unavailable in the Package.
  * User is unable to use it in a way the Package is intended to be used.
    * Regression comparing to previous versions superseded by the discussed version.
    * Functionality assumed to be included, according to its documentation, and not explicitly mentioned in the list of its limitations.
  * The Package does not meet current QA or Security requirements.
  * The Package is not compatible with the supported up to date environments.
    * All stable profiles defined in Gentoo repository.

Note that it's not assumed that the Package is affected by an issue which affects its dependency.
Explicit evidence of this has to be provided, in a separate bugticket, if the reporter desires such tracking to occur.