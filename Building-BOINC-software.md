The BOINC software consists of several parts:
* Server
* Client software (client, Manager, boinccmd)
* Application library (API)

The [BOINC repository](SourceCodeGit) includes all of these parts.

Each of these parts can be built
for different platforms (e.g. Win, Mac, Linux, Android).
Depending on your goals, you probably need just a subset of these.
For example, if you're developing a BOINC project,
you might want to build the server software for Linux,
and the API software for Win, Mac, and Linux.

## Application library [(overview)](CompileApp)

You'll need this if you're developing an application to run on BOINC
(unless you use the [Wrapper](WrapperApp) or [VirtualBox](VboxApps),
in which case you can use pre-built executables).

* [Windows](CompileAppWin)
* [Unix](CompileAppLinux)
* [Mac](BuildMacApp)
* [Android](AndroidBuildApp)

## Server

* [Linux](https://github.com/BOINC/boinc/wiki/Create-a-BOINC-server-(cookbook))

## Client [(overview)](CompileClient)
* [Win](CompileClient)
* [Linux](Building-boinc-on-unix). See also [compatibility VM](VmCompatibility).
* [Mac](MacBuild)
* [Android](AndroidBuildClient)

