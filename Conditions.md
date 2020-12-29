The Issue is eligible for tracking per defect resolution commitments on the Package if all of the following conditions are met.

* The Issue has been raised on https://bugs.gentoo.org .
* The Issue affects the Package.
* The Issue discusses a defect; not an enhancement or a feature request.
* The Issue is one of the following cases.
  * Newer upstream release exists which is unavailable in the Package.
  * User is unable to use it in a way the Package is intended to be used according to its documentation.
  * The Package does not meet current QA or Security requirements.
  * The Package is not compatible with the supported up to date environments.
    * All stable system profiles.
    * Architectures are constrained to amd64 and arm64.
* The Issue affects stable ebuild(s) of the Package on arches where it is marked stable.

Note that it's not assumed that the Package is affected by an issue which affects its dependency.
Explicit evidence of this has to be provided, in a separate bugticket, if the reporter desires such tracking to occur.