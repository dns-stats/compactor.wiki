### 2026-08-31: v1.3.0~rc1 is released

* _Download_: [dns-stats-compactor-1.3.0-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.3.0-rc1.tar.gz)
* _SHA256_: ```da3d5e02542905f329954f1f00fd076c0e1489f02e6338b08e05cce9c044eb8e```

* _Changelog_:

    * Skip to 1.3.0 release to fix backwards incompatibility with extending the QRSignature field.
      Release is as 1.2.4~rc2 with the additions below.
    * Compactor and Inspector: Extend the DNSFlags field to include the DE bit to support data
      gathering for DELEG activities: https://datatracker.ietf.org/doc/draft-ietf-deleg/ 
      For completeness this field now includes the response DO bit, the query and
      response CO bit and the query and response DE bit. The configuration option
      `extended-qrsig-mode=true` must be set to collect these fields, since the
      presence of these fields generates files that may cause errors when read by
      `inspector` 1.2.3 and earlier. See KNOWN ISSUES for a detailed discussion of
      the problem.
    * Compactor: Add RESINFO and DELEG to list of recognized RR types specified in
      configuration options.
    * Compactor: Change the default behaviour with respect to capture of EDNS0 DNS COOKIE
      client option data (RFC7873) in the OPT data of the Query/Response signature.
      Previously the full query OPT RR data was stored in the QRsignature
      structure, which effectively created a unique signature for each query that
      contained a cookie option. From this release the default is to replace the
      real client cookie request contents with just a client cookie field with the
      client cookie data containing only zeros. This is to reduce the number of
      unique QRsignatures and therefore file sizes. The previous behaviour can be
      re-instated with the `real-cookie-in-qrsig` configuration option.
    * Compactor: Add configuration option `query-opt-in-additional` to write the full query
      OPT RR into the additional section. Virtually all the information in the
      query OPT RR is stored directly in specific fields in the Query/Response
      signature but this option forces the full OPT RR to ALSO be written into the
      additional section (if that section is configured to be captured). This can
      be useful to capture e.g. new flags in the EDNS0 flags field before they are
      added to the C-DNS definition, or to also capture full EDNS0 DNS COOKIE data
      (as an alternative to using the `real-cookie-in-qr-sig` flag)

### 2026-05-12: v1.2.4~rc2 is released

* _Download_: [dns-stats-compactor-1.2.4-rc2.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.4-rc2.tar.gz)
* _SHA256_: ```e495125cc571623ffbe923e27e732eeeac2eac976d45279fdfdb66627e120c41```

* _Changelog_:

    * Compactor: Fix issue where incorrectly formatted config file meant
      `--help` and `--version` commands did not return correctly.
    * Fix deprecated build warning about literal operators
    * Update address of users mailing list

### 2026-03-19: v1.2.4~rc1 is released

* _Download_: [dns-stats-compactor-1.2.4-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.4-rc1.tar.gz)
* _SHA256_: ```17f3b4783516b65a6c74271d36862de27a2e3f3f93d763600366633b34cd6180```

* _Changelog_:

    * Compactor: Extend the DNSFlags field to include the DE bit to support data
      gathering for DELEG activities: https://datatracker.ietf.org/doc/draft-ietf-deleg/
      For completeness this field now includes the response DO bit, the query and
      response CO bit and the query and response DE bit.
    * Compactor: Refactor of packet statistics logging to now additionally 
      support logging in JSON format using the `--log-network-stats-json` 
      option. Requires additional dependency on `nlohmann/json`.
    * Compactor: Workarounds for known `libtins` serialization issue of certain 
      TCP Options, see KNOWN ISSUES.
    * Compactor: Fix for behaviour on libpcap 1.10.2 and later where pcap_breakloop()
      no longer causes a return from the capture loop until another packet arrives
    * Fix for tshark test failures with Wireshark 4.6.0 to close
      https://github.com/dns-stats/compactor/issues/92
    * Minor updates for Noble support and to improve CPP check results
    * Update golden cbor2diag output for newer versions. Thanks amesgen.

### 2023-07-31: v1.2.3 is released

* _Download_: [dns-stats-compactor-1.2.3.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.3.tar.gz)
* _SHA256_: ```a6dfff3d27635785c2ec0ee71e715b4857151000e8854f0739401e39faf09fa2```

