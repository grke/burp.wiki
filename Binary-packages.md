Lists "channels" that provide binary packages of burp for various systems and distributions.  
This is a permanent _Work In Progress_ **Community** effort: it's provided _as-is_, please check by yourself too.

Alternate scheme: build and install burp by hand

_Note to contributors_: please timestamp your contribution and provide source information.

Content:
* [RHEL, CentOS and Fedora](#rhel-centos-and-fedora)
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


## RHEL, CentOS and Fedora
 
_updated_: 2019-03

burp is not available within Red Hat Entreprise Linux distribution (nor derivatives like CentOS).  
However, alternate yum channels/repo provide it:

* EPEL (Extra Packages for Enterprise Linux):  
    see https://fedoraproject.org/wiki/EPEL  
    Overall packaging status (Fedora and EPEL): https://apps.fedoraproject.org/packages/burp  
    As of 2016-03-18:  
    * provide 1.4.40 `burp-client` and `burp-server` packages for el6 and el7 (**not** el5)
    * 2.x burp**2**-client and burp**2**-server packages are not yet provided, waiting for their inclusion:  
        see opened request here: https://bugzilla.redhat.com/show_bug.cgi?id=1318814
    * there is an opened request to add burp 1.x in EPEL for el5:  
        see opened request (since 2016-03): https://bugzilla.redhat.com/show_bug.cgi?id=1318967

* Fedora: burp 1.x is available in Fedora since Fedora 22.  
    See its overall packaging status page details (both Fedora and EPEL):  
    https://apps.fedoraproject.org/packages/burp  
    as of 2016-03, it provides only a 1.4.40 `burp-client` and `burp-server` packages.  
    2.x burp**2**-client and burp**2**-server packages are not yet provided, waiting for their inclusion:  
    see https://bugzilla.redhat.com/show_bug.cgi?id=1318814


* Unofficial Fedora/EPEL/COPR yum channel from yopito: https://copr.fedorainfracloud.org/coprs/yopito/burp2/  that provides _stable_ releases:
    As of 2019-03, it provides:
    * 1.4.40 `burp-client` and `burp-server` packages for el**5** (since missing in EPEL for el5),
    * 2.2.18 burp**2**-client and burp**2**-server packages for el5, el6, el7 and Fedora (starting f22).

* Unofficial Fedora/EPEL/COPR yum channel that provides the __latest__ releases: https://copr.fedorainfracloud.org/coprs/yopito/burp2-latest/
    As of 2019-03, it provides:
    * 2.3.2 burp**2**-client and burp**2**-server packages for el6, el7 and Fedora (starting f22).

## Debian
_updated_: 2018-08

* Debian has official packages in many versions, see https://packages.debian.org/search?keywords=burp

_updated_: 2016-06

* Debian Unstable has Burp 1.4.40 (the latest stable release).  It will soon migrate to Debian 9 and Ubuntu 16.10.

* The unofficial Repository for Debian/Ubuntu by the guy who develops the burp-ui burp web frontend.  
Provides both burp 1.x and 2.x (only 64bit packages) for Debian wheezy (7), jessie (8) and
stretch (testing), and for Ubuntu trusty (14.04) and xenial (16.04)  
See https://ziirish.info/debian/README.txt 

## Ubuntu 

_updated_: 2016-04-26

burp 1.x:
* https://ziirish.info/debian/README.txt, see section [Debian](#debian)
* PPA https://launchpad.net/~hugo-vanduijn/+archive/ubuntu/burp-latest  
    2016-03: provide burp 1.4.40  
    info from this ML thread : https://sourceforge.net/p/burp/mailman/burp-users/thread/154421f0587e93ba5ce290497bcb909a.squirrel%40grke.net/#msg34903323  
* PPA https://launchpad.net/~vshn/+archive/ubuntu/backup

*Burp2*

* https://ziirish.info/debian/README.txt
* PPA https://launchpad.net/~vshn/+archive/ubuntu/backup

## Suse / OpenSuse

_updated_: 2018-02-28

`burp` is not yet part of main packages repositories but you can search [software.opensuse.org](https://software.opensuse.org/package/burp?search_term=burp) which reveals packages for 1.4.40 version in `Archiving:Backup` repository and 2.0.54 version package built by an openSUSE Tumbleweed user.

## VoidLinux 

_updated_: 2019-03

The Official XBPS repository of this distribution (http://repo.voidlinux.org) provides:

* 2.2.18 `burp2-client` and `burp2-server` packages (__stable__ release)
* 1.4.40 `burp-client` and `burp-server` packages (__old__ stable) ... DEPRECATED: do not use

## ArchLinux

_updated_: 2016-03

* burp 1.4.40 available in the channel  "AUR":
    see https://aur.archlinux.org/packages/burp-backup/

* burp 2.0.36 available in channel "AUR": 
    see https://aur.archlinux.org/packages/burp-backup-dev/

## AlpineLinux

_updated_: 2016-03

 * burp 1.4.32 available in the channel "testing"  
    see https://pkgs.alpinelinux.org/packages?name=burp*&branch=&repo=&arch=x86_64&maintainer=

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

_updated_: 2018-03-08

There is 2.0 and 2.1 burp version in available in OpenBSD ports - [`sysutils/burp`](https://cvsweb.openbsd.org/cgi-bin/cvsweb/ports/sysutils/burp/). Direct upgrade from 2.0 to 2.1 is not supported as both version are burp port "branches". To migrate from 2.0.x to 2.1.x, one has to `pkg_delete` old burp and install new one.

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

