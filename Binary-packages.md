This is a _Work In Progress_ **Community** list of channels that provide burp binary packages for various systems / distributions (instead of build and install it by hand)  

_Note for contributors_: 
* please timestamp your contribution 
* provide source information

Content:
* [RHEL and CentOS](#rhel-and-centos)
* [Fedora](#fedora)
* [Debian](#febian)
* [Ubuntu](#ubuntu)
* [Suse / OpenSuse](#suse--opensuse)
* [VoidLinux ](#voidlinux)
* [ArchLinux](#archlinux)
* [AlpineLinux](#alpinelinux)
* [Linux (alternate scheme)](#linux-alternate-scheme)
* [NetBSD](#netbsd)
* [FreeBSD](#freebsd)
* [OpenBSD](#openbsd)
* [Apple MacOS X](#apple-macos-x)
* [Sun-Oracle Solaris / SmartOS / Illuminos](#sun---oracle-solaris--smartos--illuminos)
* [Microsoft Windows ](#microsoft-windows)


## RHEL and CentOS

_updated_: 2016-03

burp is not available out-of-stock in Red Hat Entreprise Linux (and derivatives like CentOS) distributions.  
Use one of these additional channels:

* EPEL (Extra Packages for Enterprise Linux): see https://fedoraproject.org/wiki/EPEL  
    for RHEL/CentOS 5 6 or 7  
    * provide 1.4.40 `burp-client` and `burp-server` packages,
    * 2.0.34 burp**2**-client and burp**2**-server packages _should_ be available on 2016-04


## Fedora

_updated_: 2016-03

burp is supposed to be provided within the distribution (Fedora 22+ ?), since EPEL is a subset of its package database.

XXX someone to confirm ?

## Debian

_updated_: 

Same as Ubuntu ?  

## Ubuntu 

_updated_: 2016-03

* PPA https://launchpad.net/~hugo-vanduijn/+archive/ubuntu/burp-latest
    2016-03: provide burp 1.4.40  
    info from this ML thread : https://sourceforge.net/p/burp/mailman/burp-users/thread/154421f0587e93ba5ce290497bcb909a.squirrel%40grke.net/#msg34903323  

## Suse / OpenSuse

_updated_: 

## VoidLinux 

_updated_: 2016-03

In Official XBPS repository (http://repo.voidlinux.eu):

* provide 1.4.40 `burp-client` and `burp-server` packages,
* 2.0.34 burp**2**-client and burp**2**-server packages _should_ be available on 2016-04  
    (see PR https://github.com/voidlinux/void-packages/pull/3744)

## ArchLinux

_updated_: 

XXX TODO

## AlpineLinux

_updated_: 

XXX TODO

## Linux (alternate scheme)

_updated_: 2016-03

Depending on your situation, you might use an alternate package management than the provided one.  
For instance:

* NetBSD's pkgsrc framework by Joyent https://pkgsrc.joyent.com/  (alternate package format)  
    1.4.40 provided

## NetBSD

_updated_: 2016-03

burp 1.4.40 natively available since NetBSD 6.1

## FreeBSD

_updated_: 2013-03

burp 1.4.40 is available in the FreeBSD Ports collection.

## OpenBSD

_updated_: 

XXX TODO 

## Apple MacOS X

_updated_: 2016-03

Not natively. Use one of the following binary package providers:

* Homebrew (see http://brew.sh/)  
    1.4.40 is available (see http://braumeister.org/formula/burp)

* NetBSD's pkgsrc framework by Joyent https://pkgsrc.joyent.com/  (alternate package format)  
    1.4.40 provided

## Sun-Oracle Solaris / SmartOS / Illuminos

_updated_: 2016-03

Not natively. Use one of the following providers:

* NetBSD's pkgsrc framework by Joyent https://pkgsrc.joyent.com/  (alternate package format)  
    1.4.40 provided


## Microsoft Windows 

Windows XP, 7, 8, 10 and their counterpart server releases (WS2003, WS2008, WS2012).  
Only burp client is available (1.x and 2.x).  
Provided by the burp's official project: see http://burp.grke.org/download.html