* _Changelog_:

    * Inspector: Extend template backend to write EDNS OPT codes
    * Update m4 macros to remove build warnings on Ubuntu Jammy
    * Inspector: Update pseudoanonymisation code for OpenSSL 3.0 to remove warnings
      about deprecated functions on Ubuntu Jammy


### 2023-07-10: v1.2.3-rc2 is released

* _Download_: [dns-stats-compactor-1.2.3-rc2.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.3-rc2.tar.gz)
* _SHA256_: ```1360751f05853aacfab2590dbc79d23b3c436a0af5a67b96cfeea56b4042cb2d```

* _Changelog_:

    * Update m4 macros to remove build warnings on Ubuntu Jammy
    * Inspector: Update pseudoanonymisation code for OpenSSL 3.0 to remove warnings
      about deprecated functions on Ubuntu Jammy


### 2023-06-15: v1.2.3-rc1 is released

* _Download_: [dns-stats-compactor-1.2.3-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.3-rc1.tar.gz)
* _SHA256_: ```9b6a3d426e430d13be9859957775ec5fc0ff307d56dd07f6b206c366b3f140fa```

* _Changelog_:

    * Extend template backend to write EDNS OPT codes

### 2022-07-11: v1.2.2 is released

* _Download_: [dns-stats-compactor-1.2.2.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.2.tar.gz)
* _SHA256_: ```aeb344658ba74c59278bacc6dbb53eaa99d0c6650021abd8cf4c75d67c2bfa64```

* _Changelog_:

    * Minor documentation updates since rc1


### 2022-05-26: v1.2.2-rc1 is released

* _Download_: [dns-stats-compactor-1.2.2-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.2-rc1.tar.gz)
* _SHA256_: ```e4e96eb77e634ea7f6efd8546a5c974a4b33003e6899420f1aea7cff98bbbc7d```

* _Changelog_:

    * Extend SIGUSR1 mechanism to DNSTAP capture
    * Align DNSTAP stats logging better with network capture stats logging
    * Various minor updates to documentation


### 2022-05-18: v1.2.2-beta1 is released

* _Download_: [dns-stats-compactor-1.2.2-beta1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.2-beta1.tar.gz)
* _SHA256_: ```e6df009df3e3917aa21a9eb2359e8adf6d69ebb76ce4f7031134ec9168643ff8```

