## Concepts

This document discusses FOSS software products development or maintenance.

The level of service has a lot to do with the distributions of the following measurements.

* Time to acknowledge a new issue.

  The time interval between the new issue having been reported, and the maintainer giving [the initial response](https://github.com/userbase-funded/wiki/wiki/Service-Level-Indicators#definition-of-initial-response), which also means it has been triaged.

  This is not strictly tied to a particular point in SDLC (software development life cycle), but is deemed an important part of a protocol of communication between the users and the maintainers.

* Time to having an integrated fix with limited availability.

  This means the fix has been applied to the mainline repository, with necessary QA passed, and is believed to address the issue in full (SDLC phase of integration is completed). But it is not yet a pending upgrade for all the userbase (SDLC phase of deployment is not completed). Upgrade (or mitigation) is available on opt-in basis using the recommended facilities. For example, a new non-live ebuild with a patch or a new release; but not a patch file to be put into /etc/portage/patches, and not a live ebuild (9999).

* Time to resolution.

  The time interval (in calendar terms, not "timesheet") between the new issue having been reported, and the maintainer providing [the resolution](https://github.com/userbase-funded/wiki/wiki/Service-Level-Indicators#definition-of-resolution).

  Only the issues positively acknowledged as valid and relevant to the scope of the agreed software maintenance duties are counted.

## Service Level Indicators

TODO The relevant parameters of the distributions.

## Kinds of valid issues being handled

In no particular order:

* pull requests
* patches received
* issue tracker entries
* CI failures
* infrastructure (e.g. issue tracker is down; the time of the first evidence is used )
* security issues
  * confidentially received security vulnerability reports
  * recognised public security vulnerability trackers

## Definitions

### Moment of initial response

* Public response posted by the maintainer (except for secret security stuff - to be defined)
* A statement on whether the issue deemed supported

  The issue must be classified in accordance with a document defining the services.

* A statement of intentions: whether or not the issue is going to be addressed, or that it's not decided yet.

  The decision on whether it is going to be handled or discarded must be justified in accordance to the same document.

## Definition of resolution

The issue is deemed resolved when all of the following becomes true.

* The resolution becomes available for the users of all ultimate forms of product distribution under direct control of the maintainer.
* The resolution is announced in the appropriate issue tracking channels (e.g. a bugticket, a newsletter).

Examples.

If the software product issues versioned releases, then such a versioned release is the ultimate forms of product distribution.

If the software product is a packaging script, like Gentoo ebuild, then the one having reached maximum possible stability is the ultimate form. The point is that the default version suggested for installation on a system with default settings has the fix.

If this software is packaged in various Linux distributions, it is a matter of fact that different ones have their own policies which may completely prevent an update on any sort of timeline, so there's no possibility of control from the product maintainer's side. It is safe and practical to assume it's not possible to even influence any downstream updates timeline.