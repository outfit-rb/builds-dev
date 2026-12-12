# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
for what Outfit promises: each release holds the ruby of each platform
that built from one day's snapshot of Ruby's master and passed its
checks, under the names and layout
[outfit-rb/builds](https://github.com/outfit-rb/builds) documents, and
for each platform whose ruby a release lacks, this repository has an
open issue that says what failed. A later day's snapshot, or a platform
added, is a minor change; a platform taken out of what Outfit builds,
or a change to the names or layout, is a breaking one.

## [Unreleased]

### Changed

- A release holds the ruby of each platform that built and passed ruby/spec, and leaves out the others; for each platform left out, an open issue in this repository says what failed, with a link to the run, until a release holds that platform's ruby again.
- Ruby's master of 2026-12-10, 4.1.0-dev at [1e2f738477](https://github.com/ruby/ruby/tree/1e2f738477).
- Each ruby holds the Common CA Database's root certificates that Mozilla trusts for TLS, from webpki-root-certs 1.0.12, under CDLA-Permissive-2.0, in place of Mozilla's CA certificates as curl publishes them, under MPL-2.0. The bundle is where it was, `libexec/cert.pem`, or `lib/ruby/ABI/etc/ssl/cert.pem` on Windows, and holds 112 certificates. Of the 113 in curl's extract of 2026-12-03, it leaves out DigiCert Trusted Root G4, which the Common CA Database's report of Mozilla's root store doesn't list as trusted for TLS.
- outfit-rb/build-tools 0.4.0, from c99059d.
