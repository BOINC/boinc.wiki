BOINC is a platform for 'volunteer computing',
in which consumer devices (desktops, laptops, tablets, smartphones)
are used for high-throughput scientific computing.
The goal of BOINC is to provide computational scientists
with lots of computing power at a little or no cost.

* See [an overview of BOINC](BOINC-overview).
* At the highest level, the BOINC world consists of
independent 'projects' (like LHC@home and Einstein@home).
Volunteers can donate computing power to one or more projects,
and can use 'account managers' to simplify this.
[Details](BOINC-projects).

If you have questions, [contact us](Contact-BOINC).
To contact admins of existing BOINC projects, post to the
[BOINC projects email list](https://groups.google.com/a/ssl.berkeley.edu/g/boinc_projects).

## Use BOINC Central

The easiest way to compute with BOINC is to
use [BOINC Central](https://boinc.berkeley.edu/central),
a project at UC Berkeley.
It uses a Docker-based system called [BUDA](BUDA-overview).
To use BOINC Central, you just need to:

* Register with BOINC Central.
* Package your application (Linux-based, Intel or ARM) using Docker.
* Manage your apps and submit jobs through [a simple web interface](BUDA-job-submission).

## ... or create your own BOINC project

Alternatively, you can create and operate your own BOINC project.
This can potentially give you more computing power than BOINC Central.
It also gives you control over apps and job submission;
you don't have to use BUDA.

However, it requires that you buy or rent server hardware,
and that you have various technical skills
(Linux sysadmin, MySQL, network management).
You may also need to attract and retain volunteers.

A BOINC project can serve more than one researcher.
There are various [[organizational options]].
For example, a project could serve as a [[virtual campus computing center]].

* [[Creating a BOINC project new]]

### Use BUDA if possible

We recommend that you use BUDA to package
applications and handle job processing.
BUDA makes things simple both for project admins
and for users (job submitters).
It eliminates the need to build Windows and Mac executables,
and it lets users add new applications without help from admins.

* [Setting up BUDA](BUDA-setup)

### ... or build your own platform-specific applications

BUDA has limitations,
and it can only use volunteer computers that have Docker installed.
BOINC provides other ways to package applications and process jobs.

* [[BOINC apps new]]

Note: in general, files that are sent to clients
(application files and input files) are 'immutable':
once you've used a name for a given file,
you can't use the same name for a file with different contents.
To enforce this, files typically have version numbers or timestamps.

BUDA hides this from users by automatically generating
unique internal names for files.

### Attracting volunteers

Once your project is working and fully tested, you'll need to get volunteers.
Here are some steps:

* [Contact us](Contact-BOINC) to get your project listed on the BOINC web site
and on Science United.
* Publicize your project by whatever means are available to you:
social media, Reddit, alumni magazines, conferences, etc.

BOINC provides a number of features for attraction and retaining user:

* [Volunteer issues](Project-volunteer-issues-new)

### Project operation and maintenance

Once your project is running, you'll need to deal with:

* [Technical issues](Project-technical-issues-new)
