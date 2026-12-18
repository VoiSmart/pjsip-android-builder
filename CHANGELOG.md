# Change Log

## Version 3.2.0 (2026-12-18)

What's new in this release

* PJSIP bumped to `2.18`
* SWIG bumped to `4.5.1`
* OpenSSL bumped to `3.5.10`
* bcg729 bumped to `1.1.2`
* Audio backend: `config_site.h` now explicitly enables Android JNI and disables OpenSL ES.
  Up to PJSIP 2.16 `config_site_sample.h` silently forced JNI anyway; since 2.18 the
  OpenSL value is honored and, with the previous settings, OpenSL ES would have become
  the default audio device. The effective backend (JNI) is unchanged.
* `FIX_MISSING_CONTACT_HEADER` must stay disabled: the patch does not apply to PJSIP >= 2.17
  (the fix is upstream since 2.15)

**Build system improvements** (a full build now takes about half the time):

* Every build uses parallel make: new `DEPS_MAKE_JOBS` setting for SWIG, OpenSSL, OpenH264,
  Opus and bcg729 (default: all the CPUs) and `PJSIP_MAKE_JOBS` for PJSIP and the pjsua2
  bindings (default `3`, the value used by the PJSIP CI)
* OpenSSL: only the static libraries are built (`no-shared no-tests no-docs`, `build_libs`)
* PJSIP and bcg729 are shallow cloned, the NDK and command line tools are extracted quietly
* The SHA-256 of every downloaded archive is verified against the new `*_SHA256` settings
  in `config.conf`: update them when you change a version (an empty value skips the check)
* SWIG is downloaded over HTTPS
* `prepare-build-system` stops when the OpenH264, Opus or bcg729 build fails
* `build` stops when configure does not detect an enabled library (OpenSSL, OpenH264,
  Opus, bcg729), instead of silently building without it
* New `verify-output` script, run at the end of `build`: checks the 16KB page alignment,
  the exported symbols, the audio backend, the linked libraries and the patched Java APIs

**Behavior changes inherited from PJSIP 2.17/2.18** (check them in the app):

* SWIG/Java: exceptions thrown inside Java callbacks (directors) are now caught and logged
  by the native layer instead of crashing the app; C++ exceptions surface as `RuntimeException`
* `libpjsua2.so` now exports only the JNI symbols (`pjsua2jni.map`)
* INVITE transaction termination is delayed to allow 200 OK retransmissions (pjproject #4765)
* DTLS-SRTP now uses an EC key (pjproject #5194)
* An account unregistered by the app is no longer automatically re-registered (pjproject #5362)
* Many security fixes, see the upstream release notes for 2.17 and 2.18

* **Issues fixed**:
  * #66
  * #67
  * #68

## Version 3.1.0 (2026-07-07)

* Add patch to add `pjsua_call_xfer_replaces_contact()` and the pjsua2
  `Call::xferReplacesContact()` binding: an attended transfer that targets the
  destination's remote Contact URI (falling back to its AOR)
* Add `XFER_REPLACES_CONTACT` switch to enable/disable the patch

## Version 3.0.1 (2026-02-25)

* **Issues fixed**:
  * #61

## Version 3.0.0 (2026-02-20)

What's new in this release

* NDK bumped to LTS `r27d`
* PJSIP bumped to `2.16`
* SWIG bumped to `4.4.1`
* OpenSSL bumped to current LTS `3.5.5`
* OpenH264 bumped to `2.6.0`
* Opus bumped to `1.6.1`
* Android build tools bumped to `33.0.2`
* Target SDK bumped to `34`

* **Issues fixed**:
  * #55
  * #58
  * #60 (except for the introduction of the Oboe Audio backend)

## Version 2.7.0 (2023-11-28)

* Add patch to fix update_contact_header when need_outbound is false and only reg_contact_uri_params is not empty
* **Issues fixed**:
  * #54

## Version 2.6.0 (2022-11-22)

* Add patch to allow exporting of RtcpFb event data to pjsua2
* Add switch and setting to change the default PJSIP_TRANSPORT_IDLE_TIME
* **Issues fixed**:
  * #50
  * #51

## Version 2.5.0 (2022-11-03)

* Add switch to compile with debug symbols
* **Issues fixed**:
  * #49

## Version 2.4.1 (2022-07-29)

* Add switches to compile PJSIP with only specific support libraries

## Version 2.4.0 (2022-07-28)

* Bump default versions
  * NDK to `r21e`
  * PJSIP to `2.12.1`
  * Cmd Tools to `8512546`
* **Issues fixed**:
  * #48

## Version 2.3.0 (2021-05-19)

* Bump default versions
  * NDK to `r20b`
  * SWIG to `4.0.2`
  * PJSIP to `2.11`
  * OpenSSL to `1.1.1k`
  * OpenH264 to `2.1.0`
  * Opus to `1.3.1`
* Use bcg729 to enable `g729` codec
* **Issues fixed**:
  * #43
  * #44

## Version 2.2.0 (2020-03-30)

* Add flag to support IPv6
* **Issues fixed**:
  * #41

## Version 2.1.0 (2019-09-13)

* **Issues fixed**:
  * #31
  * #36
