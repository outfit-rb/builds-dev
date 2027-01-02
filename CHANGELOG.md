# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
for what Outfit promises: each release holds the ruby of each platform
that built from one commit of Ruby's master and passed its checks,
under the names and layout
[outfit-rb/builds](https://github.com/outfit-rb/builds) documents, and
for each platform whose ruby a release lacks, this repository has an
open issue that says what failed. A later commit of Ruby's master, or a
platform added, is a minor change; a platform taken out of what Outfit
builds, or a change to the names or layout, is a breaking one.

## [Unreleased]

## [1.13.0] - 2027-01-02

### Changed

- Ruby's master of 2027-01-02, 4.2.0-dev at [a2ad2c990b](https://github.com/ruby/ruby/tree/a2ad2c990b).

## [1.12.0] - 2027-01-01

### Changed

- outfit-rb/patches e7801ae, from 4d72938.

## [1.11.0] - 2027-01-01

### Changed

- Ruby's master of 2026-12-31, 4.2.0-dev at [de71006704](https://github.com/ruby/ruby/tree/de71006704).

## [1.10.0] - 2026-12-31

### Changed

- outfit-rb/patches 4d72938, from 02898be.
- manylinux 2026.12.31-1, from 2026.12.26-1.

## [1.9.0] - 2026-12-31

### Changed

- Ruby's master of 2026-12-31, 4.2.0-dev at [eaf74c873b](https://github.com/ruby/ruby/tree/eaf74c873b).

## [1.8.0] - 2026-12-30

### Changed

- outfit-rb/patches 02898be, from 404e644.

## [1.7.0] - 2026-12-30

### Changed

- Ruby's master of 2026-12-30, 4.2.0-dev at [b252028978](https://github.com/ruby/ruby/tree/b252028978).

## [1.6.0] - 2026-12-29

### Changed

- outfit-rb/patches 404e644, from e7633ad.

## [1.5.0] - 2026-12-29

### Changed

- Ruby's master of 2026-12-29, 4.2.0-dev at [9264b1f142](https://github.com/ruby/ruby/tree/9264b1f142).

## [1.4.0] - 2026-12-28

### Changed

- outfit-rb/patches e7633ad, from 32ba85a.
- Rust 1.101.0, from 1.100.1.

## [1.3.0] - 2026-12-28

### Changed

- Ruby's master of 2026-12-27, 4.2.0-dev at [321323040a](https://github.com/ruby/ruby/tree/321323040a).

## [1.2.0] - 2026-12-27

### Changed

- outfit-rb/build-tools 1.8.0, from 1.6.0.
- outfit-rb/patches 32ba85a, from 818b001.

## [1.1.0] - 2026-12-26

### Changed

- outfit-rb/build-tools 1.6.0, from a62be25.
- outfit-rb/patches 818b001, from f73e332.
- manylinux 2026.12.26-1, from 2026.12.24-1.

## [1.0.2] - 2026-12-26

### Fixed

- `notices/NOTICES.txt` in each ruby, and the release's `notices.txt` for it, have these words from the source of the code the ruby holds, to their last sentence: CLISP's explanation of the algorithm behind `rationalize`, which the permission to use that algorithm asks for; the exception for the files that Racc writes; the warranty disclaimer in OpenSSL's assembly code and the links that end its CRYPTOGAMS and Camellia terms; the terms of musl's `crypt_blowfish.c`; and the line that offers files of Rust's `libm` under `MIT OR Apache-2.0`.

## [1.0.1] - 2026-12-26

### Fixed

- `notices/NOTICES.txt` in each ruby, and the release's `notices.txt` for it, list the copyright lines in the source of Ruby, of its bundled gems, and of the libraries compiled into the ruby, such as OpenSSL, libffi, and Rust's standard library, each under its license, with the license's words as the source has them. The notices and the SBOM give each component the licenses that its source files give, such as `dtoa` for bigdecimal and `Zlib` for nkf, and give the Windows rubies the runtime code of the compiler that built them. A ruby whose source has a copyright or license notice that Outfit's license map doesn't account for fails its build.

## [1.0.0] - 2026-12-26

### Added

- Version 1.0.0: each release has the ruby of each platform that built from one commit of Ruby's master and passed its checks, under the names and layout in [Releases](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/releases.md), and an open issue here says what failed for each platform whose ruby it lacks. From this release on, a platform taken out of what Outfit builds, or a change to the names or layout, raises the major version. A later commit of Ruby's master, whatever it changes in Ruby, or a platform added raises the minor version.

### Changed

- Ruby's master of 2026-12-25, 4.1.0-dev at [a53c8a65ee](https://github.com/ruby/ruby/tree/a53c8a65ee).
- outfit-rb/build-tools 8bde634, from 0.23.4.
- `File.lchmod` raises `NotImplementedError` in the default ruby of `arm64_linux`, as in the other glibc Linux rubies.

### Fixed

- `String#crypt` works in the default rubies of `x86_64_linux` and `arm64_linux`, where it raised `NotImplementedError` in 0.4.7. For a traditional DES, extended DES, MD5, bcrypt, SHA-256, or SHA-512 salt, it gives the opt-in rubies' hash. The opt-in rubies still have libxcrypt, which knows more kinds of salt, such as yescrypt's (`$y$`); a default ruby raises `Errno::EINVAL` for those. The hash functions are musl's, compiled into Ruby's library in `lib/`, so the rubies don't need the computer's libcrypt. Ruby 4.1 deprecates the method, and Ruby 4.2 removes it.
- The opt-in rubies of `macos`, `x86_64_linux`, and `arm64_linux` compile a gem's C extension in a folder whose path has a space. In 0.4.7, `gem install` stopped at the first check of the gem's `extconf.rb` there.

## [0.4.7] - 2026-12-25

### Changed

- outfit-rb/build-tools 0.23.4, from 0.23.3.
- outfit-rb/patches f73e332, from e11dae8.
- manylinux 2026.12.24-1, from 2026.12.19-1.

## [0.4.6] - 2026-12-25

### Changed

- Ruby's master of 2026-12-24, 4.1.0-dev at [1849f56294](https://github.com/ruby/ruby/tree/1849f56294).

## [0.4.5] - 2026-12-24

### Changed

- outfit-rb/build-tools 0.23.3, from 0.23.2.
- outfit-rb/patches e11dae8, from fdc8b7b.

## [0.4.4] - 2026-12-24

### Changed

- Ruby's master of 2026-12-23, 4.1.0-dev at [7e61793a57](https://github.com/ruby/ruby/tree/7e61793a57).

## [0.4.3] - 2026-12-23

### Changed

- MSYS2's packages 2026-12-23, from 2026-12-22.

## [0.4.2] - 2026-12-23

### Fixed

- The notices and SBOM of each macOS, Linux, and Android ruby give the Rust standard library's full license, `MIT AND Apache-2.0 WITH LLVM-exception AND (MIT OR Apache-2.0)`, with the license texts of its `compiler_builtins`. Before, they gave `MIT OR Apache-2.0` and left those texts out.

## [0.4.1] - 2026-12-23

### Added

- The x64 and ARM64 Windows rubies have YJIT, off until a program turns it on with `--yjit` or `RubyVM::YJIT.enable`, as on macOS, Linux, and Android. Ruby's maintainers support YJIT on Windows only in builds made with Microsoft's compiler, and these rubies are MinGW builds. With YJIT, Ruby's DLL holds Rust's standard library, under `MIT AND Apache-2.0 WITH LLVM-exception AND (MIT OR Apache-2.0)`, and on ARM64 also LLVM's libunwind, under `Apache-2.0 WITH LLVM-exception`. The x64 DLL is about 1.5 MB larger. ZJIT stays out of the Windows rubies, since its Rust doesn't compile for Windows.

### Changed

- outfit-rb/build-tools 0.23.2, from 0.23.0.
- outfit-rb/patches fdc8b7b, from 73e1ebf.

## [0.4.0] - 2026-12-23

### Changed

- **Breaking:** in the Windows rubies, x64 and ARM64, `rb_len_t`, the C type of String and Array lengths and indices, is 64 bits, where it was 32. rake-compiler-dock 1.13.0.rc2 compiles gems for Ruby 4.1 on Windows with 64-bit lengths. Compile again each extension, and each program that embeds Ruby, that you compiled against an earlier Windows ruby of 4.1: Ruby loads them with no error, and they read wrong lengths and indices. Check your C code for a `long *` passed where Ruby's headers take `rb_len_t *`, as in `rb_range_beg_len`. GCC 14 or later and Clang 22 or later, such as the GCC that builds the x64 ruby and the Clang that builds the ARM64 ruby, reject such a call. An earlier compiler only warns, with `-Wincompatible-pointer-types`, and when the extension runs, Ruby writes 8 bytes into your 4-byte `long`.
- outfit-rb/build-tools 0.23.0, from 0.22.14.
- outfit-rb/patches 73e1ebf, from fe461e4.

## [0.3.3] - 2026-12-23

### Added

- The ARM64 Windows opt-in ruby holds GMP 6.3.0, which its Ruby calls for arithmetic on large Integers, and `Integer::GMP_VERSION` is `"GMP 6.3.0"`. GMP is `LGPL-3.0-or-later OR GPL-2.0-or-later`, so the ruby holds it as `bin/libgmp-10.dll`, which you can replace, with its source and how to replace it in `notices/sources/gmp/`, which the release's `sources.tar.gz` for the ruby holds too.

### Changed

- Ruby's master of 2026-12-22, 4.1.0-dev at [e290099d83](https://github.com/ruby/ruby/tree/e290099d83).

## [0.3.2] - 2026-12-23

### Changed

- outfit-rb/build-tools 0.22.14, from 0.22.12.
- outfit-rb/patches fe461e4, from 24536d9.
- MSYS2's packages 2026-12-22, from 2026-12-17.

### Fixed

- The iOS ruby has Ruby's `expect` library again, so `require "expect"` gives you `IO#expect`. `require "pty"` still raises `LoadError`, since pty needs `fork`.

## [0.3.1] - 2026-12-22

### Changed

- The ARM64 Windows opt-in ruby is built without GMP, so `Integer::GMP_VERSION` is undefined in it. 0.3.0's entry lists that ruby among those that hold GMP, but 0.3.0 has no ruby for ARM64 Windows.

## [0.3.0] - 2026-12-22

### Added

- The opt-in rubies for aarch64 Linux (glibc and musl), ARM64 Windows, iOS, and Android hold GMP 6.3.0, which their Ruby calls for arithmetic on large Integers, and `Integer::GMP_VERSION` is `"GMP 6.3.0"`. GMP is `LGPL-3.0-or-later OR GPL-2.0-or-later`, so each of these rubies holds it as a shared library that you can replace, with its source and how to replace it in `notices/sources/gmp/`, which the release's `sources.tar.gz` for the ruby holds too. On Android, `OutfittedRuby.aar` holds `libgmp.so` for each ABI beside `libruby.so`. On iOS, each slice holds `lib/libgmp.dylib`, and its `outfit.links` lists it, after Ruby's library, as the framework `OutfittedRubyGMP`. An app that embeds the iOS opt-in ruby without that framework ends as it starts.

### Changed

- outfit-rb/build-tools 0.22.12, from 0.21.0.

### Removed

- **Breaking:** support for Android 8.0 to 13 (API levels 26 to 33) in the Android ruby. It needs Android 14 (API level 34) or later, the oldest Android that Google still gave security updates to on 2026-12-16, so an app that supports Android 8.0 to 13 can't take it. The build of an app that depends on `OutfittedRuby.aar` and has a `minSdkVersion` below 34 fails with an error of Android's Gradle plugin that gives 34. An app that copies the AAR's libraries into its folders builds with any `minSdkVersion`.

### Fixed

- Android's Gradle plugin no longer adds the permissions `READ_PHONE_STATE`, `READ_EXTERNAL_STORAGE`, and `WRITE_EXTERNAL_STORAGE` to each app that depends on `OutfittedRuby.aar`.
- The SBOMs of the iOS and Android rubies relate each compiled file to the library of its own slice or ABI. Before, a file of one slice could depend on the other slice's `OutfittedRuby`, and a file of one ABI on the other ABI's `libruby.so`.

## [0.2.25] - 2026-12-22

### Added

- The opt-in rubies for x86_64 Linux (glibc and musl), macOS, and x64 Windows hold GMP 6.3.0, which their Ruby calls for arithmetic on large Integers, and `Integer::GMP_VERSION` is `"GMP 6.3.0"`. GMP is `LGPL-3.0-or-later OR GPL-2.0-or-later`, so each of these rubies holds it as a shared library that you can replace, with its source and how to replace it in `notices/sources/gmp/`, which the release's `sources.tar.gz` for the ruby holds too.

## [0.2.24] - 2026-12-22

### Changed

- Ruby's master of 2026-12-22, 4.1.0-dev at [db890a219b](https://github.com/ruby/ruby/tree/db890a219b).

## [0.2.23] - 2026-12-20

### Changed

- Ruby's master of 2026-12-20, 4.1.0-dev at [7bc5bc38c7](https://github.com/ruby/ruby/tree/7bc5bc38c7).

## [0.2.22] - 2026-12-20

### Changed

- outfit-rb/patches 24536d9, from 10eaf78.

## [0.2.21] - 2026-12-19

### Changed

- Ruby's master of 2026-12-19, 4.1.0-dev at [3842205050](https://github.com/ruby/ruby/tree/3842205050).

## [0.2.20] - 2026-12-19

### Changed

- outfit-rb/patches 10eaf78, from 852ffc2.
- manylinux 2026.12.19-1, from 2026.12.11-1.

## [0.2.19] - 2026-12-18

### Changed

- Ruby's master of 2026-12-18, 4.1.0-dev at [a7019e4a4b](https://github.com/ruby/ruby/tree/a7019e4a4b).

## [0.2.18] - 2026-12-18

### Changed

- outfit-rb/patches 852ffc2, from 01084a8.

## [0.2.17] - 2026-12-18

### Changed

- Ruby's master of 2026-12-17, 4.1.0-dev at [0272fed1ce](https://github.com/ruby/ruby/tree/0272fed1ce).

## [0.2.16] - 2026-12-17

### Changed

- outfit-rb/patches 01084a8, from d0e0b97.
- MSYS2's packages 2026-12-17, from 2026-12-12.

## [0.2.15] - 2026-12-17

### Changed

- Ruby's master of 2026-12-17, 4.1.0-dev at [2f52b39888](https://github.com/ruby/ruby/tree/2f52b39888).

## [0.2.14] - 2026-12-16

### Changed

- outfit-rb/patches d0e0b97, from 80e2f69.

## [0.2.13] - 2026-12-16

### Changed

- Ruby's master of 2026-12-16, 4.1.0-dev at [a616f0053a](https://github.com/ruby/ruby/tree/a616f0053a).
- outfit-rb/build-tools 0.21.0, from 0.20.2.

## [0.2.12] - 2026-12-16

### Changed

- outfit-rb/build-tools 0.20.2, from 0.20.1.
- outfit-rb/patches 80e2f69, from 961d68e.
- llvm-mingw 20261215, from 20261202.

## [0.2.11] - 2026-12-16

### Changed

- outfit-rb/build-tools 0.20.1, from 0.19.9.
- outfit-rb/patches 961d68e, from 1c26798.

## [0.2.10] - 2026-12-16

### Changed

- outfit-rb/build-tools 0.19.9, from 0.19.4.
- outfit-rb/patches 1c26798, from 3de49b0.

## [0.2.9] - 2026-12-16

### Changed

- Ruby's master of 2026-12-15, 4.1.0-dev at [070e098176](https://github.com/ruby/ruby/tree/070e098176).

## [0.2.8] - 2026-12-15

### Changed

- outfit-rb/build-tools 0.19.4, from 0.19.1.
- outfit-rb/patches 3de49b0, from 15d4018.

## [0.2.7] - 2026-12-14

### Changed

- Ruby's master of 2026-12-14, 4.1.0-dev at [047fd5e8fb](https://github.com/ruby/ruby/tree/047fd5e8fb).

## [0.2.6] - 2026-12-13

### Changed

- outfit-rb/build-tools 0.19.1, from 0.19.0.

## [0.2.5] - 2026-12-13

### Added

- The notices and SBOM of the Windows rubies list the bundled gem win32ole under `(Ruby OR BSD-2-Clause) AND (GPL-1.0-or-later OR Artistic-1.0-Perl)`, and each Windows ruby carries the gem as `notices/sources/ruby/gems/win32ole-*.gem`.
- Each Windows ruby carries Ruby's `win32/win32.c` and `include/ruby/win32.h` in `notices/sources/ruby/`, and its notices and SBOM list them under `GPL-1.0-or-later OR Artistic-1.0-Perl`.

### Changed

- outfit-rb/build-tools 0.17.8, from 0.17.0.

## [0.2.4] - 2026-12-13

### Added

- The notices and SBOM of the iOS ruby list the code that Outfit's build took from xord/cruby, under MIT, with xord/cruby's license text.

### Changed

- Ruby's master of 2026-12-13, 4.1.0-dev at [95ccd987cd](https://github.com/ruby/ruby/tree/95ccd987cd).
- outfit-rb/build-tools 0.17.0, from 0.16.3.
- outfit-rb/patches b912799, from d8019f7.

## [0.2.3] - 2026-12-13

### Changed

- outfit-rb/build-tools 0.16.3, from 0.15.2.
- outfit-rb/patches d8019f7, from cfccc85.

## [0.2.2] - 2026-12-13

### Changed

- outfit-rb/build-tools 0.15.2, from 0.15.1.

## [0.2.1] - 2026-12-13

### Changed

- outfit-rb/build-tools 0.15.1, from 0.11.1. Each ruby's `NOTICES.txt` carries the text of every license and exception its SBOM names. Its SBOM gives each file the license of the code the file is made of, where it gave `NOASSERTION`, and each `LicenseRef-` license's full text. The notices and SBOM also list the code of others that Ruby's `LEGAL` lists, each with its license; the three IBM mapping tables of Ruby's Big5 transcoder; and the C library's start files that the linker puts into the ruby's programs and libraries: glibc's in the glibc rubies, musl's in the musl rubies, and bionic's in the Android ruby.
- outfit-rb/patches cfccc85, from 6906e34.
- manylinux 2026.12.11-1, from 2026.12.08-1.
- MSYS2's packages 2026-12-12, from 2026-12-08.

## [0.2.0] - 2026-12-12

### Changed

- **Breaking:** outfit-rb/build-tools 0.11.1, from f9f6008. The `arm64_linux` ruby needs glibc 2.39 or later, where it needed glibc 2.28: every program holds the start code of the glibc it was built against, and glibc's start code for ARM64 carries glibc's linking exception only from glibc 2.37, so this ruby is built against glibc 2.39. The `arm64_linux_optin` ruby still needs glibc 2.28, and holds glibc 2.28's start code, under LGPL-2.1-or-later, in its `bin/ruby`; it carries, in `notices/sources/glibc/`, the source of that glibc and the rest of `bin/ruby`'s object code, with how to link `bin/ruby` again, as its `lgpl-sources.tar.gz` does. The `x86_64_linux` and `x86_64_linux_optin` rubies still need glibc 2.28.

## [0.1.2] - 2026-12-12

### Changed

- Ruby's master of 2026-12-12, 4.1.0-dev at [3fb5fcee16](https://github.com/ruby/ruby/tree/3fb5fcee16).
- outfit-rb/build-tools f9f6008, from 0.9.0. Each ruby's Ruby is built from the commit of Ruby's master that the release's `inputs/ruby-master.yml` names, in Ruby's source as Ruby's `tool/make-snapshot` makes it, from the commit and Ruby's bundled gems, each checked against the SHA-256 that file pins, in place of the snapshot of Ruby's master that Ruby published that day, which Ruby serves only until it makes the next.

## [0.1.1] - 2026-12-12

### Changed

- outfit-rb/build-tools 0.8.6, from 0.8.0. The notices of each ruby hold the address of outfit-rb/builds-dev and the commit that built it.
- outfit-rb/build-tools 0.8.7, from 0.8.6. The notices and SBOM of each ruby name the releases of outfit-rb/builds-dev, and the notices of the iOS and Android rubies name it as where Outfit's packaging is.
- outfit-rb/build-tools 0.8.10, from 0.8.7.
- outfit-rb/patches 6906e34, from 280ec02.
- outfit-rb/build-tools 0.9.0, from 0.8.10. Each ruby's OpenSSL takes Outfit's changes to its source, and each ruby's `openssl.rb` the lines that tell OpenSSL where its CA certificates are, from outfit-rb/patches, and trusts the same CA certificates as it did.

## [0.1.0] - 2026-12-12

### Added

- The `arm64_windows` ruby holds LLVM's C++ runtime, `libc++.dll` and `libunwind.dll`, in `bin/`, beside `ruby.exe`, under Apache-2.0 with LLVM's exception, with its license texts in `notices/`. A gem's C++ extension compiled with MSYS2's CLANGARM64 `clang++`, or precompiled for `aarch64-mingw-ucrt` against that runtime, loads on a computer without MSYS2.
- The `x86_64_windows` and `arm64_windows` rubies hold `libz-1.dll` and `libffi-8.dll` in `bin/`, beside `ruby.exe` and Ruby's DLL, so a gem's extension compiled against MSYS2's zlib or libffi loads with nothing of MSYS2 on `PATH`, through `bin\ruby.exe`, or through a program that embeds Ruby's DLL from `bin\` or gives `bin\` to `SetDllDirectoryW`.
- Each release holds an opt-in ruby for every platform beside its default ruby, its files named with `_optin` after the platform's word, such as `ruby-VERSION.macos_optin.tar.gz`. On every platform but glibc Linux, it holds the same files as the default ruby.
- A program that embeds a ruby, on every platform, names the CA certificate file its OpenSSL trusts by default with `ruby_embed_ssl_cert_file`, which it sets before CRuby starts, with nothing in the environment of the Ruby it runs. OpenSSL takes that file whatever the environment holds; `SSL_CERT_FILE` names another only when the program honors it. [What a program that embeds a patched ruby sets](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/patches.md#ruby_embed_ssl_cert_file) describes the variable.

### Changed

- Ruby's master of 2026-12-11, 4.1.0-dev at [8e92f5f0cb](https://github.com/ruby/ruby/tree/8e92f5f0cb).
- A release holds the ruby of each platform that built and passed ruby/spec, and leaves out the others; for each platform left out, an open issue in this repository says what failed, with a link to the run, until a release holds that platform's ruby again.
- Each ruby holds the Common CA Database's root certificates that Mozilla trusts for TLS, from webpki-root-certs 1.0.12, under CDLA-Permissive-2.0, in place of Mozilla's CA certificates as curl publishes them, under MPL-2.0. The bundle is where it was, `libexec/cert.pem`, or `lib/ruby/ABI/etc/ssl/cert.pem` on Windows, and holds 112 certificates. Of the 113 in curl's extract of 2026-12-03, it leaves out DigiCert Trusted Root G4, which the Common CA Database's report of Mozilla's root store doesn't list as trusted for TLS.
- The default rubies of `x86_64_linux` and `arm64_linux` hold no libxcrypt. Their `String#crypt` computes the traditional DES hash and no other: a salt of another format, such as SHA-512's `$6$...`, gives a DES hash and raises no error. Their opt-in rubies hold libxcrypt, for its other formats, and only they have an `lgpl-sources.tar.gz`, with its source.
- No ruby holds the Silk icons of rdoc's Darkfish template, which nothing in rdoc uses.
- outfit-rb/build-tools 0.8.0, from c99059d.
- outfit-rb/patches 280ec02, from 57ea2bb.

### Fixed

- Each ruby's `notices/NOTICES.txt` holds, as `ruby/LEGAL`, the `LEGAL` of the snapshot of Ruby's master the ruby is built from. It held a copy from another Ruby, which had no entry for `win32/vcpkg-ports/mimalloc` and listed `ext/json/ext/vendor/ryu.h` where the snapshot's `LEGAL` lists `ext/json/vendor/fast_float_parser.h`.

[Unreleased]: https://github.com/outfit-rb/builds-dev/compare/v1.13.0...HEAD
[1.13.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.13.0
[1.12.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.12.0
[1.11.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.11.0
[1.10.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.10.0
[1.9.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.9.0
[1.8.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.8.0
[1.7.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.7.0
[1.6.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.6.0
[1.5.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.5.0
[1.4.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.4.0
[1.3.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.3.0
[1.2.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.2.0
[1.1.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.1.0
[1.0.2]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.0.2
[1.0.1]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.0.1
[1.0.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v1.0.0
[0.4.7]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.4.7
[0.4.6]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.4.6
[0.4.5]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.4.5
[0.4.4]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.4.4
[0.4.3]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.4.3
[0.4.2]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.4.2
[0.4.1]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.4.1
[0.4.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.4.0
[0.3.3]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.3.3
[0.3.2]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.3.2
[0.3.1]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.3.1
[0.3.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.3.0
[0.2.25]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.25
[0.2.24]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.24
[0.2.23]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.23
[0.2.22]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.22
[0.2.21]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.21
[0.2.20]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.20
[0.2.19]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.19
[0.2.18]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.18
[0.2.17]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.17
[0.2.16]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.16
[0.2.15]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.15
[0.2.14]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.14
[0.2.13]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.13
[0.2.12]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.12
[0.2.11]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.11
[0.2.10]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.10
[0.2.9]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.9
[0.2.8]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.8
[0.2.7]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.7
[0.2.6]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.6
[0.2.5]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.5
[0.2.4]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.4
[0.2.3]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.3
[0.2.2]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.2
[0.2.1]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.1
[0.2.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.2.0
[0.1.2]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.1.2
[0.1.1]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.1.1
[0.1.0]: https://github.com/outfit-rb/builds-dev/releases/tag/v0.1.0
