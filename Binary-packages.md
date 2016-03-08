Lists "channels" that provide burp in binary package format for various systems and distributions.  

This is a permanent _Work In Progress_ **Community** effort: it's provided _as-is_, please check by yourself too 

Alternate scheme: build and install burp by hand

_Note to contributors_: 
* please timestamp your contribution 
* provide source information

Content:
* [RHEL and CentOS](#rhel-and-centos)
* [Fedora](#fedora)
* [Debian](#debian)
* [Ubuntu](#ubuntu)
* [Suse / OpenSuse](#suse--opensuse)
* [VoidLinux ](#voidlinux)
* [ArchLinux](#archlinux)
* [AlpineLinux](#alpinelinux)
* [Linux/Unix alternate scheme](#linuxunix-alternate-scheme)
* [NetBSD](#netbsd)
* [FreeBSD](#freebsd)
* [OpenBSD](#openbsd)
* [Apple MacOS X](#apple-macos-x)
* [Sun-Oracle Solaris / SmartOS / Illuminos](#sun-oracle-solaris--smartos--illuminos)
* [Microsoft Windows ](#microsoft-windows)


## RHEL and CentOS

_updated_: 2016-03

burp is not available out-of-stock in Red Hat Entreprise Linux (and derivatives like CentOS) distributions.  
Use one of these additional channels:

* RHEL/CentOS 6 and 7:
    * EPEL (Extra Packages for Enterprise Linux):
        about EPEL: see https://fedoraproject.org/wiki/EPEL  
        Overall packaging status (Fedora and EPEL): https://apps.fedoraproject.org/packages/burp  
        As of 2016-03-04:  
        * provide 1.4.40 `burp-client` and `burp-server` packages,
        * 2.0.34 burp**2**-client and burp**2**-server packages _should_ be available on 2016-04

* RHEL/CentOS **5**:  
    burp not available via EPEL  
    (missing `uthash-devel` and `yajl-devel` required building packages)

## Fedora

_updated_: 2016-03

burp is available since Fedora 22.  
See its Overall packaging status page details (both Fedora and EPEL):  
https://apps.fedoraproject.org/packages/burp

As of 2016-03-04:  
* provide 1.4.40 `burp-client` and `burp-server` packages,
* 2.0.34 burp**2**-client and burp**2**-server packages _should_ be available on 2016-04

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

_updated_: 2016-03

* burp 1.4.40 available in the channel  "AUR"  
    see https://aur.archlinux.org/packages/?O=0&SeB=nd&K=burp&outdated=&SB=n&SO=a&PP=50&do_Search=Go

## AlpineLinux

_updated_: 2016-03

 * burp 1.4.32 available in the channel "testing"  
    see https://pkgs.alpinelinux.org/packages?name=burp%25&repo=all&arch=x86_64&maintainer=all

## Linux/Unix alternate scheme

_updated_: 2016-03

Depending on your situation, you might use an alternate package system than the native one.  
For instance:

* NetBSD's pkgsrc framework (http://pkgsrc.org/) and/or Joyent's one (https://pkgsrc.joyent.com/) (alternate package format)   
    burp 1.4.40 available

## NetBSD

_updated_: 2016-03

burp 1.4.40 is available since NetBSD 6.1

## FreeBSD

_updated_: 2013-03

burp 1.4.40 is available in the FreeBSD Ports collection.

XXX for all FreeBSD versions ?

## OpenBSD

_updated_: 2016-03

* burp is NOT available within OpenBSD package system as of 2016-03  
    (checked list on mirror http://ftp.bytemine.net/pub/OpenBSD/5.8/packages/amd64/)

* Consider using alternate package format like NetBSD's pkgsrc framework (http://pkgsrc.org/) and/or Joyent's one (https://pkgsrc.joyent.com/) (alternate package format)  

## Apple MacOS X

_updated_: 2016-03

Not natively. Use one of the following binary package providers:

* Homebrew (see http://brew.sh/)  
    burp 1.4.40 is available (see http://braumeister.org/formula/burp)

* NetBSD's pkgsrc framework by Joyent https://pkgsrc.joyent.com/  (alternate package format)  
    burp 1.4.40 available

## Sun-Oracle Solaris / SmartOS / Illuminos

_updated_: 2016-03

Not natively. Use one of the following providers:

* NetBSD's pkgsrc framework by Joyent https://pkgsrc.joyent.com/  (alternate package format)  
    burp 1.4.40 available


## Microsoft Windows 

Windows XP, 7, 8, 10 and their counterpart server releases (WS2003, WS2008, WS2012).  
Only burp client is available (1.x and 2.x).  
Provided by the burp's official project: see http://burp.grke.org/download.html