* _Changelog_:

     * Provide a mechanism to force a C-DNS file rollover via a SIGUSR1 signal to 
        compactor. See [KNOWN_ISSUES](https://github.com/dns-stats/compactor/blob/master/KNOWN_ISSUES.txt) for more info on file rollover issues. This change
        does not effect PCAP file rollovers. NOTE: this can result in a C-DNS file 
        containing no DNS messages being produced.
     * Update Catch from 2.13.2 to 2.13.9 (Thanks LeSuisse)


### 2022-03-23: v1.2.1 is released

* _Download_: [dns-stats-compactor-1.2.1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.1.tar.gz)
* _SHA256_: ```b6ed298f4e2ce581d14de9bcb2f7f843f13f5718fbea294c3192e13e2b841005```

* _Changelog_:

    * Minor documentation update to address 
      https://github.com/dns-stats/compactor/issues/80


### 2022-02-21: v1.2.1-rc2 is released

* _Download_: [dns-stats-compactor-1.2.1-rc2.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.2-rc1.tar.gz)
* _SHA256_: ```077c0e9b2162176def4ec6284dbbab43cdcae0e05375810874382ea13188ff46```

* _Changelog_:

    * The behaviour of `compactor` is changed when an interrupt (SIGINT, SIGTERM)
      is received e.g. when the service is restarted or a user enters ^C.
      Previously all of the in progress C-DNS compression was aborted and all of
      the in progress output files (compressed and uncompressed) were removed. Now
      the `.raw` uncompressed output file is left on disk so it can be manually
      recovered (i.e. renamed and compressed). Users will now need to choose how to
      managed these uncompressed files. Behaviour on SIGHUP (re-reading of config
      file without affecting any in progress compression) is unchanged.
    * Additional default logging is added of the specific signal received by
      `compactor`, when file rotation occurs and when compression is aborted.
    * New `log-file-handing` option to log low level details of file
      processing on file rotation and compression. This aids with debugging of file
      processing problems and measurement of C-DNS file compression times.
    * Text added in the documentation to clarify time patterns are needed in file
      output patterns for filename based file rotation to occur (based on the
      `rotation-period` option).
    * Fix a bug relating to `compactor` start_time handling introduced in rc1.

### 2022-01-18: v1.2.1-rc1 is released

* _Download_: [dns-stats-compactor-1.2.1-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.1-rc1.tar.gz)
* _SHA256_: ```c9b50dce96155f6282e25d4e0f4f9db92c3508b27585e57a27b643ab218ba708```

* _Changelog_:

  * Modify the format output by the debug option `--debug-qr` to be more human
  readable (`--debug-dns` output is left unchanged).
  * Fix 2 minor bugs where an incorrect start time could be written to the CDNS
  file, resulting in a negative file duration.
  * Documentation: correct the dependency list.
  * Fix build issue when using `configure --disable-pseudo-anonymisation`. Thanks
  Sean Burford for reporting this.
  * Add example docker image as a submodule in `contrib/dns-stats-docker`. Thanks 
  to Sean Burford for providing this.


### 2021-09-23: v1.2.1-beta2 is released

* _Download_: [dns-stats-compactor-1.2.1-beta2.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.1-beta2.tar.gz)
* _SHA256_: ```7e333adbc2d88e2cdacef85b5a2a5ef7b6e65865fc4d90c25d8768aeeca275cd```

* _Changelog_:

  * Bump the private version because schema extended with new stats.
  * Add new stats to C-DNS: sniffer drops, matcher drops and sampling discards,
  and 3 libpcap stats. The libpcap stats should not be considered reliable and 
  provided for information only. 
  * Fix file durations for files with more than one C-DNS block in them so high
  traffic rates can be correctly calculated from the statistics.
  * Constrain size of matcher queue to reduce memory consumption when 
  dropping/sampling.
  * Add `-D` option (--relaxed-mode). With this option a warning (not an error) is 
  issued for unrecognized command line and config file options. 

### 2021-08-25: v1.2.1-beta1 is released

* _Download_: [dns-stats-compactor-1.2.1-beta1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.1-beta1.tar.gz)
* _SHA256_: ```6e33cd836e4ff316bc2647c890212cdacfa7d35e37c772517ab0e8fa05d502ad```

* _Changelog_:

  * Change behaviour of internal sniffer channel when overloaded to better
    report and manage dropping/sampling of packets
  * This fixes a bug where the 'Total Packets processed' statistic did not
    include any packets dropped during overload
  * Improve `log-interval` statistics and packet drop logging
  * EXPERIMENTAL: New sampling mode option (disabled by default)
     * sampling can be enabled at a specified rate for a specified time
       when packet drops exceed a specified threshold (see config options)

### 2021-05-07: v1.2.0 is released

* _Download_: [dns-stats-compactor-1.2.0.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.0.tar.gz)
* _SHA256_: ```a5049275740068ba69130ecda07dd416ef28f323cf2523bbe5f9b7e167329cf1```

* _Changelog_:

    * Add capture from DNSTAP, either over Unix socket or from file.
    * Add custom field of collection start time to block and to info file.
      File duration in info file is now end-start time.
    * Correct stats reporting processed message count to RFC8618. Retain
      total packet count as compactor-specific item.
    * Add KNOWN ISSUE about the observed performance on VMs being much lower than
      expected, which is under investigation.
    * Get revised signal handling building on Mac as well as Linux and FreeBSD.
    * If configured service address does not exist on any interface
      log a warning not an error.
    * Minor test and documentation updates.

### 2021-04-19: v1.2.0-rc1 is released

* _Download_: [dns-stats-compactor-1.2.0-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.0-rc1.tar.gz)
* _SHA256_: ```171bf309076225cff7d45d4fdcda0acfb963dd981dc1bd06632bbca887d5620c```

* _Changelog_:

   * Get revised signal handling building on Mac as well as Linux and FreeBSD.
   * Correct stats reporting processed message count to RFC8618. Retain
     total packet count as compactor-specific item.
   * Minor test and documentation updates.

### 2021-04-12: v1.2.0-beta4 is released

* _Download_: [dns-stats-compactor-1.2.0-beta4.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.0-beta4.tar.gz)
* _SHA256_: ```e590f1335dc9a9d58bccd96fa838c1303d846b6a7b95a00a26d92ab53e399b7f```

* _Changelog_:

   * Add custom field of collection start time to block and to info file.
     File duration in info file is now end-start time.
   * Add capture from DNSTAP, either over Unix socket or from file.
   * Revise signal handling for better reliability.
   * If configured service address does not exist on any interface
     log a warning not an error.

### 2020-12-09: v1.1.0 is released

* _Download_: [dns-stats-compactor-1.1.0.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.1.0.tar.gz)
* _SHA256_: ```27bbd79053f3629e348a0e7b0f0dfa091a30344b19a75ef3ca20e6a18c2575fc```

* _Changelog_:

   * No change from ~rc1.

### 2020-11-26: v1.1.0-rc1 is released

* _Download_: [dns-stats-compactor-1.1.0-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.1.0-rc1.tar.gz)
* _SHA256_: ```9707fb6180b721223963ea137f5f28d69a4d6f9ad1ef22390f4677446049e612```

* _Changelog_:

   * No change from ~beta1.

### 2020-10-27: v1.1.0-beta1 is released

* _Download_: [dns-stats-compactor-1.1.0-beta1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.2.0-beta1.tar.gz)
* _SHA256_: ```b4e96cfa7d791d6774f9a659a1cff82938fc7c43c1fa4409a551859750ad081d```

* _Changelog_:

   * Add custom field of collection end time to block and time
     section to info file.

### 2020-03-12: v1.0.0 is released

* _Download_: [dns-stats-compactor-1.0.0.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.0.0.tar.gz)
* _SHA256_: ```b4e96cfa7d791d6774f9a659a1cff82938fc7c43c1fa4409a551859750ad081d```

* _Changelog_:

   * No change from ~rc1.

### 2020-02-25: v1.0.0-rc1 is released

* _Download_: [dns-stats-compactor-1.0.0-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.0.0-rc1.tar.gz)
* _SHA256_: ```5db620528b231c6b0061e94a134e300b6e4119db62f3c155ef752dd47e2797fb```

* _Changelog_:

   * Fix exception decoding IPv6 without transport flags.
   * Additional filtering in test for newer tshark versions.

### 2019-09-27: v1.0.0-beta1 is released

* _Download_: [dns-stats-compactor-1.0.0-beta1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-1.0.0-beta1.tar.gz)
* _SHA256_: ```ca1b76777d365af085876f1b45ebf05bf7130c4f9a4a3368d562d87ec2b451f0```

* _Changelog_:

   * Supports C-DNS as described in RFC8618.
     * compactor writes only C-DNS 1.0 format.
     * inspector reads C-DNS 1.0 and all previously supported draft formats.
   * New fine-grained selection of data stored in C-DNS via excluded_fields file.
     * Previous section 'include' settings are deprecated,
       and may only be used if excluded_fields file is not specified.
     * Default values may be supplied to inspector for individual items of data not
       present in the C-DNS file. A complete set of defaults must be supplied
       when outputting PCAP.
   * inspector command line options --info-only and --report-only are
     deprecated, and replaced with --no-info and --no-output.
   * Added template items query_response_query_has_no_question
     and  query_response_response_has_no_question. Item
     query_response_query_has_question is deprecated.
   * Addresses stored in C-DNS files may be stored only to a given prefix
     length, potentially saving storage space.

### 2019-07-08: v0.12.3 is released

* _Download_: [dns-stats-compactor-0.12.3.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.12.3.tar.gz)
* _SHA256_: ```b7bbe9f248c23fef3bb9febeeabaca555ec8eefecf2d3ce6b78358057970324a```

* _Changelog_:

   * Fix occasional failure in tshark test.

### 2019-05-22: v0.12.3-rc1 is released

* _Download_: [dns-stats-compactor-0.12.3-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.12.3-rc1.tar.gz)
* _SHA256_: ```202104d76f80b589a95970022562145949ce1bf26c9a3c73555b573500f0b981```

* _Changelog_:

   * Add new Geo template modifier for AS netmask.
   * Improve build speed by building common objects into static library.
   * Fix spacing bug in inspector error output.

### 2019-02-08: v0.12.2 is released

* _Download_: [dns-stats-compactor-0.12.2.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.12.1.tar.gz)
* _SHA256_: ```3bf5218a2988cd47e04271bfa4d85321bce495720bc6f4a11cd2004db6233706```

* _Changelog_:

   * Bug fix: inspector was not reading query size from C-DNS and reporting 0 for query_size in templates.
   * Correct response delay field name in test template and add additional template test.
   * Documentation: Document Geo template modifiers.

### 2019-02-06: v0.12.1 is released

* _Download_: [dns-stats-compactor-0.12.1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.12.1.tar.gz)
* _SHA256_: ```108001f8fbd5782e85cf3c5ebb5d6af7e97af0eecc653f4927ef96f2167615d6```

* _Changelog_:

   * Documentation: corrections.

### 2019-01-22: v0.12.1-rc1 is released

* _Download_: [dns-stats-compactor-0.12.1-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.12.1-rc1.tar.gz)
* _SHA256_: ```0115b90f3aae9bc8e01a20955926de0914d99b7b2265de6b4458a7f958d486c0```

* _Changelog_:

   * Fix bug stopping pseudo-anonymisation key specification on command line.
   * Accept PCAP with link type RAW as produced by dnscap.
   * Add optional file rotation on compactor output when uncompressed output reaches a specified limit.
   * Add text template inspector output format as alternative to PCAP output.
   * Small change to .info format when reporting inconsistencies converting C-DNS to PCAP.
   * Improve error handling on packet decode.

### 2018-05-08: v0.11.1 is released

* _Download_: [dns-stats-compactor-0.11.1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.11.1.tar.gz)
* _SHA256_: ```4f5f9b1e1abc7a5def00efae1cab6a45bedea18646df1ceb6e0d780840a9c17d```

* _Changelog_:

   * Documentation: correct location of compactor configuration file.

### 2018-05-03: v0.11.1-rc1 is released

* _Download_: [dns-stats-compactor-0.11.1-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.11.1-rc1.tar.gz)
* _SHA256_: ```29cfdad756d5dfe5fa7c2807aac2de139b60938ee7d64c5f086f05cc387e8f3c```

* _Changelog_:

   * Enable use with libtins v4.0.
   * Fix potential (but never seen) segfault in response matching.
   * Check for required tools in test scripts and skip test if not found.

### 2018-03-05: v0.11.0 is released

* _Download_: [dns-stats-compactor-0.11.0.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.11.0.tar.gz)
* _SHA256_: ```388b5b1ac5d8dd66778e9105a5d08f800e764225c3d2d41316f9896b7f293da1```

* _Changelog_:

  * Document draft version implemented.
  * Fix documentation internal links.
  * Add pseudo-anonymisation of output to inspector.

### 2018-03-05: v0.11.0-rc1 is released

* _Download_: [dns-stats-compactor-0.11.0-rc1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.11.0-rc1.tar.gz)
* _SHA256_: ```bd8464a57280ef41db9fb6e047b88a4cae332834d60b166484404a374b704e06```

* _Changelog_:

  * Add pseudo-anonymisation of output to inspector.
  * CBOR - use definite-length items where possible.
  * Small packet receive optimisation.
  * Improve detection of malformed EDNS0.

### 2017-06-20: v0.10.1 is released

* _Download_: [dns-stats-compactor-0.10.1.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.10.1.tar.gz)
* _SHA256_: ```66b2d8f38b67e9322f635d760e293f2d54d8c78bbdad86d49e6fc7b19ca9af61```

* _Changelog_:

  * Fix typos in README and author in user guide.
  * Add missing file to distribution tarball.

### 2017-06-16: v0.10.0 is released

* _Download_: [dns-stats-compactor-0.10.0.tar.gz](https://github.com/dns-stats/compactor/wiki/releases/dns-stats-compactor-0.10.0.tar.gz)
* _SHA256_: ```a9c2cd7748b2454a6c3bd671e254aaf6a76a313e16e2afdf2c5b1c16b582c1bc```

* _Changelog_:

  * Initial open source release of *DNS-STATS Compactor*
