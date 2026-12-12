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
- outfit-rb/build-tools 0.3.2, from c99059d.
