## Gentoo work

The issue is eligible for tracking per defect resolution commitments if all of the following conditions are true.

* An issue on https://bugs.gentoo.org has been raised.
* Issue discusses a defect, which fall under some of the following options.
  * User is unable to use it in a way the tool is intended to be used according to its documentation.
  * The product does not meet current QA or Security requirements.
  * The product is not compatible with the supported up to date environments.
    * All stable system profiles.
    * Architectures are constrained to amd64 and arm64.
* The issue affects stable ebuilds of the package.
* The issue affects the users of one of the packages (aka "offerings") in this list
  * app-misc/khard
  * dev-libs/libstrophe
  * dev-python/ruamel-yaml 				
  * dev-python/ruamel-yaml-clib
  * dev-python/slixmpp
  * net-im/dino
  * net-im/mcabber
  * net-im/poezio
  * net-im/profanity
  * net-libs/libsignal-protocol-c
  * net-libs/loudmouth
  * sys-block/whdd
  * sys-power/acpid

  Note that it's not assumed that all dependent packages (e.g. apps using a library) are affected whenever there's an issue in a package which has dependents.
  Explicit evidence of this is needed in a form of a separate ticket if the reporter desires such tracking to occur.