### *DNS-STATS Compactor*

The *DNS-STATS Compactor* project is a set of tools for capturing and
working with DNS server traffic recorded in Compacted-DNS (C-DNS) files. C-DNS is a
space-efficient file format for storing DNS traffic. It is defined in [RFC8618](https://tools.ietf.org/html/rfc8618).

**Note that the current Compactor release (0.12) is based on the earlier Internet Draft**
**[draft-ietf-dnsop-dns-capture-format-04](https://tools.ietf.org/html/draft-ietf-dnsop-dns-capture-format-04).**

**Experimental release 1.0.0-beta1 implements RFC8616; the significant changes involved mean it is not currently regarded as suitable for production use.**

The *DNS-STATS Compactor* suite currently comprises two programs:

* _compactor_. Similar in usage to _tcpdump_, _compactor_ reads
  traffic from one or more network interfaces and writes selected
  details to C-DNS and PCAP output files. _compactor_ can also read
  and convert pre-recorded PCAP files.
* _inspector_. Reconstructs network traffic from C-DNS files produced
  by _compactor_. It outputs one or more PCAP files suitable for
  direct inspection or input to existing analysis tools. See
 [draft-ietf-dnsop-dns-capture-format](https://datatracker.ietf.org/doc/draft-ietf-dnsop-dns-capture-format) for limitations on the reconstruction.


_compactor_ is resource efficient, and can therefore be co-located
on a nameserver. Alternatively it can be run on a standalone server
with access to the network traffic to be recorded.

_compactor_ can be configured to produce multiple output files from a single
data source. _compactor_ can optionally compress output files using the popular
[_gzip_](http://www.gzip.org) or [_xz_](https://tukaani.org/xz) compression schemes.
The output file types that may be produced are:

* C-DNS.  These contain captured DNS traffic, along with some
ancilliary information, e.g. ICMP and TCP Reset counts. These files
are significantly smaller than PCAP files containing the same
traffic. 
* 'Ignored' traffic. These contain captured non-DNS and malformed DNS packets in PCAP format.
* 'Raw' traffic. These contain all packets in the captured traffic in
PCAP format. They are similar to files produced by _tcpdump_.

*DNS-STATS Compactor* uses [Semantic](http://semver.org/) versioning for releases.

*DNS-STATS Compactor* was originally developed for [ICANN](http://www.icann.org/) by [Sinodun IT](http://sinodun.com/). 

