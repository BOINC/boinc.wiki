BOINC is a platform for 'volunteer computing',
in which consumer devices (desktops, laptops, tablets, smartphones)
are used for high-throughput scientific computing.
The goal of BOINC is to provide computational scientists
with lots of computing power at a little or no cost.

If you have questions, [contact us](Contact-BOINC).
To contact admins of existing BOINC projects, post to the
[BOINC projects email list](https://groups.google.com/a/ssl.berkeley.edu/g/boinc_projects).

* [BOINC overview](BOINC-overview)
* [BOINC projects and account managers](BOINC-projects)

## 1. Use BOINC Central

By far the easiest way to compute with BOINC is to
use [BOINC Central](https://boinc.berkeley.edu/central),
which is a BOINC project operated by us.
It uses a Docker-based system called [BUDA](BUDA-overview).
To use BOINC Central, all you need to do is:

* Register with BOINC Central.
* Package your application using Docker.
* Manage your apps and submit jobs through [a simple web interface](BUDA-job-submission).

## 2. ... or create your own BOINC project

Alternatively, you can create and operate your own BOINC project.
This can potentially give you more computing power than BOINC Central.
It also gives you control over apps and job submission;
you don't have to use BUDA.

However, it requires that you buy or rent server hardware,
and that you have various technical skills
(Linux sysadmin, MySQL, network management).

A BOINC project can serve more than one researcher.
There are various [[organizational options]].
For example, a project could serve as a
[[virtual campus computing center]].

* [[Creating a BOINC project new]]

### 3.1 Use BUDA if possible

If you create your own project,
We recommend that you use BUDA to package
applications and handle job processing.

* [Setting up BUDA](BUDA-setup)

### 3.2 ... or use lower-level systems

However, BUDA has some limitations,
and it can only use volunteer computers that have Docker installed.
BOINC provides other ways to package applications and process jobs.

* [[Developing and deploying apps new]]
* [[Job submission and control new]]
* [[Input file paradigms]]
* [[Output file paradigms]]

### 3.3 Project operation and maintenance

Once your project is operational, you'll need to deal with

* [Technical issues](Project-technical-issues-new)
* [Volunteer issues](Project-volunteer-issues-new)
