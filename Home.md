## DNS-STATS Compactor project homepage

The *DNS-STATS Compactor* project is a set of tools for capturing and
working with DNS server traffic recorded in Compacted-DNS (C-DNS) files. C-DNS is a
space-efficient file format for storing DNS traffic. It is defined in [RFC8618](https://tools.ietf.org/html/rfc8618).

### C-DNS Versions

**Release 1.0.0 and later implement RFC8618.**

### License

*DNS-STATS Compactor* is an open source project licensed under the
[Mozilla Public License v2.0](https://mozilla.org/MPL/2.0).

See [[About]] for more details.

### Latest release

#### Production

**Update 2023-07-31**

1.2.3: This release adds EDNS0 OPT output to the `inspector` template backend and updates for Jammy compatibility

#### Development

**Update 2026-08-31**

1.3.0~rc1: This release fixes a backwards incompatibility when extending the QRSignature field.

### Documentation and Installation

For the production release see the [PDF User Guide](https://github.com/dns-stats/compactor/wiki/user-guide-1.2.3.pdf) or the [HTML User Guide](https://html-preview.github.io/?url=https://raw.githubusercontent.com/wiki/dns-stats/compactor/user-guide-1.2.3.html) which includes detailed installation instructions or the.

For the latest development releases see [PDF User Guide - 1.3.0-rc1](https://github.com/dns-stats/compactor/wiki/user-guide-1.3.0-rc1.pdf) and [HTML User Guide - 1.3.0-rc1](https://html-preview.github.io/?url=https://raw.githubusercontent.com/wiki/dns-stats/compactor/user-guide-1.3.0-rc1.html) 

### Distribution Packages

Debian packages for the STABLE production 1.2.3 release are available from 

* [ppa:dns-stats/compactor-bionic](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-bionic)
* [ppa:dns-stats/compactor-focal](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-focal)
* [ppa:dns-stats/compactor-jammy](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-jammy)

Debian packages for UNSTABLE development releases are available from 

* [ppa:dns-stats/compactor-unstable](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-unstable)

For backwards compatibility these UNSTABLE releases are also available from

* [ppa:dns-stats/compactor-unstable-focal](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-unstable-focal)
* [ppa:dns-stats/compactor-unstable-jammy](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-unstable-jammy)

### Code
- [Browse the code on GitHub](https://github.com/dns-stats/compactor)
- [Download the latest release tarball.](https://github.com/dns-stats/compactor/wiki/releases)

#### Branches

As of the 1.0.0 release `develop` and `master` now contain the 1.0 code.

The 0.12 release is maintained from the 0.12 branch.


### Support

* Report a bug via the [issue tracker](https://github.com/dns-stats/compactor/issues).
* Request a feature via the [issue tracker](https://github.com/dns-stats/compactor/issues)
* Join the [dns-stats-users](https://lists.icann.org/postorius/lists/dns-stats-users.icann.org/) mailing list (note that as of March 2026 this list has moved to a new home at `dns-stats-users@icann.org`).


### Contributors

* The [Comcast Innovation Fund](https://innovationfund.comcast.com) generously supported the work of implementing the RFC format in version 1.0 of compactor via a grant.

