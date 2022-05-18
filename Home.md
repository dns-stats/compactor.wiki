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

**Update 2022-03-23**

1.2.1: This release makes minor updates to how compactor behaves under overload and how files are handled on interrupt. It also adds more detailed logging and stats. 

#### Development

**Update 2022-05-18**

1.2.2-beta1: This release introduces an alternative way to manage file rotation by sending a user signal to `compactor`.

### Documentation and Installation

For the production release see the [PDF User Guide](https://github.com/dns-stats/compactor/wiki/user-guide-1.2.1.pdf) which includes detailed installation instructions.

Or download this nicer [HTML User Guide](https://github.com/dns-stats/compactor/wiki/user-guide-1.2.1.html) to view offline (since the GitHub wiki will only show this as raw HTML - we are working on a better website!).

For the latest development releases see [PDF User Guide - 1.2.2-beta1](https://github.com/dns-stats/compactor/wiki/user-guide-1.2.2-beta1.pdf) and [HTML User Guide - 1.2.2-beta1](https://github.com/dns-stats/compactor/wiki/user-guide-1.2.2-beta1.html)

### Distribution Packages

Debian packages for the production 1.2.1 release are available from [ppa:dns-stats/compactor](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor).

Debian packages for development releases are available from [ppa:dns-stats/compactor-unstable](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-unstable).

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

