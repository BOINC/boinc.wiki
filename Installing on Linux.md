BOINC can be installed on a Linux computer in any of several ways.

## Package managers 

Some Linux distributions (Fedora, Ubuntu, Debian, possibly others) have BOINC installation packages.
The advantages of installing via the package manager are:

* the resulting BOINC installation runs BOINC as an unprivileged user, increasing security.
* the package manager checks for dependencies and installs any additional libraries required to run BOINC on your Linux distro
* installs BOINC as a daemon (BOINC runs automatically at boot time even if no user is logged in)
* BOINC updates can be automated if your Linux distro has automated package update capability (most popular distros do)

In general there are two packages that can be installed separately, one for BOINC Client and another for [BOINC Manager](BOINC_Manager).
Only the client part is required but you will likely want to install the manager if you want a GUI.

* [Fedora](Installing_BOINC_on_Fedora)
* [Debian and Ubuntu](Installing_BOINC_on_Debian_or_Ubuntu)
* [Gentoo](Installing_BOINC_on_Gentoo)

The installers start the BOINC client at boot time.
[How to stop or start the BOINC client after boot.](Stop_or_start_BOINC_daemon_after_boot)

## The Berkeley Installer 
The ''Berkeley Installer'' is available [directly from the BOINC project](http://boinc.berkeley.edu/download.php).

The installer is a self-extracting archive.
This type of installation requires that you be familiar with the UNIX command-line interface.
The download files have names like <code>boinc_6.2.14_i686-pc-linux-gnu.sh</code>.
After downloading the file, you'll need to be in the directory where you download the archive to unpack it.  

Here is an example.  The archive is downloaded to the desktop. It is then moved to the home directory.
Finally BOINC is unpacked and installed.  All of this can be done within a regular user account.  Root privileges are not needed.

This creates a directory called <tt>BOINC/</tt> under the home directory containing the following files:
; boinc : The BOINC core client.<dl><dt>

boinc
</dt>
<dd>
The BOINC core client.
</dd>
</dl>

; boincmgr : The [BOINC Manager](BOINC_Manager).<dl><dt>

boincmgr
</dt>
<dd>
The [BOINC Manager](BOINC_Manager).
</dd>
</dl>

; boinccmd :  A [command line tool](boinccmd_tool) for controlling a running core client.<dl><dt>

boinccmd
</dt>
<dd>
A [command line tool](boinccmd_tool) for controlling a running core client.
</dd>
</dl>

; run_client : A script that cd's into the BOINC directory and runs the core client.<dl><dt>

run_client
</dt>
<dd>
A script that cd's into the BOINC directory and runs the core client.
</dd>
</dl>

; run_manager : A script that cd's into the BOINC directory and runs the manager.<dl><dt>

run_manager
</dt>
<dd>
A script that cd's into the BOINC directory and runs the manager.
</dd>
</dl>


You may want to [automatically start the core client at boot time](Starting_BOINC_on_boot_(Unix)).  If you do not want to auto-start BOINC and prefer a manual start method then in a terminal enter

## Flatpak 

The BOINC client is available as a
[Flatpak](https://flathub.org/apps/details/edu.berkeley.BOINC)

## Download a bootable ISO image 

Such an image (for Intel architecture, somewhat out of date) is here:
https://delta1512.github.io/BOINCOS/

An image for embedded ARM systems:
https://github.com/CallMeFoxie/EmbeddedBOINC

These are not maintained by BOINC; use at your own risk.

## Running BOINC using Docker 

A Docker image containing a BOINC client can be downloaded from here:
https://hub.docker.com/r/boinc/client/
You can run this image using Docker on any 64-bit Intel computer (Linux, FreeBSD, Mac, or Windows).

Notes:
* Idle detection won't work.
* The image contains an old version of the client; we don't maintain it.
* You can control the client using a BOINC GUI running locally or remotely.

## Build from Source 

BOINC is open source software.  You can download the source code and build your own BOINC client, if you so desire, or even set up your own BOINC project.  It's not as easy as either of the two methods above, but it may turn out to be more interesting.  And some people might even be interested in contributing to the ongoing BOINC development efforts.

If you want to build BOINC on Linux, you need to keep in mind that BOINC consists of both client software and project server software.  To run BOINC on your own Linux computer and contribute to existing projects you only need to build the **client** software.

Instructions for building BOINC from source code are in a separate developer's wiki.  You will need to start with these pages:
* [Software Prerequisites for Linux](http://boinc.berkeley.edu/trac/wiki/SoftwarePrereqsUnix)
* [Get BOINC source code](http://boinc.berkeley.edu/trac/wiki/SourceCodeGit)
* [Building BOINC on Unix](http://boinc.berkeley.edu/trac/wiki/BuildSystem)

There is also useful documentation on other web sites:
* [Building the BOINC Client Software](http://www.boinc-wiki.info/Building_the_BOINC_Client_Software) (from the Unofficial BOINC wiki)
* [Building BOINC and BOINC Applications on Linux](http://www.spy-hill.net/help/boinc/boinc-on-linux.html) (from Spy Hill) - building the client is a by-product of these old and rather long instructions which were mainly aimed at people who want to set up a BOINC project
* [Installing and Running the BOINC client on Unix](http://www.spy-hill.net/help/boinc/unix.html) (from Spy Hill) - how to install and configure the client once you have built it
