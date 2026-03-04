BOINC is a platform for 'volunteer computing',
in which consumer devices (desktops, laptops, tables, phones)
are used for high-throughput scientific computing.

The goal of BOINC is to provide researchers
with lots of computing power at a small (or zero) cost.

For more information, [contact BOINC staff](Contact-BOINC).
To contact admins of existing BOINC projects,
post to the
[BOINC projects email list](https://groups.google.com/a/ssl.berkeley.edu/g/boinc_projects).

* [BOINC overview](BOINC-overview)
* [BOINC projects and account managers](BOINC-projects)

## 1. Use BOINC Central if possible

By far the easiest way to compute with BOINC is to
use [BOINC Central](https://boinc.berkeley.edu/central).
BOINC Central uses a Docker-based system called [BUDA](BUDA-overview).
To use it, all you need to do is:

* register with BOINC Central
* package your application using Docker
* manage your apps and submit jobs through [a simple web interface](BUDA-job-submission).

## 2. ... or create your own BOINC project

Alternatively, you can create and operate your own BOINC project.
This can potentially give you more computing power than BOINC Central.
However, it requires that buy or rent server hardware,
and that your team has various technical skills
(Linux sysadmin, MySQL, network management).

[[Creating a BOINC project new]]

### 3.1 Use BUDA if possible

We recommend that your project use BUDA to package
applications and handle job processing.

* [Setting up BUDA](BUDA-setup)

### 3.2 ... or use lower-level systems

However, BUDA has some limitations,
and it can only use volunteer computers that have Docker installed.
BOINC provides many other ways to package applications
and process jobs.

* [[Developing and deploying apps new]]
* [[Job submission and control new]]
* [[Input file management new]]
* [[Output file management new]]

## 3.3 Project operation and maintenance

Once your project is operational, you'll need to deal with

* [Technical issues](Project-technical-issues-new)
* [Volunteer issues](Project-volunteer-issues-new)
