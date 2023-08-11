THIS PAGE IS SUPERCEDED BY THE INFORMATION IN THE TEMURIN-BUILD FAQ at https://github.com/adoptium/temurin-build/blob/master/FAQ.md#what-are-the-prerequisites-for-a-system-used-for-builds


# Minimum OS levels for AdoptOpenJDK binaries

(Related issue for this page: https://github.com/AdoptOpenJDK/openjdk-website/issues/161)

This page documents the OSs we build on, and therefore the minimum levels that can be supported. This is different from the [supported platforms page](https://adoptopenjdk.net/supported_platforms.html) which tries to capture everything we believe we are able to support and lists other distributions.

* Linux/x86 - RHEL/CentOS 6
* Linux/s390x - RHEL 7
* Linux/aarch64 - RHEL/CentOS 7
* Linux/ppcle - RHEL/CentOS 7
* Linux/riscv - 
* Linux/arm32 - Ubuntu 16.04
* AIX 7.1TL04 and above (builds may work on TL03, but not TL02) (HOTSPOT-based)
* AIX 7.1TL05SP05 (OPENJ9)
* macos 10.10
* ~SmartOS 14.1~
* ~FreeBSD 11.0~
* Windows 2012

Note for reference - links to general openjdk pages:

* openjdk [Supported build platforms](https://wiki.openjdk.java.net/display/Build/Supported+Build+Platforms)
* Where to [download and install openjdk](http://openjdk.java.net/install/)
* [OpenJ9 platform support](https://www.eclipse.org/openj9/docs/openj9_support/#platform-support)