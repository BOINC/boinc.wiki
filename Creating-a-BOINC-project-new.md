## What is a BOINC project?

At a low level, a BOINC project consists of

* A [MySQL database](DataBase)
* A [directory structure](ServerDirs)
* A [configuration file](ProjectConfigFile), which specifies [options](ProjectOptions),
   [daemons](ProjectDaemons), and [periodic tasks](ProjectTasks).

  * A [master URL](Master-Url);
  the web server must be configured so that this
  points to a particular directory.

The components of a BOINC project can reside on a single computer,
or be spread across multiple computers.
A single computer can host multiple BOINC projects.

## Server HW/SW

The BOINC server must run Linux, preferably a recent version.
It can run on bare hardware, or on a VM on your computer,
or on a VM in a cloud node.

## Configure the server

You must then:
* Install a bunch of packages
* Configure MySQL
* Configure Apache
* Download and build the BOINC server software
* Create a project using the `make_project` script

These steps are detailed in
[Create a BOINC server (cookbook)](Create-a-BOINC-server-(cookbook)).

and there's a video showing the process:
[<img src=" https://github.com/BOINC/boinc/wiki/images/video-icon-8040.png" width=30px valign=bottom title="Watch video">](https://www.youtube.com/watch?v=mbAM-T09Tkk)

In the above cookbooks, the server uses an IP address in its URL.
At some point you'll want the get a domain name to
use as your project URL.
You'll also want to configure your server to
[use Secure Socket Layer (SSL)](SecureHttp)


## Operations

Some of these are mentioned in the above cookbook):
* [Administrative web interface](HtmlOps)
* [Project control](StartTool)
* [The make_project script](MakeProject)
* [The project configuration file](ProjectConfigFile)
    * [Project options](ProjectOptions)
    * [Daemons](ProjectDaemons)
    * [Periodic tasks](ProjectTasks)
    * [Other job-processing daemons](BackendPrograms)
    * [Server-side file deletion](FileDeleter)
    * [Database purging utility](DbPurge)
* [Security issues](SecurityIssues)
    * [Server security](ProjectSecurity)
    * [Encryption utility program](KeySetup)
    * [Code signing](CodeSigning)

## Getting volunteers

Once your project is working and fully tested,
you'll need to get volunteers.
Here are some steps:

* [Contact us](Contact-BOINC) to get it approved and listed
on the BOINC web site.
* [Contact us](Contact-BOINC) to potentially get it listed on Science United.
* Publicize it by whatever means are available to you:
social media, Reddit, alumni magazines, conferences, etc.
