# Release Highlights
This release has several notable features:

* The Payara Micro API has been improved, now granting control over running instances and the ability to run asadmin commands.
* There is now an auto-binding feature for the HTTP and HTTPS ports of Payara Micro instances. This feature allows Payara Micro instances to automatically find a free port if the default or specified HTTP or HTTPS ports are already bound to.
* This release also introduces the Payara-Blue series of distributions, built using the IBM JDK for AIX systems.

See the [What's new in Payara 4.1.153](http://payara.co.uk/whats-new-in-payara-server-41153) blog for descriptions of these features.

# Updated Modules
This section details the modules that have been updated since the last release (4.1.151).
* Mojarra 2.2.11
* Javax XML Registry API 1.0.7
* Weld 2.2.13.Final
* JBatch Container 1.0.1-b08
* JBatch SPI 1.0.1-b08
* Grizzly 2.3.21
* Jersey 2.19
* Jackson 2.5.1
* Mail 1.5.4
* Hazelcast 3.5

# Enhancements
This section details the GitHub issues marked as enhancements that have been implemented for this release.
* [321 - Support all attribute names in set-log-attributes](https://github.com/payara/Payara/issues/321)
* [349 - Don't make me think about payaradomain vs. domain1 (have `asadmin start-domain` "just work")](https://github.com/payara/Payara/issues/349)
* [332 - Review file handling for Master Password](https://github.com/payara/Payara/issues/332)
* [333 - file permissions should be set on master-password file using NIO2 file attribute api rather than chmod-via-ProcessBuilder](https://github.com/payara/Payara/issues/333)
* [334 - file permissions should be set on glassfish client password file using NIO2 file attribute api rather than chmod-via-ProcessBuilder](https://github.com/payara/Payara/issues/334)
* [314 - Extend Payara Micro api to enable deployment from an InputStream](Extend Payara Micro api to enable deployment from an InputStream)
* [297 - Extend Payara Micro api to enable deployment from an InputStream](https://github.com/payara/Payara/issues/297)
* [175 - Add extra usage instructions for set-batch-runtime-configuration Asadmin command](https://github.com/payara/Payara/issues/175)
* [339 - Upgrade to Hazelcast 3.5 for JCache fix](https://github.com/payara/Payara/issues/339)
* [188 - CDI container should be able to inject Cache](https://github.com/payara/Payara/issues/188)
* [61 - Docker support?](https://github.com/payara/Payara/issues/61)

* [361 - Update Japanese translation](https://github.com/payara/Payara/pull/361)
* [347 - Payara micro enhancements](https://github.com/payara/Payara/pull/347)
* [325 - Jcache enhancements](https://github.com/payara/Payara/pull/325)
* [359 - Automatically increment busy payara micro http and https ports](https://github.com/payara/Payara/pull/359)

# Fixed Issues
This section details the GitHub issues marked as bugs that have been fixed for this release.

* [329 - Add support for access-logging of session attributes](https://github.com/payara/Payara/issues/329)
* [330 - glassfish-ha module uses incorrect groupId for ha-hazelcast-store dependency](https://github.com/payara/Payara/issues/330)
* [276 - lib/ext does not exist in domains created by 4.1.152 resulting in failure during add-library](https://github.com/payara/Payara/issues/276)
* [291 - Fix of domainConfig argument, the index specified error.](https://github.com/payara/Payara/pull/291)
* [293 - Fix Payara Micro Warnings on boot](https://github.com/payara/Payara/issues/293)
* [288 - payara embedded/micro artifacts unresolvable in maven central repo](https://github.com/payara/Payara/issues/288)
* [204 - JBatch fails to execute job on @Startup](https://github.com/payara/Payara/issues/204)

## Upstream Fixes
This section details the fixes brought in from the GlassFish upstream.

* [Fix for GLASSFISH-20856](https://github.com/payara/Payara/commit/5f1bfcd6b3264c3f82ab7842fcf184b276a6e6fc)
* [fix for bug GLASSFISH-20864](https://github.com/payara/Payara/commit/4a96564a60bb3e4009fa5f9141604f704bbd62f8)
* [Glassfish part of the fix of the https://java.net/jira/browse/GRIZZLY-1786](https://github.com/payara/Payara/commit/68d6f1e810b23e177efdf1f7040e2e46406f606a)
* [GLASSFISH-21131 fix](https://github.com/payara/Payara/commit/31dff65155de83ef4f7e1749244fb6ed00a6e8ca)
* [fix aggregated test report for newer hudson versions](https://github.com/payara/Payara/commit/e51a3e5babc8ee05e3ce141cca88ca9ab896fdd7)
* [Fix for GLASSFISH-21366](https://github.com/payara/Payara/commit/a90f9cad50f19a458ac634f25f69d580ffabecc7)
* [Changed fix for GF 20680326](https://github.com/payara/Payara/commit/b5f3237d6aac9c0c22ab45092bf109d71abde6fb)
* [fix broken images links, and allow jdk8 to be used to have the {@docRoot}](https://github.com/payara/Payara/commit/ef5cdd175c9af70899d055ebcf150b13c5974b74)
* [FindBug fix](https://github.com/payara/Payara/commit/a1cbcfddf865b605833ddf59a7f50c30c2716794)
* [fix for bug-20864](https://github.com/payara/Payara/commit/33dc3fe2d241861bbe610a33744401d34d65554f)
* [fix for GLASSFISH-21261](https://github.com/payara/Payara/commit/213198a8d8ef4050a0b0a06dca866c47dd89b135)
* [Fix for GLASSFISH-20932](https://github.com/payara/Payara/commit/5c35a5006c07d905c66b6ab5382552cd1a4dcb88)
* [fiix for bug-20931](https://github.com/payara/Payara/commit/5ca24d2e980fdba0af349e3b8e25367fe9a41938)
* [Fix for GLASSFISH-21343 - GlassFish fails to start on MacOSX 10.10.3](https://github.com/payara/Payara/commit/6a141b6fc89c58401ef9b6f04ca85a6c23441aae)
* [Fix for findbug GF_UNCONDITIONAL_DEBUG_LOGGING error in In stalledLibrariesResolver.java](https://github.com/payara/Payara/commit/378718ce699687b411c59d907744d8fdf6665972)
* [Fix for findbug DLS_DEAD_LOCAL_STORE error in WebContainer.java](https://github.com/payara/Payara/commit/7f2aeb91020716e2aab6fec79b91e2ec21cd4a5d)
* [fix no args usage of gfbuild.sh](https://github.com/payara/Payara/commit/4f0b17f8b3b3a4b774202f073d4ccea1ba8731ae)
* [Fix for GLASSFISH-21251](https://github.com/payara/Payara/commit/7649bf723f8ffbcb996db38412990e05f030b730)
* [Fix for GLASSFISH-20842 - X-Forwarded-Proto not honored by glassfish 4.0](https://github.com/payara/Payara/commit/8e7c15e08eb78e7aa7dbe15747c08d65dfe0cd52)
* [Commit for Bug GLASSFISH-21028:Deployment from Web Console: temporary files are not deleted](https://github.com/payara/Payara/commit/7a16f16d906b316a1abaa8e827087b33990ace53)

