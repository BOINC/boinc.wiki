BOINC is a platform for 'volunteer computing',
in which consumer devices (desktops, laptops, tables, phones)
are used for high-throughput scientific computing.

The goal of BOINC is to provide large computing power at small cost.

For help with BOINC, post to the
[BOINC projects email list](https://groups.google.com/a/ssl.berkeley.edu/g/boinc_projects).

* [BOINC overview](BOINC-overview)
* [BOINC projects and account managers](BOINC-projects)

## BOINC Central

By far the easiest way to compute with BOINC is to
use [BOINC Central](https://boinc.berkeley.edu/central).
BOINC Central uses a Docker-based system called [BUDA](BUDA-overview).
All you need to do is register,
package your application using Docker,
and submit jobs through [a simple web interface](BUDA-job-submission).

## Create your own BOINC project

Alternatively, you can create and operate your own BOINC project.
This can potentially give you more computing power than BOINC Central.
However, it requires that buy or rent server hardware,
and that your team has various technical skills
(Linux sysadmin, MySQL, network management).

* [Create a BOINC server (cookbook)](Create-a-BOINC-server-(cookbook)) &middot; [<img src=" https://github.com/BOINC/boinc/wiki/images/video-icon-8040.png" width=30px valign=bottom title="Watch video">](https://www.youtube.com/watch?v=mbAM-T09Tkk)

## Use BUDA if possible

We recommend that your project use BUDA to package
applications and handle job processing.

* [Setting up BUDA](BUDA-setup)

## If you don't use BUDA

However, BUDA has some limitations,
and it can only use volunteer computers that have Docker installed.
BOINC provides many other ways to package applications
and process jobs.

* [[Developing and deploying apps new]]
* [[Job submission and control new]]
* [[Input file management new]]
* [[Output file management new]]

## Project operation and maintenance

* [Technical](Project-technical-issues-new)
* [Volunteer](Project-volunteer-issues-new)
