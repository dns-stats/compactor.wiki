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

**Update 2022-07-11**

1.2.2: This release introduces an alternative way to manage file rotation by sending a user signal to `compactor`.

#### Development

**Update 2023-06-15**

1.2.3-rc1: This release extends the template backend to export EDNS OPT codes.

An experimental jammy package is also available at:
* [ppa:dns-stats/compactor-unstable-jammy](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-unstable-jammy)

### Documentation and Installation

For the production release see the [PDF User Guide](https://github.com/dns-stats/compactor/wiki/user-guide-1.2.2.pdf) which includes detailed installation instructions.

Or download this nicer [HTML User Guide](https://github.com/dns-stats/compactor/wiki/user-guide-1.2.2.html) to view offline (since the GitHub wiki will only show this as raw HTML - we are working on a better website!).

For the latest development releases see [PDF User Guide - 1.2.3-rc](https://github.com/dns-stats/compactor/wiki/user-guide-1.2.3-rc1.pdf) and [HTML User Guide - 1.2.3-rc1](https://github.com/dns-stats/compactor/wiki/user-guide-1.2.3-rc1.html) -->

### Distribution Packages

Debian packages for the production 1.2.2 release are available from 

* [ppa:dns-stats/compactor-bionic](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-bionic)
* [ppa:dns-stats/compactor-focal](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-focal)

Debian packages for development releases are available from 

* [ppa:dns-stats/compactor-unstable-bionic](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-unstable-bionic)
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
* Join the [dns-stats-users](https://mm.dns-stats.org/mailman/listinfo/dns-stats-users) mailing list.

### Contributors

* The [Comcast Innovation Fund](https://innovationfund.comcast.com) generously supported the work of implementing the RFC format in version 1.0 of compactor via a grant.

