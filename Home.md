## DNS-STATS Compactor project homepage

The *DNS-STATS Compactor* project is a set of tools for capturing and
working with DNS server traffic recorded in Compacted-DNS (C-DNS) files. C-DNS is a
space-efficient file format for storing DNS traffic. It is defined in [RFC8618](https://tools.ietf.org/html/rfc8618).

### Versions

**Note that the current Compactor production release (0.12) is based on the earlier Internet Draft**
**[draft-ietf-dnsop-dns-capture-format-04](https://tools.ietf.org/html/draft-ietf-dnsop-dns-capture-format-04).** 

**Experimental release 1.0.0-beta1 implements RFC8616; the significant changes involved mean it is not currently regarded as suitable for production use.**

#### Supported Versions

Version 0.12 is now maintained for critical bug fixes only. It will be supported until the 1.1 release is available.

### License 

*DNS-STATS Compactor* is an open source project licensed under the
[Mozilla Public License v2.0](https://mozilla.org/MPL/2.0).

See [[About]] for more details.

### Latest release

#### Experimental

**Update 2019-09-27**

1.0.0-beta1: This release supports C-DNS as described in RFC8618. Compactor writes only C-DNS 1.0 format, inspector reads C-DNS 1.0 and all previously supported draft formats. See the [[Releases]] page for more details.

#### Production

**Update 2019-07-08**

0.12.3: This release adds a new GeoIP template modifier, rearranges the build to improve build speed and fixes a minor spacing bug in inspector error output. See the [[Releases]] page for more details.

### Documentation

For the production 0.12 release see the [PDF User Guide](https://github.com/dns-stats/compactor/wiki/user-guide.pdf) which includes detailed installation instructions.

Or download this nicer [HTML User Guide](https://github.com/dns-stats/compactor/wiki/user-guide.html) to view offline (since the GitHub wiki will only show this as raw HTML - we are working on a better website!).

Similarly for the 1.0.0-beta 1 release see (NB: the packages for this version are available from a different ppa, see below):

* [PDF User Guide](https://github.com/dns-stats/compactor/wiki/user-guide-1.0.0-beta1.pdf)
* [HTML User Guide](https://github.com/dns-stats/compactor/wiki/user-guide-1.0.0-beta1.html) 

### Distribution Packages

Debian packages for the production 0.12 release are available from [ppa:dns-stats/compactor](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor).

Debian packages for the experimental 1.0.0-beta1 release are available from [ppa:dns-stats/compactor-unstable](https://launchpad.net/~dns-stats/+archive/ubuntu/compactor-unstable).

### Code
- [Browse the code on GitHub](https://github.com/dns-stats/compactor)
- [Download the latest release tarball.](https://github.com/dns-stats/compactor/wiki/releases)

#### Branches

As of the 1.0.0-beta1 release `develop` and `master` now contain the 1.0 code.

The 0.12 release is maintained from the 0.12 branch.


### Support

* Report a bug via the [issue tracker](https://github.com/dns-stats/compactor/issues).
* Request a feature via the [issue tracker](https://github.com/dns-stats/compactor/issues)
* Join the [dns-stats-users](https://mm.dns-stats.org/mailman/listinfo/dns-stats-users) mailing list.

