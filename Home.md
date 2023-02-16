# What is Netatalk 2.x?
Netatalk is an open source implementation of AFP, Apple's legacy file sharing protocol, originally standing for AppleTalk Filing Protocol. This is what classic Mac OS as well as earlier versions of Mac OS X (until 10.8) uses for file sharing, when Apple deprecated AFP in favor of Samba.

As of Netatalk 3.0, support for Apple's legacy AppleTalk (DDP) protocol was dropped. AppleTalk is required for Macs running System 6.0 through Mac OS 7.6, as well as Apple IIe and IIgs computers, to be able to connect to an AppleShare server out of the box. Additionally, AppleTalk support brings the convenience of a printer server (**papd**) which can act as a two-way bridge for using modern printers on old Macs, and vice versa, as well as a time server (**timelord**) plus an Apple II netboot server (**a2boot**.)

One major motivation for keeping Netatalk 2.2 alive, is the ability to understand both AppleTalk (DDP) and TCP/IP (DSI) which allows it to serve as a bridge between very old Apple II and Mac systems, and modern macOS and other systems that understand AFP.

# Netatalk Manual
1. [Introduction to Netatalk](wiki/Chapter-1.-Introduction-to-Netatalk)
1. [Installation](wiki/Chapter-2.-Installation)
1. [Setting up Netatalk](wiki/Chapter-3.-Setting-up-Netatalk)
1. [Upgrading from Netatalk 1.x](wiki/Chapter-4.-Upgrading-from-Netatalk-1.x)
1. [Manual Pages](wiki/Chapter-5.-Manual-Pages)
1. [Legal Notice](wiki/Legal-Notice)

# Links
## Other Netatalk Versions
* [Upstream Netatalk](https://github.com/Netatalk/Netatalk/tree/branch-netatalk-2-2), the 2.2 branch of the mother project
* [Netatalk-Classic](https://github.com/christopherkobayashi/netatalk-classic), an AppleTalk-only fork of Netatalk
* A [macOS port of Netatalk 3](https://github.com/dgsga/netatalk)

## Adjacent Projects
* [macipgw](https://macipgw.sourceforge.io), MacIP Gateway for Netatalk on FreeBSD
* Linux port of [macipgw](https://github.com/jasonking3/macipgw)
* [A2SERVER](https://github.com/RasppleII/a2server), distribution built on top of Debian, Netatalk, and macipgw
* [MacIP](https://www.macip.net), another distribution built on top of Debian, Netatalk, and macipgw

## External Resources
* [FAQ](https://github.com/Netatalk/Netatalk/wiki/FAQ)
* [Using GDB to Analyze a Crash](https://github.com/Netatalk/Netatalk/wiki/Using-GDB-to-Analyze-a-Crash)
* [Special Files and Folders](https://github.com/Netatalk/Netatalk/wiki/Special-Files-and-Folders)
* [Classic Mac Networking](http://www.applefool.com/se30/) guide by Mk.558
* [Netatalk integration with PiSCSI](https://github.com/PiSCSI/piscsi/wiki/AFP-File-Sharing)
* [Differences between AFP versions](https://developer.apple.com/library/archive/documentation/Networking/Conceptual/AFP/AFPVersionDifferences/AFPVersionDifferences.html)